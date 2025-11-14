# Giorgianego VPS Deployment Guide

Complete step-by-step guide to deploy Giorgianego on a VPS (Ubuntu 22.04 LTS recommended).

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial VPS Setup](#initial-vps-setup)
3. [Install Required Software](#install-required-software)
4. [PostgreSQL Database Setup](#postgresql-database-setup)
5. [Redis Setup](#redis-setup)
6. [Deploy Application](#deploy-application)
7. [Environment Variables Configuration](#environment-variables-configuration)
8. [Build and Start Application](#build-and-start-application)
9. [Process Manager (PM2)](#process-manager-pm2)
10. [Nginx Reverse Proxy](#nginx-reverse-proxy)
11. [SSL Certificate (Let's Encrypt)](#ssl-certificate-lets-encrypt)
12. [Security Hardening](#security-hardening)
13. [Maintenance & Monitoring](#maintenance--monitoring)

---

## Prerequisites

- VPS with at least 2GB RAM (4GB recommended for production)
- Ubuntu 22.04 LTS or Debian 11+ 
- Root or sudo access
- Domain name (optional but recommended for SSL)
- SSH access to your VPS

---

## Initial VPS Setup

### 1. Connect to Your VPS

```bash
ssh root@YOUR_VPS_IP_ADDRESS
```

### 2. Update System Packages

```bash
apt update && apt upgrade -y
```

### 3. Create Application User (Security Best Practice)

```bash
# Create a new user for running the application
adduser vigoshop

# Add to sudo group
usermod -aG sudo vigoshop

# Switch to the new user
su - vigoshop
```

### 4. Configure Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

---

## Install Required Software

### 1. Install Node.js 20.x

```bash
# Install Node.js 20.x LTS
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version  # Should show v20.x.x
npm --version   # Should show v10.x.x or higher
```

### 2. Install Build Tools

```bash
sudo apt install -y build-essential git curl wget
```

---

## PostgreSQL Database Setup

### 1. Install PostgreSQL

```bash
sudo apt install -y postgresql postgresql-contrib
```

### 2. Start and Enable PostgreSQL

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### 3. Create Database and User

```bash
# Switch to postgres user
sudo -u postgres psql

# Inside PostgreSQL prompt, run these commands:
```

```sql
-- Create database
CREATE DATABASE vigoshop;

-- Create user with password (REPLACE WITH YOUR SECURE PASSWORD)
CREATE USER vigoshop_user WITH ENCRYPTED PASSWORD 'YOUR_SECURE_DB_PASSWORD_HERE';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE vigoshop TO vigoshop_user;

-- Grant schema privileges (for PostgreSQL 15+)
\c vigoshop
GRANT ALL ON SCHEMA public TO vigoshop_user;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO vigoshop_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO vigoshop_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO vigoshop_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON SEQUENCES TO vigoshop_user;

-- Exit PostgreSQL
\q
```

### 4. Configure PostgreSQL for Remote Connections (if needed)

```bash
# Edit postgresql.conf
sudo nano /etc/postgresql/14/main/postgresql.conf

# Find and modify (if you need remote access):
# listen_addresses = 'localhost'  # Change to '*' for all interfaces

# Edit pg_hba.conf for authentication
sudo nano /etc/postgresql/14/main/pg_hba.conf

# Add line for local application access:
# local   vigoshop    vigoshop_user                     md5

# Restart PostgreSQL
sudo systemctl restart postgresql
```

---

## Redis Setup

### 1. Install Redis

```bash
sudo apt install -y redis-server
```

### 2. Configure Redis with Password

```bash
# Edit Redis configuration
sudo nano /etc/redis/redis.conf
```

**Find and modify these lines:**

```conf
# Set a strong password (REPLACE WITH YOUR SECURE PASSWORD)
requirepass YOUR_SECURE_REDIS_PASSWORD_HERE

# For external access, change bind to:
bind 0.0.0.0

# Enable persistence
appendonly yes
```

### 3. Restart Redis

```bash
sudo systemctl restart redis-server
sudo systemctl enable redis-server
```

### 4. Test Redis Connection

```bash
# Test with password
redis-cli
# Inside redis-cli:
AUTH YOUR_SECURE_REDIS_PASSWORD_HERE
PING  # Should return PONG
exit
```

---

## Deploy Application

### 1. Create Application Directory

```bash
sudo mkdir -p /var/www/vigoshop
sudo chown vigoshop:vigoshop /var/www/vigoshop
cd /var/www/vigoshop
```

### 2. Clone or Upload Your Code

**Option A: Using Git**
```bash
git clone https://github.com/YOUR_USERNAME/vigoshop.git .
```

**Option B: Using SCP from local machine**
```bash
# Run this from your local machine (not VPS)
scp -r /path/to/vigoshop vigoshop@YOUR_VPS_IP:/var/www/vigoshop
```

**Option C: Download from Replit**
```bash
# Download as ZIP from Replit and upload
```

### 3. Install Dependencies

```bash
cd /var/www/vigoshop
npm install --production
```

---

## Environment Variables Configuration

### 1. Create Environment File

```bash
nano /var/www/vigoshop/.env
```

### 2. Add All Required Variables

```env
# ============================================
# ENVIRONMENT
# ============================================
NODE_ENV=production
PORT=5000

# ============================================
# DATABASE
# ============================================
# PostgreSQL Connection String
# Format: postgresql://username:password@host:port/database
DATABASE_URL=postgresql://vigoshop_user:YOUR_SECURE_DB_PASSWORD_HERE@localhost:5432/vigoshop

# Individual PostgreSQL variables (auto-populated if using Replit)
PGHOST=localhost
PGPORT=5432
PGUSER=vigoshop_user
PGPASSWORD=YOUR_SECURE_DB_PASSWORD_HERE
PGDATABASE=vigoshop

# ============================================
# REDIS (for caching and queues)
# ============================================
# Redis Connection String with password
# Format: redis://:password@host:port
REDIS_URL=redis://:YOUR_SECURE_REDIS_PASSWORD_HERE@localhost:6379

# ============================================
# ADMIN CREDENTIALS
# ============================================
# Admin panel login at /idara
ADMIN_USERNAME=your_admin_username_here
ADMIN_PASSWORD=your_secure_admin_password_here

# ============================================
# SESSION SECRET
# ============================================
# Generate a random 64+ character string
# You can use: openssl rand -base64 48
SESSION_SECRET=GENERATE_RANDOM_64_CHARACTER_STRING_HERE

# ============================================
# SMS NOTIFICATIONS (Bulkgate)
# ============================================
# Optional: Get from https://portal.bulkgate.com/
BULKGATE_APP_ID=your_bulkgate_app_id_here
BULKGATE_APP_TOKEN=your_bulkgate_app_token_here

# ============================================
# ERROR MONITORING (Optional)
# ============================================
# Sentry DSN for error tracking
# Get from https://sentry.io/
SENTRY_DSN=your_sentry_dsn_here

# ============================================
# PIXEL TRACKING (Optional)
# ============================================
# These can also be configured per-product in admin panel
FACEBOOK_PIXEL_ID=your_facebook_pixel_id
FACEBOOK_ACCESS_TOKEN=your_facebook_capi_access_token
TIKTOK_PIXEL_ID=your_tiktok_pixel_id
GOOGLE_ADS_CONVERSION_ID=your_google_ads_id
GOOGLE_ADS_CONVERSION_LABEL=your_conversion_label
GA4_MEASUREMENT_ID=your_ga4_measurement_id

# ============================================
# OBJECT STORAGE (Optional - Replit App Storage)
# ============================================
# Only needed if using Replit App Storage for images
# REPLIT_OBJECT_STORAGE_URL=your_replit_storage_url
```

### 3. Secure the Environment File

```bash
chmod 600 /var/www/vigoshop/.env
```

---

## Build and Start Application

### 1. Run Database Migrations

```bash
cd /var/www/vigoshop

# Push database schema
npm run db:push
```

### 2. Build Frontend

```bash
npm run build
```

### 3. Test Application

```bash
# Start application in test mode
NODE_ENV=production npm start
```

Visit `http://YOUR_VPS_IP:5000` to verify it works. Press `Ctrl+C` to stop.

---

## Process Manager (PM2)

### 1. Install PM2 Globally

```bash
sudo npm install -g pm2
```

### 2. Create PM2 Ecosystem File

```bash
nano /var/www/vigoshop/ecosystem.config.js
```

```javascript
module.exports = {
  apps: [{
    name: 'vigoshop',
    cwd: '/var/www/vigoshop',
    script: 'npm',
    args: 'start',
    env: {
      NODE_ENV: 'production',
      PORT: 5000
    },
    instances: 1,
    exec_mode: 'fork',
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    error_file: '/var/www/vigoshop/logs/error.log',
    out_file: '/var/www/vigoshop/logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
  }]
};
```

### 3. Create Logs Directory

```bash
mkdir -p /var/www/vigoshop/logs
```

### 4. Start Application with PM2

```bash
cd /var/www/vigoshop
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save

# Setup PM2 to start on system boot
pm2 startup systemd
# Follow the instructions shown (it will give you a command to run with sudo)
```

### 5. PM2 Commands

```bash
# View status
pm2 status

# View logs
pm2 logs vigoshop

# View logs in real-time
pm2 logs vigoshop --lines 100

# Restart application
pm2 restart vigoshop

# Stop application
pm2 stop vigoshop

# Monitor
pm2 monit
```

---

## Nginx Reverse Proxy

### 1. Install Nginx

```bash
sudo apt install -y nginx
```

### 2. Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/vigoshop
```

**Basic Configuration (HTTP only - for testing):**

```nginx
server {
    listen 80;
    server_name YOUR_DOMAIN.COM www.YOUR_DOMAIN.COM;  # Replace with your domain or VPS IP

    # Increase client body size for image uploads
    client_max_body_size 50M;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        
        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        proxy_cache_bypass $http_upgrade;
    }

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/rss+xml font/truetype font/opentype application/vnd.ms-fontobject image/svg+xml;
}
```

### 3. Enable Site and Test Configuration

```bash
# Create symbolic link to enable site
sudo ln -s /etc/nginx/sites-available/vigoshop /etc/nginx/sites-enabled/

# Test Nginx configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx

# Enable Nginx to start on boot
sudo systemctl enable nginx
```

---

## SSL Certificate (Let's Encrypt)

### 1. Install Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

### 2. Obtain SSL Certificate

```bash
# Replace with your actual domain
sudo certbot --nginx -d YOUR_DOMAIN.COM -d www.YOUR_DOMAIN.COM

# Follow the prompts:
# - Enter your email address
# - Agree to terms
# - Choose to redirect HTTP to HTTPS (option 2)
```

### 3. Auto-Renewal Setup

```bash
# Test auto-renewal
sudo certbot renew --dry-run

# Certbot automatically creates a cron job or systemd timer
# Verify it's active:
sudo systemctl status certbot.timer
```

### 4. Updated Nginx Configuration (After SSL)

Certbot will automatically update your Nginx config, but here's what it looks like:

```nginx
server {
    listen 80;
    server_name YOUR_DOMAIN.COM www.YOUR_DOMAIN.COM;
    
    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name YOUR_DOMAIN.COM www.YOUR_DOMAIN.COM;

    # SSL certificates (managed by Certbot)
    ssl_certificate /etc/letsencrypt/live/YOUR_DOMAIN.COM/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/YOUR_DOMAIN.COM/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    client_max_body_size 50M;

    location / {
        proxy_pass http://localhost:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/json application/javascript application/xml+rss application/rss+xml font/truetype font/opentype application/vnd.ms-fontobject image/svg+xml;
}
```

---

## Security Hardening

### 1. PostgreSQL Security

```bash
# Only allow local connections (recommended)
sudo nano /etc/postgresql/14/main/pg_hba.conf

# Ensure it has:
local   all             postgres                                peer
local   vigoshop        vigoshop_user                           md5
host    vigoshop        vigoshop_user       127.0.0.1/32        md5
```

### 2. Redis Security

```bash
# Ensure Redis is not publicly accessible
sudo nano /etc/redis/redis.conf

# Set:
bind 127.0.0.1 ::1
requirepass YOUR_SECURE_REDIS_PASSWORD_HERE
```

### 3. File Permissions

```bash
# Ensure correct ownership
sudo chown -R vigoshop:vigoshop /var/www/vigoshop

# Secure environment file
chmod 600 /var/www/vigoshop/.env

# Node modules should not be writable
chmod -R 755 /var/www/vigoshop/node_modules
```

### 4. Fail2Ban (Protection Against Brute Force)

```bash
sudo apt install -y fail2ban

# Create jail for Nginx
sudo nano /etc/fail2ban/jail.local
```

```ini
[nginx-http-auth]
enabled = true

[nginx-noscript]
enabled = true

[nginx-badbots]
enabled = true
```

```bash
# Restart Fail2Ban
sudo systemctl restart fail2ban
```

### 5. Automatic Security Updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

---

## Maintenance & Monitoring

### Daily Operations

```bash
# View application logs
pm2 logs vigoshop

# View system logs
sudo journalctl -u nginx -f

# Check PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-14-main.log

# Check Redis logs
sudo tail -f /var/log/redis/redis-server.log
```

### Backup Database

```bash
# Create backup
sudo -u postgres pg_dump vigoshop > /home/vigoshop/backups/vigoshop-$(date +%Y%m%d).sql

# Create automated daily backups
sudo nano /etc/cron.daily/backup-vigoshop
```

```bash
#!/bin/bash
BACKUP_DIR="/home/vigoshop/backups"
mkdir -p $BACKUP_DIR
sudo -u postgres pg_dump vigoshop | gzip > $BACKUP_DIR/vigoshop-$(date +%Y%m%d-%H%M%S).sql.gz
# Keep only last 7 days
find $BACKUP_DIR -name "vigoshop-*.sql.gz" -mtime +7 -delete
```

```bash
# Make executable
sudo chmod +x /etc/cron.daily/backup-vigoshop
```

### Update Application

```bash
cd /var/www/vigoshop

# Pull latest code
git pull origin main

# Install dependencies
npm install --production

# Run database migrations
npm run db:push

# Rebuild frontend
npm run build

# Restart application
pm2 restart vigoshop

# View logs to ensure it started correctly
pm2 logs vigoshop --lines 50
```

### Monitor Resources

```bash
# Check disk space
df -h

# Check memory usage
free -m

# Check CPU usage
top

# PM2 monitoring
pm2 monit

# Check application status
pm2 status
```

---

## Quick Reference: All Credentials

**Replace these placeholders with your actual secure values:**

| Variable | Placeholder | Location |
|----------|-------------|----------|
| Database Password | `YOUR_SECURE_DB_PASSWORD_HERE` | PostgreSQL & .env |
| Redis Password | `YOUR_SECURE_REDIS_PASSWORD_HERE` | Redis config & .env |
| Admin Username | `your_admin_username_here` | .env |
| Admin Password | `your_secure_admin_password_here` | .env |
| Session Secret | `GENERATE_RANDOM_64_CHARACTER_STRING_HERE` | .env |
| Domain Name | `YOUR_DOMAIN.COM` | Nginx config |
| VPS IP | `YOUR_VPS_IP_ADDRESS` | SSH & DNS |

**Generate Session Secret:**
```bash
openssl rand -base64 48
```

---

## Troubleshooting

### Application Won't Start

```bash
# Check PM2 logs
pm2 logs vigoshop --lines 100

# Check if port is already in use
sudo lsof -i :5000

# Check environment variables
pm2 env 0
```

### Database Connection Issues

```bash
# Test PostgreSQL connection
psql -U vigoshop_user -d vigoshop -h localhost

# Check if PostgreSQL is running
sudo systemctl status postgresql

# View PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-14-main.log
```

### Redis Connection Issues

```bash
# Test Redis connection
redis-cli -a YOUR_SECURE_REDIS_PASSWORD_HERE ping

# Check if Redis is running
sudo systemctl status redis-server

# View Redis logs
sudo tail -f /var/log/redis/redis-server.log
```

### Nginx Issues

```bash
# Test Nginx configuration
sudo nginx -t

# Check Nginx status
sudo systemctl status nginx

# View Nginx error logs
sudo tail -f /var/log/nginx/error.log

# View Nginx access logs
sudo tail -f /var/log/nginx/access.log
```

### SSL Certificate Issues

```bash
# Check certificate status
sudo certbot certificates

# Renew manually
sudo certbot renew --force-renewal

# Check Let's Encrypt logs
sudo tail -f /var/log/letsencrypt/letsencrypt.log
```

---

## Post-Deployment Checklist

- [ ] VPS configured with firewall (ports 80, 443, SSH)
- [ ] PostgreSQL installed and database created
- [ ] Redis installed with password authentication
- [ ] Node.js 20.x installed
- [ ] Application code deployed to `/var/www/vigoshop`
- [ ] All environment variables set in `.env`
- [ ] Database schema migrated (`npm run db:push`)
- [ ] Frontend built (`npm run build`)
- [ ] PM2 configured and application running
- [ ] PM2 startup script created for auto-restart on reboot
- [ ] Nginx installed and configured as reverse proxy
- [ ] SSL certificate obtained and configured
- [ ] Firewall rules configured (UFW)
- [ ] Fail2Ban configured for security
- [ ] Automated backups scheduled
- [ ] Admin panel accessible at `https://yourdomain.com/idara`
- [ ] Test order creation and completion flow
- [ ] SMS notifications configured (if using Bulkgate)
- [ ] Pixel tracking configured (if using)

---

## Support & Additional Resources

- **Vigoshop Admin Panel:** `https://yourdomain.com/idara`
- **PostgreSQL Documentation:** https://www.postgresql.org/docs/
- **Redis Documentation:** https://redis.io/documentation
- **Nginx Documentation:** https://nginx.org/en/docs/
- **PM2 Documentation:** https://pm2.keymetrics.io/docs/
- **Let's Encrypt:** https://letsencrypt.org/docs/

---

**Security Note:** Keep your `.env` file, database passwords, and Redis password secure. Never commit them to version control. Use a password manager to store all credentials securely.
