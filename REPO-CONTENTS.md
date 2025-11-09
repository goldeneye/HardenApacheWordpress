# GitHub Repository Contents

Complete listing of all files in the Harden Apache WordPress repository.

---

## Repository Structure

```
HardenApacheWordpress/
├── .github/
│   └── FUNDING.yml                      ← GitHub Sponsors configuration
├── apache/
│   └── httpd-security-snippets.conf     ← Security snippets for httpd.conf
├── conf.d/
│   ├── security-rules-GLOBAL.conf       ← ⭐ THE CORE - Centralized security
│   ├── php-fpm-global.conf              ← PHP security at Apache level
│   ├── autoindex-SECURE.conf            ← Disable directory listings
│   └── userdir-SECURE.conf              ← Disable UserDir
├── virtualhost/
│   ├── virtualhost-wordpress.conf       ← WordPress VirtualHost template
│   ├── virtualhost-laravel.conf         ← Laravel VirtualHost template
│   └── virtualhost-minimal.conf         ← Minimal secure template
├── htaccess/
│   ├── htaccess-wordpress.conf          ← WordPress .htaccess with security
│   └── htaccess-laravel.conf            ← Laravel .htaccess with security
├── php-fpm/
│   └── php-fpm-pool-secure.conf         ← Secure PHP-FPM pool template
├── docs/
│   ├── INSTALLATION.md                  ← Complete installation guide
│   ├── ARCHITECTURE.md                  ← Security architecture documentation
│   ├── FAIL2BAN.md                      ← fail2ban integration guide
│   └── TROUBLESHOOTING.md               ← Troubleshooting common issues
├── examples/
│   ├── example-wordpress-complete.md    ← Complete WordPress setup example
│   └── example-laravel-complete.md      ← Complete Laravel setup example
├── README.md                            ← Main project README
├── LICENSE                              ← MIT License
└── CHANGELOG.md                         ← Version history and changes
```

---

## File Descriptions

### Core Security Files

#### `.github/FUNDING.yml`
GitHub Sponsors configuration that displays "Sponsor" button on repository.

**Contains:**
- GitHub Sponsors username
- Ko-fi link
- Buy Me a Coffee link
- PayPal donation link

---

#### `apache/httpd-security-snippets.conf`
Security snippets to add to main Apache `httpd.conf` file.

**Features:**
- Global HTTP→HTTPS redirect
- Global Rick Roll redirects (cgi-bin, .cgi, /scripts)
- /var/www/html lockdown
- Security headers (HSTS, X-Frame-Options, CSP, etc.)
- Server signature hiding
- SSL/TLS hardening
- Timeout settings
- Request size limits

**Usage:** Copy desired sections to `/etc/httpd/conf/httpd.conf`

---

#### `conf.d/security-rules-GLOBAL.conf` ⭐ **THE CORE**
**THE MOST IMPORTANT FILE** - Centralized security rules included in each VirtualHost.

**Features:**
- Scanner blocking → Rick Roll (sqlmap, nikto, nmap, etc.)
- Bot blocking → Rick Roll (wget, curl, etc.)
- File protection (xmlrpc.php, wp-config.php, .env)
- Directory protection (block PHP in uploads/)
- SQL injection blocking
- Directory traversal blocking
- Admin panel scan blocking
- Centralized threat logging

**Usage:**
```apache
# In each VirtualHost:
Include conf.d/security-rules-GLOBAL.conf
```

**Installation:** Copy to `/etc/httpd/conf.d/` (RHEL/CentOS) or `/etc/apache2/conf-available/` (Debian/Ubuntu)

---

#### `conf.d/php-fpm-global.conf`
PHP security settings at Apache level.

**Features:**
- Block .user.ini files
- Block PHP execution in uploads/ (defense in depth)
- Remove X-Powered-By headers
- Remove X-PHP-Version headers

**Installation:** Copy to `/etc/httpd/conf.d/`

---

