# Common Errors

## Error 1 — `502 Bad Gateway` from the Browser

### Symptom
User visits the app and sees `502 Bad Gateway` from nginx.

### Possible Causes & Fixes

**A. nginx couldn't resolve the Internal ALB hostname**
- `AUTH_SERVICE_HOST` / `PRODUCT_SERVICE_HOST` / `ORDER_SERVICE_HOST` env vars are wrong or empty
- Fix: Check container env vars
  ```bash
  docker exec shopnova-frontend env | grep SERVICE_HOST
  ```
- Fix: Verify the Internal ALB DNS name is correct in `.env.frontend.local`

**B. Internal ALB target group is Unhealthy**
- Backend services not running, or health checks failing
- Fix: Check target group health in AWS Console → EC2 → Target Groups
- Fix: Check backend health directly: `curl http://localhost:8001/health` from the backend EC2

**C. Security group blocking nginx → Internal ALB**
- `sg-frontend` is missing outbound TCP 80 to `sg-internal-alb`
- Fix: Add the outbound rule to `sg-frontend`

**D. nginx.conf not rendered (env vars were empty at startup)**
- `envsubst` wrote empty strings into `proxy_pass http://:80/api/auth/`
- nginx failed to start, Docker restarted it, still fails
- Fix: Check nginx container logs
  ```bash
  docker logs shopnova-frontend
  ```
- Fix: Ensure all 6 env vars are set before `docker compose up`

---

## Error 2 — Backend Services Restart-Loop on Start

### Symptom
`docker ps` shows backend containers restarting repeatedly.

### Cause
MongoDB is unreachable — `db.js` calls `process.exit(1)` on connection failure. `restart: unless-stopped` causes perpetual restarts.

### Fix
```bash
# From the backend EC2, test MongoDB connectivity
nc -zv <MONGO_HOST> 27017

# If connection refused:
# → Check sg-mongodb allows inbound 27017 from sg-backend
# → Check MongoDB is running on the DB EC2: systemctl status mongod

# If timeout:
# → Check MONGO_HOST is the correct private IP
# → Check route tables in both subnets allow VPC-internal traffic

# View service logs for the specific error
docker logs shopnova-auth
docker logs shopnova-product
docker logs shopnova-order
```

---

## Error 3 — `401 Unauthorized` on All API Requests After Login

### Symptom
Login succeeds, but every subsequent request returns `401 Unauthorized`.

### Possible Causes

**A. JWT_SECRET mismatch**
- `auth-service` signed the token with a different `JWT_SECRET` than `order-service` uses to verify
- Fix: Ensure `JWT_SECRET` is identical across all backend services
  ```bash
  docker exec shopnova-auth env | grep JWT_SECRET
  docker exec shopnova-order env | grep JWT_SECRET
  ```

**B. JWT_SECRET is missing (undefined)**
- `jwt.sign(payload, undefined)` produces a token that `jwt.verify(token, undefined)` also accepts locally but fails if the value changes
- Fix: Set `JWT_SECRET` to a non-empty value in `.env.backend.local`

**C. Token expired**
- Default JWT expiry is set in the auth-service code (check `authController.js`)
- Fix: Log in again to get a fresh token

---

## Error 4 — Products Page is Empty (No Products Showing)

### Symptom
The products page loads but shows no items.

### Cause
`product-service` seeds its database on startup. If the seeder failed or MongoDB wasn't ready, no products were inserted.

### Fix
```bash
# Check product-service logs for seeder errors
docker logs shopnova-product

# If seeder ran but MongoDB wasn't ready:
# Restart product-service to re-run the seeder
docker compose -f infrastructure/docker/docker-compose.yml restart product-service

# Verify products exist in MongoDB
docker exec -it shopnova-mongo mongosh
use productdb
db.products.countDocuments()  # Should be > 0
```

---

## Error 5 — Orders Created but No Email Received

### Symptom
Order creation returns 201, but the customer never receives a confirmation email.

### Possible Causes

**A. SQS_QUEUE_URL is empty or wrong**
- `SendMessage` fails silently (error caught and logged)
- Fix: Check order-service logs for `Failed to send SQS notification`
  ```bash
  docker logs shopnova-order | grep -i sqs
  ```
- Fix: Set the correct `SQS_QUEUE_URL` in `.env.backend.local`

**B. EC2 has no SQS IAM permissions**
- No IAM instance profile attached, no AWS credentials in env
- Fix: Attach `iam-role-shopnova-backend` to the EC2 instance profile
- Or temporarily set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in env

**C. Outbound port 443 blocked (NAT Gateway not configured)**
- SQS uses HTTPS (port 443) — blocked security group or missing NAT Gateway
- Fix: Add outbound TCP 443 to 0.0.0.0/0 in `sg-backend`
- Fix: Ensure a NAT Gateway exists in the public subnet with a route from the private route table

**D. EMAIL_USER / EMAIL_PASS are wrong**
- Gmail App Password invalid or 2-Step Verification not enabled
- Fix: Check notification-service logs
  ```bash
  docker logs shopnova-notification | grep -i email
  docker logs shopnova-notification | grep -i error
  ```
- Fix: Regenerate the Gmail App Password (Google Account → Security → App Passwords)

---

## Error 6 — `Cannot GET /` or React SPA Not Loading

### Symptom
Browser returns a plain `Cannot GET /` error.

### Cause
The Docker build failed and the `dist/` folder is empty, or nginx is serving a directory with no `index.html`.

### Fix
```bash
# Rebuild the frontend image with verbose output
docker compose -f infrastructure/docker/docker-compose.yml build --no-cache frontend-service

# Check if the build succeeded (look for "built in X.Xs" in the Vite output)
docker logs shopnova-frontend

# Verify files exist in the container
docker exec shopnova-frontend ls /usr/share/nginx/html
# Should show: index.html assets/ ...
```

---

## Error 7 — Docker Build Fails With `npm install` Errors

### Symptom
`docker compose up --build` fails at the `npm install` step.

### Possible Cause
`package-lock.json` is missing or out of sync with `package.json`.

### Fix
```bash
# On the affected service directory
cd services/auth-service   # or product-service, etc.
npm install               # regenerates package-lock.json
```

Then rebuild:
```bash
docker compose -f infrastructure/docker/docker-compose.yml up --build auth-service
```

---

## Quick Diagnostic Commands

```bash
# View all container statuses
docker compose -f infrastructure/docker/docker-compose.yml ps

# Tail all service logs
docker compose -f infrastructure/docker/docker-compose.yml logs -f

# Check nginx rendered config
docker exec shopnova-frontend cat /etc/nginx/conf.d/default.conf

# Ping backend services from within the frontend container
docker exec shopnova-frontend wget -qO- http://auth-service:8001/health  # local compose
docker exec shopnova-frontend wget -qO- http://<alb-dns>:80/api/auth/me  # EC2 setup

# Check MongoDB connection from backend
docker exec shopnova-auth node -e "
  const mongoose = require('mongoose');
  mongoose.connect(process.env.AUTH_MONGO_URI || 'mongodb://localhost:27017/authdb')
    .then(() => console.log('Connected'))
    .catch(err => console.error(err.message));
"
```
