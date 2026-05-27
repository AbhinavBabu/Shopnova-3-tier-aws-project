# Route 53 Setup

## Overview

**Route 53** provides DNS resolution for the ShopNova custom domain. It maps the domain to the External ALB using an **Alias A record**, which is AWS-native (no IP address needed, auto-updates when the ALB changes).

```
shopnova.example.com
        │
        │ Route 53 Alias A record
        ▼
External ALB DNS
shopnova-external-alb-xxxx.us-east-1.elb.amazonaws.com
        │
        ▼
Frontend EC2 → Internal ALB → Backend Services
```

---

## Step 1 — Register or Transfer a Domain

If you don't have a domain:
- **Route 53 → Registered Domains → Register Domain** (AWS reseller, ~$10–$15/year for `.com`)
- Or use an existing domain registered at another registrar (GoDaddy, Namecheap, etc.) and update the nameservers to Route 53

---

## Step 2 — Create a Hosted Zone

1. Route 53 → Hosted Zones → **Create Hosted Zone**
2. **Domain name**: `shopnova.example.com`
3. **Type**: `Public Hosted Zone`
4. Click **Create**

Route 53 will create:
- An **SOA record** (Start of Authority)
- **NS records** (4 nameservers — copy these to your registrar if using an external one)

---

## Step 3 — Create an Alias A Record

1. Route 53 → Hosted Zones → `shopnova.example.com` → **Create Record**
2. Configure:

| Field | Value |
|---|---|
| **Record name** | (leave empty for root domain, or `www` for subdomain) |
| **Record type** | `A — Routes traffic to an IPv4 address` |
| **Alias** | Toggle **ON** |
| **Route traffic to** | `Alias to Application and Classic Load Balancer` |
| **Region** | `us-east-1` |
| **Load balancer** | Select `shopnova-external-alb` |
| **Routing policy** | `Simple routing` |
| **Evaluate target health** | `Yes` |

3. Click **Create Records**

> **Why Alias instead of CNAME?**
> - Alias records work at the root domain (`shopnova.example.com`) where CNAMEs are not allowed by DNS spec
> - Alias records are free (no extra charge per query)
> - Route 53 automatically tracks the ALB's IPs — no manual updates needed

---

## Step 4 — Create a `www` Subdomain (Optional)

Create a second A record to also handle `www.shopnova.example.com`:

1. Route 53 → Hosted Zones → `shopnova.example.com` → **Create Record**
2. **Record name**: `www`
3. Same Alias configuration as Step 3

Or add an **HTTP redirect** at the nginx level to redirect `www` → root domain.

---

## Step 5 — Add HTTPS with ACM (Recommended)

1. AWS Certificate Manager → **Request Certificate**
2. **Domain names**: `shopnova.example.com`, `www.shopnova.example.com`
3. **Validation method**: `DNS validation`
4. ACM provides a CNAME record → Add it to your Route 53 hosted zone (ACM can do this automatically)
5. Wait for validation (1–5 minutes)
6. Add an HTTPS listener to the External ALB (port 443) using this certificate
7. Add an HTTP → HTTPS redirect rule on the port 80 listener

---

## Verify DNS Resolution

```bash
# Check if the A record is resolving
nslookup shopnova.example.com

# Or
dig shopnova.example.com

# Expected: returns the External ALB IPs (these change — that's normal for ALBs)
```

### DNS Propagation Time

- Route 53 changes propagate in seconds to minutes globally (TTL is set by the record — Alias A records use a 60s TTL by default)
- If using an external registrar, NS record changes can take up to 48 hours to propagate

---

## Health-Based Routing (Optional Enhancement)

Enable **Evaluate target health** on the Alias A record (done in Step 3). If the External ALB becomes unhealthy (all targets are unhealthy), Route 53 will stop returning the ALB's IPs in DNS responses.

For multi-region failover, configure **Route 53 Failover Routing Policy** with primary (us-east-1) and secondary (us-west-2) ALB endpoints.

---

## Summary

| DNS Record | Type | Points To |
|---|---|---|
| `shopnova.example.com` | A (Alias) | External ALB |
| `www.shopnova.example.com` | A (Alias) | External ALB |
| `_acme-challenge.shopnova.example.com` | CNAME | ACM validation (auto-created) |
