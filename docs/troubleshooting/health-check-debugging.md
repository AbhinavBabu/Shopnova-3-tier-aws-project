# Health Check Debugging

## Overview

ShopNova uses ALB health checks to determine if backend service instances are healthy enough to receive traffic. When an instance fails health checks, the ALB stops sending it requests and eventually the ASG replaces it.

---

## Health Check Endpoints

Every backend service exposes a `/health` endpoint:

| Service | URL | Expected Response |
|---|---|---|
| auth-service | `GET http://<instance>:8001/health` | `200 {"status":"ok","service":"authservice"}` |
| product-service | `GET http://<instance>:8002/health` | `200 {"status":"ok","service":"product-service"}` |
| order-service | `GET http://<instance>:8003/health` | `200 {"status":"ok","service":"order-service"}` |

> `notification-service` is **not registered** with the ALB — it has no ALB health check. It uses SQS for all communication.

---

## ALB Health Check Configuration

| Parameter | Value | Impact |
|---|---|---|
| Protocol | HTTP | Health check uses HTTP |
| Path | `/health` | Must match the service's health endpoint |
| Port | `traffic-port` | Same port the TG forwards traffic on |
| Healthy threshold | 2 | Two consecutive 200 responses = Healthy |
| Unhealthy threshold | 3 | Three consecutive failures = Unhealthy |
| Timeout | 5s | ALB waits 5s for a response |
| Interval | 30s | Check every 30 seconds |

---

## Debugging Workflow

### Step 1 — Check ALB Target Group Status

```
AWS Console → EC2 → Target Groups → Select TG
→ Targets tab → Check Status column
```

| Status | Meaning |
|---|---|
| `healthy` | ALB can route traffic to this instance |
| `unhealthy` | Health check failing — check the reason code |
| `initial` | Instance just registered — waiting for first check |
| `draining` | Being deregistered — existing connections finishing |
| `unused` | Instance is registered but TG is not attached to an ALB |

### Step 2 — Read the Health Check Reason Code

Click on the instance in the Targets tab to see the **reason code**:

| Reason Code | Meaning | Fix |
|---|---|---|
| `Target.ResponseCodeMismatch` | Service returned non-200 (e.g., 500, 502) | Check service logs — likely a startup error |
| `Target.Timeout` | No response within 5s | Service may be starting up, or port wrong |
| `Target.ConnectionError` | TCP connection refused | Service not running on that port, or SG blocked |
| `Elb.InternalError` | ALB internal issue | Retry; contact AWS support if persistent |
| `Target.HealthCheckFailed` | Generic failure | Check logs for the specific cause |

### Step 3 — Test the Health Endpoint Directly

Connect to the Backend EC2 via SSM Session Manager and test:

```bash
# Test all three health endpoints
curl -v http://localhost:8001/health
curl -v http://localhost:8002/health
curl -v http://localhost:8003/health
```

**If curl returns a response:**
- The service is running
- Health check should succeed — check SG rules between ALB and EC2

**If curl returns `Connection refused`:**
- The service is not listening on that port
- Check Docker containers: `docker ps`
- Check service logs: `docker logs shopnova-auth`

**If curl hangs/times out:**
- The service may be in a crash loop or deadlocked
- Check: `docker ps` — is the container `Up` or `Restarting`?

---

## Common Health Check Failure Scenarios

### Scenario A — Services Not Started Yet (Grace Period Violation)

**What happens:** New EC2 instance launches, ASG registers it with TGs immediately. But Docker services take 60–90 seconds to start. Health checks begin before services are ready → failures.

**Fix:** Increase **Health Check Grace Period** to `120 seconds` in ASG settings. This gives services time to start before health checks begin.

```bash
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name shopnova-backend-asg \
  --health-check-grace-period 120
```

---

### Scenario B — MongoDB Connection Failure Crashes the Service

**What happens:** `db.js` calls `process.exit(1)` on MongoDB connection failure. The Node.js process exits. Docker's `restart: unless-stopped` restarts it. The service never stays up long enough to pass health checks.

**How to detect:**
```bash
docker logs shopnova-auth
# Look for: "[auth-service] MongoDB connection error: ..."
```

**Fix:**
1. Verify MONGO_HOST is reachable: `nc -zv $MONGO_HOST 27017`
2. Fix the connection (security group, IP address, MongoDB running)
3. Docker will auto-restart the service when MongoDB becomes available

---

### Scenario C — Wrong Health Check Path

**What happens:** ALB configured with health check path `/` instead of `/health`. The root path (`/`) on Express returns `404 Cannot GET /` → health check fails.

**Fix:**
- Set health check path to `/health` in each target group
- Verify: AWS Console → Target Groups → Health checks tab

---

### Scenario D — Security Group Blocking ALB → EC2

**What happens:** ALB sends health check to port 8001. The EC2 security group (`sg-backend`) doesn't have inbound TCP 8001 from `sg-internal-alb`.

**How to detect:**
- Reason code: `Target.ConnectionError`
- Confirmed by testing from within the VPC: `curl http://<ec2-private-ip>:8001/health` works, but ALB shows unhealthy

**Fix:**
- `sg-backend` → Inbound rules → Add TCP 8001, 8002, 8003 from `sg-internal-alb`

---

### Scenario E — Health Check Grace Period Expired, Service Still Starting

**What happens:** Slow internet on EC2 → Docker image pull takes >120 seconds → health checks fail before services start → ASG terminates instance and launches a new one → same problem.

**Fix:**
- Bake Docker images into the AMI (use `docker pull` in the AMI build process)
- Or increase grace period to 300 seconds

---

## Container Health Check Commands

```bash
# See all container statuses and restart counts
docker ps -a

# Watch containers in real time
watch docker ps

# Check why a container exited
docker inspect shopnova-auth --format='{{.State.ExitCode}} {{.State.Error}}'

# Follow logs of a crashing container
docker logs -f shopnova-auth --tail 50

# Check resource usage (CPU, memory)
docker stats --no-stream
```

---

## ALB Access Logs (Advanced)

Enable ALB access logs to see all health check requests and their responses:

1. AWS Console → Load Balancers → Internal ALB → **Attributes** → Edit
2. **Access logs**: Enable
3. **S3 bucket**: `shopnova-alb-logs`
4. Analyze logs:
   ```bash
   # Download and grep for health check patterns
   aws s3 sync s3://shopnova-alb-logs/ ./alb-logs/
   grep '/health' ./alb-logs/*.log | grep ' 200 ' | wc -l  # healthy checks
   grep '/health' ./alb-logs/*.log | grep -v ' 200 ' | head  # failing checks
   ```
