# Project Structure

A detailed reference for every folder and file in this repository.

---

## Root Layout

```
shopnova-3-tier/
│
├── docs/                  ← All documentation
├── infrastructure/        ← Infrastructure configuration (Docker, env)
├── services/              ← Application source code (5 microservices)
├── assets/                ← Diagrams, screenshots, presentation materials
│
├── .gitignore             ← Git ignore rules
├── LICENSE                ← MIT license
├── PROJECT-STRUCTURE.md   ← This file
└── README.md              ← Project overview and quick-start guide
```

---

## `docs/` — Documentation

All documentation is written in Markdown and organised by category.

```
docs/
├── architecture/          ← System design documentation
│   ├── architecture-overview.md  ← 3-tier model, AWS components, ALB-ASG-TG
│   ├── request-flow.md           ← End-to-end request path (browser → DB)
│   ├── networking.md             ← VPC, subnets, security groups, NAT GW
│   ├── security.md               ← IAM roles, private isolation, secret mgmt
│   ├── scaling.md                ← Launch templates, ASG, health checks
│   └── sqs-flow.md               ← Async notification producer/consumer
│
├── deployment/            ← Step-by-step deployment guides
│   ├── local-setup.md            ← Run all services locally with Docker
│   ├── ec2-deployment.md         ← Deploy to AWS EC2 (all 3 instance types)
│   ├── alb-setup.md              ← External + Internal ALB configuration
│   ├── asg-setup.md              ← Auto Scaling Group and Launch Templates
│   ├── route53-setup.md          ← DNS, Alias records, ACM HTTPS
│   └── mongodb-setup.md          ← MongoDB EC2 install and configuration
│
└── troubleshooting/       ← Debugging guides
    ├── common-errors.md          ← 7 common failure types with fixes
    └── health-check-debugging.md ← ALB health check analysis and diagnosis
```

**Purpose of `docs/`**: Acts as the project's runbook. A developer or ops engineer with no prior knowledge of this project should be able to deploy it end-to-end using only these documents.

---

## `infrastructure/` — Infrastructure Configuration

Contains all Docker Compose and environment configuration. Separates infrastructure concerns from application code.

```
infrastructure/
│
├── docker/                ← Docker Compose files
│   ├── docker-compose.yml          ← All-in-one for local development
│   ├── docker-compose.backend.yml  ← Backend services only (private EC2)
│   └── docker-compose.frontend.yml ← Frontend only (public EC2)
│
└── env/                   ← Environment variable templates (safe to commit)
    ├── .env.example        ← Local all-in-one template
    ├── backend.env.example ← Backend EC2 template
    └── frontend.env.example← Frontend EC2 template
```

### `infrastructure/docker/`

Three Compose files support three deployment scenarios:

| File | Use Case | Services Included |
|---|---|---|
| `docker-compose.yml` | Local development (all-in-one) | All 5 services + MongoDB container |
| `docker-compose.backend.yml` | Backend EC2 (private subnet) | 4 backend services, no MongoDB, no frontend |
| `docker-compose.frontend.yml` | Frontend EC2 (public subnet) | nginx + React SPA only |

**Path convention**: Build contexts use `../../services/<name>` (relative to `infrastructure/docker/`) to reference the correct service directories.

### `infrastructure/env/`

**Example files** contain placeholder values and are safe to commit. **Never commit real secrets.**

| File | Used By |
|---|---|
| `.env.example` | `docker-compose.yml` (local dev) |
| `backend.env.example` | `docker-compose.backend.yml` (backend EC2) |
| `frontend.env.example` | `docker-compose.frontend.yml` (frontend EC2) |

Actual `.env`, `.env.backend.local`, `.env.frontend.local` files are in `.gitignore`.

---

## `services/` — Application Code

Each subdirectory is an independent microservice with its own `package.json`, `Dockerfile`, and source code.

