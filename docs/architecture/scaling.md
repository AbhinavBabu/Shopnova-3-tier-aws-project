# Scaling

## Scaling Strategy Overview

ShopNova's backend tier uses **AWS Auto Scaling Groups (ASG)** to automatically adjust the number of EC2 instances based on real-time traffic. Only the backend services scale — the Frontend EC2 and MongoDB are single instances (acceptable for this project scope).

```
               ┌─────────────────────┐
               │    Internal ALB     │
               └──────────┬──────────┘
                           │ distributes traffic
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │Backend 1 │ │Backend 2 │ │Backend 3 │  ← Auto Scaling Group
        │(t3.small)│ │(t3.small)│ │(t3.small)│     Min: 1, Max: 3
        └──────────┘ └──────────┘ └──────────┘
              │            │            │
              └────────────┼────────────┘
                           ▼
                     MongoDB EC2
```

---

## Launch Template

The ASG uses a **Launch Template** that defines what each new Backend EC2 instance looks like:

| Setting | Value |
|---|---|
| AMI | Amazon Linux 2023 (with Docker pre-installed via User Data) |
| Instance Type | t3.small |
| IAM Instance Profile | `iam-role-shopnova-backend` |
| Security Group | `sg-backend` |
| Key Pair | (optional — use SSM for access) |
| User Data | Installs Docker, clones repo, starts `docker-compose.backend.yml` |

### Sample User Data Script
```bash
#!/bin/bash
yum update -y
yum install -y docker git
systemctl start docker
systemctl enable docker
usermod -a -G docker ec2-user

# Pull and start backend services
cd /home/ec2-user
git clone https://github.com/your-org/shopnova-3-tier.git
cd shopnova-3-tier

# Write backend env file (in practice, fetch from Secrets Manager)
cat > .env.backend.local << EOF
MONGO_HOST=10.0.5.10
JWT_SECRET=<from-secrets-manager>
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/ACCOUNT/shopnova-queue
AWS_REGION=us-east-1
EMAIL_USER=<email>
EMAIL_PASS=<pass>
EOF

docker compose -f infrastructure/docker/docker-compose.backend.yml \
  --env-file .env.backend.local up -d
```

---

## Auto Scaling Group Configuration

| Parameter | Value |
|---|---|
| Min Instances | 1 |
| Max Instances | 3 |
| Desired Capacity | 1 (initial) |
| Health Check Type | ELB (ALB health checks) |
| Health Check Grace Period | 120 seconds |
| Cooldown Period | 300 seconds |

### Target Groups Registered
All three backend target groups are registered with the ASG:
- `tg-auth` — port 8001
- `tg-products` — port 8002
- `tg-orders` — port 8003

When the ASG launches a new instance, it is **automatically registered** with all three target groups. The ALB will not route traffic to a new instance until its health checks pass.

---

## Health Checks

### ALB Health Check Configuration (per Target Group)

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Path | `/health` |
| Port | `traffic-port` (8001, 8002, or 8003) |
| Healthy threshold | 2 consecutive checks |
| Unhealthy threshold | 3 consecutive checks |
| Timeout | 5 seconds |
| Interval | 30 seconds |

### Health Check Endpoints

All backend services expose a `/health` endpoint:

```
GET http://10.0.3.x:8001/health
→ 200 OK { "status": "ok", "service": "authservice" }

GET http://10.0.3.x:8002/health
→ 200 OK { "status": "ok", "service": "product-service" }

GET http://10.0.3.x:8003/health
→ 200 OK { "status": "ok", "service": "order-service" }
```

An instance is marked **healthy** when all three endpoints return HTTP 200. An instance becomes **unhealthy** after 3 consecutive failures on any target group and is replaced.

---

## Scaling Policies

### Scale-Out (Add Instances)

**Trigger**: Average CPU utilization > 70% across the ASG for 2 consecutive periods (60s each)

**Action**: Add 1 instance

**Cooldown**: 300 seconds (prevents thrashing — waits for the new instance to boot and serve traffic before re-evaluating)

### Scale-In (Remove Instances)

**Trigger**: Average CPU utilization < 30% across the ASG for 5 consecutive periods (60s each)

**Action**: Remove 1 instance

**Connection Draining**: The ALB deregisters the instance from target groups with a **300-second draining period** — in-flight requests complete before the instance is terminated.

---

## Scale-In and Scale-Out Flow

### Scale-Out
```
CloudWatch: CPU > 70%
     ↓
ASG Policy triggered
     ↓
New EC2 launched from Launch Template
     ↓
User Data runs (Docker + services start)
     ↓
Instance registered with all 3 Target Groups
     ↓
ALB health check: GET /health × 2 = 200 OK
     ↓
Instance marked Healthy — traffic flows in
     ↓
Cooldown: 300s (no further scaling action)
```

### Scale-In
```
CloudWatch: CPU < 30% for 5 minutes
     ↓
ASG selects oldest instance for termination
     ↓
Instance deregistered from Target Groups
     ↓
ALB connection draining: 300s
     ↓
All in-flight requests complete
     ↓
EC2 instance terminated
```

---

## Stateless Service Design

Services scale horizontally because they are **stateless**:
- No session data stored in memory (JWT tokens are self-contained)
- No shared disk volumes between instances
- All state lives in MongoDB (separate instance — not scaled here)
- SQS ensures notification events are not lost even if the publishing instance is replaced

This is what makes horizontal scaling work without data loss.
