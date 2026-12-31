# Changelog

All notable changes to NVMA Panel. Versions follow [Semantic Versioning](https://semver.org/).
To upgrade, open **Panel settings → Updates → Update now**, or run the install command with `--upgrade`.

## 0.5.1 — 2026-12-31

### Added
- **The panel tells you when a new version is out.** It looks for a newer version every few hours. An
  administrator then sees a notice on the Dashboard with **What's new** and **Update**, and a mark in the sidebar
  next to Panel settings and next to the version number. The alert channel gets one message per version, on the
  Free edition too. The notice can be hidden until the next version; a release with a security fix is shown more
  strongly and cannot be hidden. From a shell: `nvma update check`.

### Changed
- System upgrades.

### Fixed
- **Ubuntu: the move of PHP packages to packages.sury.org could stop half-way.** On servers where `apt-get update`
  refused the old PPA after it was renamed, the upgrade to 0.5.0 printed "the PHP package source was not switched"
  and the system's package list could no longer be refreshed. The panel now removes the old source before it
  refreshes the list. Upgrading to this version finishes the move; nothing else is needed.

## 0.5.0 — 2026-12-23

### Added
- **WordPress in one click.** Websites → Add website has a WordPress preset, and every empty PHP website has a
  WordPress tab with one form: site title, administrator and language. The panel creates the database, downloads
  WordPress from wordpress.org, writes `wp-config.php` readable by that website only, turns on pretty permalinks and
  runs the scheduler from a cron job every 5 minutes. The install only writes into an empty website. All editions.
- **WordPress tab for every WordPress site**, including the ones you uploaded yourself: version, plugins and themes
  with waiting updates; update WordPress, all plugins, all themes or one plugin; verify the core files against the
  checksums published by wordpress.org; maintenance mode; warnings for WP_DEBUG shown to visitors, an `http://`
  address on a site with SSL, and wp-cron turned off with nothing running it.
- **Sign in to WordPress from the panel.** One click opens the dashboard as an administrator, without a password. The
  link works once for one minute and the sign-in is written to the activity log.
- **Redis object cache for WordPress**, connected with the website's own Redis user and key prefix, so websites on
  the same server cannot read or empty each other's cache.
- **WP-CLI** as a module (Apps & services), installed with the first WordPress and always run as the website's user.
- **Restore test for backups.** One button restores a backup into scratch space, the files into a temporary folder
  and each database into a temporary database, counts what came back and removes it again, without touching the
  live website. The result stays next to the backup. A backup plan can run the test on its newest copy once a week
  and alerts you when a backup turns out not to be restorable. All editions.
- **Import from cPanel.** Websites → Import from cPanel reads a cPanel account backup (`backup-…_user.tar.gz` or
  `cpmove-user.tar.gz`) that you copied to the server, lists its domains and MySQL databases, and moves one
  domain into an empty website: files copied by the website's own user, each database created new and loaded by
  its own user, and a WordPress pointed at its new database. Mailboxes, DNS records, certificates and cron jobs
  are not imported. Read as cPanel documents the format and tested with archives built to that layout; not yet
  run against backups from many hosting companies, so tell us when one of yours is not read. All editions.
- **Install guides per provider** on the product page (AWS, Google Cloud, Azure, Oracle Cloud, DigitalOcean, Hetzner,
  Vultr, Akamai and more), each marked as installed there by us or written from the provider's documentation, and a
  user data script that installs the panel while the server is created.
- **Ubuntu 26.04 LTS** is accepted by the installer. It has not been run on a real server yet; the table on the
  product page says which systems were, and when.
- More providers are recognised on the dashboard and in the firewall hints: Huawei Cloud, Open Telekom Cloud,
  Scaleway, UpCloud, Exoscale, Outscale, Yandex Cloud, Selectel, netcup, CloudSigma and OpenStack-based clouds.

### Changed
- The installer waits for up to five minutes when a new server is still running its first-boot package updates, and
  when nobody is at the terminal (user data, provisioning tools) it names the credentials file without printing the
  password into logs.
- A staging copy of a WordPress website gets its own database settings and address, loses the object cache drop-in
  of the live site and asks search engines not to index it.
- **PHP packages on Ubuntu** now come from packages.sury.org. The `ppa:ondrej/php` archive that Ubuntu servers used
  was frozen by its maintainer in November 2026 and publishes at the new address instead. The upgrade switches an
  existing server over (installed PHP versions stay as they are); `nvma setup php-repo` does the same by hand.
- Wording: NVMA Panel is the control panel for a cloud instance, a VPS or a dedicated server.

### Security
- **SQL files are loaded without privileges.** The `mysql` and `psql` clients run shell commands they find in the
  file they load. An SQL file imported into a database (Databases → Import) was loaded by a client running as
  root, so somebody with an account on the panel and a database could run commands on the server. Imports, restore
  tests and the cPanel import now run the client as an unprivileged account, signed in as a database user with
  rights on that one database, and in the client's sandbox mode where it has one. Servers where only the
  administrator has an account were not exposed. Upgrade if other people have accounts on your panel.

## 0.4.2 — 2026-12-16

### Changed
- **Alerts on Free.** The Free edition now sends the essential alerts to the NVMA ID the server is connected to
  (Monitoring → Alerts): a website whose health path stops answering, and when it is back; a disk 90% full or more; a
  certificate that expires within 7 days; a failed backup; a failed service. The thresholds are fixed and at most 30
  alerts leave a day. Pro keeps everything else: your own Telegram bot, your own thresholds for CPU, memory, disk and
  certificates, the other alerts and webhooks. Settings saved on a paid edition stay stored and apply again after an
  upgrade.
- **Website disk usage.** Websites → Disk usage showed 0 B for every site. The panel now measures each website folder
  every 6 hours (code, uploads and releases; databases, logs and backups are not counted) and shows when it was
  measured. A website's overview has **Measure now**; a site that was not measured yet says so instead of showing 0 B.
- The Firewall page lists the ports an installed service opens (FTP and its passive range, TURN, DNS, mail), marked
  "Service". They were open but not shown.

### Fixed
- After a reboot, SSH and cloud-init could fail to start (Ubuntu 24.04 starts SSH from a socket): the panel firewall
  unit made a boot ordering loop and systemd dropped them to break it. The unit now starts before the network like the
  system nftables unit; the panel rewrites an older unit by itself, without reloading the firewall rules.
- Dashboard network: the speed showed about 0 B/s and the "Total" line showed a speed. The card now shows the current
  speed and the traffic since the server started. The network chart under Monitoring showed almost nothing for the same
  reason.
- CPU % and network speed are no longer skewed when several pages ask for them at once. The first CPU figure after
  signing in is no longer 0 %, and the per-minute history and the CPU alert measure whole minutes again.
- On Debian and Ubuntu, MariaDB was listed twice in the services (as MariaDB and as MySQL, which is the same service
  there).
- PHP extensions: Sodium showed as "Not in this PHP build" on Debian and Ubuntu, where it is built into PHP.
- Websites list: a site waiting for automatic SSL (DNS not pointing here yet) or whose SSL failed showed "No SSL". It
  now shows that it is waiting or that it failed.
- Databases: when the database server is stopped, sizes show "—" instead of 0 B.
- Account → Sessions showed an end up to 30 days away; it now shows the real one (every session ends after 7 days at
  most). Settings → Session length now refuses values outside 1–168 hours instead of silently resetting them to 12.
- Errors for numbers that are not ports (backup copies and hour, DNS TTL and priority, mailbox quota, alert thresholds,
  app instances, stop timeout, memory and CPU limits, rate limit) said "Port must be between 1 and 65535". They now
  give the allowed range, on the right field. A wrong relay port says which ports are allowed.
- Files: sorting by date at the top level (a user with several websites) broke the page.
- Small display fixes: "1 cores" on the dashboard, a missing space in API token details, the page title of a missing
  page ("Sign in"), and worker start times in the Laravel tab now follow the panel language.

## 0.4.1 — 2026-12-10

A security fix, alerts through your NVMA ID, and cron jobs that no longer slow websites down at the start of every minute.

### Security
- **A HEAD request could change things.** A few API addresses serve a read and a change at one address and told them apart
  by the request method. A request with the method HEAD was taken for the change, without the token a change needs: an
  administrator's session could write a website's custom nginx file that way, and a signed-in account without administrator
  rights could start the installation of a Node.js version. Nobody who is not signed in could do either. HEAD is now always
  a read, for every address. Upgrade when you have accounts on the panel that are not yours.

### Added
- **Alerts to your NVMA ID.** A server connected to an NVMA ID can send its alerts there (Monitoring → Alerts → "Also send
  to my NVMA ID"): overload, a failed service or backup, a website that stops answering, a certificate about to expire. They
  arrive by the channels you chose at id.nvma.site, Telegram by default, with no bot of your own. A server connected before
  this version has to be connected again once.
- A connected server now tells NVMA ID its panel version, operating system, processor type, kernel version and name when it
  connects and at every sign-in, so NVMA support can see which build a server runs. The NVMA ID card says so.

### Changed
- **Cron jobs no longer all start in the same second.** A website's job that runs every minute or every few minutes (the
  Laravel scheduler, for one) now starts a few seconds into the minute, at a second fixed for that job, and at low
  priority, so the websites keep answering quickly while the jobs run. On a small server with several Laravel sites, pages
  were a few seconds slower at the start of every minute. Jobs that must start on the minute can keep doing so ("Start at
  second 0"); root jobs and jobs at fixed times are unchanged. Existing jobs get the new timing after the upgrade.

### Fixed
- Pausing or resuming a cron job with its switch on the Cron page failed with "invalid schedule".
- The limit on questions to the assistant and on MCP calls was cleared for everyone once more than 2,000 addresses or
  accounts were being counted.

## 0.4.0 — 2026-11-27

PHP 8.5, an assistant inside the panel, and a way for AI tools to work with your server.

### Fixed
- **Changing a website's PHP version could stop PHP for other websites.** The version the website left and the one it
  moved to were reloaded in no particular order while both still used the website's socket; when the new one came first,
  its PHP-FPM did not start and every website on that version was down until the next restart. The versions now hand the
  socket over in order, and a PHP-FPM that did not come back is started again.
- **Installing another PHP version moved phpMyAdmin and Adminer to it**, with the same effect as above for the newly
  installed version. The database tools now stay on the PHP version they run on.

### Added
- **PHP 8.5.** OPcache is part of PHP from this version on: it shows as "Built in" and there is no package to install.
  Every version on the PHP page shows until when it gets security fixes, and versions past that date are marked.
- **Check before a PHP version change** (Website → Overview, after picking another version): extensions the website loads
  today that the new version lacks, Composer's platform requirements, and a syntax check of the app's own files with the
  new version. The check changes nothing.
- **A PHP version change that can go back by itself**: the website's workers restart on the new version, and when the
  website has a health path that stops answering 200, the previous version is put back and the reason is shown.
- **Assistant** (Panel settings → AI assistant and MCP; off until you turn it on). Ask about the panel or about your own
  server: the assistant looks at lists, checks and logs to answer, in the language you chose for the panel, and an "Ask AI"
  button sits next to errors and failed jobs. It works with your own key for Claude, ChatGPT, Gemini or OpenRouter, or with
  a model on your own machine. It reads and explains and never changes the server by itself. Nothing is sent before someone
  asks; passwords, keys and tokens are hidden first; an administrator decides who may use it and whether it may read logs.
  Open it with the floating button (drag it where you like) or Ctrl+K.
- **MCP for AI tools** such as Claude Code, Codex and Cursor: `nvma mcp` over SSH (no port to open, no token), or HTTPS with
  an API token when an administrator allows it. 34 tools for websites, databases, apps, backups and logs. A read-only token
  gets read tools only, deleting needs a confirmation code, and the terminal, files, accounts and firewall rules are never
  offered. Every change is in the audit log.
- **Guide** inside the panel (Personal → Guide), in English and Vietnamese: the same text the assistant answers from,
  readable without the assistant and without Internet.
- **Sign in with NVMA ID** (Settings → Sign in with NVMA ID, off until you connect it). One NVMA ID can sign in as one
  administrator of the server. Connecting is done only from inside the panel: the panel password (and 2FA) again, approval
  at id.nvma.site, then a last confirmation in the panel that shows the NVMA ID's e-mail address. Every sign-in needs
  two-step verification on the NVMA ID within the last 5 minutes and a confirmation screen at id.nvma.site; the panel
  checks the signed answer against the issuer built into it (`https://id.nvma.site`) and the NVMA ID it stored, and records
  the sign-in in the audit log. id.nvma.site holds no password or key of the server. Sessions opened this way still ask for
  the panel password for the Terminal, the backup key and password changes.
- `nvma panel nvmaid` shows the connection; `nvma panel nvmaid off` removes it and signs the linked account out everywhere.
- **Help & Support** link at the bottom of the menu: opens the NVMA support desk in a new tab. On a white-labelled panel
  only administrators see it.

### Changed
- New servers are installed with PHP 8.4. New websites get the version you chose as default, else 8.4 when it is
  installed; the newest PHP version is offered and never chosen by itself.

## 0.3.5 — 2026-11-21

For web games and other apps that run next to a website: a Laravel site with a Node game server on a WebSocket.

### Fixed
- **The panel's own memory grew by about 5 MB a day.** Every call the background tasks made to the agent left a goroutine
  behind, so after two weeks the web process used around 100 MB instead of 25–30 MB. The panel now stays at its starting
  size. Updating restarts it and frees that memory at once.
- Static files were cached for 30 days even when they were a service worker or a web manifest: a new version of a PWA did
  not reach its users. `sw.js`, `service-worker.js` and `*.webmanifest` are now revalidated on every load.
- The uptime check kept an idle connection open after each request.

### Added
- **Internal paths** (Website → Advanced): paths that answer 404 from the Internet, also in the `/index.php/<path>` form,
  and an **internal port** on `127.0.0.1` that serves only those paths. An app on the same server (a game server) calls the
  website there instead of going out through the public name.
- **Real visitor IP behind Cloudflare per website**, next to the server-wide switch. The SSL tab warns when a website is
  proxied by Cloudflare while real IP is off, and shows Cloudflare's SSL mode for the zone (Flexible, Full, Full strict)
  when the API token may read it.
- **Health checks for apps**: a URL on the server is requested every minute. No answer three times in a row restarts the
  app; HTTP 503 only sends an alert, so connected players are not dropped. State and restart count are shown on the Apps
  page; Telegram alerts and webhooks `app.restarted`, `app.unhealthy`, `app.healthy`.
- **Graceful stops and start order for apps**: stop timeout, stop signal (SIGTERM, SIGINT, SIGQUIT, SIGHUP) and "start
  after" MySQL/MariaDB, Redis or PostgreSQL.
- **Node.js version per app**: several majors can be installed side by side; an app pins its own, the others keep the
  server default.
- **Adopt a running service**: a hand-written systemd service that runs as a website's user becomes a panel app (logs,
  restarts, limits, health check). The old unit is disabled, not deleted.
- **Update from an archive** (Website → Deploy), for code that is uploaded instead of deployed from Git: the new version
  replaces the old one, `.env`, `storage` and the paths you list stay with the site, a script runs as the site's user, apps
  and workers restart, and the previous version is kept for a one-click rollback. A failing script rolls back by itself.
- **Command line for install scripts**:
  - `nvma site exec <domain> -- <command>` runs a command as the site's user, with the site's PHP and Composer, in the
    site's folder (instead of `sudo composer install`, which leaves files owned by root);
  - `nvma app add --site <domain> --command "…" [--port --kind --health --stop-timeout --signal --after --node]`;
  - `nvma site proxy add|remove <domain> <path> [port]` and `nvma site internal <domain> <port|off> [path…]`;
  - `nvma site list`.
  These go through the panel's own API, so the same checks and plan limits apply as in the web interface.
- **Laravel tab**: reports files in the app folder that are not owned by the site's user, with a **Fix ownership** button
  (admin); a **free artisan command** box; hints for Reverb (`/app` proxy path and the `REVERB_*` lines) and for a sender
  domain that has no relay of its own.
- **One-click stack "Laravel + Node game server"**: Laravel site, MySQL, Redis, a Node game server on `/ws` with a health
  check and a 30-second stop timeout, an internal port for `/internal/`, real visitor IP.
- **TURN module (coturn)** for WebRTC voice and video: opens UDP/TCP 3478 and relay ports UDP 49160–49200, short-lived
  credentials from a shared secret, relaying to private networks denied.
- The website page reminds you when a website has no backup schedule, with a button that creates the default one.
- Game asset types (`glb`, `gltf`, `wasm`, `ktx2`, `ogg`, `mp3`) get the 30-day static cache.
- Panel updates fall back to a second download source when the server cannot reach GitHub; the package is verified the
  same way.
- `systemctl kill -s USR1 nvma-web` writes the panel's memory statistics and heap profile to `/var/lib/nvma/debug`
  (root only), for diagnosing the panel itself.

### Changed
- Backups leave out the previous version kept by "Update from an archive" (`public_html.prev`).

## 0.3.4 — 2026-11-05

Lessons from moving real Laravel applications from cPanel hosting to cloud servers.

### Added
- **Laravel tab** on every PHP website:
  - checks the app: caches that still hold the old host's paths (the usual HTTP 500 after a move), missing `vendor/`,
    `.env` lines Laravel cannot read (unquoted spaces, `<…>` placeholders), empty `APP_KEY`, `public/storage` not linked or
    copied as a folder, `storage/` not writable, `APP_DEBUG` on in production;
  - checks the server side: `MAIL_MAILER=sendmail` on a server that cannot send mail, Redis in use without a password,
    `proc_open` disabled in PHP, workers started before the last `.env` change;
  - **Finish setup** button (clears the old host's caches, makes storage writable, `storage:link`, `optimize`,
    `filament:optimize`), plus optimize, optimize:clear, storage:link, migrate and key:generate, all run as the site's user;
  - the site's workers: restart them, add a Laravel queue, Horizon or Reverb worker;
  - **a Redis user per site** (reads and writes only the site's own keys, cannot flush other sites' data), with the `.env`
    lines to copy;
  - a viewer for `storage/logs`.
- After a Laravel app is extracted in the file manager, the panel points to the Laravel tab.
- Git deploys for Laravel also run `storage:link` and `filament:optimize`.
- **Uptime checks**: a health path per website (for example `/up`) is requested every 2 minutes; two failures in a row send
  a Telegram alert and a webhook (`site.down`, `site.up`).
- Worker presets are named after the website (`shop-queue`), so every Laravel site has its own queue and Reverb worker,
  with memory limits filled in (queue 256 MB, Horizon 512 MB, Reverb 256 MB) and `--timeout` for queues.
- Rescue command `nvma app list | start | stop | restart <name> | logs <name>`.
- `nvma panel login <name>` prints a one-time sign-in link, valid for 5 minutes (forgotten password, no 2FA device).
- **Sender relays per domain**: mail from each sending domain can go through that domain's own SMTP relay.
- Email page: a "next step" card after install, a warning when mail is queued while sending is off, the number of deferred
  messages with the reason, a **Retry now** button, a test message from each domain.
- Customer domains can include **every subdomain** (`*.domain`, wildcard certificate through Cloudflare DNS-01); up to 1,000
  domains per website; `GET …/domains` accepts `?q=&offset=&limit=`.
- The SSL tab checks every name the website serves: whether the certificate covers it (including `*.domain`) and whether it
  goes through Cloudflare, and suggests an Origin CA certificate for proxied names.
- **Custom nginx configuration** per website, edited on the Advanced tab (admin); the panel runs `nginx -t` before saving.
- HSTS can be turned off per website (for apps that send their own header).
- Cloudflare **account API tokens** are accepted; Cloudflare's own error message is shown.
- The overview lists websites without a backup schedule and creates a default one (daily, keep 7) in one click.
- **Adopt existing databases** (created outside the panel) into the Databases list.
- The website page shows the site ID for the API (admin); the API also accepts the domain: `api/sites/example.com`.

### Changed
- The Apps menu is now **Apps, workers & game servers**.
- The Email module installs only Postfix (enough for send-only mode); Dovecot and OpenDKIM are installed when full mode
  is chosen.
- Saving a relay tries the SMTP login at once and shows the error on the form (it can still be saved when the relay is
  temporarily unreachable); a password is required when a user name is set; passwords may contain spaces.

### Fixed
- Archives made on Windows were extracted with world-writable files (mode 666): files are now 644, folders 755, `.env` 600.
- Deleting a website with its files left `/home/<user>` behind, and the next user with the same UID inherited it.
- Deleting a website left its `schedule:run` cron job and its workers running and failing every minute.
- PHP websites: paths that look like static files but are served by Laravel (Livewire scripts, `/media/…` images,
  `sitemap.xml`) returned 404.
- The `/app` proxy path (Reverb) also caught `/apple`, `/app.js`…: it now matches only `/app` and `/app/…`.
- Websites with a sub-folder web root (`public`) showed 404 instead of the placeholder page before any code was uploaded.
- A false `postfix@-` failure reported while installing the Email module.
- Self-signed certificates now include `127.0.0.1` for programs that call the API from the same server.

## 0.3.3 — 2026-11-03

### Added
- **File manager trash**: deleted items go to the website's `.trash`, can be restored to their original place, deleted
  forever one by one or all at once, and are cleared after 30 days. Shift+Del or the right-click menu deletes at once.
- **Drag and drop to move**: drag files and folders (several at a time) onto a folder in the list, the folder tree or the
  path bar.
- **Open in its own tab**: the file manager in a separate browser tab, without the sidebar.

### Changed
- Archives with up to 200,000 entries can be extracted (was 20,000, too few for a Laravel app with `vendor/`).

### Fixed
- Importing SQL dumps made by MariaDB (cPanel hosting) into MySQL: the "sandbox mode" line of recent `mariadb-dump`
  versions is skipped and MariaDB-only `uca1400` collations become `utf8mb4_unicode_ci` (data in INSERT lines is untouched).
- Error messages with a number were shown as `%!d(float64=20000)`.

## 0.3.2 — 2026-11-02

### Fixed
- SSL is issued right after a DNS record is created: the panel asks the domain's own nameservers (for example Cloudflare)
  instead of the server provider's resolver. Some cloud resolvers remember "no such domain" for up to 30 minutes, which
  delayed certificates although the record was correct. Applies to websites, customer domains and the panel hostname check.
- Domains proxied by Cloudflare on servers without IPv6: the check before issuing tries IPv4 first and then every address,
  instead of only the first one.
- A clear message when a domain **has no DNS record yet**, separate from a record pointing to another server, shown in the
  account's language on the SSL tab and the customer domains card. The panel still retries every 15 minutes for 48 hours.

## 0.3.1 — 2026-11-01

### Security
- `trust_proxy` only trusts `X-Forwarded-For` when the proxy also sends the `proxy_secret` (header `X-NVMA-Proxy`);
  otherwise the header is ignored and a warning is logged. Before, a program running on the server itself could choose its
  own IP when `trust_proxy` had been turned on by hand.
- The DNS self-check before issuing SSL no longer connects to internal addresses (loopback, private networks, link-local)
  and no longer returns response details to the user.
- Admins can list and revoke the API tokens of every account (Accounts → API tokens of all accounts).

### Added
- **Rename a sign-in name** (Accounts → rename icon, or `nvma user rename <name> <new-name>` over SSH). Password, 2FA, API
  tokens, websites and databases are kept; open sessions stay signed in.

### Changed
- The first admin account of a new install is named **`nvma`** (it was `admin`; existing installs keep their name). Choose
  another name at install time with `--admin <name>`; list account names with `nvma user list`.

### Fixed
- Oracle Linux 9 on 1 GB servers: the installer disables the `ol9_oci_included` and `ol9_ksplice` repositories below 2 GB of
  RAM (their metadata made `dnf` run out of memory and hang the server) and disables kdump below 2.5 GB (the image reserves
  448 MB for it). The memory comes back after the next reboot. Re-enable a repository with
  `dnf config-manager --set-enabled <name>`.

## 0.3.0 — 2026-10-29

### Added
- **Debian 12 and 13** (amd64, arm64): several PHP versions from packages.sury.org with automatic security updates, official
  MySQL on amd64 (MariaDB on Debian ARM), Docker from the official repository, Dovecot 2.4 on Debian 13.
- **API tokens** (Account → API tokens): read or read/write, expiry date, IP limit, shown once; creating one asks for the
  password and 2FA again. They work for websites, databases, backups, apps, cron, jobs and customer domains; the Terminal,
  file manager, accounts and settings still need a sign-in.
- **Webhooks** (Pro, Monitoring → Alerts): HMAC-SHA256-signed JSON events for backups, deploys, failed services, expiring
  SSL, high CPU/RAM/disk, websites created or deleted, malware and new panel versions, with retries.
- **Customer domains** (Website → Overview, or the API): attach hundreds of customer domains to one website, each with its
  own Let's Encrypt certificate that waits for DNS for 48 hours and renews itself. A website can also serve **every
  subdomain** `*.domain` (admin) for multi-tenant apps.
- **Malware scan** (ClamAV module, Settings → Malware scan): nightly at 3:30 and on demand, lowest priority, never follows
  links; one-click quarantine; alerts through Telegram and webhooks.
- **White-label** (Business, Settings → Branding): name, tagline, logo, favicon and colour; the version number can be hidden.

### Changed
- The installer stops early with a clear reason on OpenVZ/LXC containers, with less than 2 GB of free disk, when ports
  80/443 are already in use, or when another panel is installed (CloudPanel, FastPanel, ISPConfig, Webmin and VestaCP are
  now detected too); it warns below 1 GB of RAM.
- The end of the install and the Firewall page remind you to open ports in the dashboard firewall of **any** provider.
  Alibaba Cloud and Tencent Cloud are recognised.

### Security
- A website cannot claim the hostname of the panel, the mail server or webmail (as a customer domain, alias or staging
  site); regular accounts cannot take subdomains of those, or customer domains attached to someone else's website.
- API tokens cannot create cron jobs that run as root; changing a password revokes all of the account's API tokens.
- Malware quarantine scans the exact file again before moving it, so a crafted file name cannot make the panel move another
  account's file.
- Webhook delivery errors no longer reveal internal connection details; logs keep only the host of a webhook URL.
- The MySQL repository key is pinned by SHA-256.

### Fixed
- **Full email mode** did not start on Ubuntu, Debian 12 and AlmaLinux/Rocky/Oracle Linux 9 (Dovecot 2.3 reported
  `Garbage after '{'`); on Ubuntu/Debian, OpenDKIM could not read the DKIM key, so outgoing mail was refused
  (`4.7.1 Service unavailable`). After upgrading, save the email settings once to apply the fix.
- **Installing MySQL on amd64** (Ubuntu, Debian, AlmaLinux/Rocky) failed because the repo.mysql.com signing key expired on
  2025-10-22; servers that already used that repository also had a broken `apt update`. The panel replaces the key on upgrade.
- Installing PHP on Debian could leave the php-fpm package failed (too many restarts) and report missing extensions.
- **AlmaLinux/Rocky/Oracle Linux 9**: the MySQL install stopped while switching root to socket login; MySQL's
  `validate_password` blocked database creation and phpMyAdmin; SELinux stopped Dovecot from writing mail to `/var/vmail`;
  `sudo nvma …` could not find the command.
- Deleting a website's last backup also removes its empty folder.
- The Webmail install no longer writes into a data folder that already belongs to the webmail user.
- The first phpMyAdmin install on a new server failed with an `nvmatools` group error.
- An interrupted install continues when run again instead of reporting "already installed"; the credentials are saved as
  soon as the admin account exists. `nvma setup` and `nvma module` no longer create locked folders under umask 077.

## 0.2.0 — 2026-10-26

The first stable release of the 0.2 line, run on a real Ubuntu 24.04 ARM server with Laravel websites, MySQL, Redis,
workers and Reverb, SSL, Cloudflare, SFTP/FTPS and backups.

### Added
- **phpMyAdmin opens signed in** and shows only the account's databases. It runs on **its own port (panel port + 1)** so a
  flaw in the tool cannot reach the panel; open that port in your provider's firewall too.
- **cPanel-style file manager**: folder tree, multi-select, copy/move, zip, extract .zip/.tar/.tar.gz, filter, sort,
  right-click menu, keyboard shortcuts.
- **Advanced PHP**: extra php.ini lines per version, install/enable/disable extensions, per-site `disable_functions` (admin).
- **One-click update** (Settings → Updates): verifies the signed release, backs up the configuration first and goes back to
  the previous version if the new one fails.
- **Daily panel configuration backups** (`/var/backups/nvma`), restored with `nvma panel restore`.
- **Encrypted cloud backups** (rclone crypt); SFTP targets use the panel's own SSH key (its public key is shown on the form).
- **Email**: full mode can send through a relay when the provider blocks port 25; per-provider instructions to get port 25
  opened (AWS, Oracle, Google, Azure, DigitalOcean, Hetzner, Vultr, Linode).

### Security
- The Terminal asks for the password each time it is opened (it can be disabled entirely); sessions last at most 7 days and
  can be listed and signed out one by one; a 2FA code cannot be used twice; **fail2ban is on by default** (SSH, panel login,
  mail, FTP); a site's `mail()` cannot forge another domain; every site has its own temporary folder; Docker ports follow
  the panel firewall; MySQL grants no longer match another account's database by accident (the `_` wildcard).
- Review before the stable release: webmail runs in its own PHP pool (it cannot read phpMyAdmin sessions); phpMyAdmin's
  MySQL user cannot be pre-created by another account; changing an account's role signs out all its sessions; viewing the
  backup encryption key also needs the 2FA code; panel configuration backup and restore never follow links.

### Fixed
- Websites proxied by Cloudflare returned error 525.
- Turning on "Issue SSL automatically" for an existing website did not issue a certificate.
- `npm` did not run for site users; cron jobs written as `cd … && php artisan` used the wrong PHP version.
- Setting a panel hostname that is proxied by Cloudflare locked you out: there is now a warning and a way back.
- Pre-release versions are compared correctly (beta.3 > beta.2).
- The Webmail install failed with "no SnappyMail tarball" when the newest SnappyMail release had no package attached.

## 0.2.0-beta.2 — 2026-10-23

### Added
- Cloud servers (Oracle Cloud, AWS, Google Cloud, Azure): the panel finds the public IP behind NAT (DNS, email, PTR),
  lists the ports to open in the platform firewall and removes the catch-all iptables REJECT rules of Oracle's Ubuntu
  images. Oracle Linux 9 is supported. MySQL on Ubuntu ARM uses Ubuntu's packages.
- **Port check** (Firewall → Port check): listening services, whether the firewall allows them, a warning when an internal
  service is exposed, and a connection test through the public IP (through the cloud firewall).

### Security
- Full review: stricter isolation between websites (file manager, logs, FTP, symlinks, backup restore), Linux user and DNS
  permissions, a Redis password, login rate limiting, mailboxes that send only as themselves, automatic OS security updates.

## 0.2.0-beta.1 — 2026-10-22

### Added
- **Laravel websites**: custom web root (`public/`), a Laravel template (scheduler added for you), PHP CLI and Composer per
  site.
- **Automatic SSL** on site creation (waits for DNS and retries for 48 hours) with Let's Encrypt, ZeroSSL, Google or a custom
  ACME provider, wildcards through Cloudflare, Cloudflare Origin CA and CSRs for commercial certificates.
- Per-domain PHP settings (memory, upload size, execution time…); site rules (redirects, password-protected folders, IP
  blocking, error pages, hotlink protection).
- MySQL 8.4 LTS (or MariaDB), phpMyAdmin, Adminer, large SQL imports (.sql/.sql.gz).
- Chrooted SFTP with SSH keys; FTP/FTPS accounts (Pure-FTPd).
- Email: send-only through SES/Resend/Brevo, or a full mail server (Postfix, Dovecot, DKIM, forwarders, autoreply) with
  SnappyMail webmail.
- Zone editor for Cloudflare DNS and PowerDNS: an A record with each website, one-click mail records.
- Scheduled local backups of websites and databases, restore and download; 24-hour resource charts; Cloudflare real IP.
- **Pro — Game & Realtime**: one-click Laravel realtime (PHP, MySQL, Redis, Horizon/queue, Reverb) and Node/Go realtime
  (Node, Redis, PostgreSQL/PostGIS, PgBouncer) stacks; multi-process workers, path-based WebSocket proxy, PHP-FPM
  performance modes, MySQL/Redis/Nginx tuning, request rate limiting; service monitoring, Telegram alerts, zero-downtime
  Git deploys with a webhook, staging clones, backups to S3/R2/B2/SFTP.
- One-line install from GitHub Releases with signed packages.

## 0.1.0 — 2026-10-21

- Own engine written in Go: a non-root web process and a root agent, SQLite; Ubuntu 22.04/24.04, AlmaLinux 9, Rocky Linux 9.
- PHP, static and proxy websites, Let's Encrypt, PHP 7.4–8.4, MariaDB, PostgreSQL, Redis, Node.js, Docker, Fail2ban.
- Apps (Pro), cron, firewall, file manager, terminal, 2FA, audit log; Free, Pro, Business and Agency plans.
