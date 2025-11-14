# VPS Deployment Guide

Complete guide for deploying Giorgianego to any Ubuntu/Debian VPS with a single automated script.

---

## 📋 Choose Your Deployment Method

**Using CloudPanel?** → See **[CLOUDPANEL_DEPLOYMENT.md](./CLOUDPANEL_DEPLOYMENT.md)** for a CloudPanel-optimized guide with UI-based setup.

**Standard VPS (Ubuntu/Debian)?** → Continue reading below for automated script installation.

---

## Quick Start (5 Minutes)

```bash
# 1. Upload code to VPS
scp -r ./* root@your-vps:/var/www/giorgianego
# OR clone from git
git clone https://your-repo.git /var/www/giorgianego

# 2. SSH into server
ssh root@your-vps
cd /var/www/giorgianego

# 3. Configure environment
cp .env.example .env
nano .env  # Fill in required values (install script will generate DB/Redis credentials)

# 4. Run automated installation
bash scripts/install.sh

# 5. Update .env with generated credentials (shown by install script)
nano .env

# 6. Test application
NODE_ENV=production npm start
# Press Ctrl+C after verifying it works

# 7. Set up PM2 daemon
bash scripts/pm2.sh

# 8. Done! Application is running at http://your-server-ip:5000
```

## System Requirements

- **OS**: Ubuntu 20.04/22.04 or Debian 11/12
- **RAM**: 1GB minimum (2GB+ recommended)
- **CPU**: 1 vCPU minimum
- **Storage**: 10GB minimum
- **Node.js**: 22.x (auto-installed)
- **PostgreSQL**: 14+ (auto-installed)
- **Redis**: 6+ (auto-installed)

## What the Installation Script Does

The `scripts/install.sh` script automatically:

1. ✅ Installs Node.js 22.x from NodeSource
2. ✅ Installs and configures PostgreSQL
3. ✅ Installs and secures Redis with password
4. ✅ Creates database and user with strong passwords
5. ✅ Installs application dependencies
6. ✅ Builds the production bundle
7. ✅ Pushes database schema
8. ✅ Outputs credentials you need for .env

**Important**: Save the credentials output by the script - you'll need them for your `.env` file!

## Environment Configuration

After running `install.sh`, update `.env` with the generated credentials:

```bash
nano .env
```

**Required variables:**
```env
NODE_ENV=production
PORT=5000
DATABASE_URL=postgresql://giorgianego_user:PASSWORD_FROM_SCRIPT@localhost:5432/giorgianego
REDIS_URL=redis://:PASSWORD_FROM_SCRIPT@127.0.0.1:6379
SESSION_SECRET=your_random_32_char_string  # Generate: openssl rand -base64 32
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_secure_password
```

## Testing Before Going Live

```bash
# Start in production mode
NODE_ENV=production npm start

# In another terminal, test endpoints
curl http://localhost:5000/healthz
# Should return: {"ok":true,"timestamp":"...","env":"production"}

curl http://localhost:5000
# Should return HTML homepage

# Stop with Ctrl+C
```

## Running with PM2 (Production)

PM2 keeps your app running 24/7, restarts on crashes, and starts on boot.

```bash
# Set up PM2
bash scripts/pm2.sh

# Useful commands
pm2 list                 # List processes
pm2 logs giorgianego     # View logs
pm2 restart giorgianego  # Restart
pm2 stop giorgianego     # Stop
pm2 monit                # Monitor resources
```

## Reverse Proxy Setup

Your app runs on port 5000. To serve on port 80/443 with HTTPS:

### Option A: Nginx + Let's Encrypt

```bash
sudo apt install -y nginx certbot python3-certbot-nginx

# Create Nginx config
sudo nano /etc/nginx/sites-available/giorgianego
```

```nginx
server {
    listen 80;
    server_name your-domain.com www.your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/giorgianego /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

# Get HTTPS certificate
sudo certbot --nginx -d your-domain.com
```

### Option B: Caddy (Automatic HTTPS)

```bash
# Install Caddy
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy

# Configure Caddy
sudo nano /etc/caddy/Caddyfile
```

```
your-domain.com {
    reverse_proxy localhost:5000
}
```

```bash
sudo systemctl restart caddy
```

## Firewall Configuration

```bash
sudo ufw allow 22/tcp   # SSH
sudo ufw allow 80/tcp   # HTTP
sudo ufw allow 443/tcp  # HTTPS
sudo ufw enable
```

## Updating the Application

