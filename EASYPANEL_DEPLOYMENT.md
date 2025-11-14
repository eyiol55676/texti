# Easypanel Deployment Guide for Ubuntu 22.04

This guide walks you through deploying the Giorgianego e-commerce application on an Ubuntu 22.04 VPS using Easypanel - a modern, user-friendly alternative to CloudPanel with a beautiful interface and one-command installation.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Step 1: Connect to Your VPS with PuTTY (Windows)](#step-1-connect-to-your-vps-with-putty-windows)
- [Step 2: Install Easypanel](#step-2-install-easypanel)
- [Step 3: Access Easypanel Dashboard](#step-3-access-easypanel-dashboard)
- [Step 4: Create PostgreSQL Database](#step-4-create-postgresql-database)
- [Step 5: Install Redis](#step-5-install-redis)
- [Step 6: Deploy the Application](#step-6-deploy-the-application)
- [Step 7: Configure Environment Variables](#step-7-configure-environment-variables)
- [Step 8: Build and Start](#step-8-build-and-start)
- [Step 9: Configure Domain and SSL](#step-9-configure-domain-and-ssl)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, you'll need:

1. **Ubuntu 22.04 VPS** with at least:
   - 2 GB RAM (4 GB recommended)
   - 2 CPU cores
   - 20 GB disk space
   - Root or sudo access

2. **Domain name** pointed to your VPS IP address (A record)

3. **PuTTY** (for Windows users) - Download from [putty.org](https://www.putty.org/)

4. **VPS credentials**: IP address, username (usually `root`), and password or SSH key

---

## Step 1: Connect to Your VPS with PuTTY (Windows)

### 1.1 Download and Install PuTTY

1. Download PuTTY from [putty.org](https://www.putty.org/)
2. Run the installer and follow the prompts
3. Launch PuTTY after installation

### 1.2 Configure PuTTY Connection

1. **Open PuTTY** - You'll see the configuration window

2. **Enter your VPS details:**
   - **Host Name (or IP address)**: Enter your VPS IP address (e.g., `123.45.67.89`)
   - **Port**: `22` (default SSH port)
   - **Connection type**: Select `SSH`

3. **Optional: Save the session**
   - In the **Saved Sessions** field, enter a name (e.g., "My VPS")
   - Click **Save** to save these settings for future use

4. **Click "Open"** to connect

### 1.3 Login to Your VPS

1. **Accept the security alert** (first time only):
   - Click **Yes** to trust the server's host key

2. **Login:**
   ```
   login as: root
   password: [enter your VPS password]
   ```
   *Note: The password won't be visible as you type - this is normal for security*

3. **You're now connected!** You should see a command prompt like:
   ```
   root@vps-hostname:~#
   ```

### 1.4 Update System Packages

Before installing Easypanel, update your system:

```bash
apt update && apt upgrade -y
```

---

## Step 2: Install Easypanel

Easypanel offers a **one-command installation** that sets up everything automatically.

### 2.1 Run the Installation Command

Copy and paste this command into your PuTTY terminal:

```bash
curl -sSL https://get.easypanel.io | sh
```

**What this does:**
- Installs Docker and Docker Compose
- Installs Easypanel dashboard
- Sets up the control panel on port 3000
- Creates necessary system users and permissions

### 2.2 Wait for Installation

The installation takes **5-10 minutes**. You'll see progress messages like:
```
✓ Installing Docker...
✓ Installing Easypanel...
✓ Starting services...
```

### 2.3 Installation Complete

When finished, you'll see:
```
✅ Easypanel has been installed successfully!

Access your panel at: http://YOUR_VPS_IP:3000
```

**Important:** Keep this terminal open - you'll need it for the next steps.

---

## Step 3: Access Easypanel Dashboard

### 3.1 Open Easypanel in Your Browser

1. Open your web browser
2. Navigate to: `http://YOUR_VPS_IP:3000`
   - Replace `YOUR_VPS_IP` with your actual VPS IP address
   - Example: `http://123.45.67.89:3000`

### 3.2 Complete Initial Setup

1. **Create admin account:**
   - Enter your email address
   - Create a strong password
   - Click **Create Account**

2. **You're now logged in!** You'll see the Easypanel dashboard

---

## Step 4: Create PostgreSQL Database

### 4.1 Create a New Service

1. In the Easypanel dashboard, click **Services** in the left sidebar
2. Click **+ Create Service**
3. Select **Database** → **PostgreSQL**

### 4.2 Configure PostgreSQL

1. **Service name**: `giorgianego-db` (or any name you prefer)
2. **PostgreSQL version**: Select latest stable version (e.g., `16`)
3. **Database settings:**
   - **Database name**: `giorgianego`
   - **Username**: `giorgianego_user`
   - **Password**: Create a strong password (save this!)

4. Click **Create Service**

### 4.3 Note Database Connection Details

Easypanel will show you the connection details. **Save these for later:**

```
Host: giorgianego-db
Port: 5432
Database: giorgianego
Username: giorgianego_user
Password: [your password]
```

Your **DATABASE_URL** will be:
```
postgresql://giorgianego_user:[password]@giorgianego-db:5432/giorgianego
```

---

## Step 5: Install Redis

Redis is **REQUIRED** for SMS notifications, pixel tracking, and background job processing.

### 5.1 Create Redis Service

1. In Easypanel, click **Services** → **+ Create Service**
2. Select **Database** → **Redis**

### 5.2 Configure Redis

1. **Service name**: `giorgianego-redis`
2. **Redis version**: Select latest stable version (e.g., `7`)
3. **Memory limit**: `256MB` (increase if needed)
4. Click **Create Service**

### 5.3 Note Redis Connection Details

Your **REDIS_URL** will be:
```
redis://giorgianego-redis:6379
```

---

## Step 6: Deploy the Application

### 6.1 Create Application Service

1. In Easypanel, click **Services** → **+ Create Service**
2. Select **App** → **Node.js**

### 6.2 Configure Application

1. **Service name**: `giorgianego-app`
2. **Build settings:**
   - **Node.js version**: `22.x`
   - **Build command**: `npm install && npm run build`
   - **Start command**: `npm run start:prod`

### 6.3 Upload Your Code

You have two options:

#### Option A: GitHub Integration (Recommended)
1. Connect your GitHub account in Easypanel
2. Select your repository
3. Choose the branch (e.g., `main`)
4. Enable **auto-deploy** for automatic updates

#### Option B: Manual Upload via SFTP
1. Download all files from this Replit project
2. Use an SFTP client (FileZilla, WinSCP) to upload to:
   ```
   /home/easypanel/projects/giorgianego-app/
   ```

**Files to upload:**
```
✓ client/
✓ server/
✓ shared/
✓ scripts/
✓ package.json
✓ tsconfig.json
✓ vite.config.ts
✓ tailwind.config.ts
✓ drizzle.config.ts
✓ .env.example (rename to .env and configure)
```

**Files to EXCLUDE:**
```
✗ node_modules/
✗ dist/
✗ .git/
✗ .replit
✗ replit.nix
```

---

## Step 7: Configure Environment Variables

### 7.1 Set Environment Variables in Easypanel

1. In your application service, go to **Environment** tab
2. Add the following variables:

```bash
# Node Environment
NODE_ENV=production

# Database (from Step 4)
DATABASE_URL=postgresql://giorgianego_user:[your-password]@giorgianego-db:5432/giorgianego

# Redis (from Step 5) - REQUIRED for SMS/pixel tracking
REDIS_URL=redis://giorgianego-redis:6379

# Session Secret (generate a random string)
SESSION_SECRET=your-super-secret-session-key-here-change-this

# Admin Credentials (create your own)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-secure-admin-password

# Optional: Bulkgate SMS (if using SMS notifications)
BULKGATE_APP_ID=your-bulkgate-app-id
BULKGATE_APP_TOKEN=your-bulkgate-app-token

# Optional: Facebook Conversion API (if using Facebook pixel)
FACEBOOK_PIXEL_ID=your-facebook-pixel-id
FACEBOOK_ACCESS_TOKEN=your-facebook-access-token

# Optional: Sentry (error monitoring)
SENTRY_DSN=your-sentry-dsn

# Optional: Google Cloud Storage (for product images)
GCS_PROJECT_ID=your-gcs-project-id
GCS_BUCKET_NAME=your-bucket-name
GCS_KEYFILE_PATH=/app/gcs-keyfile.json
```

### 7.2 Generate Secure Secrets

**For SESSION_SECRET**, generate a random string:

In PuTTY terminal:
```bash
openssl rand -hex 32
```

Copy the output and use it as your `SESSION_SECRET`.

---

## Step 8: Build and Start

### 8.1 Build the Application

1. In Easypanel, go to your app service
2. Click **Build** tab
3. Click **Trigger Build**

This will:
- Install Node.js 22.x
- Run `npm install`
- Run `npm run build` (creates `dist/` folder)

### 8.2 Run Database Migration

After build completes, go to **Terminal** tab and run:

```bash
npm run db:push
```

This syncs the database schema.

### 8.3 Seed the Database

Still in the Terminal:

```bash
npm run seed
```

This creates:
- Admin user (with your ADMIN_USERNAME/ADMIN_PASSWORD)
- Demo product
- Demo orders
- Default settings

**Note:** The seed script is fully idempotent - you can run it multiple times safely.

### 8.4 Start the Application

1. Go to **Deployment** tab
2. Click **Start Service**

The app will start on port 5000 internally.

### 8.5 Verify the Application is Running

Check the **Logs** tab. You should see:
```
✓ Configuration validated
⚠ Sentry monitoring disabled - SENTRY_DSN not configured
✓ Cache service enabled - Redis connected
✓ SMS Queue enabled
✓ Pixel Queue enabled
Database seeding completed successfully!
[express] serving on port 5000
```

---

## Step 9: Configure Domain and SSL

### 9.1 Add Domain in Easypanel

1. In your app service, go to **Domains** tab
2. Click **+ Add Domain**
3. Enter your domain: `giorgianego.it` (or your domain)
4. Click **Add**

### 9.2 Enable SSL Certificate

Easypanel automatically provisions SSL certificates via Let's Encrypt:

1. Make sure your domain's A record points to your VPS IP
2. In **Domains** tab, click **Enable SSL**
3. Easypanel will automatically request and install the certificate

**Wait 2-3 minutes** for DNS propagation and certificate issuance.

### 9.3 Force HTTPS (Optional but Recommended)

1. In **Domains** tab, enable **Force HTTPS**
2. This redirects all HTTP traffic to HTTPS

### 9.4 Test Your Website

Visit your domain:
```
https://giorgianego.it
```

You should see your e-commerce homepage!

---

## Troubleshooting

### App Won't Start

**Check logs:**
1. Go to **Logs** tab in Easypanel
2. Look for error messages

**Common issues:**
- Missing environment variables (DATABASE_URL, SESSION_SECRET)
- Redis not running (check Redis service status)
- Database connection failed (verify DATABASE_URL)

### Database Connection Error

**Verify connection:**
```bash
# In Terminal tab
echo $DATABASE_URL
```

**Make sure:**
- PostgreSQL service is running
- Database name, username, password are correct
- Service name matches (e.g., `giorgianego-db`)

### Redis Connection Failed

**Check Redis service:**
1. Go to **Services**
2. Make sure `giorgianego-redis` is running
3. Restart if needed

**Verify REDIS_URL:**
```bash
# In Terminal tab
echo $REDIS_URL
```

### Port 5000 Not Accessible

**This is normal!** Easypanel handles internal routing. You access the app via your domain, not port 5000.

**If using domain:**
- Make sure DNS A record points to VPS IP
- Wait 5-10 minutes for DNS propagation
- Check domain configuration in Easypanel

### SSL Certificate Issues

**Check DNS:**
```bash
# In PuTTY terminal
nslookup giorgianego.it
```

Should return your VPS IP address.

**Force certificate renewal:**
1. Go to **Domains** tab
2. Click **Renew Certificate**

### Build Fails

**Check build logs** in the **Build** tab.

**Common issues:**
- Node.js version mismatch (make sure it's 22.x)
- Missing package.json
- Build script errors

**Fix:**
1. Verify all source files are uploaded
2. Check `package.json` exists
3. Manually trigger build again

### Application Crashes After Restart

**Check if seeding causes duplicate key errors:**

The seed script is now fully idempotent. If you still see errors:

1. Go to **Terminal** tab
2. Run database reset (WARNING: deletes all data):
   ```bash
   npm run db:push -- --force
   npm run seed
   ```

### Can't Access Admin Panel

**Admin panel URL:**
```
https://giorgianego.it/idara
```

**Default credentials** (from your environment variables):
- Username: Value of `ADMIN_USERNAME`
- Password: Value of `ADMIN_PASSWORD`

**Reset admin password:**
1. Go to **Terminal** tab
2. Run:
   ```bash
   npm run seed
   ```
   This recreates the admin user with your current env variables.

### SMS Notifications Not Working

**Verify Redis is running:**
- Check `giorgianego-redis` service status
- Verify `REDIS_URL` environment variable

**Check Bulkgate credentials:**
- `BULKGATE_APP_ID` must be set
- `BULKGATE_APP_TOKEN` must be set

**Check logs** for SMS queue errors.

### High Memory Usage

**Increase service resources:**
1. Go to your app service
2. Click **Resources** tab
3. Increase memory limit (e.g., 1GB → 2GB)

**For production with 500+ users**, recommended specs:
- 4 GB RAM
- 2 CPU cores

---

## Next Steps

### 1. Configure Pixel Tracking (Optional)

Set these environment variables:

```bash
# Facebook Pixel
FACEBOOK_PIXEL_ID=your-pixel-id
FACEBOOK_ACCESS_TOKEN=your-access-token

# TikTok Pixel (add in admin panel)
# Google Ads (add in admin panel)
# GA4 (add in admin panel)
```

### 2. Set Up Backups

**Database backups:**
1. Go to PostgreSQL service
2. Click **Backups** tab
3. Enable automatic daily backups

**Redis backups:**
Redis data can be recreated (queues), but for safety:
1. Go to Redis service
2. Enable persistence in configuration

### 3. Monitor Performance

**Easypanel metrics:**
- CPU usage
- Memory usage
- Request logs

**Optional: Add Sentry**
```bash
SENTRY_DSN=your-sentry-dsn
```

### 4. Scale for Production

For **500+ concurrent users:**

**Upgrade VPS:**
- 4 GB RAM minimum
- 4 CPU cores recommended

**Enable caching:**
- Redis is already configured for caching
- Caching will automatically activate once Redis is available

**Optimize images:**
- Use BunnyCDN for global image delivery
- Configure in admin panel under **Product Images**

---

## Support

If you encounter issues not covered in this guide:

1. **Check Easypanel documentation**: [easypanel.io/docs](https://easypanel.io/docs)
2. **Review application logs** in the Logs tab
3. **Verify all environment variables** are set correctly
4. **Check service status** - make sure PostgreSQL and Redis are running

---

## Summary

You've successfully deployed Giorgianego on Ubuntu 22.04 with Easypanel! 🎉

**Your deployment includes:**
- ✅ Node.js 22.x application
- ✅ PostgreSQL database
- ✅ Redis (for SMS, pixel tracking, caching)
- ✅ Automatic SSL certificate
- ✅ Domain configuration
- ✅ Admin panel at `/idara`

**Key URLs:**
- Website: `https://your-domain.com`
- Admin: `https://your-domain.com/idara`
- Easypanel: `http://YOUR_VPS_IP:3000`
