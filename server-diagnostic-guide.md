# Server Diagnostic & Recovery Guide

## Issue Summary
Both servers (production and staging) are showing "We're having trouble finding that site" error, indicating either DNS resolution failure or servers being completely unreachable.

## Server Details
| Environment | IP Address     | SSH Command |
|-------------|----------------|-------------|
| Production  | 143.198.29.43  | `ssh -i ~/.ssh/endlesstravel_staging root@143.198.29.43` |
| Staging     | 64.225.59.30   | `ssh -i ~/.ssh/endlesstravel_staging root@64.225.59.30`  |

| Domain                        | Expected IP    |
|-------------------------------|----------------|
| endlesstravelplans.com        | 143.198.29.43  |
| test.endlesstravelplans.com   | 64.225.59.30   |

---

## Step 1: DNS Verification

Run these commands from your local machine:

```bash
# Check DNS resolution for production
nslookup endlesstravelplans.com
dig endlesstravelplans.com +short

# Check DNS resolution for staging
nslookup test.endlesstravelplans.com
dig test.endlesstravelplans.com +short
```

**Expected Results:**
- `endlesstravelplans.com` → `143.198.29.43`
- `test.endlesstravelplans.com` → `64.225.59.30`

**If DNS is wrong:** Go to your DNS provider (DigitalOcean, Cloudflare, Namecheap, etc.) and verify/update A records.

---

## Step 2: Server Connectivity Test

```bash
# Test if servers are reachable
ping -c 4 143.198.29.43
ping -c 4 64.225.59.30

# Test specific ports
nc -zv 143.198.29.43 22    # SSH
nc -zv 143.198.29.43 80    # HTTP
nc -zv 143.198.29.43 443   # HTTPS

nc -zv 64.225.59.30 22
nc -zv 64.225.59.30 80
nc -zv 64.225.59.30 443
```

**Possible outcomes:**
- **No ping response**: Server is down or has firewall blocking ICMP
- **SSH works but HTTP/HTTPS doesn't**: Web server is down
- **Nothing works**: Server is offline or suspended

---

## Step 3: SSH Into Servers

Try SSHing into each server:

```bash
# Production
ssh -i ~/.ssh/endlesstravel_staging root@143.198.29.43

# Staging
ssh -i ~/.ssh/endlesstravel_staging root@64.225.59.30
```

**If SSH fails:**
- Check DigitalOcean console - server may be suspended (billing), crashed, or powered off
- Try accessing via DigitalOcean web console

---

## Step 4: Once Logged In - System Health Check

```bash
# Check system uptime and load
uptime
free -h
df -h

# Check if web server is running
systemctl status nginx
# OR
systemctl status apache2

# Check if any critical services crashed
journalctl -xe --no-pager | tail -100

# Check recent system logs
tail -100 /var/log/syslog
```

---

## Step 5: Web Server Diagnostics

### For Nginx:
```bash
# Check status
systemctl status nginx

# Test configuration
nginx -t

# Check error logs
tail -100 /var/log/nginx/error.log
tail -100 /var/log/nginx/access.log

# Restart if needed
systemctl restart nginx
```

### For Apache:
```bash
# Check status
systemctl status apache2

# Test configuration
apache2ctl configtest

# Check error logs
tail -100 /var/log/apache2/error.log

# Restart if needed
systemctl restart apache2
```

---

## Step 6: SSL Certificate Check

```bash
# Check SSL certificate expiry
echo | openssl s_client -servername endlesstravelplans.com -connect localhost:443 2>/dev/null | openssl x509 -noout -dates

# If using Let's Encrypt
certbot certificates

# Renew if expired
certbot renew --dry-run
certbot renew
```

---

## Step 7: Firewall Check

```bash
# Check UFW status
ufw status verbose

# Ensure HTTP/HTTPS are allowed
ufw allow 80/tcp
ufw allow 443/tcp

# Check iptables
iptables -L -n
```

---

## Step 8: Application Health Check

If you're running a Node.js/Python/Ruby app:

```bash
# Check running processes
ps aux | grep -E "(node|python|ruby|pm2|gunicorn|unicorn)"

# Check PM2 status (if using Node.js)
pm2 status
pm2 logs

# Check Docker containers (if using Docker)
docker ps -a
docker logs <container_name>

# Check systemd service (if app runs as service)
systemctl status your-app-name
journalctl -u your-app-name -n 100
```

---

## Common Issues & Fixes

### Issue 1: Server Suspended (DigitalOcean)
- Log into DigitalOcean dashboard
- Check for billing issues or abuse notifications
- Power on the droplet if it's off

### Issue 2: Nginx/Apache Crashed
```bash
systemctl start nginx  # or apache2
systemctl enable nginx # ensure auto-start on boot
```

### Issue 3: SSL Certificate Expired
```bash
certbot renew
systemctl reload nginx
```

### Issue 4: Disk Full
```bash
df -h
# Find large files
du -sh /* | sort -hr | head -20
# Clean up
apt clean
journalctl --vacuum-time=7d
```

### Issue 5: Memory Exhausted / OOM Killer
```bash
# Check for OOM kills
dmesg | grep -i "out of memory"
journalctl | grep -i "oom"

# Restart crashed services
systemctl restart nginx
pm2 restart all
```

### Issue 6: DNS Records Missing/Wrong
- Log into your DNS provider
- Verify A records point to correct IPs
- DNS propagation can take up to 48 hours

---

## Quick Recovery Commands

Run these in order on each server:

```bash
# 1. Restart web server
systemctl restart nginx  # or apache2

# 2. If using PM2 for Node.js
pm2 restart all

# 3. Check if services came back up
systemctl status nginx
curl -I http://localhost

# 4. If still failing, check logs
tail -50 /var/log/nginx/error.log
```

---

## DigitalOcean Console Access

If SSH is completely failing:

1. Go to https://cloud.digitalocean.com
2. Navigate to Droplets
3. Select your droplet (143.198.29.43 or 64.225.59.30)
4. Click "Console" for web-based terminal access
5. Login with root credentials

---

## Contact

If servers are suspended due to billing/policy:
- DigitalOcean Support: https://cloud.digitalocean.com/support
