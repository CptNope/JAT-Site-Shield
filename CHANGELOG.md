# Changelog

All notable changes to JAT Site Shield. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the plugin uses [semantic versioning](https://semver.org/). The WordPress.org changelog in [readme.txt](readme.txt) is a shorter version of this file.

## [1.1.4]: 2026-12-20

Changes suggested in Jean Berrios's security review of December 9, 2026. The review found no vulnerabilities.

### Added
- **Hide author pages** (`harden_author_pages`, Hardening tab, off by default). Author archives (`/author/<username>/`) and their feeds redirect to the homepage for anyone who can't list users. Username scanning protection already blocked `?author=N`, the REST users list, oEmbed author fields and the users sitemap, but the author archive's address is itself the login name, and search engines index it. It is a separate option because multi-author blogs need these pages.

### Changed
- File integrity labels cut-off copies of core files. Some unzip tools and FTP clients shorten long paths and leave both the shortened copy and the full-length file, as found on a site with 21 such copies under `wp-includes/php-ai-client/`. When an unknown file's path is the start of an official core path and its MD5 matches that file's official checksum, it is reported as an info-level `core_cutoff` finding ("Cut-off copy of a core file … safe to delete") instead of an unknown file. Files whose contents don't match are reported as before.
- Tested up to WordPress 7.2.

## [1.1.3]: 2026-11-19

### Fixed
- File integrity no longer reports PHP data files that open with `<?php exit;` or `die` (optionally with a string or number argument) as unknown PHP in plugins or uploads. Independent Analytics writes its click tracking settings to `iawp-click-config.php` this way and deletes and rewrites it after every plugin install or update, so the scan raised a critical alert each time even after the file was accepted. Nothing after the exit can run. The exit has to be the very first statement, so a file with code planted before it, or `exit(include …)`, is still reported. WordPress core checks are unchanged.

## [1.1.2]: 2026-11-15

Credits and links only; the plugin works exactly as in 1.1.1.

### Added
- Jean Berrios ([jeanberrios](https://profiles.wordpress.org/jeanberrios/) on WordPress.org, @CyberJean98 on GitHub) is listed as a contributor in `readme.txt` and credited for the Spanish translation, so he shows on the WordPress.org plugin page.
- `Plugin URI` header, so the WordPress.org listing links to the plugin's page on jeremyanderson.tech.

## [1.1.1]: 2026-11-04

Changes requested in the WordPress.org plugin review, and a Spanish translation.

### Added
- Spanish (es_ES) translation by Jean Berrios (@CyberJean98), bundled in `languages/`. WordPress loads it through the new `Domain Path` plugin header.

### Changed
- The two-factor encryption key is no longer written to `wp-content/jatss-key.php`. It is generated once and kept in a network option (`jatss_secret_key`), so it is shared by every site in a multisite network, like the users are. On sites that had the key file, its key is read as text (never run) and carried over, so every existing two-factor setup keeps working. `JATSS_SECRET_KEY` in `wp-config.php` still takes priority and keeps the key out of the database; secrets made with any earlier key are still read, and move to the current key at the user's next login. The overview check for the key is now optional.
- The PHP-in-uploads test no longer writes a PHP file. It requests a random, non-existent `.php` address in the uploads folder: a server that blocks PHP there refuses the request (401 or 403), one that doesn't answers "Not Found". Results are now "blocked", "open" or "unknown"; a stored "executes" result from older versions is shown as "open".
- Anderson Site Shield's key file is read as text during the move instead of being included.
- Every admin action calls `check_admin_referer()` directly after the capability check. Resetting another user's two-factor from their profile has its own nonce.
- Uninstalling deletes the `jatss_secret_key` option, and the old key file if one is left.
- Event severity labels (Info, Notice, Warning, Critical) and relative times ("%s ago") now go through the translation functions. English output is unchanged.

## [1.1.0]: 2026-11-02

### Added
- Automatic move from Anderson Site Shield, this plugin's name before 1.0. On activation (or the next dashboard visit if the plugin was replaced without activating), JAT Site Shield copies the settings, including the custom login address; two-factor enrolment and backup codes; the "passed two-factor" mark on current login sessions, so nobody is logged out or flagged; the lockout list and file integrity baseline; and the activity log. It then turns Anderson Site Shield off. Two-factor secrets are decrypted with the old key and encrypted again with this plugin's key, because the rename changed how the key is derived. Users whose secret can't be decrypted are listed in the migration record and logged as a warning. The move runs once and is recorded in the `jatss_legacy_migrated` option.

### Changed
- The file integrity scan no longer flags `wp-content/anshield-key.php`, Anderson Site Shield's key file, as a stray PHP file. Deleting Anderson Site Shield removes it.

## [1.0.2]: 2026-10-30

The release submitted to the WordPress.org plugin directory. The plugin works exactly as in 1.0.1.

### Changed
- README, support page, issue forms and the Cloudflare guide no longer link to WordPress.org pages that only exist once the plugin is listed, and the duplicate security link on the new-issue page is gone.
- The bug report form's version example and the release steps in CONTRIBUTING.md use the current version format.

## [1.0.1]: 2026-10-30

### Fixed
- The QR code on the two-factor setup screen was missing from zips built from the GitHub repository (including the v1.0.0 GitHub release). The bundled QR library in `assets/vendor/` had been excluded by a `.gitignore` rule meant for Composer's `vendor/` folder. The manual setup key always worked.
- While an administrator was still setting up two-factor, the admin screens logged a REST error, because the block on the API also stopped WordPress reading the user's own profile (`GET /wp/v2/users/me`) for their preferences. That one read is now allowed, with method overrides refused; everything else stays blocked until setup is finished.

### Added
- CI builds the plugin zip on every pull request and fails if a required file is missing from it.

## [1.0.0]: 2026-10-30

First release.

### Login protection
- Locks out an IP after repeated failed logins (5 in 15 minutes by default), with a 24-hour lockout after repeated lockouts. IPv6 addresses are grouped by /64.
- While an IP is locked out, password checks are skipped entirely, so attacks cost the server less.
- Login and password-reset forms give the same answer, and redirect the same way, whether or not an account exists.
- Optional custom login address. `wp-login.php`, `wp-signup.php` and logged-out `/wp-admin` return "Not Found", including `//wp-login.php` and other path tricks. Password-protected posts keep working.
- A per-username counter flags distributed attacks that per-IP lockouts can't stop, without locking out the account owner.

### Two-factor authentication
- Six-digit codes (RFC 6238) from any authenticator app, plus 10 single-use backup codes stored as hashes.
- Required by role; administrators by default. Users in required roles can't use the dashboard, AJAX, `admin-post.php` or the REST API until they enroll.
- Every login session records that it passed two-factor. Sessions created without the code step, for example by plugins that call `wp_set_auth_cookie()` directly, are ended and logged as critical. The `jatss_session_requires_2fa` filter allows trusted single sign-on plugins.
- Secrets are encrypted with a dedicated key in `wp-content/jatss-key.php`, or `JATSS_SECRET_KEY` in `wp-config.php`, so rotating the WordPress salts doesn't break them. A missing key refuses the login rather than skipping two-factor.
- Attempts are locked per user, so parallel requests can't reuse a code or get around the attempt limits. Codes can't be replayed.
- Works in the dashboard's session-expired login popup.

### Hardening
- Blocks XML-RPC (kept on when Jetpack needs it), username scanning through `?author=`, REST `/users`, oEmbed and the users sitemap, the theme and plugin editor, and PHP in uploads, with a live test that PHP really is blocked.
- Security headers, and optional HSTS.
- Hides the WordPress version by replacing it with a hash, so browsers and Cloudflare still fetch new files after updates.

### Monitoring
- Activity log for logins, two-factor, users, roles, plugins, themes, core updates and key settings, with filters, search and CSV export (protected against spreadsheet formula injection).
- Email alerts with an hourly cap, and a **Send a test alert** button.
- Daily file integrity scan: WordPress core and WordPress.org plugins against official checksums; themes, must-use plugins and other plugins against the previous scan; PHP files in uploads (hidden folders included) and in `wp-content`. Large folders are scanned in steps.
- Probe events are logged at most once an hour per IP, and low-severity events are capped per hour, so attacks can't fill the database.

### Networking
- Detects Cloudflare automatically. The visitor header is trusted only from Cloudflare's published ranges, private networks or listed trusted proxies. **Settings → Network** shows what each IP source reports.
- Warns when a Cloudflare header arrives through an untrusted proxy, and when Cloudflare connects to the server over plain HTTP.

### Everything else
- Overview with a single verdict, Logins / Hardening / Files tiles and a protection checklist.
- WP-CLI commands: `status`, `login-url`, `lockouts`, `unlock`, `reset-2fa`, `scan` and `log`.
- `JATSS_SAFE_MODE` recovery switch.
- Suggested privacy policy text. Uninstall removes all data, the two-factor key and the uploads rules.
- Passes WordPress's Plugin Check with no errors or warnings, and the WordPress security and PHP 7.4+ compatibility sniffs in CI.

[1.1.2]: https://github.com/CptNope/JAT-Site-Shield/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/CptNope/JAT-Site-Shield/compare/v1.0.2...v1.1.1
[1.1.0]: https://github.com/CptNope/JAT-Site-Shield/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/CptNope/JAT-Site-Shield/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/CptNope/JAT-Site-Shield/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/CptNope/JAT-Site-Shield/releases/tag/v1.0.0
