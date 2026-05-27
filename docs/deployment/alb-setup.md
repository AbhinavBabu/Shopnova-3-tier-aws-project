# ALB Setup

## Overview

ShopNova uses **two Application Load Balancers**:

| ALB | Scheme | Subnets | Purpose |
|---|---|---|---|
| External ALB | Internet-facing | Public subnets | Receive internet traffic → Frontend EC2 |
| Internal ALB | Internal | Private subnets | Route backend traffic → Microservices |

---

## External ALB Setup

### Create the Load Balancer

1. AWS Console → EC2 → Load Balancers → **Create Load Balancer**
2. Choose **Application Load Balancer**
3. Configure:
   - **Name**: `shopnova-external-alb`
   - **Scheme**: `Internet-facing`
   - **IP address type**: `IPv4`
   - **VPC**: `shopnova-vpc`
   - **Subnets**: Public Subnet 1 (`10.0.1.0/24`), Public Subnet 2 (`10.0.2.0/24`)
   - **Security Group**: `sg-external-alb`

### Create Frontend Target Group

1. EC2 → Target Groups → **Create Target Group**
2. Configure:
   - **Target type**: `Instances`
   - **Name**: `tg-frontend`
   - **Protocol**: `HTTP`
   - **Port**: `3000`
   - **VPC**: `shopnova-vpc`
   - **Health check path**: `/`
   - **Health check interval**: `30s`
   - **Healthy threshold**: `2`
3. Register the Frontend EC2 instance → **port 3000**

### Add Listener to External ALB

1. External ALB → **Listeners** → **Add Listener**
2. Configure:
   - **Protocol**: `HTTP`
   - **Port**: `80`
   - **Default action**: Forward to `tg-frontend`

> **For HTTPS**: Add a second listener on port 443, use an ACM certificate, and add an HTTP → HTTPS redirect rule on the port 80 listener.

---

## Internal ALB Setup

### Create the Load Balancer

1. AWS Console → EC2 → Load Balancers → **Create Load Balancer**
2. Choose **Application Load Balancer**
3. Configure:
   - **Name**: `shopnova-internal-alb`
   - **Scheme**: `Internal`
   - **IP address type**: `IPv4`
   - **VPC**: `shopnova-vpc`
   - **Subnets**: Private Subnet 1 (`10.0.3.0/24`), Private Subnet 2 (`10.0.4.0/24`)
   - **Security Group**: `sg-internal-alb`

### Create Backend Target Groups

Create one target group per backend service:

#### tg-auth
- **Target type**: `Instances`
- **Name**: `tg-auth`
- **Protocol**: `HTTP` / **Port**: `8001`
- **Health check path**: `/health`
- **Healthy threshold**: `2` / **Unhealthy threshold**: `3`

#### tg-products
- Same as above with **Port**: `8002`, **Name**: `tg-products`

#### tg-orders
- Same as above with **Port**: `8003`, **Name**: `tg-orders`

### Add Listener with Path-Based Rules

1. Internal ALB → **Listeners** → **Add Listener**
2. **Protocol**: `HTTP` / **Port**: `80`
3. Configure **Listener Rules** (evaluated in order):

| Priority | Condition | Action |
|---|---|---|
| 1 | Path is `/api/auth*` | Forward to `tg-auth` |
| 2 | Path is `/api/products*` | Forward to `tg-products` |
| 3 | Path is `/api/orders*` | Forward to `tg-orders` |
| Default | — | Return 404 |

> **Path pattern**: Use `Path is /api/auth*` (with wildcard `*`) to match both `/api/auth/login` and `/api/auth/register`.

---

## Register Backend EC2 with Target Groups

If **not using an ASG** (manual registration):

1. EC2 → Target Groups → **tg-auth** → **Register Targets**
2. Select the Backend EC2 instance → Port: `8001` → **Include as pending**
3. Repeat for `tg-products` (port 8002) and `tg-orders` (port 8003)

If **using an ASG** (automatic registration):
- During ASG creation, attach all three target groups under **Load balancing**
- New instances register automatically when they launch

---

## Verify ALB Configuration

### Test External ALB
```bash
# From your local machine
curl http://shopnova-external-alb-xxxx.us-east-1.elb.amazonaws.com/
# Should return HTML of the React SPA
```

### Test Internal ALB (from a Backend EC2 or Frontend EC2)
```bash
# Test path routing for each backend service
curl http://shopnova-internal-alb-xxxx.us-east-1.elb.amazonaws.com/api/auth/me
# → 401 (JWT required — proves routing works)

curl http://shopnova-internal-alb-xxxx.us-east-1.elb.amazonaws.com/api/products/
# → 200 with product list

curl http://shopnova-internal-alb-xxxx.us-east-1.elb.amazonaws.com/api/orders/my
# → 401 (JWT required — proves routing works)
```

### Check Target Group Health
1. EC2 → Target Groups → Select any target group
2. **Targets** tab → check **Status** column
3. All registered instances should show **Healthy**
4. If **Unhealthy**: check [health-check-debugging.md](../troubleshooting/health-check-debugging.md)

---

## Common ALB Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Wrong security group on ALB | 502 from everywhere | Add inbound rule for the correct source SG |
| Health check path not `/health` | Target always Unhealthy | Set health check path to `/health` per service |
| Path rule missing wildcard | Only exact path matches | Use `/api/auth*` not `/api/auth` |
| Target registered on wrong port | 502 for that service | Re-register with the correct service port |
| Internal ALB subnets are public | ALB accessible from internet | Use private subnets for the Internal ALB |