```bash
cd /var/www/giorgianego

# Pull latest code
git pull

# Install dependencies
npm ci

# Build
npm run build

# Push schema changes
npm run db:push

# Restart
pm2 restart giorgianego
```

## Database Backups

### Manual Backup

```bash
pg_dump giorgianego > backup_$(date +%Y%m%d).sql
```

### Automated Daily Backups

```bash
# Create backup script
sudo nano /usr/local/bin/backup-giorgianego.sh
```

```bash
#!/bin/bash
BACKUP_DIR="/var/backups/giorgianego"
mkdir -p $BACKUP_DIR
pg_dump giorgianego | gzip > $BACKUP_DIR/backup_$(date +%Y%m%d_%H%M%S).sql.gz
find $BACKUP_DIR -name "backup_*.sql.gz" -mtime +7 -delete
```

```bash
chmod +x /usr/local/bin/backup-giorgianego.sh

# Add to crontab (daily at 2 AM)
(crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/backup-giorgianego.sh") | crontab -
```

## Troubleshooting

### Check Application Status

```bash
# PM2 status
pm2 list
pm2 logs giorgianego

# Health check
curl http://localhost:5000/healthz

# Check what's using port 5000
sudo lsof -i :5000
```

### Database Issues

```bash
# Test database connection
psql $DATABASE_URL

# Check PostgreSQL status
sudo systemctl status postgresql

# View PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-*-main.log
```

### Redis Issues

```bash
# Test Redis connection
redis-cli -u $REDIS_URL ping
# Should return: PONG

# Check Redis status
sudo systemctl status redis-server
```

### Application Won't Start

Common causes and fixes:

1. **Missing environment variables**
   ```bash
   cat .env  # Verify all required vars are set
   ```

2. **Build not complete**
   ```bash
   npm run build
   ```

3. **Database schema not pushed**
   ```bash
   npm run db:push
   ```

4. **Port already in use**
   ```bash
   sudo lsof -i :5000
   # Kill process if needed: sudo kill -9 <PID>
   ```

## Performance Optimization

### PM2 Cluster Mode

Use multiple CPU cores:

```bash
pm2 delete giorgianego
pm2 start npm --name giorgianego -i max -- run start:prod
pm2 save
```

### PostgreSQL Tuning

```bash
sudo nano /etc/postgresql/*/main/postgresql.conf

# Adjust based on your RAM:
shared_buffers = 256MB       # 25% of RAM
effective_cache_size = 1GB   # 50-75% of RAM
work_mem = 16MB

sudo systemctl restart postgresql
```

### Redis Persistence

```bash
sudo nano /etc/redis/redis.conf

# Enable snapshotting:
save 900 1
save 300 10
save 60 10000

sudo systemctl restart redis-server
```

## Monitoring

### PM2 Monitoring

```bash
pm2 monit             # Real-time monitoring
pm2 logs giorgianego  # View logs
htop                  # System resources
```

### Application Logs

```bash
# PM2 logs
pm2 logs giorgianego --lines 100

# Nginx logs (if using Nginx)
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

## Security Checklist

- [ ] Strong passwords for PostgreSQL, Redis, and Admin
- [ ] HTTPS enabled via Let's Encrypt
- [ ] Firewall configured (UFW)
- [ ] Redis password authentication enabled
- [ ] PostgreSQL listening only on localhost
- [ ] Regular security updates: `sudo apt update && sudo apt upgrade`
- [ ] Session secret is random and secure
- [ ] Database backups configured

## CloudPanel / Similar Control Panels

**If using CloudPanel:** Follow the dedicated **[CloudPanel Deployment Guide](./CLOUDPANEL_DEPLOYMENT.md)** which provides:
- Step-by-step UI-based setup
- Database creation via CloudPanel interface
- Automatic Nginx reverse proxy configuration
- SSL certificate automation
- Redis installation (REQUIRED for SMS/pixel tracking)
- CloudPanel-specific troubleshooting

**For cPanel or similar control panels:**
1. Use their built-in Node.js app manager
2. Point it to your app directory
3. Set environment variables in their interface
4. Use their reverse proxy configuration
5. Skip manual Nginx/PM2 setup

## Replit Deployment (Alternative)

This app also runs on Replit with one-click deployment:

1. Import to Replit
2. Add secrets in Replit Secrets tab
3. Click "Publish" button
4. Choose Autoscale or Reserved VM
5. Done - Replit handles all infrastructure

## Need Help?

1. Check `/healthz` endpoint first
2. Review PM2 logs: `pm2 logs giorgianego`
3. Verify `.env` configuration
4. Check this troubleshooting section
5. Review GitHub issues/discussions

## License

MIT
