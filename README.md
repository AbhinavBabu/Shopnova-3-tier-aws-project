# ShopNova — AWS 3-Tier Microservices Architecture

> **Production-inspired scalable 3-tier microservices e-commerce platform deployed on AWS**

[![Architecture](https://img.shields.io/badge/Architecture-3--Tier%20AWS-orange?style=flat-square)](docs/architecture/architecture-overview.md)
[![Docker](https://img.shields.io/badge/Container-Docker%20Compose-blue?style=flat-square)](infrastructure/docker/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%2020-green?style=flat-square)](services/)
[![React](https://img.shields.io/badge/Frontend-React%2018-61DAFB?style=flat-square)](services/frontend-service/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%207-brightgreen?style=flat-square)](docs/deployment/mongodb-setup.md)
[![SQS](https://img.shields.io/badge/Messaging-Amazon%20SQS-FF9900?style=flat-square)](docs/architecture/sqs-flow.md)

---

## Overview

ShopNova is a fully containerised, cloud-native e-commerce application built to demonstrate real-world AWS infrastructure design. It implements a clean 3-tier architecture — presentation, application, and data — across isolated network layers with production-grade concerns: load balancing, auto scaling, asynchronous messaging, private subnet isolation, and IAM-based access control.

The project is intentionally designed to reflect what a **startup-scale production deployment on AWS looks like** — not just a Docker tutorial, but a system that could handle real traffic, scale under load, and recover from failures automatically.

---

## Architecture

```
                          ┌─────────────────┐
          Users           │   Route 53      │
         ────────────────►│   DNS           │
                          └────────┬────────┘
                                   │
                          ┌────────▼────────┐
                          │  External ALB   │ ← Internet-facing
                          │  (Public ALBs)  │
                          └────────┬────────┘
                                   │
                     ┌─────────────▼──────────────┐
                     │       Frontend EC2          │
                     │   nginx + React SPA         │ ← Public Subnet
                     │     (port 3000)             │
                     └─────────────┬──────────────┘
                                   │ /api/* proxy
                          ┌────────▼────────┐
                          │  Internal ALB   │ ← Private, not internet-accessible
                          │ (path routing)  │
                          └────────┬────────┘
                    ┌──────────────┼──────────────┐
                    │              │              │
             ┌──────▼──────┐ ┌────▼────┐ ┌──────▼──────┐
             │auth-service │ │product  │ │order-service│ ← Private Subnet
             │   :8001     │ │:8002    │ │   :8003     │   (Auto Scaling Group)
             └─────────────┘ └─────────┘ └──────┬──────┘
                                                 │ SQS
                                         ┌───────▼───────┐
                                         │notification-  │
                                         │service :8004  │ ← SQS Consumer
                                         └───────┬───────┘
                                                 │ Email
                                                 ▼
                                           User Inbox
                    │              │              │
                    └──────────────▼──────────────┘
                                   │ TCP:27017
                          ┌────────▼────────┐
                          │   MongoDB EC2   │ ← Private DB Subnet
                          │  (port 27017)   │   (no public IP)
                          └─────────────────┘
```

---

## AWS Services Used

| Service | Role |
|---|---|
| **EC2** | Hosts frontend, backend services, and MongoDB |
| **Application Load Balancer (x2)** | External (public) + Internal (private) routing |
| **Auto Scaling Group** | Horizontally scales backend EC2 instances |
| **Launch Templates** | Defines the backend EC2 configuration |
| **Target Groups** | Health-check-based routing to service ports |
| **Route 53** | DNS — maps custom domain to External ALB |
| **Amazon SQS** | Async order-notification event queue |
| **IAM Roles** | Least-privilege SQS access for EC2 instances |
| **NAT Gateway** | Outbound internet for private subnet resources |
| **VPC + Subnets** | Network isolation (public / private / DB layers) |
| **Security Groups** | Firewall rules between each layer |

---

## Microservices

| Service | Port | Technology | Responsibility |
|---|---|---|---|
| **auth-service** | 8001 | Node.js + Express + JWT | User registration, login, token issuance |
| **product-service** | 8002 | Node.js + Express + Mongoose | Product catalogue, auto-seeding |
| **order-service** | 8003 | Node.js + Express + SQS SDK | Order creation, SQS event publishing |
| **notification-service** | 8004 | Node.js + Nodemailer + SQS SDK | SQS polling, email confirmation |
| **frontend-service** | 3000 | React 18 + Vite + nginx | SPA + API reverse proxy |

---

## Key Features

- **3-Tier Architecture** — Strict separation of presentation, application, and data tiers
- **Auto Scaling** — Backend fleet scales automatically based on CPU utilisation
- **Zero-Downtime Routing** — ALB drains connections before replacing unhealthy instances
- **Async Notifications** — SQS decouples order creation from email delivery
- **Private Networking** — Backend services and MongoDB have no internet exposure
- **IAM Instance Roles** — No hardcoded AWS credentials; EC2 inherits permissions automatically
- **Runtime Config** — nginx reverse proxy targets are environment-variable-driven (`envsubst`)
- **Local Dev Parity** — Same services run locally with `docker compose` — no cloud account needed

---

## Repository Structure

```
shopnova-3-tier/
│
├── docs/                        # Architecture and deployment documentation
│   ├── architecture/            # System design, networking, security, scaling
│   └── deployment/              # Step-by-step AWS deployment guides
│
├── infrastructure/              # Infrastructure configuration
│   ├── docker/                  # Docker Compose files (local + split-EC2)
│   └── env/                     # Environment variable templates
│
├── services/                    # Application microservices
│   ├── auth-service/            # Authentication (port 8001)
│   ├── product-service/         # Products (port 8002)
│   ├── order-service/           # Orders + SQS producer (port 8003)
│   ├── notification-service/    # Email + SQS consumer (port 8004)
│   └── frontend-service/        # React SPA + nginx (port 3000)
│
├── assets/                      # Diagrams and presentation materials
│   └── presentation/
│
├── .gitignore
├── LICENSE
├── PROJECT-STRUCTURE.md         # Detailed folder purpose reference
└── README.md                    # This file
```

---

## Local Development Setup

**Prerequisites:** Docker Desktop 24+, Git

```bash
# 1. Clone the repository
git clone https://github.com/your-org/shopnova-3-tier.git
cd shopnova-3-tier

# 2. Configure environment (minimal setup — SQS/email optional locally)
cp infrastructure/env/.env.example .env
# Edit .env: set JWT_SECRET to any local string

# 3. Start all services
docker compose -f infrastructure/docker/docker-compose.yml --env-file .env up --build

# 4. Open http://localhost:3000
```

The local Compose file starts all 5 services plus a MongoDB container — no cloud account required for local development.

For detailed setup: [docs/deployment/local-setup.md](docs/deployment/local-setup.md)

---

## Production Deployment Overview

Deployment uses two separate Compose files — one per EC2 type:

### Backend EC2 (private subnet)
```bash
cp infrastructure/env/backend.env.example .env.backend.local
# Fill in: MONGO_HOST, JWT_SECRET, SQS_QUEUE_URL, EMAIL_USER, EMAIL_PASS

docker compose -f infrastructure/docker/docker-compose.backend.yml \
  --env-file .env.backend.local up -d
```

### Frontend EC2 (public subnet)
```bash
cp infrastructure/env/frontend.env.example .env.frontend.local
# Fill in: AUTH_SERVICE_HOST, PRODUCT_SERVICE_HOST, ORDER_SERVICE_HOST
#          (all point to the Internal ALB DNS name, port 80)

docker compose -f infrastructure/docker/docker-compose.frontend.yml \
  --env-file .env.frontend.local up -d
```

For the complete deployment guide: [docs/deployment/ec2-deployment.md](docs/deployment/ec2-deployment.md)

---

## Documentation

| Document | Description |
|---|---|
| [Architecture Overview](docs/architecture/architecture-overview.md) | 3-tier model, AWS components, ALB-ASG-TG |
| [Request Flow](docs/architecture/request-flow.md) | End-to-end request path from browser to MongoDB |
| [Networking](docs/architecture/networking.md) | VPC, subnets, security groups, NAT Gateway |
| [Security](docs/architecture/security.md) | IAM roles, private isolation, secret management |
| [Scaling](docs/architecture/scaling.md) | Launch templates, ASG policies, health checks |
| [SQS Flow](docs/architecture/sqs-flow.md) | Async notification producer/consumer pattern |
| [Local Setup](docs/deployment/local-setup.md) | Run everything locally with Docker Compose |
| [EC2 Deployment](docs/deployment/ec2-deployment.md) | Deploy to AWS EC2 step by step |
| [ALB Setup](docs/deployment/alb-setup.md) | External and Internal ALB configuration |
| [ASG Setup](docs/deployment/asg-setup.md) | Auto Scaling Group and scaling policies |
| [Route 53 Setup](docs/deployment/route53-setup.md) | DNS, Alias records, ACM HTTPS |
| [MongoDB Setup](docs/deployment/mongodb-setup.md) | MongoDB EC2 install and configuration |
| [Common Errors](docs/troubleshooting/common-errors.md) | Diagnosis and fixes for 7 common failure types |
| [Health Check Debugging](docs/troubleshooting/health-check-debugging.md) | ALB health check analysis and debugging |

---

## Future Improvements

| Enhancement | Benefit |
|---|---|
| AWS Secrets Manager | Eliminate env file secrets; automatic rotation |
| MongoDB Replica Set | High availability for the data tier |
| CloudFront CDN | Cache React SPA globally; reduce frontend EC2 load |
| ACM + HTTPS | Encrypted traffic via ALB with a free managed certificate |
| Dead-Letter Queue (DLQ) | Capture unprocessable SQS messages for analysis |
| CloudWatch Dashboards | Centralised monitoring for all services |
| CI/CD Pipeline | GitHub Actions → ECR → rolling ASG Instance Refresh |
| Multi-Region Failover | Route 53 failover routing between two regional deployments |

---

## License

MIT — see [LICENSE](LICENSE) for details.
