# Local Setup

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Docker Desktop | 24+ | https://www.docker.com/products/docker-desktop |
| Docker Compose | v2 (bundled) | Included with Docker Desktop |
| Node.js | 20 LTS | https://nodejs.org/ (optional — only for running services outside Docker) |
| Git | Any | https://git-scm.com/ |

---

## Clone the Repository

```bash
git clone https://github.com/your-org/shopnova-3-tier.git
cd shopnova-3-tier
```

---

## Configure Environment Variables

Copy the example env file and fill in your values:

```bash
cp infrastructure/env/.env.example .env
```

Open `.env` in your editor. The minimum required values for local testing:

```env
# Required — JWT signing secret
JWT_SECRET=any_strong_local_secret_here

# Optional — SQS (leave empty; SQS errors are caught and logged)
SQS_QUEUE_URL=
AWS_REGION=us-east-1

# Optional — Email (leave as example; emails will fail gracefully)
EMAIL_USER=test@example.com
EMAIL_PASS=changeme
```

> **Note**: MongoDB is included in the local Compose file as a container. No external MongoDB is needed for local testing.

---

## Start All Services

```bash
docker compose -f infrastructure/docker/docker-compose.yml --env-file .env up --build
```

Docker Compose will:
1. Pull `mongo:7` image
2. Build Docker images for all 5 services (auth, product, order, notification, frontend)
3. Start MongoDB and wait for its health check to pass
4. Start all backend services (connected to MongoDB)
5. Start the nginx frontend (connected to backend services via Docker DNS)

**First run** takes 3–5 minutes (npm install + image build). Subsequent runs are faster because layers are cached.

---

## Verify Services are Running

```bash
docker compose -f infrastructure/docker/docker-compose.yml ps
```

Expected output:
```
NAME                    STATUS          PORTS
shopnova-mongo          Up (healthy)    0.0.0.0:27017->27017/tcp
shopnova-auth           Up              (no host port — proxied by nginx)
shopnova-product        Up              (no host port — proxied by nginx)
shopnova-order          Up              (no host port — proxied by nginx)
shopnova-notification   Up              (SQS consumer only)
shopnova-frontend       Up              0.0.0.0:3000->3000/tcp
```

---

## Access the Application

| URL | Description |
|---|---|
| http://localhost:3000 | React SPA (ShopNova storefront) |
| http://localhost:3000/api/auth/me | Auth service health (requires JWT) |
| http://localhost:27017 | MongoDB (direct, for inspection tools like Compass) |

---

## Useful Commands

### View logs for a specific service
```bash
docker compose -f infrastructure/docker/docker-compose.yml logs -f auth-service
docker compose -f infrastructure/docker/docker-compose.yml logs -f frontend-service
docker compose -f infrastructure/docker/docker-compose.yml logs -f notification-service
```

### Restart a single service
```bash
docker compose -f infrastructure/docker/docker-compose.yml restart order-service
```

### Stop all services (keep volumes)
```bash
docker compose -f infrastructure/docker/docker-compose.yml down
```

### Stop and remove MongoDB data (full reset)
```bash
docker compose -f infrastructure/docker/docker-compose.yml down -v
```

### Rebuild after code changes
```bash
docker compose -f infrastructure/docker/docker-compose.yml up --build
```

---

## Troubleshooting Local Setup

| Symptom | Cause | Fix |
|---|---|---|
| `shopnova-auth` exits immediately | MongoDB not healthy yet | Wait and re-run — `restart: unless-stopped` will retry |
| `shopnova-frontend` shows blank page | React build failed | Check `docker compose logs frontend-service` |
| Port 3000 already in use | Another app is on 3000 | Stop the other app or change the port mapping in `docker-compose.yml` |
| `Cannot connect to Docker daemon` | Docker Desktop not running | Start Docker Desktop |
| Products not showing | Seeder didn't run | Check `docker compose logs product-service` |

See [common-errors.md](../troubleshooting/common-errors.md) for more detail.
