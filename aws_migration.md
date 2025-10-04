# AWS Migration Runbook: Next.js + FastAPI Application

## Overview
This runbook covers migrating a Next.js frontend, FastAPI backend, and TiDB Cloud database to AWS infrastructure.

**Target Architecture:**
- Frontend: Next.js on AWS EC2
- Backend: FastAPI on AWS EC2
- Database: AWS RDS (MySQL/PostgreSQL)

---

## Phase 1: AWS Prerequisites & Setup

### 1.1 AWS Account Setup
1. **Create/Login to AWS Account**
   - Go to https://aws.amazon.com
   - Complete account setup if new

2. **Setup IAM User (Security Best Practice)**
   - Go to IAM Console
   - Create new user with Administrator Access
   - Enable MFA (Multi-Factor Authentication)
   - Save Access Keys securely

3. **Install AWS CLI**
   ```bash
   # macOS
   brew install awscli
   
   # Linux
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install
   
   # Windows
   # Download and run AWS CLI MSI installer from AWS website
   ```

4. **Configure AWS CLI**
   ```bash
   aws configure
   # Enter: AWS Access Key ID
   # Enter: AWS Secret Access Key
   # Enter: Default region (e.g., us-east-1)
   # Enter: Default output format (json)
   ```

### 1.2 Create VPC and Security Groups
1. **Create VPC** (or use default)
   - Go to VPC Dashboard
   - Note down VPC ID for later use

2. **Create Security Groups**
   
   **Frontend Security Group:**
   - Name: `nextjs-frontend-sg`
   - Inbound Rules:
     - SSH: Port 22 (Your IP only)
     - HTTP: Port 80 (0.0.0.0/0)
     - HTTPS: Port 443 (0.0.0.0/0)
     - Custom TCP: Port 3000 (0.0.0.0/0) - Next.js dev port

   **Backend Security Group:**
   - Name: `fastapi-backend-sg`
   - Inbound Rules:
     - SSH: Port 22 (Your IP only)
     - Custom TCP: Port 8000 (Frontend SG)
     - Custom TCP: Port 8000 (Your IP for testing)

   **Database Security Group:**
   - Name: `rds-database-sg`
   - Inbound Rules:
     - MySQL/Aurora: Port 3306 (Backend SG only)
     - OR PostgreSQL: Port 5432 (Backend SG only)

---

## Phase 2: Database Migration (TiDB Cloud → AWS RDS)

### 2.1 Export Data from TiDB Cloud

1. **Using mysqldump (if TiDB is MySQL compatible)**
   ```bash
   # Install mysql client if not present
   sudo apt-get install mysql-client  # Ubuntu/Debian
   brew install mysql-client          # macOS
   
   # Export database
   mysqldump -h <tidb_host> \
     -P <tidb_port> \
     -u <tidb_username> \
     -p<tidb_password> \
     --databases <database_name> \
     --single-transaction \
     --quick \
     --lock-tables=false \
     > tidb_backup_$(date +%Y%m%d).sql
   ```

