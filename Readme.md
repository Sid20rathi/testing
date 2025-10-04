# 📑 Docuguard Deployment Guide (AWS EC2 - FastAPI + Next.js)

This guide explains how to deploy and run **Docuguard** (FastAPI backend + Next.js frontend) on an **AWS EC2 Ubuntu instance** with HTTPS enabled.

---

## 🚀 Prerequisites
- AWS EC2 instance (Ubuntu 22.04 recommended)
- Git installed on EC2 (`sudo apt update && sudo apt install git -y`)
- Node.js + npm (`curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - && sudo apt-get install -y nodejs`)
- Python 3.9+ with `pip` and `venv`
- Security Group open for ports:
  - `22` (SSH)
  - `80` (HTTP)
  - `443` (HTTPS)
  - `3000` (Frontend)
  - `8000` (Backend)

---




## ⚙️ Backend Setup (FastAPI)

1. **Clone repository**
   ```bash
   git clone <your-backend-repo-url> Docugurad_2_backend
   cd Docugurad_2_backend
Setup virtual environment

bash
Copy code
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
Generate SSL certificates
(self-signed example, replace CN with your domain or IP)

bash
Copy code
mkdir ~/ssl
openssl req -x509 -newkey rsa:4096 -keyout ~/ssl/key.pem -out ~/ssl/cert.pem -days 365 -nodes -subj "/CN=<EC2-IP>"
Create start_fastapi.sh

bash
Copy code
#!/bin/bash
cd /home/ubuntu/Docugurad_2_backend
source venv/bin/activate
uvicorn main:app --host 0.0.0.0 --port 8000 \
    --ssl-keyfile=~/ssl/key.pem \
    --ssl-certfile=~/ssl/cert.pem
Make it executable:

bash
Copy code
chmod +x start_fastapi.sh
Run backend

bash
Copy code
./start_fastapi.sh
✅ Verify:
https://<EC2-IP>:8000/ → { "status": "ok", "message": "Backend is running" }

🌐 Frontend Setup (Next.js)
Clone repository

bash
Copy code
git clone <your-frontend-repo-url> Docugurad_2_Frontend
cd Docugurad_2_Frontend
Create .env.local

env
Copy code
DB_HOST=gateway01.ap-southeast-1.prod.aws.tidbcloud.com
DB_PORT=4000
DB_USERNAME=<your-db-user>
DB_PASSWORD=<your-db-password>
DB_DATABASE=test

JWT_SECRET=try_to_guess_the_secret
BLOB_READ_WRITE_TOKEN=<your-vercel-blob-token>

NEXT_PUBLIC_Backend_URL="https://<EC2-IP>:8000"
Install dependencies

bash
Copy code
npm install
Build & start frontend

bash
Copy code
npm run build
npm start
✅ Verify:
http://<EC2-IP>:3000

🛠️ Common Commands
Restart backend:

bash
Copy code
pkill -f uvicorn
./start_fastapi.sh
Restart frontend:

bash
Copy code
pkill -f node
npm start
Update code (backend or frontend):

bash
Copy code
git pull origin main
📌 Notes

If EC2 IP changes, update:

.env.local → NEXT_PUBLIC_Backend_URL

SSL certificate CN (if regenerating)

Make changes in the Nginx config file - add the new ip to the server block


For production:

Use Nginx reverse proxy with Let’s Encrypt instead of self-signed certs.

Use PM2 or systemd to auto-restart services on reboot.

✅ Verification Checklist
 Backend health: https://<EC2-IP>:8000/

 File API: https://<EC2-IP>:8000/files/...

 Title Doc API: https://<EC2-IP>:8000/title_document/...

 Frontend: http://<EC2-IP>:3000

yaml
Copy code

---

Do you want me to **extend this README with systemd service configs** so backend/frontend r