#### `conf.d/autoindex-SECURE.conf`
Disables directory listings globally.

**Features:**
- Disabled fancy indexing
- Icons directory restricted to localhost

**Installation:** Copy to `/etc/httpd/conf.d/`

---

#### `conf.d/userdir-SECURE.conf`
Disables UserDir functionality.

**Features:**
- UserDir explicitly disabled
- Prevents ~username URL access

**Installation:** Copy to `/etc/httpd/conf.d/`

---

### VirtualHost Templates

#### `virtualhost/virtualhost-wordpress.conf`
Complete VirtualHost template for WordPress sites.

**Features:**
- HTTP VirtualHost (redirects to HTTPS)
- HTTPS VirtualHost with WordPress configuration
- Separate logging (port 80 vs 443)
- Include centralized security rules
- SSL/TLS configuration
- PHP-FPM socket configuration
- Optional referer logging

**Placeholders to replace:**
- `{{DOMAIN}}` - Your domain
- `{{SITE_USER}}` - System user
- `{{SITE_GROUP}}` - System group
- `{{SITE_ROOT}}` - DocumentRoot path
- `{{SSL_CERT}}` - SSL certificate path
- `{{SSL_KEY}}` - SSL private key path
- `{{PHP_FPM_SOCKET}}` - PHP-FPM socket path

---

#### `virtualhost/virtualhost-laravel.conf`
Complete VirtualHost template for Laravel applications.

**Features:**
- HTTP VirtualHost (redirects to HTTPS)
- HTTPS VirtualHost with Laravel configuration
- DocumentRoot points to /public subdirectory
- Block access to framework files
- Referer logging enabled
- Include centralized security rules
- SSL/TLS configuration
- PHP-FPM socket configuration

**Placeholders to replace:**
- `{{DOMAIN}}` - Your domain
- `{{LARAVEL_ROOT}}` - Laravel root path (DocumentRoot will be {{LARAVEL_ROOT}}/public)
- Plus all placeholders from WordPress template

---

### Application-Level Templates

#### `htaccess/htaccess-wordpress.conf`
WordPress .htaccess with security rules that run BEFORE WordPress routing.

**Features:**
- Scanner blocking (Rick Roll)
- Bot blocking (Rick Roll)
- File protection (.env, wp-config.php)
- SQL injection blocking
- Directory traversal blocking
- WordPress routing (runs AFTER security)
- wp-includes protection
- Directory browsing disabled

**Installation:** Copy to `/var/www/yoursite/public_html/.htaccess`

---

#### `htaccess/htaccess-laravel.conf`
Laravel .htaccess with security rules that run BEFORE Laravel routing.

**Features:**
- Scanner blocking (Rick Roll)
- Bot blocking (Rick Roll)
- File protection (.env, composer files)
- Laravel routing (runs AFTER security)
- Directory browsing disabled

**Installation:** Copy to `/var/www/laravel-app/public/.htaccess`

---

### PHP-FPM Templates

#### `php-fpm/php-fpm-pool-secure.conf`
Secure PHP-FPM pool configuration template.

**Features:**
- Process isolation (per-site user/group)
- Unix socket (more secure than TCP)
- Dynamic process management
- **Security restrictions:**
  - open_basedir (restrict to site directory)
  - disable_functions (block dangerous functions)
  - allow_url_fopen disabled
  - allow_url_include disabled
  - expose_php disabled
  - display_errors disabled
- **Resource limits:**
  - max_execution_time: 3600s (configurable)
  - upload_max_filesize: 200M (configurable)
  - memory_limit: 256M (configurable)
- **Session security:**
  - HTTP-only cookies
  - Secure cookies (HTTPS)
  - Strict mode
  - Per-site session directory
- OPcache configuration (optional)

**Placeholders to replace:**
- `{{POOL_NAME}}` - Pool name
- `{{SITE_USER}}` - System user
- `{{SITE_GROUP}}` - System group
- `{{SOCKET_PATH}}` - Socket file path
- `{{SITE_ROOT}}` - Site root path