2. **Alternative: Using Dumpling (TiDB's official tool)**
   ```bash
   # Download Dumpling
   wget https://download.pingcap.org/dumpling-latest-linux-amd64.tar.gz
   tar -xzf dumpling-latest-linux-amd64.tar.gz
   
   # Export data
   ./dumpling -h <tidb_host> \
     -P <tidb_port> \
     -u <tidb_username> \
     -p <tidb_password> \
     -F 256MB \
     -t 8 \
     -o /path/to/backup/directory
   ```

3. **Verify Backup**
   ```bash
   # Check file size and integrity
   ls -lh tidb_backup_*.sql
   # or
   ls -lh /path/to/backup/directory
   ```

### 2.2 Create AWS RDS Instance

1. **Go to RDS Console**
   - Click "Create database"

2. **Database Configuration**
   - **Engine:** MySQL 8.0 or PostgreSQL (match TiDB compatibility)
   - **Template:** Production or Dev/Test
   - **DB Instance Identifier:** `your-app-database`
   - **Master username:** `admin` (or your choice)
   - **Master password:** Create strong password (save securely)

3. **Instance Specifications**
   - **DB Instance Class:** 
     - Start with `db.t3.micro` (free tier) or `db.t3.small`
     - Scale up based on requirements
   - **Storage:**
     - Type: General Purpose SSD (gp3)
     - Allocated: Start with 20-100 GB
     - Enable storage autoscaling

4. **Connectivity**
   - **VPC:** Select your VPC
   - **Public access:** No (recommended)
   - **VPC Security Group:** Select `rds-database-sg`
   - **Availability Zone:** No preference

5. **Additional Configuration**
   - **Initial database name:** `your_database_name`
   - **Backup retention:** 7 days minimum
   - **Enable deletion protection**

6. **Create Database**
   - Wait 5-10 minutes for provisioning
   - Note down the **Endpoint** and **Port**

### 2.3 Import Data to AWS RDS

1. **Test Connection**
   ```bash
   mysql -h <rds_endpoint> \
     -P 3306 \
     -u admin \
     -p
   # Enter password when prompted
   ```

2. **Import Database**
   ```bash
   # For mysqldump backup
   mysql -h <rds_endpoint> \
     -P 3306 \
     -u admin \
     -p < tidb_backup_YYYYMMDD.sql
   
   # For Dumpling backup (load with mysql)
   mysql -h <rds_endpoint> \
     -P 3306 \
     -u admin \
     -p <database_name> < /path/to/backup/directory/schema.sql
   
   # Then import data files
   for file in /path/to/backup/directory/*.sql; do
     mysql -h <rds_endpoint> -P 3306 -u admin -p <database_name> < "$file"
   done
   ```

3. **Verify Data Migration**
   ```sql
   -- Connect to RDS
   mysql -h <rds_endpoint> -P 3306 -u admin -p
   
   -- Check databases
   SHOW DATABASES;
   
   -- Check tables
   USE your_database_name;
   SHOW TABLES;
   
   -- Count records in key tables
   SELECT COUNT(*) FROM your_table_name;
   ```

---

## Phase 3: Prepare Application Code

### 3.1 Update Backend Configuration

1. **Update Database Connection String**
   ```python
   # In your FastAPI config file
   # OLD (TiDB Cloud)
   DATABASE_URL = "mysql+pymysql://user:pass@tidb_host:4000/dbname"
   
   # NEW (AWS RDS)
   DATABASE_URL = "mysql+pymysql://admin:password@rds_endpoint:3306/dbname"
   ```

2. **Use Environment Variables**
   ```python
   # config.py or settings.py
   import os
   from dotenv import load_dotenv
   
   load_dotenv()
   
   DATABASE_URL = os.getenv("DATABASE_URL")
   # or separate variables
   DB_HOST = os.getenv("DB_HOST")
   DB_PORT = os.getenv("DB_PORT", "3306")
   DB_USER = os.getenv("DB_USER")
   DB_PASSWORD = os.getenv("DB_PASSWORD")
   DB_NAME = os.getenv("DB_NAME")
   ```

3. **Create .env.example**
   ```bash
   # .env.example
   DB_HOST=your-rds-endpoint.region.rds.amazonaws.com
   DB_PORT=3306
   DB_USER=admin
   DB_PASSWORD=your_password
   DB_NAME=your_database_name
   ```

### 3.2 Update Frontend Configuration

1. **Update API Endpoint**
   ```javascript
   // In your Next.js config or environment files
   // .env.local (for local development)
   NEXT_PUBLIC_API_URL=http://localhost:8000
   
   // .env.production (for production)
   NEXT_PUBLIC_API_URL=http://<backend_ec2_public_ip>:8000
   ```

### 3.3 Prepare Deployment Scripts

1. **Create requirements.txt for Backend**
   ```bash
   cd backend
   pip freeze > requirements.txt
   ```

2. **Create package.json for Frontend** (should already exist)
   ```bash
   cd frontend
   # Ensure all dependencies are in package.json
   npm install
   ```

---

## Phase 4: Launch EC2 Instances

### 4.1 Launch Backend EC2 Instance

1. **Go to EC2 Console**
   - Click "Launch Instance"

2. **Configure Instance**
   - **Name:** `fastapi-backend`
   - **AMI:** Ubuntu Server 22.04 LTS
   - **Instance Type:** t2.micro (free tier) or t2.small
   - **Key Pair:** Create new or select existing
     - Download `.pem` file and save securely
     - Set permissions: `chmod 400 your-key.pem`

3. **Network Settings**
   - **VPC:** Your VPC
   - **Security Group:** Select `fastapi-backend-sg`
   - **Auto-assign Public IP:** Enable

4. **Storage:** 20 GB GP3

5. **Launch Instance**

6. **Note Down:**
   - Instance ID
   - Public IP Address
   - Private IP Address

### 4.2 Launch Frontend EC2 Instance

1. **Repeat Steps Above** with:
   - **Name:** `nextjs-frontend`
   - **Same AMI and Configuration**
   - **Security Group:** Select `nextjs-frontend-sg`
   - **Note down Public IP**

---

## Phase 5: Deploy Backend (FastAPI)

### 5.1 Connect to Backend EC2

```bash
# Connect via SSH
ssh -i "your-key.pem" ubuntu@<backend_public_ip>
```

### 5.2 Setup Environment

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Python and pip
sudo apt install python3-pip python3-venv -y

# Install additional dependencies
sudo apt install python3-dev default-libmysqlclient-dev build-essential -y

# Install nginx (for reverse proxy)
sudo apt install nginx -y

# Install supervisor (for process management)
sudo apt install supervisor -y
```

### 5.3 Setup Application

```bash
# Create app directory
sudo mkdir -p /var/www/backend
sudo chown ubuntu:ubuntu /var/www/backend
cd /var/www/backend

# Upload your code (from local machine)
# Option 1: Using SCP
scp -i "your-key.pem" -r /path/to/local/backend/* ubuntu@<backend_public_ip>:/var/www/backend/

# Option 2: Using Git
git clone <your_repository_url> .

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
pip install gunicorn uvicorn[standard]

# Create .env file
nano .env
# Paste your environment variables
# DB_HOST=<rds_endpoint>
# DB_PORT=3306
# DB_USER=admin
# DB_PASSWORD=<your_password>
# DB_NAME=<your_database>
# Save with Ctrl+X, Y, Enter
```

### 5.4 Test Application

```bash
# Test FastAPI directly
uvicorn main:app --host 0.0.0.0 --port 8000

# Visit http://<backend_public_ip>:8000/docs
# Test API endpoints
# Press Ctrl+C to stop
```

### 5.5 Setup Gunicorn Service

```bash
# Create gunicorn config
sudo nano /etc/supervisor/conf.d/fastapi.conf
```

**Add the following:**
```ini
[program:fastapi]
directory=/var/www/backend
command=/var/www/backend/venv/bin/gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
user=ubuntu
autostart=true
autorestart=true
stderr_logfile=/var/log/fastapi.err.log
stdout_logfile=/var/log/fastapi.out.log
environment=PATH="/var/www/backend/venv/bin"
```

```bash
# Update supervisor
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start fastapi
sudo supervisorctl status fastapi
```

### 5.6 Setup Nginx Reverse Proxy (Optional but Recommended)

```bash
# Create nginx config
sudo nano /etc/nginx/sites-available/fastapi
```

**Add:**
```nginx
server {
    listen 80;
    server_name <backend_public_ip>;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/fastapi /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Phase 6: Deploy Frontend (Next.js)

### 6.1 Connect to Frontend EC2

```bash
ssh -i "your-key.pem" ubuntu@<frontend_public_ip>
```

### 6.2 Setup Environment

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js 18.x
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version
npm --version

# Install PM2 (process manager)
sudo npm install -g pm2

# Install nginx
sudo apt install nginx -y
```

### 6.3 Setup Application

```bash
# Create app directory
sudo mkdir -p /var/www/frontend
sudo chown ubuntu:ubuntu /var/www/frontend
cd /var/www/frontend

# Upload your code
# Option 1: Using SCP (from local machine)
scp -i "your-key.pem" -r /path/to/local/frontend/* ubuntu@<frontend_public_ip>:/var/www/frontend/

# Option 2: Using Git
git clone <your_repository_url> .

# Install dependencies
npm install

# Create production environment file
nano .env.production
# Add:
# NEXT_PUBLIC_API_URL=http://<backend_public_ip>:8000
# Save with Ctrl+X, Y, Enter

# Build application
npm run build
```

### 6.4 Setup PM2 Service

```bash
# Start Next.js with PM2
pm2 start npm --name "nextjs-app" -- start

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup systemd
# Copy and run the command shown

# Check status
pm2 status
pm2 logs nextjs-app
```

### 6.5 Setup Nginx Reverse Proxy

```bash
# Create nginx config
sudo nano /etc/nginx/sites-available/nextjs
```

**Add:**
```nginx
server {
    listen 80;
    server_name <frontend_public_ip>;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/nextjs /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default  # Remove default site
sudo nginx -t
sudo systemctl restart nginx
```

---

## Phase 7: Testing & Verification

### 7.1 Test Database Connection

```bash
# On backend EC2
cd /var/www/backend
source venv/bin/activate

# Create test script
nano test_db.py
```

```python
# test_db.py
import pymysql
import os
from dotenv import load_dotenv

load_dotenv()

connection = pymysql.connect(
    host=os.getenv('DB_HOST'),
    port=int(os.getenv('DB_PORT', 3306)),
    user=os.getenv('DB_USER'),
    password=os.getenv('DB_PASSWORD'),
    database=os.getenv('DB_NAME')
)

cursor = connection.cursor()
cursor.execute("SELECT VERSION()")
version = cursor.fetchone()
print(f"Database version: {version}")
cursor.close()
connection.close()
print("Database connection successful!")
```

```bash
python test_db.py
```

### 7.2 Test Backend API

```bash
# Test health endpoint
curl http://<backend_public_ip>:8000/

# Test specific endpoints
curl http://<backend_public_ip>:8000/api/your-endpoint
```

### 7.3 Test Frontend

```bash
# Open in browser
http://<frontend_public_ip>

# Check if it loads and can communicate with backend
# Test all critical user flows
```

### 7.4 Test End-to-End Flow

1. Open frontend in browser
2. Perform CRUD operations
3. Verify data in RDS database
4. Check logs for errors

---

## Phase 8: Domain & SSL (Optional but Recommended)

### 8.1 Setup Domain

1. **Purchase domain** (Route 53, GoDaddy, etc.)

2. **Configure DNS in Route 53**
   - Create Hosted Zone
   - Create A Records:
     - `api.yourdomain.com` → Backend EC2 IP
     - `yourdomain.com` → Frontend EC2 IP

### 8.2 Setup SSL with Let's Encrypt

**For Backend:**
```bash
# On backend EC2
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d api.yourdomain.com
```

**For Frontend:**
```bash
# On frontend EC2
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

---

## Phase 9: Monitoring & Maintenance

### 9.1 Setup CloudWatch

1. **Enable detailed monitoring** on EC2 instances
2. **Create alarms** for:
   - CPU utilization > 80%
   - Disk space < 20%
   - StatusCheckFailed

### 9.2 Setup Backup

```bash
# Create backup script
nano /home/ubuntu/backup.sh
```

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/home/ubuntu/backups"

mkdir -p $BACKUP_DIR

# Backup database
mysqldump -h <rds_endpoint> -u admin -p<password> <database_name> > $BACKUP_DIR/db_backup_$DATE.sql

# Compress
gzip $BACKUP_DIR/db_backup_$DATE.sql

# Remove backups older than 7 days
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete
```

```bash
chmod +x /home/ubuntu/backup.sh

# Setup cron job (daily at 2 AM)
crontab -e
# Add: 0 2 * * * /home/ubuntu/backup.sh
```

### 9.3 Log Monitoring

```bash
# Backend logs
sudo tail -f /var/log/fastapi.out.log
sudo tail -f /var/log/fastapi.err.log

# Frontend logs
pm2 logs nextjs-app

# Nginx logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

---

## Phase 10: Optimization & Scaling

### 10.1 Performance Optimization

1. **Enable RDS Multi-AZ** (for high availability)
2. **Setup RDS Read Replicas** (for read-heavy workloads)
3. **Use Application Load Balancer** (for multiple EC2 instances)
4. **Setup Auto Scaling Groups** (for automatic scaling)

### 10.2 Cost Optimization

1. **Use Reserved Instances** (if predictable workload)
2. **Setup CloudWatch billing alarms**
3. **Right-size instances** based on usage
4. **Use S3 for static assets** (offload from Next.js)

---

## Troubleshooting Guide

### Common Issues

**Database Connection Issues:**
```bash
# Check security group rules
# Verify RDS endpoint
# Test connection manually
telnet <rds_endpoint> 3306
```

**Backend Not Starting:**
```bash
sudo supervisorctl status fastapi
sudo tail -f /var/log/fastapi.err.log
# Check for missing dependencies or config errors
```

**Frontend Build Fails:**
```bash
# Check Node.js version
node --version
# Clear cache and rebuild
rm -rf .next node_modules
npm install
npm run build
```

**502 Bad Gateway:**
```bash
# Check if application is running
sudo supervisorctl status  # Backend
pm2 status                 # Frontend
# Check nginx config
sudo nginx -t
```

---

## Rollback Plan

If migration fails:

1. **Revert DNS** to point to old infrastructure
2. **Keep TiDB Cloud** active until fully tested
3. **Take EC2 snapshots** before major changes
4. **Keep RDS automated backups** enabled

---

## Security Checklist

- [ ] Enable MFA on AWS account
- [ ] Use IAM roles instead of access keys where possible
- [ ] Restrict security group rules to minimum required
- [ ] Use private subnets for RDS
- [ ] Enable RDS encryption at rest
- [ ] Setup VPC Flow Logs
- [ ] Regularly update OS packages
- [ ] Use secrets manager for sensitive data
- [ ] Enable CloudTrail for audit logging
- [ ] Setup AWS WAF for frontend (if needed)

---

## Estimated Timeline

- **Phase 1-2:** 2-4 hours (AWS setup + Database migration)
- **Phase 3:** 1 hour (Code preparation)
- **Phase 4:** 30 minutes (Launch EC2)
- **Phase 5-6:** 2-3 hours (Deploy applications)
- **Phase 7:** 1 hour (Testing)
- **Phase 8:** 1 hour (Domain/SSL - optional)

**Total:** 7-10 hours for complete migration

---

## Post-Migration Checklist

- [ ] All API endpoints working
- [ ] Database queries performing well
- [ ] Frontend loading correctly
- [ ] User authentication working
- [ ] File uploads working (if applicable)
- [ ] Email notifications working (if applicable)
- [ ] Monitoring and alerts configured
- [ ] Backup strategy implemented
- [ ] Documentation updated
- [ ] Team trained on new infrastructure
- [ ] Old infrastructure decommissioned (after testing period)