```
services/
│
├── auth-service/          ← Authentication microservice (port 8001)
│   ├── src/
│   │   ├── config/db.js        ← MongoDB connection (MONGO_HOST fallback)
│   │   ├── controllers/        ← authController.js (register, login, getMe)
│   │   ├── middleware/         ← authMiddleware.js (JWT verify)
│   │   ├── models/             ← User.js (Mongoose schema)
│   │   └── routes/             ← authRoutes.js
│   ├── Dockerfile
│   └── package.json
│
├── product-service/       ← Product catalogue microservice (port 8002)
│   ├── src/
│   │   ├── config/db.js        ← MongoDB connection
│   │   ├── controllers/        ← productController.js (list, get by ID)
│   │   ├── models/             ← Product.js
│   │   ├── routes/             ← productRoutes.js
│   │   └── seed/products.js    ← Auto-seed on startup
│   ├── Dockerfile
│   └── package.json
│
├── order-service/         ← Order management + SQS producer (port 8003)
│   ├── src/
│   │   ├── config/db.js        ← MongoDB connection
│   │   ├── controllers/        ← orderController.js (create, list, getById)
│   │   │                          ↳ sendSqsNotification() (fire-and-forget)
│   │   ├── middleware/         ← authMiddleware.js (JWT verify)
│   │   ├── models/             ← Order.js
│   │   └── routes/             ← orderRoutes.js
│   ├── Dockerfile
│   └── package.json
│
├── notification-service/  ← SQS consumer + email sender (port 8004)
│   ├── src/
│   │   ├── config/mailer.js    ← Nodemailer transporter (Gmail SMTP)
│   │   ├── sqsConsumer.js      ← SQS polling loop (startSqsConsumer)
│   │   ├── controllers/        ← notificationController.js (HTTP /notify)
│   │   └── routes/             ← notificationRoutes.js
│   ├── Dockerfile
│   └── package.json
│
└── frontend-service/      ← React SPA + nginx reverse proxy (port 3000)
    ├── src/
    │   ├── api/index.js        ← Axios instances (relative URL base)
    │   ├── components/         ← React UI components
    │   ├── pages/              ← Route-level page components
    │   └── main.jsx            ← Vite entry point
    ├── nginx.conf              ← nginx template (${VAR} placeholders)
    ├── Dockerfile              ← Multi-stage: Vite build → nginx serve
    ├── vite.config.js
    └── package.json
```

### Key Design Decisions in Services

**`auth-service` and `order-service` share `JWT_SECRET`**
- Both verify tokens using `process.env.JWT_SECRET`
- No runtime call from `order-service` to `auth-service` — tokens are self-contained

**All `db.js` files use a fallback chain**
```javascript
const uri = process.env.AUTH_MONGO_URI           // 1. Full URI (takes priority)
  || `mongodb://${process.env.MONGO_HOST}:27017/authdb`  // 2. MONGO_HOST (split-EC2)
  || "mongodb://localhost:27017/authdb";           // 3. localhost (bare dev)
```

**`nginx.conf` uses `${VAR}` placeholders**
- The Dockerfile CMD runs `envsubst` at container start
- Only 6 custom vars are substituted — nginx's own `$uri`, `$host` etc. are preserved
- The same Docker image works locally (Docker DNS names) and in production (ALB DNS)

---

## `assets/` — Static Assets

```
assets/
└── presentation/          ← Architecture diagrams, slides, screenshots
```

**Purpose**: Stores visual materials for presentations, portfolio, and documentation. Place architecture diagrams, AWS console screenshots, or slide decks here.

> These files are not used by the application — they are documentation aids only.

---

## Root Files

| File | Purpose |
|---|---|
| `README.md` | Project overview, architecture summary, quick-start guide |
| `PROJECT-STRUCTURE.md` | This file — detailed folder and file reference |
| `.gitignore` | Prevents secrets, build artifacts, and OS files from being committed |
| `LICENSE` | MIT license |

### `.gitignore` Rules

| Pattern | What it ignores |
|---|---|
| `node_modules/` | npm dependencies (large, reproducible) |
| `.env*` | All env files (contain secrets) |
| `!*.env.example` | EXCEPT example files (safe to commit) |
| `dist/`, `build/` | Frontend build output |
| `*.pem`, `*.key` | SSH keys and SSL certificates |
| `*.log` | Application log files |
| `mongo-backup/` | Database dump files |
