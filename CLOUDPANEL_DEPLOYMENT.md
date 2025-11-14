# Giorgianego - CloudPanel Deployment Guide (Ubuntu 24.04)

Complete step-by-step guide for deploying Giorgianego on Ubuntu 24.04 LTS VPS with CloudPanel.

---

## 🚀 Quick Start (Ubuntu 24.04 + CloudPanel)

For experienced users who already have CloudPanel installed:

```bash
# 1. Install Redis (REQUIRED)
sudo apt install redis-server -y && sudo systemctl enable redis-server

# 2. Install Node.js 22
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# 3. Clone your code
cd /home/your-site-user/htdocs/your-domain.com
git clone https://github.com/your-username/giorgianego.git .

# 4. Configure .env and build
cp .env.example .env
nano .env  # Fill in credentials
npm install
npm run build

# 5. Start with PM2
sudo npm install -g pm2
pm2 start npm --name giorgianego -- run start:prod
pm2 save && pm2 startup
```

**First time?** Follow the full guide below ⬇️

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [CloudPanel Installation (Ubuntu 24.04)](#cloudpanel-installation-ubuntu-2404)
3. [CloudPanel Site Setup](#cloudpanel-site-setup)
4. [Redis Installation (REQUIRED)](#redis-installation-required)
5. [Database Setup via CloudPanel](#database-setup-via-cloudpanel)
6. [Application Deployment](#application-deployment)
7. [Environment Configuration](#environment-configuration)
8. [PM2 Process Manager](#pm2-process-manager)
9. [Verification & Testing](#verification--testing)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### System Requirements
- **OS**: Ubuntu 24.04 LTS (Noble Numbat)
- **RAM**: 2GB minimum (4GB recommended for production)
- **CPU**: 1 vCPU minimum (2+ recommended)
- **Storage**: 20GB minimum
- **Fresh Ubuntu installation** (not previously configured)

### What You Need
- VPS with **Ubuntu 24.04 LTS** installed
- Root or sudo access via SSH
- Domain or subdomain pointed to your VPS IP
- Basic command-line knowledge

### What CloudPanel Provides
✅ Nginx (automatic reverse proxy)  
✅ SSL certificates (Let's Encrypt via UI)  
✅ Database management (PostgreSQL via UI)  
✅ File permissions management  
✅ Domain/subdomain configuration  
✅ Automatic security updates

---

## CloudPanel Installation (Ubuntu 24.04)

If you don't have CloudPanel installed yet, follow these steps:

### 1. Connect to Your VPS

```bash
ssh root@your-vps-ip
```

### 2. Update System

```bash
apt update && apt upgrade -y
```

### 3. Install CloudPanel

```bash
# Download and run CloudPanel installer for Ubuntu 24.04
curl -sS https://installer.cloudpanel.io/ce/v2/install.sh -o install.sh
bash install.sh
```

The installer will:
- Install required packages (Nginx, PHP, MySQL, etc.)
- Configure firewall
- Set up CloudPanel admin interface
- Generate admin credentials

**Important**: Save the admin credentials shown at the end of installation!

### 4. Access CloudPanel

1. Open browser: `https://your-vps-ip:8443`
2. Accept the self-signed certificate warning (temporary)
3. Login with credentials from installation
4. **Change default admin password immediately**

### 5. Configure Firewall (if needed)

```bash
# CloudPanel installer usually handles this, but verify:
ufw status

# Should show:
# 22/tcp (SSH)
# 80/tcp (HTTP)
# 443/tcp (HTTPS)
# 8443/tcp (CloudPanel)
```

---  

---

## CloudPanel Site Setup

### 1. Create Node.js Site

1. **Log into CloudPanel** admin panel (usually `https://your-ip:8443`)

2. **Navigate to Sites** → **Add Site**

3. **Configure Site:**
   - **Site Type:** Node.js
   - **Domain Name:** your-domain.com (or subdomain)
   - **Node.js Version:** 22.x (required)
   - **App Port:** 5000
   - **Site User:** Keep default or create custom user
   - **Document Root:** Will be auto-created

4. **Click "Create"** - CloudPanel will:
   - Create site directory structure
   - Configure Nginx reverse proxy automatically
   - Set up SSL if domain is pointing to server

### 2. Note Your Site Path

CloudPanel typically creates sites at:
```
/home/{site-user}/htdocs/{your-domain.com}
```

Example: `/home/giorgianego/htdocs/shop.example.com`

---

## Redis Installation (REQUIRED)

⚠️ **CRITICAL:** Redis is **MANDATORY**, not optional. Your application requires Redis for:
- **SMS Notifications** (order confirmations via Bulkgate)
- **Pixel Tracking** (Facebook CAPI, TikTok, Google Ads background events)
- **Performance Caching** (API response caching for 500+ users)
- **Bull Queues** (background job processing with retry logic)

**Without Redis:** SMS won't send, pixel tracking won't work, and performance will degrade.

### Install Redis (Ubuntu 24.04)

```bash
# Connect via SSH (if not already connected)
ssh root@your-vps-ip

# Update package list
sudo apt update

# Install Redis server (Ubuntu 24.04 includes Redis 7.x)
sudo apt install redis-server -y

# Redis version check
redis-server --version
# Should show: Redis server v=7.x.x

# Enable Redis to start on boot
sudo systemctl enable redis-server

# Start Redis
sudo systemctl start redis-server

# Verify Redis is running
sudo systemctl status redis-server
# Should show: "active (running)"
```

### Secure Redis (Recommended)

```bash
# Open Redis config
sudo nano /etc/redis/redis.conf

# Make these changes:
# 1. Bind to localhost only (find and uncomment)
bind 127.0.0.1 ::1

# 2. Set a strong password (find "requirepass" and add)
requirepass YOUR_STRONG_REDIS_PASSWORD_HERE

# Save and exit (Ctrl+X, Y, Enter)

# Restart Redis
sudo systemctl restart redis-server
```

### Test Redis Connection

```bash
# Test without password (if you didn't set one)
redis-cli ping
# Should return: PONG

# Test with password (if you set one)
redis-cli -a YOUR_STRONG_REDIS_PASSWORD_HERE ping
# Should return: PONG
```

### Generate Secure Redis Password

```bash
openssl rand -hex 32
# Use this as your REDIS_PASSWORD in .env
```

---

## Database Setup via CloudPanel

### 1. Create PostgreSQL Database

1. **In CloudPanel Dashboard:**
   - Navigate to **Databases** → **Add Database**

2. **Configure Database:**
   - **Database Type:** PostgreSQL 14+ (recommended)
   - **Database Name:** `giorgianego`
   - **Database User:** `giorgianego_user`
   - **Database Password:** Generate a strong password (CloudPanel can auto-generate)
   - **Click "Create"**

3. **Note Your Credentials:**
   ```
   Database Name: giorgianego
   Username: giorgianego_user
   Password: [generated_password]
   Host: localhost
   Port: 5432
   ```

### 2. Verify Database Access

```bash
# Connect to PostgreSQL
sudo -u postgres psql

# List databases
\l

# You should see "giorgianego" in the list

# Connect to your database
\c giorgianego

# Exit
\q
```

---

## Application Deployment

### 1. Connect to Your VPS

```bash
ssh {site-user}@your-vps-ip
# Or if using root:
ssh root@your-vps-ip
```

### 2. Navigate to Site Directory

```bash
cd /home/{site-user}/htdocs/{your-domain.com}
```

### 3. Upload Application Code

**Option A: Git Clone (Recommended)**
```bash
git clone https://github.com/your-username/giorgianego.git .
```

**Option B: SCP Upload from Local Machine**
```bash
# From your local machine:
scp -r /path/to/giorgianego/* {site-user}@your-vps:/home/{site-user}/htdocs/{your-domain.com}/
```

**Option C: Use CloudPanel File Manager**
- Use CloudPanel's built-in file manager to upload files via UI

### 4. Install Node.js 22.x (Ubuntu 24.04)

CloudPanel may install an older Node.js version. Giorgianego **requires Node.js 22.x**.

```bash
# Check current Node version
node -v

# If NOT v22.x.x, install Node.js 22 from NodeSource:
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node -v   # Should show v22.x.x (e.g., v22.11.0)
npm -v    # Should show v10.x.x or higher

# Optional: Update npm to latest
sudo npm install -g npm@latest
```

**Note for Ubuntu 24.04**: If you encounter `libnode.so` errors, this is normal after Node upgrade. Simply restart your shell or run `hash -r` to refresh command cache.

### 5. Install Dependencies

```bash
cd /home/{site-user}/htdocs/{your-domain.com}
npm install
```

---

## Environment Configuration

### 1. Create .env File

```bash
cp .env.example .env
nano .env
```

### 2. Configure Required Variables

```env
# Environment
NODE_ENV=production

# Server
PORT=5000

# Database (from CloudPanel database creation)
DATABASE_URL=postgresql://giorgianego_user:YOUR_DB_PASSWORD@localhost:5432/giorgianego
PGHOST=localhost
PGPORT=5432
PGUSER=giorgianego_user
PGPASSWORD=YOUR_DB_PASSWORD
PGDATABASE=giorgianego

# Redis (REQUIRED - from Redis setup above)
REDIS_URL=redis://:YOUR_REDIS_PASSWORD@127.0.0.1:6379

# Session
SESSION_SECRET=YOUR_RANDOM_32_CHAR_STRING

# Admin Credentials
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_secure_password

# Optional: SMS (Bulkgate)
BULKGATE_APP_ID=your_bulkgate_app_id
BULKGATE_APP_TOKEN=your_bulkgate_token

# Optional: Monitoring
SENTRY_DSN=your_sentry_dsn
```

### 3. Generate Secure Secrets

```bash
# Generate SESSION_SECRET
openssl rand -base64 32

# Generate Redis password (if you haven't already)
openssl rand -hex 32
```

### 4. Secure .env File

```bash
chmod 600 .env
chown {site-user}:{site-user} .env
```

---

## PM2 Process Manager

### 1. Install PM2 Globally

```bash
sudo npm install -g pm2
```

### 2. Build Application

```bash
cd /home/{site-user}/htdocs/{your-domain.com}
npm run build
```

Expected output:
```
✓ Frontend built (dist/public)
✓ Server built (dist/server)
✓ Build clean: no unwanted imports
```

### 3. Start with PM2

```bash
pm2 start npm --name giorgianego -- run start:prod
```

### 4. Configure PM2 Startup

```bash
# Save current PM2 processes
pm2 save

# Generate startup script
pm2 startup

# Run the command it outputs (it will look like):
# sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u {user} --hp /home/{user}
```

### 5. Verify PM2 Status

```bash
pm2 list
# Should show "giorgianego" as "online"

pm2 logs giorgianego
# Check for any errors
```

---

## Verification & Testing

### 1. Check Application Health

```bash
curl http://localhost:5000/healthz
```

Expected response:
```json
{"status":"ok","database":"connected","timestamp":"..."}
```

### 2. Check Redis Connection

Look in PM2 logs:
```bash
pm2 logs giorgianego --lines 50
```

Should **NOT** see:
```
⚠ Cache service disabled - Redis not available
⚠ SMS Queue disabled - REDIS_URL not configured
⚠ Pixel Queue disabled - REDIS_URL not configured
```

Should see:
```
✓ Cache service initialized
✓ SMS Queue ready
✓ Pixel Queue ready
```

### 3. Access via Domain

Visit: `https://your-domain.com`

CloudPanel automatically configured:
- Nginx reverse proxy (port 5000 → port 80/443)
- SSL certificate (if domain DNS is pointing to server)

### 4. Access Admin Panel

Visit: `https://your-domain.com/idara`

Login with credentials from `.env`:
- Username: `ADMIN_USERNAME`
- Password: `ADMIN_PASSWORD`

### 5. Test Database Seeding

Check if demo data was created:
```bash
pm2 logs giorgianego --lines 100 | grep -i seed
```

Should see:
```
Database seeding completed successfully!
```

---

## Troubleshooting

### Issue: "Redis connection refused"

**Symptoms:**
```
⚠ Cache service disabled - Redis not available
⚠ SMS Queue disabled
```

**Solution:**
```bash
# Check if Redis is running
sudo systemctl status redis-server

# If not running, start it
sudo systemctl start redis-server

# Verify REDIS_URL in .env is correct
cat .env | grep REDIS_URL
# Should be: redis://:password@127.0.0.1:6379

# Restart application
pm2 restart giorgianego
```

---

### Issue: "Database connection failed"

**Symptoms:**
```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Solution:**
```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Verify database exists
sudo -u postgres psql -l | grep giorgianego

# Test connection with credentials from .env
psql -h localhost -U giorgianego_user -d giorgianego
# Enter password when prompted

# If successful, check DATABASE_URL in .env
cat .env | grep DATABASE_URL
```

---

### Issue: "502 Bad Gateway" when accessing domain

**Symptoms:**
- Nginx shows 502 error
- Can access via `localhost:5000` but not via domain

**Solution:**
```bash
# Check if app is running
pm2 status

# Check if port 5000 is listening
sudo netstat -tulpn | grep 5000

# Check Nginx error logs
sudo tail -f /var/log/nginx/error.log

# In CloudPanel, verify:
# 1. App Port is set to 5000
# 2. Node.js site is active
# 3. Domain DNS is pointing to server IP
```

---

### Issue: "Admin login not working"

**Solution:**
```bash
# Check admin credentials in .env
cat .env | grep ADMIN

# Verify database seeded successfully
pm2 logs giorgianego | grep -i "admin user"

# Should see: "Admin user '{username}' created successfully"

# If not seeded, manually trigger seed:
cd /home/{site-user}/htdocs/{your-domain.com}
npm run db:push
npm run seed
pm2 restart giorgianego
```

---

### Issue: "Port 5000 already in use"

**Solution:**
```bash
# Find what's using port 5000
sudo lsof -i :5000

# Kill the process
sudo kill -9 {PID}

# Or change port in .env
nano .env
# Set PORT=5001 (or any available port)

# Update CloudPanel site settings to match new port
# Then restart:
pm2 restart giorgianego
```

---

### Issue: "Build fails with out of memory"

**Solution:**
```bash
# Increase Node.js memory limit
export NODE_OPTIONS="--max-old-space-size=2048"

# Then rebuild
npm run build

# If still fails, add swap space:
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
# Make permanent:
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

### Issue: "SSL certificate not auto-generated"

**Solution:**
```bash
# In CloudPanel:
# 1. Go to Sites → Your Site
# 2. Click "SSL/TLS" tab
# 3. Click "Request Let's Encrypt Certificate"

# Verify DNS is pointing to server:
nslookup your-domain.com
# Should show your VPS IP

# Check Nginx config:
sudo nginx -t

# Reload Nginx:
sudo systemctl reload nginx
```

---

## Useful PM2 Commands

```bash
# View logs
pm2 logs giorgianego
pm2 logs giorgianego --lines 100

# Restart application
pm2 restart giorgianego

# Stop application
pm2 stop giorgianego

# Delete from PM2
pm2 delete giorgianego

# Monitor resources
pm2 monit

# Show detailed info
pm2 show giorgianego
```

---

## CloudPanel-Specific Notes

### File Permissions
CloudPanel manages permissions automatically. If you need to modify files:
```bash
# Ensure correct ownership
sudo chown -R {site-user}:{site-user} /home/{site-user}/htdocs/{your-domain.com}

# Set proper permissions
find /home/{site-user}/htdocs/{your-domain.com} -type d -exec chmod 755 {} \;
find /home/{site-user}/htdocs/{your-domain.com} -type f -exec chmod 644 {} \;
chmod 600 .env
```

### Nginx Configuration
CloudPanel handles Nginx automatically. To view config:
```bash
sudo cat /etc/nginx/sites-enabled/{your-domain.com}.conf
```

Do NOT manually edit - use CloudPanel UI instead.

### SSL Renewal
CloudPanel auto-renews Let's Encrypt certificates. No manual action needed.

---

## Production Checklist

Before going live:

- [ ] ✅ Redis installed and running with password
- [ ] ✅ PostgreSQL database created via CloudPanel
- [ ] ✅ Application built successfully (`npm run build`)
- [ ] ✅ PM2 running and saved (`pm2 save`)
- [ ] ✅ PM2 startup configured for auto-restart on boot
- [ ] ✅ All environment variables set in `.env`
- [ ] ✅ `.env` file secured (`chmod 600`)
- [ ] ✅ Admin credentials tested (can login to `/idara`)
- [ ] ✅ SSL certificate active (HTTPS working)
- [ ] ✅ Domain pointing to VPS
- [ ] ✅ Health endpoint responding (`/healthz`)
- [ ] ✅ Redis connection confirmed (no warnings in logs)
- [ ] ✅ SMS/Pixel queues initialized (check logs)
- [ ] ✅ Test order placed successfully
- [ ] ✅ Backup strategy in place

---

## Need Help?

- **CloudPanel Docs:** https://www.cloudpanel.io/docs/
- **PM2 Docs:** https://pm2.keymetrics.io/docs/
- **Redis Docs:** https://redis.io/docs/
- **PostgreSQL Docs:** https://www.postgresql.org/docs/

---

## Next Steps

1. **Configure SMS Settings** - Go to `/idara/settings` to configure Bulkgate
2. **Add Products** - Use `/idara/products` to add your products
3. **Configure SEO** - Update `/idara/seo` with your metadata
4. **Test Checkout Flow** - Place a test order to verify everything works
5. **Monitor Logs** - Keep an eye on `pm2 logs` for the first few days

---

---

## Ubuntu 24.04 Specific Notes

### System Updates
Ubuntu 24.04 LTS receives updates until April 2029. Keep your system current:
```bash
# Weekly maintenance
sudo apt update && sudo apt upgrade -y
sudo apt autoremove -y
```

### Systemd Services
Ubuntu 24.04 uses systemd for service management:
```bash
# Check service status
sudo systemctl status redis-server
sudo systemctl status postgresql
sudo systemctl status nginx

# Restart services if needed
sudo systemctl restart redis-server
sudo systemctl restart nginx
```

### Firewall (UFW)
Ubuntu 24.04 includes UFW (Uncomplicated Firewall). CloudPanel configures it automatically, but verify:
```bash
sudo ufw status verbose

# Should show:
# 22/tcp (SSH) - ALLOW
# 80/tcp (HTTP) - ALLOW
# 443/tcp (HTTPS) - ALLOW
# 8443/tcp (CloudPanel) - ALLOW
```

### Log Locations (Ubuntu 24.04)
```bash
# Application logs (PM2)
pm2 logs giorgianego

# Redis logs
sudo journalctl -u redis-server -f

# PostgreSQL logs
sudo journalctl -u postgresql -f

# Nginx access logs
sudo tail -f /var/log/nginx/access.log

# Nginx error logs
sudo tail -f /var/log/nginx/error.log

# System logs
sudo journalctl -xe
```

### Performance Tuning (Ubuntu 24.04)
```bash
# Check system resources
htop
free -h
df -h

# Monitor disk I/O
iostat -x 2

# Check network connections
ss -tunlp
```

---

**Congratulations!** Your Giorgianego e-commerce application is now live on Ubuntu 24.04 + CloudPanel. 🎉
