# MongoDB Setup

## Overview

ShopNova's data tier is a **single MongoDB instance** running on a dedicated EC2 in a private DB subnet. It is completely isolated from the internet — accessible only from the backend security group.

---

## Launch the MongoDB EC2

### Instance Settings

| Setting | Value |
|---|---|
| **AMI** | Amazon Linux 2023 |
| **Instance Type** | `t3.small` (4 GB RAM — sufficient for development/light production) |
| **Subnet** | Private DB Subnet 1 (`10.0.5.0/24`) |
| **Security Group** | `sg-mongodb` |
| **Public IP** | **Disabled** |
| **Storage** | 20 GB gp3 EBS volume |
| **IAM Profile** | (none required) |

---

## Install MongoDB 7

Connect via **SSM Session Manager** (no public IP or SSH needed):

```bash
# On the MongoDB EC2
# Add MongoDB official repository
cat > /etc/yum.repos.d/mongodb-org-7.0.repo << 'EOF'
[mongodb-org-7.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2023/mongodb-org/7.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-7.0.asc
EOF

# Install MongoDB
sudo yum install -y mongodb-org

# Start and enable
sudo systemctl start mongod
sudo systemctl enable mongod

# Verify it's running
sudo systemctl status mongod

# Check listening port
sudo ss -tlnp | grep 27017
```

---

## Configure MongoDB (Bind Address)

By default, MongoDB only listens on `127.0.0.1`. Change it to accept connections from the VPC:

```bash
sudo nano /etc/mongod.conf
```

Find the `net:` section and update:

```yaml
net:
  port: 27017
  bindIp: 0.0.0.0   # Listen on all interfaces (VPC traffic)
```

Restart MongoDB:
```bash
sudo systemctl restart mongod
```

> **Security note**: The security group `sg-mongodb` only allows inbound port 27017 from `sg-backend`. Even with `bindIp: 0.0.0.0`, MongoDB is not accessible from the internet.

---

## Databases Created Automatically

ShopNova services create their databases on first connection via Mongoose:

| Service | Database | Collections |
|---|---|---|
| auth-service | `authdb` | `users` |
| product-service | `productdb` | `products` |
| order-service | `orderdb` | `orders` |

No manual database or collection creation is needed.

---

## Verify Connectivity from Backend EC2

Connect to a Backend EC2 (via SSM) and test:

```bash
# Install mongo shell temporarily for testing
# Or use nc to check port connectivity
nc -zv 10.0.5.10 27017

# Expected output:
# Connection to 10.0.5.10 27017 port [tcp/*] succeeded!
```

If the connection times out:
1. Check `sg-mongodb` — ensure inbound TCP 27017 from `sg-backend` is allowed
2. Check `sg-backend` — ensure outbound TCP 27017 to `sg-mongodb` is allowed
3. Check MongoDB is running: `sudo systemctl status mongod`
4. Check bind address: `sudo grep bindIp /etc/mongod.conf`

---

## Connection String Format

Services connect using `MONGO_HOST` (the private IP of the MongoDB EC2):

```
mongodb://10.0.5.10:27017/authdb      ← auth-service
mongodb://10.0.5.10:27017/productdb   ← product-service
mongodb://10.0.5.10:27017/orderdb     ← order-service
```

These are constructed automatically by each service's `db.js`:
```javascript
const uri = process.env.AUTH_MONGO_URI ||
  `mongodb://${process.env.MONGO_HOST || "localhost"}:27017/authdb`;
```

---

## Enable MongoDB Authentication (Production Hardening)

For production, enable authentication:

```bash
# Connect to mongo shell on the EC2
mongosh

# Create admin user
use admin
db.createUser({
  user: "shopnova_admin",
  pwd: "strong_password_here",
  roles: [ { role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase" ]
})

exit
```

Enable auth in `/etc/mongod.conf`:
```yaml
security:
  authorization: enabled
```

```bash
sudo systemctl restart mongod
```

Update the connection strings in `backend.env.example`:
```env
AUTH_MONGO_URI=mongodb://shopnova_admin:strong_password@10.0.5.10:27017/authdb?authSource=admin
```

---

## Backup Strategy (Recommended)

### EBS Snapshot
- Create a snapshot of the MongoDB EC2's EBS volume daily
- AWS Backup can automate this with a lifecycle policy
- Restoring: launch a new EC2 from the snapshot

### mongodump
```bash
# On the MongoDB EC2 — create a dump
mongodump --out /home/ec2-user/backup/$(date +%Y-%m-%d)

# Transfer to S3 (requires S3 IAM permissions on the MongoDB EC2)
aws s3 cp /home/ec2-user/backup/ s3://shopnova-backups/mongodb/ --recursive
```

---

## MongoDB EC2 Sizing Guide

| Use Case | Instance Type | RAM | Storage |
|---|---|---|---|
| Development / Demo | t3.small | 2 GB | 20 GB gp3 |
| Light Production | t3.medium | 4 GB | 50 GB gp3 |
| Production | r6i.large | 16 GB | 100 GB gp3 |

For high availability, consider **MongoDB replica set** across two DB subnet instances.
