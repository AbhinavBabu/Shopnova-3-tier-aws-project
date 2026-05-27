# Networking

## VPC Design

```
VPC: shopnova-vpc
CIDR: 10.0.0.0/16  (65,536 addresses)
Region: us-east-1
│
├── Availability Zone: us-east-1a
│   ├── Public Subnet:    10.0.1.0/24  (254 hosts)
│   └── Private Subnet:   10.0.3.0/24  (254 hosts)
│
├── Availability Zone: us-east-1b
│   ├── Public Subnet:    10.0.2.0/24  (254 hosts)
│   └── Private Subnet:   10.0.4.0/24  (254 hosts)
│
└── Private DB Subnets
    ├── 10.0.5.0/24  (AZ a)
    └── 10.0.6.0/24  (AZ b)
```

> **Why two AZs?** ALBs require at least two subnets in different Availability Zones. The ASG can launch instances in either AZ for fault tolerance.

---

## Subnet Summary

| Subnet | CIDR | AZ | Type | Resources |
|---|---|---|---|---|
| Public 1 | 10.0.1.0/24 | us-east-1a | Public | Ext. ALB, Frontend EC2, NAT GW |
| Public 2 | 10.0.2.0/24 | us-east-1b | Public | Ext. ALB (HA span) |
| Private 1 | 10.0.3.0/24 | us-east-1a | Private | Int. ALB, Backend EC2 (ASG) |
| Private 2 | 10.0.4.0/24 | us-east-1b | Private | Int. ALB (HA span), ASG |
| DB Private 1 | 10.0.5.0/24 | us-east-1a | Private | MongoDB EC2 |
| DB Private 2 | 10.0.6.0/24 | us-east-1b | Private | (reserved for replica) |

---

## Internet Gateway

- **One IGW** attached to the VPC
- Enables two-way internet communication for resources in **public subnets**
- Public route table: `0.0.0.0/0 → igw-xxxxxxxx`
- Used by: External ALB (inbound from internet), Frontend EC2 (outbound for package installs during AMI build)

---

## NAT Gateway

- Deployed in **Public Subnet 1** (with an Elastic IP)
- Allows resources in **private subnets** to make outbound internet requests
- Private subnet route table: `0.0.0.0/0 → nat-xxxxxxxx`
- Used by:
  - Backend EC2 → calls **Amazon SQS** HTTPS endpoint (`sqs.us-east-1.amazonaws.com`)
  - Backend EC2 → calls **Gmail SMTP** (`smtp.gmail.com:587`) for email delivery
  - Backend EC2 → downloads Docker images / OS updates during initialization

> Backend EC2 instances have **no public IP**. All outbound traffic goes through the NAT Gateway. Inbound traffic can only arrive from the Internal ALB.

---

## Route Tables

### Public Route Table
Attached to: Public Subnet 1, Public Subnet 2

| Destination | Target | Notes |
|---|---|---|
| 10.0.0.0/16 | local | VPC-internal traffic |
| 0.0.0.0/0 | IGW | Internet access |

### Private Route Table
Attached to: Private Subnet 1, Private Subnet 2, DB Subnets

| Destination | Target | Notes |
|---|---|---|
| 10.0.0.0/16 | local | VPC-internal traffic |
| 0.0.0.0/0 | NAT GW | Outbound-only internet access |

---

## Security Groups

Security groups act as virtual firewalls at the instance level.

### sg-external-alb
_Attached to: External ALB_

| Direction | Protocol | Port | Source | Reason |
|---|---|---|---|---|
| Inbound | TCP | 80 | 0.0.0.0/0 | HTTP from internet |
| Inbound | TCP | 443 | 0.0.0.0/0 | HTTPS from internet (if SSL) |
| Outbound | TCP | 3000 | sg-frontend | Forward to nginx |

### sg-frontend
_Attached to: Frontend EC2_

| Direction | Protocol | Port | Source | Reason |
|---|---|---|---|---|
| Inbound | TCP | 3000 | sg-external-alb | Receive from Ext. ALB |
| Outbound | TCP | 80 | sg-internal-alb | nginx → Int. ALB |
| Outbound | TCP | 443 | 0.0.0.0/0 | HTTPS (optional) |

### sg-internal-alb
_Attached to: Internal ALB_

| Direction | Protocol | Port | Source | Reason |
|---|---|---|---|---|
| Inbound | TCP | 80 | sg-frontend | Receive from nginx |
| Outbound | TCP | 8001 | sg-backend | Forward to auth-service |
| Outbound | TCP | 8002 | sg-backend | Forward to product-service |
| Outbound | TCP | 8003 | sg-backend | Forward to order-service |

### sg-backend
_Attached to: Backend EC2 (ASG instances)_

| Direction | Protocol | Port | Source | Reason |
|---|---|---|---|---|
| Inbound | TCP | 8001 | sg-internal-alb | auth-service |
| Inbound | TCP | 8002 | sg-internal-alb | product-service |
| Inbound | TCP | 8003 | sg-internal-alb | order-service |
| Outbound | TCP | 27017 | sg-mongodb | MongoDB connections |
| Outbound | TCP | 443 | 0.0.0.0/0 | SQS HTTPS + Gmail SMTP |

### sg-mongodb
_Attached to: MongoDB EC2_

| Direction | Protocol | Port | Source | Reason |
|---|---|---|---|---|
| Inbound | TCP | 27017 | sg-backend | Mongoose connections |
| Outbound | (none) | — | — | MongoDB does not initiate |

---

## Traffic Flow Summary

```
Internet
   │ :80/:443
   ▼
[sg-external-alb] External ALB
   │ :3000
   ▼
[sg-frontend] Frontend EC2 (nginx)
   │ :80
   ▼
[sg-internal-alb] Internal ALB
   │ :8001/:8002/:8003
   ▼
[sg-backend] Backend EC2 (ASG)
   │ :27017
   ▼
[sg-mongodb] MongoDB EC2
```

Each arrow crosses a security group boundary — all communication is explicitly whitelisted and nothing else is permitted.
