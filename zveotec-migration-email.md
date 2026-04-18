To: contact@zveotec.com
Cc: [your-address]
Subject: zveotec.com — VPS Migration Overview, Stack Audit & Security Recommendations

Hi,

Ahead of engaging a third party to migrate zveotec.com from Bluehost shared hosting to a new VPS, below is an overview of the current stack, a suggested migration approach, and security items we'd like addressed as part of the work. The intent is that the third party will perform the migration once we have verified core backups and a tested backup/restore add-on in place.

---

## 1. Current stack (as observed)

- CMS: WordPress 6.9.4
- Theme: Themify Ultra
- E-commerce: WooCommerce 10.7.0
- Payments: WooCommerce PayPal Payments
- Other plugins observed: Jetpack 15.7.1 (incl. Jetpack Forms)
- Web server: Apache (HTTP/2)
- Hosting: Bluehost shared (confirmed via host-header response)
- Exposed endpoints: WP REST API (/wp-json/), oEmbed
- Generator meta tags and asset ?ver= query strings currently leak component versions

---

## 2. Backup requirements (to be verified BEFORE migration)

Please confirm we have, and have successfully test-restored, the following:

a) Full file backup of the WordPress root, including:
   - wp-content/ (themes, plugins, uploads)
   - wp-config.php
   - .htaccess
b) Full MySQL database dump (utf8mb4, --single-transaction).
c) DNS zone export.
d) Email / mailbox export if email is currently hosted on Bluehost.
e) TLS: note current cert provider; a fresh Let's Encrypt cert will be issued on the VPS.
f) A documented, tested restore procedure using the chosen backup/restore add-on
   (e.g. Duplicator, All-in-One WP Migration, WPvivid, or UpdraftPlus).

A migration should not proceed until (a)–(f) are green.

---

## 3. Suggested migration approach

Recommended target stack on the new VPS:
- Ubuntu 24.04 LTS
- Nginx + PHP-FPM 8.3
- MariaDB 10.11 (or MySQL 8)
- Redis object cache (notable WooCommerce performance benefit)
- Let's Encrypt / certbot, UFW firewall, fail2ban

Migration path options, in order of preference:
1. Backup/restore add-on (simplest, lowest risk if tested).
2. Manual rsync of files + mysqldump import (cleanest, most control).

WooCommerce-specific considerations:
- Schedule a maintenance window; put the store into maintenance mode during cutover
  to avoid losing orders.
- Take a final DB dump immediately before DNS flip.
- Keep $table_prefix and site URL identical to avoid serialized-data rewrites.
  If any URL changes are required, use WP-CLI `wp search-replace`.

DNS cutover:
- Lower TTL to 300s at least 24 hours before go-live.
- Keep the old Bluehost environment read-only for several days post-cutover as fallback.

---

## 4. Security risks to address during / after migration

Version / fingerprint leakage:
- Remove WordPress and WooCommerce `generator` meta tags.
- Strip ?ver= query strings from enqueued scripts/styles.

Exposed endpoints:
- Restrict unauthenticated access to /wp-json/wp/v2/users (prevents username enumeration).
- Disable xmlrpc.php unless actively required (Jetpack can use REST instead).
- Protect /wp-login.php and /wp-admin with rate limiting, 2FA, and ideally IP allowlist.

Transport and response headers (add at Nginx level):
- Strict-Transport-Security
- Content-Security-Policy
- X-Content-Type-Options: nosniff
- Referrer-Policy
- X-Frame-Options / frame-ancestors

PHP / platform:
- Move to PHP 8.3 on the VPS (both WP 6.9 and Woo 10.7 support it).

Application hardening:
- Set `DISALLOW_FILE_EDIT` in wp-config.php.
- Enforce strong, unique admin passwords and 2FA on all admin accounts.
- Limit login attempts (Wordfence, Limit Login Attempts Reloaded, or fail2ban rules).
- Deny public access to wp-config.php, .env, xmlrpc.php, readme.html.
- Disable directory listing.

WooCommerce / PayPal:
- Keep PayPal Payments plugin patched.
- Enforce HTTPS site-wide.
- Review and lock down PayPal webhook endpoints.

Ongoing:
- Automated nightly DB dumps and weekly full-file snapshots to off-box storage
  (S3 / Backblaze B2 / equivalent).
- Periodic test restores — an untested backup is not a backup.
- Monitor plugin/theme vulnerabilities via WPScan or Patchstack.

---

## 5. Acceptance criteria for the third-party migration

Before sign-off, please verify:
- Site loads on the new VPS with valid TLS and all pages/products rendering.
- Checkout completes end-to-end against the PayPal sandbox/live flow.
- WooCommerce order history, customers, and coupons are intact.
- Media library intact (spot-check recent uploads).
- Admin logins and 2FA work.
- Scheduled tasks / WP-Cron running.
- Automated backup job is live and a test restore has been performed on the VPS.
- Old Bluehost environment kept read-only for N days as rollback.

---

Please confirm the backup/restore add-on you plan to use, the proposed VPS provider and
spec, and a target maintenance window.

Thanks,
[your name]
