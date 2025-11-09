# Installation Guide

Complete installation guide for hardening Apache httpd with WordPress and Laravel support.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Quick Install (5 minutes)](#quick-install)
3. [Detailed Installation](#detailed-installation)
4. [Configuration](#configuration)
5. [Testing](#testing)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required

- Apache 2.4+ (uses modern `Require` syntax)
- PHP-FPM (recommended over mod_php)
- Root/sudo access to server
- Existing WordPress or Laravel site

### Apache Modules Required

```bash
# Check enabled modules
apachectl -M

# RHEL/CentOS: Install if missing
yum install mod_ssl mod_rewrite

# Debian/Ubuntu: Enable if missing
a2enmod rewrite headers ssl proxy_fcgi
systemctl restart apache2
```

### Verify Module Status

```bash
# Should see these modules:
# - mod_rewrite
# - mod_headers
# - mod_ssl
# - mod_proxy_fcgi (for PHP-FPM)
```

---

## Quick Install (5 minutes)

For those who want to get started quickly:

### Step 1: Install Centralized Security Rules

```bash
# Download security rules
cd /tmp
git clone https://github.com/goldeneye/HardenApacheWordpress.git
cd HardenApacheWordpress

# Copy to Apache conf.d
# RHEL/CentOS:
cp conf.d/security-rules-GLOBAL.conf /etc/httpd/conf.d/

# Debian/Ubuntu:
cp conf.d/security-rules-GLOBAL.conf /etc/apache2/conf-available/
a2enconf security-rules-GLOBAL
```

### Step 2: Update VirtualHost

Edit your HTTPS VirtualHost (port 443 only):

```bash
# RHEL/CentOS:
vi /etc/httpd/sites/yoursite.conf

# Debian/Ubuntu:
vi /etc/apache2/sites-available/yoursite.conf
```

Add this line inside your `<VirtualHost *:443>` block:

```apache
# Include centralized security rules
Include conf.d/security-rules-GLOBAL.conf
```

### Step 3: Test and Reload

```bash
# Test configuration
apachectl configtest

# If OK, reload Apache
# RHEL/CentOS:
systemctl reload httpd

# Debian/Ubuntu:
systemctl reload apache2
```

### Step 4: Test Rick Roll

```bash
curl -I -A "nikto" https://yoursite.com/
# Expected: HTTP/2 301 → https://letmegooglethat.com/?q=Rick+roll&l=1
```

**Done!** Your site is now protected.

---

## Detailed Installation

For production deployments across multiple sites.

### 1. Download Templates

```bash
cd /opt
git clone https://github.com/goldeneye/HardenApacheWordpress.git
cd HardenApacheWordpress
```

### 2. Install Global Security Files

#### conf.d Directory Security

```bash
# RHEL/CentOS:
cp conf.d/*.conf /etc/httpd/conf.d/

# Debian/Ubuntu:
cp conf.d/*.conf /etc/apache2/conf-available/
cd /etc/apache2/conf-available/
a2enconf security-rules-GLOBAL
a2enconf php-fpm-global
a2enconf autoindex-SECURE
a2enconf userdir-SECURE
```

#### httpd.conf Security Snippets (Optional)

```bash
# Back up existing httpd.conf
# RHEL/CentOS:
cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.backup

# Debian/Ubuntu:
cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf.backup

# Add snippets from apache/httpd-security-snippets.conf
# Edit your httpd.conf and add desired sections
```

### 3. Configure VirtualHost

#### For WordPress Sites

```bash
# Copy template
cp virtualhost/virtualhost-wordpress.conf /tmp/yoursite.conf

# Edit template - replace placeholders:
vi /tmp/yoursite.conf

# Replace:
# {{DOMAIN}} → yoursite.com
# {{SITE_USER}} → wpuser
# {{SITE_GROUP}} → wpuser
# {{SITE_ROOT}} → /var/www/yoursite.com/public_html
# {{SSL_CERT}} → /etc/letsencrypt/live/yoursite.com/fullchain.pem
# {{SSL_KEY}} → /etc/letsencrypt/live/yoursite.com/privkey.pem
# {{PHP_FPM_SOCKET}} → /run/php-fpm/yoursite.sock

# Copy to sites directory
# RHEL/CentOS:
cp /tmp/yoursite.conf /etc/httpd/sites/yoursite.conf

# Debian/Ubuntu:
cp /tmp/yoursite.conf /etc/apache2/sites-available/yoursite.conf
a2ensite yoursite
```

#### For Laravel Sites

```bash
# Copy template
cp virtualhost/virtualhost-laravel.conf /tmp/yoursite.conf

# Edit template - replace placeholders:
vi /tmp/yoursite.conf

# Replace:
# {{DOMAIN}} → yoursite.com
# {{LARAVEL_ROOT}} → /var/www/laravel-app
# (DocumentRoot will be {{LARAVEL_ROOT}}/public)

# Copy to sites directory (same as WordPress above)
```

### 4. Configure .htaccess

#### For WordPress

```bash
# Back up existing .htaccess
cp /var/www/yoursite.com/public_html/.htaccess /var/www/yoursite.com/public_html/.htaccess.backup

# Copy template
cp htaccess/htaccess-wordpress.conf /var/www/yoursite.com/public_html/.htaccess

# Set permissions
chown wpuser:wpuser /var/www/yoursite.com/public_html/.htaccess
chmod 644 /var/www/yoursite.com/public_html/.htaccess
```

#### For Laravel

```bash
# Back up existing .htaccess
cp /var/www/laravel-app/public/.htaccess /var/www/laravel-app/public/.htaccess.backup

# Copy template
cp htaccess/htaccess-laravel.conf /var/www/laravel-app/public/.htaccess

# Set permissions
chown laraveluser:laraveluser /var/www/laravel-app/public/.htaccess
chmod 644 /var/www/laravel-app/public/.htaccess
```

### 5. Configure PHP-FPM Pool

```bash
# Copy template
cp php-fpm/php-fpm-pool-secure.conf /tmp/yoursite-pool.conf

# Edit template - replace placeholders:
vi /tmp/yoursite-pool.conf

# Replace:
# {{POOL_NAME}} → yoursite_com
# {{SITE_USER}} → wpuser
# {{SITE_GROUP}} → wpuser
# {{SOCKET_PATH}} → /run/php-fpm/yoursite.sock
# {{SITE_ROOT}} → /var/www/yoursite.com

# Copy to PHP-FPM pool directory
# RHEL/CentOS:
cp /tmp/yoursite-pool.conf /etc/php-fpm.d/yoursite.conf

# Debian/Ubuntu (adjust PHP version):
cp /tmp/yoursite-pool.conf /etc/php/8.3/fpm/pool.d/yoursite.conf
```

### 6. Create Required Directories

```bash
# Create temp and log directories for PHP-FPM
mkdir -p /var/www/yoursite.com/tmp/{sessions,uploads}
mkdir -p /var/www/yoursite.com/logs

# Set permissions
chown -R wpuser:wpuser /var/www/yoursite.com/{tmp,logs}
chmod 755 /var/www/yoursite.com/{tmp,logs}
chmod 755 /var/www/yoursite.com/tmp/{sessions,uploads}
```

### 7. Create Centralized Log Files

```bash
# Create centralized threat intelligence logs
# RHEL/CentOS:
touch /var/log/httpd/blocked_scanners.log
touch /var/log/httpd/blocked_bots.log
chmod 644 /var/log/httpd/blocked_*.log

# Debian/Ubuntu:
touch /var/log/apache2/blocked_scanners.log
touch /var/log/apache2/blocked_bots.log
chmod 644 /var/log/apache2/blocked_*.log
```

### 8. Test Configuration

```bash
# Test Apache configuration
apachectl configtest
# Expected: Syntax OK

# Test PHP-FPM configuration
php-fpm -t
# Expected: configuration file test is successful
```

### 9. Reload Services

```bash
# Reload Apache
# RHEL/CentOS:
systemctl reload httpd

# Debian/Ubuntu:
systemctl reload apache2

# Reload PHP-FPM
systemctl reload php-fpm  # RHEL/CentOS
systemctl reload php8.3-fpm  # Debian/Ubuntu (adjust version)
```

---

## Configuration

### Adjust Logging Paths

Edit `conf.d/security-rules-GLOBAL.conf` and uncomment/adjust log paths:

```apache
# RHEL/CentOS:
CustomLog /var/log/httpd/blocked_scanners.log scanner_blocked env=SCANNER_BLOCKED
CustomLog /var/log/httpd/blocked_bots.log scanner_blocked env=BOT_BLOCKED

# Debian/Ubuntu:
CustomLog /var/log/apache2/blocked_scanners.log scanner_blocked env=SCANNER_BLOCKED
CustomLog /var/log/apache2/blocked_bots.log scanner_blocked env=BOT_BLOCKED
```

### Adjust Resource Limits

Edit your PHP-FPM pool config:

```ini
# For production sites without imports:
php_admin_value[max_execution_time] = 300  # 5 minutes

# For sites with imports/migrations:
php_admin_value[max_execution_time] = 3600  # 1 hour

# For small uploads:
php_value[upload_max_filesize] = 10M

# For large uploads (media, backups):
php_value[upload_max_filesize] = 200M
```

### Adjust Blocked User Agents

Edit `conf.d/security-rules-GLOBAL.conf` to add/remove scanners:

```apache
# Add your scanner to block:
RewriteCond %{HTTP_USER_AGENT} (sqlmap|nikto|yourscanner) [NC]
```

---

## Testing

### Test Normal Site Access

```bash
curl -I https://yoursite.com/
# Expected: HTTP/2 200 OK
```

### Test Rick Roll (Scanner Blocking)

```bash
curl -I -A "nikto" https://yoursite.com/
# Expected: HTTP/2 301
# Location: https://letmegooglethat.com/?q=Rick+roll&l=1
```

### Test File Protection

```bash
# Test .env file blocked
curl -I https://yoursite.com/.env
# Expected: HTTP 403 Forbidden or 301 Rick Roll

# Test wp-config.php blocked
curl -I https://yoursite.com/wp-config.php
# Expected: HTTP 403 Forbidden
```

### Test HTTP to HTTPS Redirect

```bash
curl -I http://yoursite.com/
# Expected: HTTP/1.1 301 Moved Permanently
# Location: https://yoursite.com/
```

### Test WordPress Functionality

```bash
# Login to WordPress admin
# Upload media files
# Install plugins
# All should work normally
```

### Test Laravel Functionality

```bash
# Access Laravel routes
# Submit forms
# Upload files
# All should work normally
```

### Monitor Logs

```bash
# Watch centralized scanner blocks
tail -f /var/log/httpd/blocked_scanners.log

# Watch site-specific errors
tail -f /var/log/httpd/yoursite.com_error_443.log
```

---

## Troubleshooting

### Problem: Syntax Error on Reload

```bash
# Check configuration
apachectl configtest

# Common issues:
# - Missing Include file (check path)
# - Typo in VirtualHost config
# - Missing required module
```

**Solution:** Read error message carefully, fix syntax error.

---

### Problem: 403 Forbidden on Normal Access

```bash
# Check if .htaccess is blocking legitimate traffic
# Check User-Agent:
curl -I -A "Mozilla/5.0" https://yoursite.com/

# If this works, your scanner blocking is too aggressive
# Edit security-rules-GLOBAL.conf and adjust patterns
```

---

### Problem: Rick Roll Not Working

```bash
# Check if Include directive is present in VirtualHost
grep "Include conf.d/security-rules-GLOBAL.conf" /etc/httpd/sites/yoursite.conf

# Check if mod_rewrite is enabled
apachectl -M | grep rewrite

# Check logs for errors
tail -f /var/log/httpd/yoursite.com_error_443.log
```

---

### Problem: WordPress/Laravel Functionality Broken

```bash
# Check PHP-FPM disable_functions
# Some functions may be needed by your app

# Edit PHP-FPM pool config and remove needed function from disable_functions
# Example: Remove curl_exec if needed for API calls
php_admin_value[disable_functions] = exec,passthru,shell_exec,system,proc_open,popen

# Reload PHP-FPM
systemctl reload php-fpm
```

---

### Problem: Large Uploads Failing

```bash
# Check PHP limits in PHP-FPM pool config:
php_value[upload_max_filesize] = 200M
php_value[post_max_size] = 200M

# Also check Apache LimitRequestBody in httpd.conf
# Ensure it's not set too low

# Reload both services
systemctl reload httpd php-fpm
```

---

### Problem: Session Issues

```bash
# Check session directory exists and is writable
ls -la /var/www/yoursite.com/tmp/sessions/
# Should be owned by site user, 755 permissions

# Create if missing:
mkdir -p /var/www/yoursite.com/tmp/sessions
chown wpuser:wpuser /var/www/yoursite.com/tmp/sessions
chmod 755 /var/www/yoursite.com/tmp/sessions
```

---

### Problem: Logs Not Being Created

```bash
# Check log directory permissions
ls -la /var/log/httpd/

# Check SELinux (RHEL/CentOS):
getenforce
# If Enforcing, you may need to adjust SELinux context

# Set correct context:
chcon -t httpd_log_t /var/log/httpd/blocked_*.log

# Or disable SELinux temporarily for testing:
setenforce 0
```

---

## Next Steps

After successful installation:

1. **Monitor logs** for 24-48 hours
2. **Test all functionality** thoroughly
3. **Configure fail2ban** (see [FAIL2BAN.md](FAIL2BAN.md))
4. **Review blocked requests** in centralized logs
5. **Adjust security rules** as needed
6. **Deploy to remaining sites**

---

## Rollback

If something goes wrong:

```bash
# Restore Apache config
cp /etc/httpd/conf/httpd.conf.backup /etc/httpd/conf/httpd.conf

# Restore VirtualHost
cp /etc/httpd/sites/yoursite.conf.backup /etc/httpd/sites/yoursite.conf

# Restore .htaccess
cp /var/www/yoursite.com/public_html/.htaccess.backup /var/www/yoursite.com/public_html/.htaccess

# Remove conf.d files
rm /etc/httpd/conf.d/security-rules-GLOBAL.conf

# Reload Apache
systemctl reload httpd
```

---

## Support

- **Issues:** [GitHub Issues](https://github.com/goldeneye/HardenApacheWordpress/issues)
- **Documentation:** See [docs/](../docs/) directory
- **Examples:** See [examples/](../examples/) directory

---

**Ready to deploy to production? Make sure you've tested everything thoroughly first!**
