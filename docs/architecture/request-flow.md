# Request Flow

## End-to-End Request Path

Every user-initiated API call travels through the following stages:

```
User Browser
     │
     │ HTTPS (port 443) or HTTP (port 80)
     ▼
Route 53 (DNS)
     │ Alias A record → External ALB DNS
     ▼
External ALB (Public, internet-facing)
     │ Listener rule: forward to Frontend Target Group
     ▼
Frontend EC2 — nginx (port 3000)
     │ Serves static React SPA for non-/api/* requests
     │ proxy_pass for /api/* requests → Internal ALB
     ▼
Internal ALB (Private, internal-facing)
     │ Path-based routing rules:
     │   /api/auth*     → auth-service:8001
     │   /api/products* → product-service:8002
     │   /api/orders*   → order-service:8003
     ▼
Backend EC2 (Auto Scaling Group)
     │ Express.js microservice handles request
     │ Queries MongoDB for data
     ▼
MongoDB EC2 (Private DB Subnet)
     │ Returns query result
     ▼
(Response travels back up the same path)
     ▼
User Browser receives JSON response
```

---

## Stage-by-Stage Breakdown

### Stage 1 — DNS Resolution (Route 53)
- User types `shopnova.example.com`
- Route 53 resolves the Alias A record to the External ALB's DNS name
- Browser connects to the External ALB over the internet

### Stage 2 — External ALB
- Terminates the connection
- Listener on port 80 (or 443 with SSL certificate) evaluates rules
- Forwards traffic to the **Frontend Target Group**
- **Health check**: `GET /` on port 3000 of the Frontend EC2

### Stage 3 — Frontend EC2 (nginx)
- nginx serves the React SPA (`/usr/share/nginx/html`) for root `/` requests
- For `/api/*` requests, nginx consults the rendered `nginx.conf`:
  - `/api/auth/*` → `proxy_pass http://<internal-alb>:80/api/auth/`
  - `/api/products/*` → `proxy_pass http://<internal-alb>:80/api/products/`
  - `/api/orders/*` → `proxy_pass http://<internal-alb>:80/api/orders/`
- All proxy requests set: `Host`, `X-Real-IP`, `X-Forwarded-For` headers

### Stage 4 — Internal ALB
- Private ALB receives request from the Frontend EC2
- Evaluates path-based listener rules
- Forwards to the appropriate backend **Target Group**
- **Health checks**: `GET /health` on each backend service port

### Stage 5 — Backend EC2 (Microservice)
- Express.js service receives the forwarded request
- Applies JWT middleware for protected routes
- Executes business logic (validate, query DB, publish SQS event)
- Returns JSON response

### Stage 6 — MongoDB
- Mongoose opens a TCP connection to the MongoDB EC2 private IP on port 27017
- Executes the query (find, create, etc.)
- Returns result to the service

---

## Asynchronous Order Notification Flow (SQS)

Order creation uses a **fire-and-forget** pattern — the HTTP response is sent immediately, then the notification is dispatched asynchronously:

```
Browser
  │  POST /api/orders
  ▼
nginx → Internal ALB → order-service
  │
  │  1. Save order to MongoDB  ──────────────────► MongoDB
  │  2. Send HTTP 201 response ──────────────────► Browser (DONE)
  │  3. sendSqsNotification()  (async, non-blocking)
  │
  ▼
Amazon SQS Queue
  │
  │  (notification-service polls every 5 seconds)
  ▼
notification-service
  │
  ▼
Gmail SMTP → User email inbox
```

**Key design decision**: SQS decouples order creation from email delivery. A temporary email failure never fails the order request.

---

## Browser-side API Call Details

The React SPA uses axios instances with relative base URLs:

```javascript
authApi    → baseURL: "/api/auth"
productApi → baseURL: "/api/products"
orderApi   → baseURL: "/api/orders"
```

Relative URLs mean all API calls go to **the same origin** as the page (the Frontend EC2). nginx intercepts and proxies them to the Internal ALB. The browser never directly contacts the backend services.

---

## Port Reference

| Layer | Component | Port |
|---|---|---|
| External | External ALB listener | 80 / 443 |
| Frontend EC2 | nginx | 3000 |
| Internal ALB | Listener | 80 |
| Backend | auth-service | 8001 |
| Backend | product-service | 8002 |
| Backend | order-service | 8003 |
| Backend | notification-service | 8004 (SQS only, not ALB-registered) |
| Database | MongoDB | 27017 |