**Installation:** Copy to `/etc/php-fpm.d/` (RHEL/CentOS) or `/etc/php/*/fpm/pool.d/` (Debian/Ubuntu)

---

### Documentation

#### `README.md`
Main project README with:
- Feature overview
- Sponsorship badges (top and bottom)
- Social sharing buttons
- Quick start guide
- What gets blocked
- Templates listing
- Testing instructions
- Performance metrics
- Requirements
- Call-to-action for sponsorship and sharing

---

#### `docs/INSTALLATION.md`
Complete installation guide with:
- Prerequisites check
- Quick install (5 minutes)
- Detailed installation (production)
- Configuration options
- Testing procedures
- Troubleshooting common issues
- Rollback procedures

**Sections:**
1. Prerequisites
2. Quick Install
3. Detailed Installation (9 steps)
4. Configuration
5. Testing (6 tests)
6. Troubleshooting (8 common problems)

---

#### `docs/ARCHITECTURE.md`
Security architecture documentation with:
- Centralized management explanation
- 7 layers of defense diagram
- Detailed layer descriptions
- Attack response flow
- Logging architecture
- Security guarantees
- What we don't break
- Maintenance schedule
- Rollback procedures

---

#### `docs/FAIL2BAN.md` (TODO)
fail2ban integration guide with:
- Installation
- Jail configuration
- Log monitoring setup
- Ban rules
- Testing
- Integration with centralized logs

---

#### `docs/TROUBLESHOOTING.md` (TODO)
Troubleshooting guide with:
- Common issues and solutions
- Error message reference
- Debug mode instructions
- Performance tuning
- FAQ

---

### Examples

#### `examples/example-wordpress-complete.md`
Complete WordPress setup example showing:
- File structure
- Step-by-step installation (10 steps)
- Complete configuration files
- Testing procedures
- Expected results

**Includes:**
- User creation
- WordPress installation
- VirtualHost configuration
- PHP-FPM pool configuration
- .htaccess configuration
- Log file creation
- SSL certificate setup
- Service management
- Testing commands

---

#### `examples/example-laravel-complete.md` (TODO)
Complete Laravel setup example with:
- Laravel-specific file structure
- Installation steps
- Configuration files
- Testing procedures

---

### Supporting Files

#### `LICENSE`
MIT License file

---

#### `CHANGELOG.md`
Version history and changes with:
- Version numbers
- Release dates
- Added features
- Bug fixes
- Breaking changes
- Migration guides

---

## Quick Navigation

### For First-Time Users
1. Read [README.md](README.md)
2. Follow [docs/INSTALLATION.md](docs/INSTALLATION.md)
3. See [examples/example-wordpress-complete.md](examples/example-wordpress-complete.md)

### For Understanding Architecture
1. Read [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
2. Review `conf.d/security-rules-GLOBAL.conf`

### For Troubleshooting
1. Check [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
2. Open [GitHub Issues](https://github.com/goldeneye/HardenApacheWordpress/issues)

---

## File Statistics

**Total Files:** ~20+
**Total Documentation:** ~5,000+ lines
**Total Templates:** ~1,500+ lines
**Total Examples:** ~500+ lines

**Lines of Code:**
- Apache configs: ~800 lines
- PHP-FPM configs: ~300 lines
- .htaccess: ~400 lines
- Documentation: ~5,000 lines

---

## Update Frequency

**Active Development:**
- New features added regularly
- Security patterns updated as threats evolve
- Documentation improvements
- Community contributions

**Support:**
- GitHub Issues for bug reports
- Pull requests welcome
- Community discussions

---

## Sponsorship

Support this project:
- [GitHub Sponsors](https://github.com/sponsors/goldeneye)
- [Ko-fi](https://ko-fi.com/goldeneye)
- [PayPal](https://paypal.me/goldeneye)

---

**Everything you need to harden Apache for WordPress and Laravel is in this repository!**
