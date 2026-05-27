# Architecture Overview

## What is ShopNova?

ShopNova is a production-inspired, cloud-native e-commerce platform built on a **3-tier microservices architecture** deployed on AWS. It demonstrates real-world patterns including public/private subnet separation, load balancing, auto scaling, asynchronous messaging, and secure database isolation.

---

## The 3-Tier Model

```
┌─────────────────────────────────────────────────────┐
│                    PRESENTATION TIER                 │
│     React SPA served by nginx on Frontend EC2        │
│              (Public Subnet)                         │
└────────────────────────┬────────────────────────────┘
                         │ HTTP /api/*
┌────────────────────────▼────────────────────────────┐
│                    APPLICATION TIER                  │
│   Node.js Microservices (auth, product, order,       │
│   notification) on Backend EC2 in Auto Scaling Group │
│              (Private Subnet)                        │
└────────────────────────┬────────────────────────────┘
                         │ mongoose TCP:27017
┌────────────────────────▼────────────────────────────┐
│                      DATA TIER                       │
│         MongoDB on dedicated EC2 instance            │
│              (Private DB Subnet)                     │
└─────────────────────────────────────────────────────┘
```

| Tier | Technology | Subnet | Purpose |
|---|---|---|---|
| Presentation | React + nginx | Public | Serve SPA, proxy API calls |
| Application | Node.js (x4 services) | Private | Business logic, authentication |
| Data | MongoDB | Private (DB) | Persistent storage |

---

## AWS Components

### Traffic Entry
- **Route 53** — Maps the custom domain (`shopnova.example.com`) to the External ALB via an Alias A record
- **External ALB (Public)** — Internet-facing load balancer in public subnets; terminates user HTTPS traffic and forwards to Frontend EC2

### Presentation Layer
- **Frontend EC2** — t3.micro/small in a public subnet; runs Docker (nginx + React SPA); proxies `/api/*` calls to the Internal ALB

### Application Layer
- **Internal ALB (Private)** — Internal load balancer reachable only from the Frontend EC2; routes path-based to backend services
- **Auto Scaling Group (ASG)** — Manages the fleet of Backend EC2 instances (target: 1–3 instances)
- **Backend EC2 instances** — Run Docker Compose with 4 microservices (auth:8001, product:8002, order:8003, notification:8004)

### Async Messaging
- **Amazon SQS** — Order-placed events published by `order-service`; consumed by `notification-service` for email delivery

### Data Layer
- **MongoDB EC2** — Single instance in a private DB subnet; no public IP; only accessible from backend EC2 security group

### Supporting
- **NAT Gateway** — Allows outbound internet access (SQS API calls, Gmail SMTP) from private subnets without exposing instances
- **IAM Roles** — Grant EC2 instances least-privilege access to SQS; no hardcoded AWS credentials

---

## Public vs Private Subnet Separation

```
VPC: 10.0.0.0/16
│
├── Public Subnets (10.0.1.0/24, 10.0.2.0/24)
│   ├── External ALB
│   ├── Frontend EC2 (nginx + React)
│   └── NAT Gateway
│
├── Private Subnets (10.0.3.0/24, 10.0.4.0/24)
│   ├── Internal ALB
│   └── Backend EC2 instances (ASG)
│
└── Private DB Subnets (10.0.5.0/24, 10.0.6.0/24)
    └── MongoDB EC2
```

- Backend services are **never directly reachable from the internet**
- MongoDB is **only reachable from the backend security group**
- All outbound calls from private subnets route through the **NAT Gateway**

---

## ALB → ASG → Target Group Relationship

```
Internal ALB
 │
 ├── Listener: HTTP:80
 │   ├── Rule: Path /api/auth*     → Target Group: tg-auth     (port 8001)
 │   ├── Rule: Path /api/products* → Target Group: tg-products (port 8002)
 │   └── Rule: Path /api/orders*   → Target Group: tg-orders   (port 8003)
 │
 └── Target Groups
     └── Each TG registered with ASG instances via the Launch Template
         └── Health Check: GET /health (HTTP 200 expected)
```

- The ASG automatically registers new EC2 instances with all target groups on launch
- Unhealthy instances are deregistered and terminated; new ones are launched
- Scale-out adds instances to target groups; scale-in drains connections before termination

---

## Microservices

| Service | Port | Responsibility |
|---|---|---|
| `auth-service` | 8001 | User registration, login, JWT issuance |
| `product-service` | 8002 | Product catalogue, seeding |
| `order-service` | 8003 | Order creation, SQS event publishing |
| `notification-service` | 8004 | SQS polling, email delivery |
