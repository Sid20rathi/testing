# 🔒 Docuguard Deployment Guide

Complete deployment guide for **Docuguard** (FastAPI backend + Next.js frontend) on AWS EC2 Ubuntu instance with HTTPS enabled.

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Backend Setup (FastAPI)](#️-backend-setup-fastapi)
- [Frontend Setup (Next.js)](#-frontend-setup-nextjs)
- [Service Management](#-service-management)
- [Common Commands](#️-common-commands)
- [Production Notes](#-production-notes)
- [Verification](#-verification-checklist)
- [Troubleshooting](#-troubleshooting)

## 🚀 Prerequisites

### AWS EC2 Setup
- **Instance**: Ubuntu 22.04 LTS (recommended)
- **Instance Type**: t3.small or higher
- **Security Group Rules**:
  - Port `22` - SSH access
  - Port `80` - HTTP traffic
  - Port `443` - HTTPS traffic
  - Port `3000` - Frontend development server
  - Port `8000` - Backend API server

### Required Software Installation

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Git
sudo apt install git -y

# Install Node.js 18.x
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Python and pip
sudo apt install python3 python3-pip python3-venv -y

# Verify installations
node --version
npm --version
python3 --version
```

## ⚙️ Backend Setup (FastAPI)

### 1. Clone and Setup Repository

```bash
# Clone the backend repository
git clone <your-backend-repo-url> Docuguard_2_backend
cd Docuguard_2_backend

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt
```

### 2. SSL Certificate Generation

```bash
# Create SSL directory
mkdir ~/ssl

# Generate self-signed certificate (replace <EC2-IP> with your actual IP)
openssl req -x509 -newkey rsa:4096 \
    -keyout ~/ssl/key.pem \
    -out ~/ssl/cert.pem \
    -days 365 -nodes \
    -subj "/CN=<EC2-IP>"
```

### 3. Create Backend Startup Script

```bash
# Create the startup script
cat > start_fastapi.sh << 'EOF'
#!/bin/bash
cd /home/ubuntu/Docuguard_2_backend
source venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8000 \
    --ssl-keyfile=~/ssl/key.pem \
    --ssl-certfile=~/ssl/cert.pem
EOF

# Make it executable
chmod +x start_fastapi.sh
```

### 4. Start Backend Service

```bash
# Run the backend
./start_fastapi.sh
```

**✅ Verify Backend**: Visit `https://<EC2-IP>:8000/` 
- Expected response: `{"status": "ok", "message": "Backend is running"}`

## 🌐 Frontend Setup (Next.js)

### 1. Clone and Setup Repository

```bash
# Clone the frontend repository
git clone <your-frontend-repo-url> Docuguard_2_Frontend
cd Docuguard_2_Frontend
```

### 2. Environment Configuration

```bash
# Create environment file
cat > .env.local << 'EOF'
# Database Configuration
DB_HOST=gateway01.ap-southeast-1.prod.aws.tidbcloud.com
DB_PORT=4000
DB_USERNAME=<your-db-user>
DB_PASSWORD=<your-db-password>
DB_DATABASE=test

# Security
JWT_SECRET=try_to_guess_the_secret

# Vercel Blob Storage
BLOB_READ_WRITE_TOKEN=<your-vercel-blob-token>

# Backend URL (replace <EC2-IP> with your actual IP)
NEXT_PUBLIC_Backend_URL="https://<EC2-IP>:8000"
EOF
```

### 3. Install and Build

```bash
# Install dependencies
npm install

# Build the application
npm run build

# Start the production server
npm start
```

**✅ Verify Frontend**: Visit `http://<EC2-IP>:3000`

## 🔄 Service Management

### Background Process Management

To run services in the background and keep them running after SSH disconnection:

#### Backend (using nohup)
```bash
# Stop any running backend process
pkill -f uvicorn

# Start backend in background
cd ~/Docuguard_2_backend
nohup ./start_fastapi.sh > backend.log 2>&1 &

# Check if running
ps aux | grep uvicorn
```

#### Frontend (using nohup)
```bash
# Stop any running frontend process
pkill -f "node.*next"

# Start frontend in background
cd ~/Docuguard_2_Frontend
nohup npm start > frontend.log 2>&1 &

# Check if running
ps aux | grep node
```

## 🛠️ Common Commands

### Restart Services
```bash
# Restart Backend
pkill -f uvicorn
cd ~/Docuguard_2_backend && ./start_fastapi.sh

# Restart Frontend
pkill -f "node.*next"
cd ~/Docuguard_2_Frontend && npm start
```

### Update Code
```bash
# Backend updates
cd ~/Docuguard_2_backend
git pull origin main
source venv/bin/activate
pip install -r requirements.txt
pkill -f uvicorn
./start_fastapi.sh

# Frontend updates
cd ~/Docuguard_2_Frontend
git pull origin main
npm install
npm run build
pkill -f "node.*next"
npm start
```

### Check Service Status
```bash
# Check running processes
ps aux | grep -E "(uvicorn|node.*next)"

# Check ports
sudo netstat -tlnp | grep -E "(3000|8000)"

# View logs
tail -f ~/Docuguard_2_backend/backend.log
tail -f ~/Docuguard_2_Frontend/frontend.log
```

## 📝 Production Notes

### For Production Deployment

1. **Use a Reverse Proxy**:
   ```bash
   # Install Nginx
   sudo apt install nginx -y
   
   # Configure Nginx for SSL termination and load balancing
   # Use Let's Encrypt for valid SSL certificates
   ```

2. **Process Management**:
   ```bash
   # Install PM2 for better process management
   npm install -g pm2
   
   # Use systemd services for auto-restart on reboot
   ```

3. **Environment Variables**:
   - Store sensitive data in environment variables
   - Use AWS Parameter Store or Secrets Manager
   - Never commit `.env.local` to version control

4. **Domain Configuration**:
   - Use a proper domain name instead of IP address
   - Configure DNS A records pointing to your EC2 IP
   - Update SSL certificate CN with your domain

## ✅ Verification Checklist

- [ ] **Backend Health Check**: `https://<EC2-IP>:8000/`
  - Should return: `{"status": "ok", "message": "Backend is running"}`

- [ ] **Backend API Endpoints**:
  - [ ] File API: `https://<EC2-IP>:8000/files/`
  - [ ] Document API: `https://<EC2-IP>:8000/title_document/`

- [ ] **Frontend Access**: `http://<EC2-IP>:3000`
  - [ ] Login page loads
  - [ ] Can create account
  - [ ] Dashboard accessible

- [ ] **Integration Test**:
  - [ ] Frontend can communicate with backend
  - [ ] File upload works
  - [ ] Document processing works

## 🔧 Troubleshooting

### Common Issues

**Backend won't start**:
```bash
# Check if port is in use
sudo netstat -tlnp | grep 8000

# Check SSL certificate permissions
ls -la ~/ssl/
```

**Frontend build fails**:
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Cannot access from browser**:
- Verify EC2 Security Group rules
- Check if services are running on correct ports
- Ensure firewall isn't blocking ports

**SSL certificate issues**:
- Regenerate certificate with correct CN
- Check certificate file permissions
- Browser may show security warning for self-signed certs

### Log Files
- Backend logs: `~/Docuguard_2_backend/backend.log`
- Frontend logs: `~/Docuguard_2_Frontend/frontend.log`
- System logs: `sudo journalctl -f`

---

## 📞 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Review log files for error messages
3. Ensure all prerequisites are properly installed
4. Verify network connectivity and security group settings

---

**Last Updated**: [Current Date]
**Version**: 1.0