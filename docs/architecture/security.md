# Security

## Security Design Principles

ShopNova follows the **principle of least privilege** and **defence in depth**:

1. No resource is accessible unless explicitly permitted
2. Each layer can only talk to the layer directly below it
3. Credentials are never hardcoded — all secrets are injected via environment variables
4. The database has zero internet exposure

---

## IAM Roles

### EC2 Instance Role — Backend (iam-role-shopnova-backend)

Attached to Backend EC2 instances via an **Instance Profile**.

**Permissions:**

| Action | Resource | Purpose |
|---|---|---|
| `sqs:SendMessage` | `arn:aws:sqs:*:*:shopnova-notification-queue` | order-service publishes events |
| `sqs:ReceiveMessage` | `arn:aws:sqs:*:*:shopnova-notification-queue` | notification-service polls |
| `sqs:DeleteMessage` | `arn:aws:sqs:*:*:shopnova-notification-queue` | Delete after processing |
| `sqs:GetQueueAttributes` | `arn:aws:sqs:*:*:shopnova-notification-queue` | SDK health checks |

**How it works:**
- The IAM role is attached to the Launch Template used by the ASG
- When a new Backend EC2 instance launches, it automatically inherits the role
- The AWS SDK (inside Docker containers on that EC2) picks up credentials via the **EC2 Instance Metadata Service (IMDS)**
- No `AWS_ACCESS_KEY_ID` or `AWS_SECRET_ACCESS_KEY` env vars are needed

**Sample IAM Policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:ACCOUNT_ID:shopnova-notification-queue"
    }
  ]
}
```

---

## Private Subnet Isolation

### Backend Services

- Backend EC2 instances live in **private subnets with no public IP**
- The only inbound path is: `Internet → External ALB → Frontend EC2 → Internal ALB → Backend`
- No direct SSH access from the internet (use AWS Systems Manager Session Manager or a Bastion host in a public subnet)
- Outbound internet access goes through the **NAT Gateway** (one-way: outbound only)

### MongoDB

- MongoDB EC2 is in a **private DB subnet** — completely isolated from the internet
- Security group `sg-mongodb` only allows inbound TCP port 27017 from `sg-backend`
- Even if an attacker gained access to the Frontend EC2, they cannot reach MongoDB (Frontend's `sg-frontend` has no outbound rule to `sg-mongodb`)
- No public IP assigned

---

## Security Group Chain

The security groups form a strict chain — each group only trusts the group directly upstream:

```
Internet
  ↓ (anyone)
sg-external-alb
  ↓ (sg-external-alb only)
sg-frontend
  ↓ (sg-frontend only)
sg-internal-alb
  ↓ (sg-internal-alb only)
sg-backend
  ↓ (sg-backend only)
sg-mongodb
```

**Lateral movement is impossible:**
- `sg-frontend` cannot talk directly to `sg-backend` (no rule)
- `sg-backend` cannot talk to `sg-external-alb` (no rule)
- `sg-mongodb` only accepts connections from `sg-backend`

---

## Secret Management

### Environment Variables (Current)

All sensitive values are injected as environment variables through Docker Compose `.env` files:

| Secret | Services | Notes |
|---|---|---|
| `JWT_SECRET` | auth-service, order-service | Must be identical across both |
| `EMAIL_USER` / `EMAIL_PASS` | notification-service | Gmail App Password (not login password) |
| `MONGO_HOST` | auth, product, order | Private IP of MongoDB EC2 |
| `SQS_QUEUE_URL` | order-service, notification-service | Full SQS queue URL |
| `AWS_REGION` | order-service, notification-service | Must match queue region |

**Best Practices Applied:**
- `.env` files are listed in `.gitignore` — never committed to the repository
- Example files (`backend.env.example`, `frontend.env.example`) contain only placeholder values
- IAM role replaces AWS access key/secret for SQS access on EC2

### Future Improvement — AWS Secrets Manager

For production hardening, migrate secrets to **AWS Secrets Manager**:
- JWT_SECRET, EMAIL_PASS stored as managed secrets
- EC2 instance role given `secretsmanager:GetSecretValue` permission
- Application retrieves secrets at startup via the AWS SDK
- Automatic rotation available for database credentials

---

## SQS Queue Security

- SQS queue is a **Standard Queue** (not a FIFO queue) in a private AWS-managed service
- Queue policy restricts `SendMessage` to the backend EC2 instance role
- `ReceiveMessage` and `DeleteMessage` are also restricted to the same role
- No anonymous access; no resource-based policy allowing all principals

---

## TLS / HTTPS

- External ALB can terminate HTTPS with an **ACM (AWS Certificate Manager)** certificate
- Certificate is free and auto-renews via ACM
- ALB listener on port 443 decrypts traffic; forwards as HTTP to the Frontend EC2
- HTTP Strict Transport Security (HSTS) can be added at the nginx layer

---

## SSH Access

| Instance | Access Method |
|---|---|
| Frontend EC2 | Key pair SSH from known IP (port 22) or SSM Session Manager |
| Backend EC2 | SSM Session Manager only (no public IP, no SSH inbound rule) |
| MongoDB EC2 | SSM Session Manager only (no public IP) |

> **SSM Session Manager** is the recommended approach — it requires no open port 22, no bastion host, and all sessions are logged to CloudTrail.
