# PARKEASE — Clean-Slate Installation Guide

This guide provides step-by-step instructions for installing, configuring, and running the **PARKEASE Parking Management System** on a clean Ubuntu environment.

---

## 1. System Overview

This section introduces the technologies used in developing and deploying PARKEASE.

PARKEASE is built using:

- **Backend:** Flask (Python)
- **Frontend:** React (Vite)
- **Database:** PostgreSQL
- **Web Server:** Nginx (optional reverse proxy)
- **Deployment:** systemd (Ubuntu)

---

## 2. System Requirements

This section lists the minimum requirements needed to install and run the system properly.

- **OS:** Ubuntu 20.04 / 22.04
- **RAM:** Minimum 4GB (8GB recommended)
- **Storage:** At least 10GB available space
- **Network:** Stable internet connection
- **Privileges:** sudo access

---

## 3. Update System

This step updates the package lists and upgrades installed packages to ensure system compatibility and security.

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 4. Install Dependencies

This section installs the required software and development tools needed by the PARKEASE application.

### 4.1 Install Basic Tools

These utilities are used for downloading files, managing packages, and handling project setup.

```bash
sudo apt install -y git curl unzip software-properties-common
```

### 4.2 Install Python Environment

Install Python and virtual environment tools required for the Flask backend.

```bash
sudo apt install -y python3 python3-pip python3-venv
```

### 4.3 Install Node.js (Frontend)

Install Node.js to support React and Vite frontend development.

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

### 4.4 Install PostgreSQL

Install PostgreSQL to store parking, reservation, and user information.

```bash
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

### 4.5 Install Nginx (Optional)

Install Nginx to act as a reverse proxy for handling client requests.

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

---

## 5. Clone Repository

This step downloads the PARKEASE project files from the repository into the local machine.

```bash
git clone <YOUR_REPOSITORY_URL> ParkEase
cd ParkEase
```

---

## 6. Database Setup (PostgreSQL)

This section creates and configures the database environment used by PARKEASE.

### Access PostgreSQL

Open the PostgreSQL command-line interface.

```bash
sudo -i -u postgres
psql
```

### Create Database and User

Create a dedicated database and user account for the application.

```sql
CREATE DATABASE parking_db;

CREATE USER parking_user
WITH PASSWORD 'your_password';

GRANT ALL PRIVILEGES
ON DATABASE parking_db
TO parking_user;
```

### Exit PostgreSQL

Exit the database shell after configuration.

```bash
\q
exit
```

---

## 7. Backend Setup (Flask)

This section configures and launches the Flask backend application.

### Navigate to Backend Directory

Move into the backend project folder.

```bash
cd backend
```

### Create Virtual Environment

Create an isolated Python environment for dependency management.

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

Install all required Python packages.

```bash
pip install -r requirements.txt
```

### Run Backend

Start the Flask backend server.

```bash
python3 app.py
```

Backend URL:

```text
http://127.0.0.1:5000
```

---

## 8. Frontend Setup (React + Vite)

This section installs and runs the user interface of the PARKEASE system.

### Navigate to Frontend Directory

Move into the frontend project folder.

```bash
cd ../frontend
```

### Install Dependencies

Install required Node.js packages.

```bash
npm install
```

### Start Frontend Server

Launch the Vite development server.

```bash
npm run dev -- --host
```

Frontend URLs:

```text
http://localhost:3000
http://<VM-IP>:3000
```

---

## 9. Configure systemd Service

This step enables the backend to automatically run during system startup.

### Create Service File

Create a service definition file.

```bash
sudo nano /etc/systemd/system/parkease-backend.service
```

### Service Configuration

Configure backend execution settings.

```ini
[Unit]
Description=PARKEASE Flask Backend
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/ParkEase/backend
Environment="PATH=/home/ubuntu/ParkEase/backend/venv/bin"
ExecStart=/home/ubuntu/ParkEase/backend/venv/bin/python app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Enable Service

Reload services and activate automatic startup.

```bash
sudo systemctl daemon-reload
sudo systemctl enable parkease-backend
sudo systemctl start parkease-backend
```

### Verify Status

Confirm that the backend service is running.

```bash
sudo systemctl status parkease-backend
```

---

## 10. Configure Nginx (Optional)

This section sets up Nginx to route traffic between frontend and backend services.

### Create Configuration File

Create a new Nginx configuration.

```bash
sudo nano /etc/nginx/sites-available/parkease
```

### Add Configuration

Configure reverse proxy rules.

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://localhost:3000;
    }

    location /api {
        proxy_pass http://localhost:5000;
    }
}
```

### Enable Configuration

Activate the configuration and restart Nginx.

```bash
sudo ln -s /etc/nginx/sites-available/parkease \
/etc/nginx/sites-enabled

sudo systemctl restart nginx
```

---

## 11. Final Verification

This section confirms that all major system components are operating correctly.

### Backend

```text
http://127.0.0.1:5000
```

### Frontend

```text
http://localhost:3000
```

### Database Connection Test

```bash
psql -U parking_user -d parking_db
```

---

## 12. Troubleshooting

Use these commands to diagnose issues during deployment.

### View Backend Logs

```bash
journalctl -u parkease-backend
```

### Check PostgreSQL Status

```bash
systemctl status postgresql
```

### Check Open Ports

```bash
ss -tulpn
```

---

## 13. System Ready

Verify that all services are functioning correctly before using the system.

- [x] Flask backend running
- [x] React frontend deployed
- [x] PostgreSQL connected
- [x] systemd service active
- [x] Nginx configured (optional)

PARKEASE is now fully installed and ready for operation.
