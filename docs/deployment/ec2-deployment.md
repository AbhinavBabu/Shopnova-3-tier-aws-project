# EC2 Deployment

## Overview

ShopNova is deployed across three EC2 instance types:

| Instance | Subnet | Role | Compose File |
|---|---|---|---|
| Frontend EC2 | Public | nginx + React SPA | `docker-compose.frontend.yml` |
| Backend EC2 (ASG) | Private | 4 microservices | `docker-compose.backend.yml` |
| MongoDB EC2 | Private (DB) | MongoDB database | (manual setup) |

Deploy in this order: **MongoDB → Backend → Frontend**

---

## Step 0 — Prerequisites

On your local machine or CI:
- AWS CLI configured with appropriate permissions
- EC2 key pair created (if using SSH access)
- VPC, subnets, NAT Gateway, and security groups configured (see [networking.md](../architecture/networking.md))
- Internal and External ALBs created (see [alb-setup.md](alb-setup.md))

---

## Step 1 — Deploy MongoDB EC2

See [mongodb-setup.md](mongodb-setup.md) for the full guide.

**Quick summary:**
- Launch a `t3.small` EC2 in the DB private subnet with `sg-mongodb` security group
- Install MongoDB 7: `sudo yum install -y mongodb-org`
- Start and enable: `sudo systemctl start mongod && sudo systemctl enable mongod`
- Note the **private IP** (e.g., `10.0.5.10`) — you'll need it for `MONGO_HOST`

---

## Step 2 — Deploy Backend EC2

### Launch Instance

| Setting | Value |
|---|---|
| AMI | Amazon Linux 2023 (`al2023-ami-*`) |
| Instance Type | `t3.small` |
| Subnet | Private Subnet 1 (`10.0.3.0/24`) |
| Security Group | `sg-backend` |
| IAM Instance Profile | `iam-role-shopnova-backend` |
| Public IP | **Disabled** (private subnet) |

### User Data (paste in Launch Template)

```bash
#!/bin/bash
set -e

# Update and install Docker
yum update -y
yum install -y docker git
systemctl start docker
systemctl enable docker
usermod -a -G docker ec2-user

# Install Docker Compose v2
mkdir -p /usr/local/lib/docker/cli-plugins
curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
  -o /usr/local/lib/docker/cli-plugins/docker-compose
chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Clone the repository
cd /home/ec2-user
git clone https://github.com/your-org/shopnova-3-tier.git
chown -R ec2-user:ec2-user shopnova-3-tier
cd shopnova-3-tier

# Write backend env file
# In production: replace with AWS Secrets Manager retrieval
cat > .env.backend.local << 'EOF'
MONGO_HOST=10.0.5.10
JWT_SECRET=CHANGE_THIS_TO_A_STRONG_SECRET
SQS_QUEUE_URL=https://sqs.us-east-1.amazonaws.com/YOUR_ACCOUNT/shopnova-queue
AWS_REGION=us-east-1
EMAIL_USER=your@gmail.com
EMAIL_PASS=your_app_password
EOF

# Start backend services
docker compose -f infrastructure/docker/docker-compose.backend.yml \
  --env-file .env.backend.local up -d

echo "Backend services started"
```

### Verify Backend is Running

SSH via SSM Session Manager or from the frontend EC2:

```bash
# Check service health from within the backend EC2
curl http://localhost:8001/health
curl http://localhost:8002/health
curl http://localhost:8003/health
```

Expected responses:
```json
{"status":"ok","service":"authservice"}
{"status":"ok","service":"product-service"}
{"status":"ok","service":"order-service"}
```

---

## Step 3 — Deploy Frontend EC2

### Launch Instance

| Setting | Value |
|---|---|
| AMI | Amazon Linux 2023 |
| Instance Type | `t3.micro` |
| Subnet | Public Subnet 1 (`10.0.1.0/24`) |
| Security Group | `sg-frontend` |
| IAM Instance Profile | (none required) |
| Public IP | **Enabled** (or via External ALB — no public IP needed) |

### User Data

```bash
#!/bin/bash
set -e

yum update -y
yum install -y docker git
systemctl start docker
systemctl enable docker
usermod -a -G docker ec2-user

mkdir -p /usr/local/lib/docker/cli-plugins
curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
  -o /usr/local/lib/docker/cli-plugins/docker-compose
chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

cd /home/ec2-user
git clone https://github.com/your-org/shopnova-3-tier.git
chown -R ec2-user:ec2-user shopnova-3-tier
cd shopnova-3-tier

cat > .env.frontend.local << 'EOF'
AUTH_SERVICE_HOST=internal-alb.us-east-1.elb.amazonaws.com
AUTH_SERVICE_PORT=80
PRODUCT_SERVICE_HOST=internal-alb.us-east-1.elb.amazonaws.com
PRODUCT_SERVICE_PORT=80
ORDER_SERVICE_HOST=internal-alb.us-east-1.elb.amazonaws.com
ORDER_SERVICE_PORT=80
EOF

docker compose -f infrastructure/docker/docker-compose.frontend.yml \
  --env-file .env.frontend.local up -d

echo "Frontend service started"
```

### Verify Frontend is Running

```bash
# From the frontend EC2
curl http://localhost:3000
# Should return HTML of the React SPA

# Test backend proxy
curl http://localhost:3000/api/auth/me
# Should return 401 (JWT required) — proves nginx → ALB → backend is working
```

---

## Step 4 — Register with ALB Target Groups

After the Backend EC2 is running:
1. Open AWS Console → EC2 → Target Groups
2. Select `tg-auth`, add the Backend EC2 private IP on port 8001
3. Select `tg-products`, add on port 8002
4. Select `tg-orders`, add on port 8003
5. Wait for health checks to show **Healthy**

If using an ASG, registration is automatic — instances register when they launch.

---

## Deployment Checklist

- `[ ]` MongoDB EC2 running, accepting port 27017
- `[ ]` Backend EC2 started, all 3 health checks return 200
- `[ ]` Backend EC2 registered in all 3 ALB target groups and showing Healthy
- `[ ]` Internal ALB listener rules configured (see [alb-setup.md](alb-setup.md))
- `[ ]` Frontend EC2 started, nginx running on port 3000
- `[ ]` Frontend EC2 registered in External ALB target group
- `[ ]` External ALB DNS resolves and returns the React SPA
- `[ ]` Route 53 alias record points to External ALB
- `[ ]` End-to-end test: Register user → Login → View products → Place order → Receive email
