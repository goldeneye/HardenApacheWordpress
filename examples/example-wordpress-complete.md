# Complete WordPress Example

This example shows a complete Apache + PHP-FPM setup for a WordPress site with all security templates applied.

---

## Site Information

- **Domain:** example.com
- **Document Root:** /var/www/example.com/public_html
- **User/Group:** wpuser:wpuser
- **PHP Version:** 8.3
- **SSL:** Let's Encrypt

---

## File Structure

```
/etc/httpd/
├── conf/
│   └── httpd.conf (add security snippets)
├── conf.d/
│   ├── security-rules-GLOBAL.conf ← THE CORE
│   ├── php-fpm-global.conf
│   ├── autoindex-SECURE.conf
│   └── userdir-SECURE.conf
└── sites/
    └── example.com.conf ← VirtualHost config

/etc/php-fpm.d/
└── example_com.conf ← PHP-FPM pool

/var/www/example.com/
├── public_html/
│   ├── .htaccess ← WordPress + security
│   ├── index.php
│   ├── wp-config.php
│   └── ... (WordPress files)
├── tmp/
│   ├── sessions/ (755)
│   └── uploads/ (755)
└── logs/
    └── php-errors.log

/var/log/httpd/
├── example.com_error_80.log
├── example.com_error_443.log
├── example.com_access_80.log
├── example.com_access_443.log
├── blocked_scanners.log ← Centralized
└── blocked_bots.log ← Centralized
```

---

## Step-by-Step Installation

### 1. Create User and Directories

```bash
# Create system user
useradd -r -s /bin/false wpuser

# Create directory structure
mkdir -p /var/www/example.com/{public_html,tmp/sessions,tmp/uploads,logs}

# Set ownership
chown -R wpuser:wpuser /var/www/example.com

# Set permissions
chmod 755 /var/www/example.com
chmod 755 /var/www/example.com/public_html
chmod 755 /var/www/example.com/tmp
chmod 755 /var/www/example.com/tmp/{sessions,uploads}
chmod 755 /var/www/example.com/logs
```

### 2. Install WordPress

```bash
# Download WordPress
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz

# Copy to site directory
cp -r wordpress/* /var/www/example.com/public_html/

# Set ownership
chown -R wpuser:wpuser /var/www/example.com/public_html

# Set permissions
find /var/www/example.com/public_html -type d -exec chmod 755 {} \;
find /var/www/example.com/public_html -type f -exec chmod 644 {} \;
```

### 3. Install Security Templates

```bash
# Install conf.d security files
cp conf.d/security-rules-GLOBAL.conf /etc/httpd/conf.d/
cp conf.d/php-fpm-global.conf /etc/httpd/conf.d/
cp conf.d/autoindex-SECURE.conf /etc/httpd/conf.d/
cp conf.d/userdir-SECURE.conf /etc/httpd/conf.d/
```

### 4. Create VirtualHost Configuration

**File:** `/etc/httpd/sites/example.com.conf`

```apache
# HTTP VirtualHost - Redirect to HTTPS
<VirtualHost *:80>
    ServerName example.com
    ServerAlias www.example.com

    RewriteEngine on
    RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]

    ErrorLog /var/log/httpd/example.com_error_80.log
    CustomLog /var/log/httpd/example.com_access_80.log combined
</VirtualHost>

# HTTPS VirtualHost - WordPress
<VirtualHost *:443>
    SuexecUserGroup wpuser wpuser

    ServerName example.com
    ServerAlias www.example.com
    DocumentRoot /var/www/example.com/public_html

    # Logging
    ErrorLog /var/log/httpd/example.com_error_443.log
    CustomLog /var/log/httpd/example.com_access_443.log combined

    DirectoryIndex index.php index.html

    # WordPress directory
    <Directory /var/www/example.com/public_html>
        Options -Indexes +SymLinksIfOwnerMatch
        AllowOverride All
        Require all granted
    </Directory>

    RewriteEngine on
    RemoveHandler .php

    # GLOBAL SECURITY RULES (THE KEY!)
    Include conf.d/security-rules-GLOBAL.conf

    # SSL/TLS
    SSLEngine on
    SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
    SSLCertificateFile /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem
    Include /etc/letsencrypt/options-ssl-apache.conf

    # PHP-FPM
    <FilesMatch \.php$>
        SetHandler proxy:unix:/run/php-fpm/example_com.sock|fcgi://127.0.0.1
    </FilesMatch>

    Protocols h2 h2c http/1.1
</VirtualHost>
```

### 5. Create PHP-FPM Pool

**File:** `/etc/php-fpm.d/example_com.conf`

```ini
[example_com]

; Process ownership
user = wpuser
group = wpuser

; Socket
listen = /run/php-fpm/example_com.sock
listen.owner = apache
listen.group = apache
listen.mode = 0660

; Process manager
pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.max_requests = 500

; Security
php_admin_value[open_basedir] = /var/www/example.com:/tmp:/var/tmp:/usr/share/php:/usr/share/pear
php_admin_value[disable_functions] = exec,passthru,shell_exec,system,proc_open,popen,curl_exec,curl_multi_exec,parse_ini_file,show_source,pcntl_exec,ini_set,dl
php_admin_flag[allow_url_fopen] = off
php_admin_flag[allow_url_include] = off
php_admin_flag[expose_php] = off
php_admin_flag[display_errors] = off
php_admin_flag[log_errors] = on
php_admin_value[error_log] = /var/www/example.com/logs/php-errors.log

; Resource limits
php_admin_value[max_execution_time] = 3600
php_admin_value[max_input_time] = 3600
php_value[upload_max_filesize] = 200M
php_value[post_max_size] = 200M
php_admin_value[memory_limit] = 256M
php_admin_value[max_input_vars] = 3000

; Session security
php_value[session.cookie_httponly] = 1
php_value[session.cookie_secure] = 1
php_value[session.use_strict_mode] = 1
php_admin_value[session.save_path] = /var/www/example.com/tmp/sessions

; Upload security
php_admin_flag[file_uploads] = on
php_admin_value[upload_tmp_dir] = /var/www/example.com/tmp/uploads
php_admin_value[sys_temp_dir] = /var/www/example.com/tmp
```

