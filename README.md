# Harden Apache WordPress

**Production-ready Apache httpd security templates for WordPress and Laravel sites**

Comprehensive Apache security hardening templates featuring centralized management, scanner blocking with Rick Roll redirects, defense-in-depth architecture, and separate logging per VirtualHost.

---

## 💖 Support This Project

If this project helped secure your Apache server, consider supporting its development:

[![GitHub Sponsors](https://img.shields.io/badge/❤️%20Sponsor-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/goldeneye)
[![PayPal](https://img.shields.io/badge/💵%20Donate-PayPal-blue?style=for-the-badge&logo=paypal)](https://www.paypal.com/ncp/payment/YFWBHYVM9SZQJ)

**Why support?**
- ⭐ Keeps this project actively maintained
- 🔒 Helps add new security features
- 📚 Supports documentation improvements
- 🐛 Enables faster bug fixes
- 💬 Provides priority support

### Share with Others

Help others secure their servers! Share this project:

[![Twitter](https://img.shields.io/badge/Share%20on-Twitter-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/intent/tweet?text=Check%20out%20this%20awesome%20Apache%20security%20hardening%20project!%20Centralized%20management,%20Rick%20Roll%20scanner%20blocking,%20and%207%20layers%20of%20defense!&url=https://github.com/goldeneye/HardenApacheWordpress)
[![LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/sharing/share-offsite/?url=https://github.com/goldeneye/HardenApacheWordpress)
[![Reddit](https://img.shields.io/badge/Share%20on-Reddit-FF4500?style=for-the-badge&logo=reddit)](https://www.reddit.com/submit?url=https://github.com/goldeneye/HardenApacheWordpress&title=Harden%20Apache%20WordPress%20-%20Production-ready%20security%20templates)
[![Facebook](https://img.shields.io/badge/Share%20on-Facebook-1877F2?style=for-the-badge&logo=facebook)](https://www.facebook.com/sharer/sharer.php?u=https://github.com/goldeneye/HardenApacheWordpress)

⭐ **Star this repo** if you found it helpful!

---

## Features

- ✅ **Centralized Security Management** - Update one file, protect all sites
- ✅ **Rick Roll Scanner Blocking** - Waste attackers' time and resources
- ✅ **7 Layers of Defense** - Defense-in-depth security architecture
- ✅ **Separate Logging** - Per-VirtualHost and centralized threat intelligence
- ✅ **WordPress Optimized** - Blocks xmlrpc.php, wp-config.php, malicious uploads
- ✅ **Laravel Support** - DocumentRoot and .env file protection
- ✅ **PHP-FPM Hardening** - disable_functions, open_basedir, resource limits
- ✅ **fail2ban Integration** - Behavioral analysis and IP blocking
- ✅ **Zero Functionality Impact** - All features work, no performance loss

---

## Quick Start

### 1. Install Security Rules

```bash
# Copy centralized security rules to Apache conf.d
cp conf.d/security-rules-GLOBAL.conf /etc/httpd/conf.d/

# Test configuration
apachectl configtest

# Reload Apache
systemctl reload httpd
```

### 2. Update VirtualHost

Add this line to your HTTPS VirtualHost (port 443):

```apache
# Include centralized security rules
Include conf.d/security-rules-GLOBAL.conf
```

### 3. Test Rick Roll

```bash
curl -I -A "nikto" https://yoursite.com/
# Expected: HTTP/2 301 → Rick Roll URL
```

**That's it!** Your site is now protected.

---

## What You Get

### Centralized Security Management

**The Problem:** Managing security for multiple sites is impractical when each requires individual configuration.

**The Solution:** ONE central file controls security for ALL sites via `Include` directive.

```apache
# In each VirtualHost:
Include conf.d/security-rules-GLOBAL.conf
```

**Benefit:** Update once, applies everywhere. No configuration drift.

---

### Rick Roll Attackers

**Traditional approach:** Return `403 Forbidden`

**Our approach:** `301 redirect` to Rick Roll URL

**Why?**
- Wastes attackers' time and bandwidth
- Clear signal in logs with `[RICK_ROLLED]` marker
- Psychological impact - attackers know they've been detected
- More fun than 403!

```apache
RewriteCond %{HTTP_USER_AGENT} (sqlmap|nikto|nmap|...) [NC]
RewriteRule .* https://letmegooglethat.com/?q=Rick+roll&l=1 [R=301,L]
```

---

### Defense in Depth (7 Layers)

```
Attacker
  ├─> Layer 0: Cloudflare WAF (optional)
  ├─> Layer 1: httpd.conf (global security headers)
  ├─> Layer 2: conf.d rules (scanner blocking)
  ├─> Layer 3: VirtualHost (SSL/TLS, logging)
  ├─> Layer 4: .htaccess (application-level)
  ├─> Layer 5: PHP-FPM (runtime restrictions)
  └─> Layer 6: fail2ban (behavioral analysis)
        └─> Application (WordPress/Laravel)
```

---

## What Gets Blocked

| Attack Vector | Status | How |
|--------------|--------|-----|
| Vulnerability scanners | ✅ Blocked | Rick Roll redirect |
| Bots (wget, curl) | ✅ Blocked | Rick Roll redirect |
| xmlrpc.php attacks | ✅ Blocked | Files directive |
| wp-config.php access | ✅ Blocked | Files directive |
| .env file access | ✅ Blocked | Multiple layers |
| PHP in uploads | ✅ Blocked | DirectoryMatch |
| SQL injection | ✅ Blocked | Query string filtering |
| Directory traversal | ✅ Blocked | Path filtering |
| Directory listing | ✅ Blocked | IndexOptions disabled |
| cgi-bin exploits | ✅ Blocked | Rick Roll redirect |
| Weak SSL/TLS | ✅ Blocked | TLS 1.2+ only |

---

## Templates Included

### Apache Configuration
- **httpd-security-snippets.conf** - Security headers, redirects for httpd.conf
- **security-rules-GLOBAL.conf** - Centralized scanner blocking (THE CORE)
- **php-fpm-global.conf** - PHP security at Apache level
- **autoindex-SECURE.conf** - Disable directory listings
- **userdir-SECURE.conf** - Disable UserDir

### VirtualHost Templates
- **virtualhost-wordpress.conf** - WordPress site template
- **virtualhost-laravel.conf** - Laravel application template
- **virtualhost-minimal.conf** - Minimal secure template

### Application-Level
- **htaccess-wordpress.conf** - WordPress .htaccess with security
- **htaccess-laravel.conf** - Laravel .htaccess with security

### PHP-FPM Security
- **php-fpm-pool-secure.conf** - Secure PHP-FPM pool template

---

## Installation

See **[INSTALLATION.md](docs/INSTALLATION.md)** for detailed setup instructions.

---

## Architecture

See **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** for technical architecture details.

---

## Testing

### Test Rick Roll (Scanner Blocking)
```bash
curl -I -A "nikto" https://yoursite.com/
# Expected: HTTP/2 301 → https://letmegooglethat.com/?q=Rick+roll&l=1
```

### Test Site Loads (Normal Visitors)
```bash
curl -I https://yoursite.com/
# Expected: HTTP/2 200
```

### Test File Protection
```bash
# .env file should be blocked
curl -I https://yoursite.com/.env
# Expected: 403 Forbidden or 301 Rick Roll

# wp-config.php should be blocked
curl -I https://yoursite.com/wp-config.php
# Expected: 403 Forbidden
```

---

## Logging

### Per-Site Logs
- `/var/log/virtualmin/sitename.com_error_80_log` - HTTP errors
- `/var/log/virtualmin/sitename.com_error_443_log` - HTTPS errors
- `/var/log/virtualmin/sitename.com_access_443_log` - HTTPS access

### Centralized Threat Intelligence
- `/var/log/apache2/blocked_scanners.log` - All scanner blocks across all sites
- `/var/log/apache2/blocked_bots.log` - All bot blocks across all sites

**Benefit:** One place to monitor threats across all sites.

---

## fail2ban Integration

Monitor centralized logs for repeat offenders:

```ini
[apache-scanner-block]
enabled = true
port = http,https
logpath = /var/log/apache2/blocked_scanners.log
          /var/log/apache2/blocked_bots.log
maxretry = 3
findtime = 600
bantime = 3600
```

See **[docs/FAIL2BAN.md](docs/FAIL2BAN.md)** for complete configuration.

---

## Performance

- **Log volume:** 80-95% reduction (after removing LogLevel debug)
- **Site load time:** No measurable impact
- **CPU usage:** No change
- **Memory usage:** No change
- **Scanner blocking:** Instant 301 redirect (minimal resources)

---

## WordPress-Specific Protections

- Block xmlrpc.php (prevents brute force, DDoS)
- Block wp-config.php (prevents credential theft)
- Block PHP execution in wp-content/uploads/ (prevents malware)
- SQL injection filtering
- Directory traversal blocking
- Admin panel scan blocking

---

## Laravel-Specific Protections

- DocumentRoot must point to /public subdirectory
- .env file blocked (multiple layers)
- Security rules run BEFORE Laravel routing
- PHP-FPM restrictions prevent shell access

---

## Security Guarantees

✅ No HTTP traffic (all redirects to HTTPS)
✅ No cgi-bin access (Rick Roll redirect)
✅ No directory listing (IndexOptions disabled)
✅ No UserDir access (UserDir disabled)
✅ No PHP in uploads (DirectoryMatch blocked)
✅ No .env file access (multiple layers)
✅ No wp-config.php access (Files directive)
✅ No xmlrpc.php access (Files directive)
✅ No scanner success (Rick Roll redirect)
✅ No version disclosure (headers stripped)
✅ No weak SSL/TLS (TLS 1.2+ only)

---

## What We Don't Break

✅ WordPress functionality (all features work)
✅ Laravel functionality (all features work)
✅ Imports/migrations (configurable timeouts)
✅ Large uploads (configurable limits)
✅ Plugin installations (all work)
✅ Theme customization (all work)
✅ API integrations (all work)
✅ Site performance (no impact)

---

## Requirements

- Apache 2.4+ (uses modern `Require` syntax)
- mod_rewrite enabled
- mod_headers enabled
- mod_ssl enabled (for HTTPS)
- PHP-FPM (recommended for PHP sites)

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

## Contributing

Contributions welcome! Please:
1. Test your changes on a local Apache instance
2. Follow existing patterns and style
3. Update documentation
4. Submit a pull request

---

## Support

- **Issues:** [GitHub Issues](https://github.com/goldeneye/HardenApacheWordpress/issues)
- **Documentation:** See [docs/](docs/) directory
- **Examples:** See [examples/](examples/) directory

---

## Credits

Developed for production use across 300+ WordPress and Laravel sites.

Built with defense-in-depth security principles and centralized management in mind.

---

## Disclaimer

**Test in a staging environment first!** While these templates are production-tested, every server environment is different. Always:

1. Back up your configurations
2. Test in staging
3. Monitor logs after deployment
4. Have a rollback plan

**Use at your own risk.** We're not responsible for any issues that may arise from using these templates.

---

## Quick Links

- [Installation Guide](docs/INSTALLATION.md)
- [Architecture Overview](docs/ARCHITECTURE.md)
- [fail2ban Integration](docs/FAIL2BAN.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Changelog](CHANGELOG.md)

---

## 🎉 Did This Project Save You Time and Money?

This project took hundreds of hours to develop and test across 300+ production sites. If it helped you:

### 💖 Support the Project

Your support keeps this project alive and helps add new features!

[![GitHub Sponsors](https://img.shields.io/badge/❤️%20Sponsor-GitHub%20Sponsors-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/goldeneye)
[![PayPal](https://img.shields.io/badge/💵%20Donate-PayPal-blue?style=for-the-badge&logo=paypal)](https://www.paypal.com/ncp/payment/YFWBHYVM9SZQJ)

### 🌟 Star This Repo

If you can't sponsor financially, a GitHub star means the world!

[![Star on GitHub](https://img.shields.io/github/stars/goldeneye/HardenApacheWordpress?style=social)](https://github.com/goldeneye/HardenApacheWordpress)

### 📢 Share with Your Network

Help other sysadmins discover this project:

[![Twitter](https://img.shields.io/badge/Share%20on-Twitter-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/intent/tweet?text=Just%20secured%20my%20Apache%20server%20with%20this%20amazing%20project!%20Centralized%20security%2C%20Rick%20Roll%20scanner%20blocking%2C%20and%207%20layers%20of%20defense!%20%23ApacheSecurity%20%23WordPress%20%23Laravel&url=https://github.com/goldeneye/HardenApacheWordpress)
[![LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/sharing/share-offsite/?url=https://github.com/goldeneye/HardenApacheWordpress)
[![Reddit](https://img.shields.io/badge/Share%20on-Reddit-FF4500?style=for-the-badge&logo=reddit)](https://www.reddit.com/submit?url=https://github.com/goldeneye/HardenApacheWordpress&title=Harden%20Apache%20WordPress%20-%20Production-ready%20security%20templates)

### 📝 Write a Blog Post or Tutorial

Share your experience implementing this on your infrastructure. Tag us!

### 🐛 Report Issues or Suggest Features

Help make this project better: [GitHub Issues](https://github.com/goldeneye/HardenApacheWordpress/issues)

---

**Thank you for using Harden Apache WordPress!** Your support and feedback make this project better for everyone.

---

**Ready to secure your Apache WordPress sites? Start with [INSTALLATION.md](docs/INSTALLATION.md)**
