# ASG Setup

## Overview

The **Auto Scaling Group (ASG)** manages the fleet of Backend EC2 instances. It automatically adds instances when CPU is high and removes them when traffic drops, ensuring the backend is always right-sized.

**Scope:** Only the **backend services** use an ASG. The Frontend EC2 and MongoDB EC2 are single instances.

---

## Step 1 — Create a Launch Template

A Launch Template defines the blueprint for every new instance the ASG creates.

### Console Steps

1. EC2 → Launch Templates → **Create Launch Template**
2. Configure:

| Field | Value |
|---|---|
| **Name** | `shopnova-backend-lt` |
| **Description** | Backend EC2 for ShopNova microservices |
| **AMI** | Amazon Linux 2023 (latest) |
| **Instance Type** | `t3.small` |
| **Key Pair** | (optional) |
| **Security Group** | `sg-backend` |
| **IAM Instance Profile** | `iam-role-shopnova-backend` |
| **Public IP** | Do not include |

### Advanced — User Data

Paste the User Data script from [ec2-deployment.md](ec2-deployment.md#step-2--deploy-backend-ec2).

> **Tip**: For production, replace inline secrets with AWS Secrets Manager retrieval in the User Data script.

---

## Step 2 — Create the Auto Scaling Group

1. EC2 → Auto Scaling Groups → **Create Auto Scaling Group**
2. **Name**: `shopnova-backend-asg`
3. **Launch Template**: `shopnova-backend-lt` (latest version)
4. **VPC**: `shopnova-vpc`
5. **Subnets**: Private Subnet 1 + Private Subnet 2 (both AZs for fault tolerance)

### Load Balancing

6. Enable: **Attach to an existing load balancer**
7. **Target groups**:
   - `tg-auth`
   - `tg-products`
   - `tg-orders`
8. **Health check type**: `ELB` (uses ALB target group health checks)
9. **Health check grace period**: `120 seconds`
   (allows time for Docker and services to start before health checks begin)

### Group Size

| Setting | Value |
|---|---|
| Minimum | `1` |
| Maximum | `3` |
| Desired | `1` |

---

## Step 3 — Configure Scaling Policies

### Scale-Out Policy (CPU > 70%)

1. ASG → **Automatic Scaling** → **Create Dynamic Scaling Policy**
2. **Policy type**: `Target Tracking Scaling`
3. **Metric type**: `Average CPU Utilization`
4. **Target value**: `70`
5. **Scale-out cooldown**: `300 seconds`
6. **Scale-in cooldown**: `300 seconds`

> **Target Tracking** automatically creates both scale-out and scale-in CloudWatch alarms. You don't need to create them separately.

### Manual Scale-Out (Optional — for testing)

```bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name shopnova-backend-asg \
  --desired-capacity 2
```

---

## Step 4 — Configure Instance Refresh (Rolling Updates)

When the Launch Template is updated (e.g., new Docker image), use **Instance Refresh** for zero-downtime rolling replacement:

1. ASG → **Instance Refresh** → **Start Instance Refresh**
2. **Minimum healthy percentage**: `50%` (at least 1 instance healthy during refresh)
3. **Instance warmup**: `120 seconds`

This replaces instances one at a time, allowing the ALB to drain connections before termination.

---

## Step 5 — Verify ASG is Working

```bash
# List running instances in the ASG
aws autoscaling describe-auto-scaling-instances \
  --query 'AutoScalingInstances[?AutoScalingGroupName==`shopnova-backend-asg`]'

# Check instance health in the ASG
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names shopnova-backend-asg \
  --query 'AutoScalingGroups[0].Instances'
```

Expected output shows instances with `HealthStatus: Healthy` and `LifecycleState: InService`.

### Check ALB Target Group Health

```bash
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:us-east-1:ACCOUNT:targetgroup/tg-auth/xxxx
```

---

## ASG Lifecycle

```
New Instance Needed (CPU spike or desired > running)
         │
         ▼
EC2 launched from Launch Template
         │
         ▼
User Data runs (~60-90 seconds)
Docker services start
         │
         ▼
Instance enters "Grace Period" (120s — no health checks yet)
         │
         ▼
ALB health checks begin
GET /health on ports 8001, 8002, 8003
         │
    ┌────┴────┐
    │         │
  PASS       FAIL
    │         │
    ▼         ▼
InService   Unhealthy → Terminate → New instance launched
Traffic
routed in
```

---

## Termination Policy

Default termination policy: **OldestInstance** (removes the oldest EC2 first when scaling in).

Before termination:
1. Instance is deregistered from all target groups
2. ALB **connection draining** (300 seconds) — in-flight requests finish
3. EC2 terminates

---

## Monitoring the ASG

| CloudWatch Alarm | Threshold | Action |
|---|---|---|
| `CPUUtilization` | > 70% for 2 periods | Scale out |
| `CPUUtilization` | < 30% for 5 periods | Scale in |
| `UnHealthyHostCount` per TG | > 0 | Alert (SNS notification) |