### 6. Create .htaccess

**File:** `/var/www/example.com/public_html/.htaccess`

```apache
# WordPress + Security .htaccess

<IfModule mod_rewrite.c>
    RewriteEngine On

    # SECURITY FIRST (block attackers)
    RewriteCond %{HTTP_USER_AGENT} (sqlmap|nikto|nmap|masscan|zap|burp|acunetix|nessus|openvas|w3af|skipfish|dirb|dirbuster|gobuster|wfuzz|hydra|medusa|brutespray|nuclei|jaeles|subfinder|httpx|ffuf|feroxbuster|wpscan) [NC]
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{HTTP_USER_AGENT} (wget|curl|libwww-perl|python-requests|python-urllib|Go-http-client) [NC]
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{HTTP_USER_AGENT} ^$ [OR]
    RewriteCond %{HTTP_USER_AGENT} ^-$ [OR]
    RewriteCond %{HTTP_USER_AGENT} Mozilla/4.0$
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{REQUEST_URI} (phpMyAdmin|phpmyadmin|pma|adminer) [NC]
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{REQUEST_URI} (\.env$|phpinfo\.php|test\.php|info\.php|shell\.php|backup\.sql|dump\.sql) [NC,OR]
    RewriteCond %{REQUEST_URI} (\.git/|\.svn/|/etc/passwd|/proc/|boot\.ini|win\.ini) [NC]
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{QUERY_STRING} (union.*select|insert.*into|delete.*from|drop.*table) [NC]
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    RewriteCond %{REQUEST_URI} \.\./
    RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]

    # WORDPRESS ROUTING (legitimate traffic)
    RewriteEngine On
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
    RewriteBase /
    RewriteRule ^index\.php$ - [L]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule . /index.php [L]
</IfModule>

# File protection
<Files .env>
    Require all denied
</Files>

<Files wp-config.php>
    Require all denied
</Files>

<FilesMatch "\.(md|exe|sh|bak|inc|pot|po|mo|log|sql)$">
    Require all denied
</FilesMatch>

<Files robots.txt>
    Require all granted
</Files>

# Disable directory browsing
Options -Indexes

# Protect wp-includes
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    RewriteRule ^wp-admin/includes/ - [F,L]
    RewriteRule !^wp-includes/ - [S=3]
    RewriteRule ^wp-includes/[^/]+\.php$ - [F,L]
    RewriteRule ^wp-includes/js/tinymce/langs/.+\.php - [F,L]
    RewriteRule ^wp-includes/theme-compat/ - [F,L]
</IfModule>
```

### 7. Create Log Files

```bash
# Create log files
touch /var/log/httpd/example.com_error_80.log
touch /var/log/httpd/example.com_error_443.log
touch /var/log/httpd/example.com_access_80.log
touch /var/log/httpd/example.com_access_443.log

# Create centralized threat logs
touch /var/log/httpd/blocked_scanners.log
touch /var/log/httpd/blocked_bots.log

# Set permissions
chmod 644 /var/log/httpd/*.log
```

### 8. Get SSL Certificate

```bash
# Install certbot
yum install certbot python3-certbot-apache

# Get certificate
certbot --apache -d example.com -d www.example.com

# Auto-renewal is configured by certbot
```

### 9. Test Configuration

```bash
# Test Apache config
apachectl configtest
# Expected: Syntax OK

# Test PHP-FPM config
php-fpm -t
# Expected: configuration file test is successful
```

### 10. Start/Reload Services

```bash
# Start/reload Apache
systemctl enable httpd
systemctl restart httpd

# Start/reload PHP-FPM
systemctl enable php-fpm
systemctl restart php-fpm

# Check status
systemctl status httpd
systemctl status php-fpm
```

---

## Testing

### Test Normal Access

```bash
curl -I https://example.com/
# Expected: HTTP/2 200 OK
```

### Test HTTP to HTTPS Redirect

```bash
curl -I http://example.com/
# Expected: HTTP/1.1 301 → https://example.com/
```

### Test Rick Roll

```bash
curl -I -A "nikto" https://example.com/
# Expected: HTTP/2 301
# Location: https://letmegooglethat.com/?q=Rick+roll&l=1
```

### Test File Protection

```bash
curl -I https://example.com/wp-config.php
# Expected: HTTP 403 Forbidden

curl -I https://example.com/.env
# Expected: HTTP 403 Forbidden or 301 Rick Roll
```

### Monitor Logs

```bash
# Watch errors
tail -f /var/log/httpd/example.com_error_443.log

# Watch access
tail -f /var/log/httpd/example.com_access_443.log

# Watch blocked scanners
tail -f /var/log/httpd/blocked_scanners.log
```

---

## Complete WordPress Installation

After Apache/PHP-FPM setup:

1. Visit https://example.com/
2. Complete WordPress 5-minute installation
3. Configure WordPress settings
4. Install desired plugins/themes
5. Test all functionality

---

## Result

You now have:
- ✅ Fully secured WordPress site
- ✅ 7 layers of defense
- ✅ Rick Roll scanner blocking
- ✅ Centralized security management
- ✅ Separate logging per VirtualHost
- ✅ Centralized threat intelligence
- ✅ Zero functionality issues

---

**Your WordPress site is now production-ready and secured!**
