<div align="center">
  <img src="play-store-icon-512.png" alt="Hosting Client for cPanel icon" width="96" height="96" />
  <h1>Hosting Client for cPanel</h1>
  <p>Manage your cPanel hosting accounts directly from your Android phone or tablet.</p>
  <p>
    <strong>Version 3.0.0</strong> · Android 7.0+ · English &amp; தமிழ் (Tamil) · No Ads · No Analytics
  </p>
  <p><em>Independent app. Not affiliated with or endorsed by cPanel, L.L.C.</em></p>
</div>

---

Hosting Client for cPanel gives you a fast, mobile-friendly way to check server health and manage websites, files, databases, email, domains, DNS, SSL certificates, backups, FTP accounts, cron jobs, and more. It connects **directly to your own cPanel server over HTTPS** using cPanel API tokens—there is no middle server.

## Previews

<table>
  <tr>
    <td align="center"><img src="store-assets/mockups/1-dashboard.png" alt="Dashboard preview" width="210" /><br /><sub><strong>Dashboard</strong></sub></td>
    <td align="center"><img src="store-assets/mockups/2-files.png" alt="Files preview" width="210" /><br /><sub><strong>Files &amp; Editor</strong></sub></td>
    <td align="center"><img src="store-assets/mockups/3-databases.png" alt="Databases preview" width="210" /><br /><sub><strong>Databases</strong></sub></td>
    <td align="center"><img src="store-assets/mockups/4-email.png" alt="Email preview" width="210" /><br /><sub><strong>Email</strong></sub></td>
  </tr>
</table>

---

## Features

The app is organized into five tabs—**Dashboard**, **Files**, **Databases**, **Email**, and **More**—with an adaptive side rail on tablets and larger screens.

### Accounts & Safety Modes
- Save and switch between multiple cPanel accounts from the top bar.
- Group accounts, mark favourites, and search by name, group, or server.
- **Monitoring mode (default):** Read-only safety mode that blocks changes inside the app to protect live sites from accidental taps.
- **Administration mode:** Enables making changes on your server when you are ready.
- Every account is verified with a connection test before being saved.

### Dashboard
- At-a-glance summary of the active domain, mode, cPanel version, and PHP version.
- Usage meters for disk, bandwidth, and hosting quotas (missing figures reported by your host are hidden automatically).
- Configurable warning thresholds for usage (**70%**, **80%**, or **90%**) and SSL expiry (**7**, **14**, or **30 days**).
- Pull to refresh, with last-updated time and cached figures when the server cannot be reached.

### Files & Code Editor
- Browse your home folder starting at `public_html`, sort by name, size, or date, search files, and toggle hidden files (like `.htaccess`).
- Create files/folders, upload files (with cancel support and no silent overwrites), rename, copy, move, change permissions (`chmod`), compress (`.zip` / `.tar.gz`), and extract archives.
- Download and share individual files up to **8 MB** (where permitted by your host).
- **Trash support:** Move items to `.trash`, restore them, or delete permanently.
- **Built-in text editor:** Edit UTF-8 files up to **512 KB** with line numbers, basic highlighting, find & replace, undo/redo, a diff/change review before saving, optional `.bak` backup copies, and server-side conflict detection.

### Databases
- Manage **MySQL** and **PostgreSQL** databases, users, passwords, and user privileges.
- View MySQL tables, run **Check**, and run **Repair**.
- Open **phpMyAdmin** directly inside the app (Administration mode; uses your cPanel password).

### Email
- Create and manage **mailboxes**, quotas, passwords, and **forwarders**.
- View IMAP/SMTP/POP server settings for configuring other mail apps.
- Launch **Open mail** or **Webmail** (Administration mode).
- Manage **autoresponders**, **filters**, **mail routing**, **spam settings**, and **mailing lists**.
- Inspect **SPF**, **DKIM**, and **DMARC** status checks.

### Domains & DNS
- View domains, add or remove **addon domains** and **subdomains**, and manage **redirects**.
- View, add, edit, and delete **A**, **AAAA**, **CNAME**, **MX**, **TXT**, **SRV**, and **CAA** DNS records.
- Includes a before-and-after change preview, stale-zone protection (prevents overwriting newer changes on the server), and DNS change history.

### SSL Certificates & Backups
- List installed SSL certificates with issuer, covered domains, expiry dates, and hostname-mismatch warnings.
- Run **AutoSSL** and check its progress.
- Install custom SSL certificates (private keys stay in memory only and are sent directly to your server).
- List existing backups and request a **full backup** to your home folder *(note: backup download and restore must be done in cPanel or FTP).*

### FTP, Cron Jobs, PHP & Server Insights
- **FTP accounts:** Add/delete logins (keeping files intact), change passwords, quotas, and folders, and view connection details.
- **Cron jobs:** View, add, edit, and delete scheduled jobs (with safety checks so modified or duplicate lines are not removed accidentally).
- **PHP versions:** Inspect installed versions and switch a site's PHP version per domain.
- **Traffic & logs:** View recent visitors, latest error log entries, and monthly bandwidth history by domain.
- **Software & Terminal:** Open your host's **Softaculous** and **Terminal** pages inside the app (Administration mode; requires host support and shell access for Terminal).

### Notifications & Telegram Bot
- **Phone notifications:** Optional background checks (about every 6 hours) for new usage and SSL certificate warnings.
- **Telegram bot integration:** Connect your own bot via `@BotFather` for daily reports (after 8 AM), new-warning alerts, certificate expiry reminders (7 / 14 / 30 days), and interactive commands:
  `/report`, `/status`, `/alerts`, `/visitors`, `/errors`, `/cron`, `/php`, `/bandwidth`, `/help`
  *(Only your saved chat ID is answered. Cron commands and visitor IP addresses are omitted from Telegram messages.)*

### Appearance & Customization
- **Theme modes:** System default, Light, Dark, and **AMOLED pure black**.
- **Color palettes:** Ocean, Emerald, Sunset, Violet, Rose, Graphite, plus **Dynamic color** from your wallpaper on Android 12+.
- **Background styles:** Plain, Soft gradient, Glow, and Pattern.
- **Languages:** English and Tamil (`தமிழ்`).

### Updates, Change Log & Support
- **Change log:** Records the last 200 changes made through the app's cPanel API screens (webmail/phpMyAdmin actions are excluded).
- **In-app updates & changelog:** Checks for new releases with SHA-256 verification, plus options to reinstall or install from a local APK file.
- **Offline Help & FAQ:** Searchable in-app guides and troubleshooting tips.
- **Developer Area:** Browse and update other apps from the developer, visit the website, or reach out via WhatsApp or Email with pre-filled device/version info.
- **Opt-in crash reports:** Crash details stay on your device and are sent only if you explicitly choose to share them.

---

## Requirements

- **Android 7.0 (API 24)** or later
- A **cPanel hosting account** with **API tokens** enabled by your host
- A **Google account** to sign in when opening the app
- *Optional:* A Telegram bot token for Telegram alerts and reports

---

## Getting Started

1. **Install the app** on your Android device (allow installs from your browser or file manager if sideloading the APK).
2. **Sign in with Google** on first launch. *(See [Privacy & Security](#privacy--security) below for details.)*
3. **Create a cPanel API token:**
   - Sign in to cPanel on the web.
   - Open **Security → Manage API Tokens**.
   - Create a token and copy it immediately—cPanel shows it only once.
   - *(Tip: For read-only access, create a limited/read-only token in addition to using Monitoring mode.)*
4. **Add your account in the app:**
   - Go to **More → Manage accounts → Add account**.
   - Enter a display name, the server **host name** (matching the SSL certificate, without `https://`), **port** (usually `2083`), **cPanel username**, and the **API token**.
   - Keep **Monitoring mode** selected for your first look, then tap **Test and save**.
5. **Start managing:** Open **Dashboard** to check server health. Switch to **Administration mode** (under **More → Manage accounts → Edit**) whenever you want to make changes.

---

## Privacy & Security

- **Direct HTTPS only:** The app talks directly to your own cPanel server over encrypted HTTPS. Plain HTTP (`cleartext`) traffic is disabled, and Let's Encrypt root certificates (ISRG Root X1/X2) are bundled for compatibility with Android 7.0.
- **No middle server, ads, or analytics:** Your cPanel data is never routed through a third-party backend.
- **Encrypted token storage:** API tokens and Telegram bot tokens are encrypted on your device using **Android Keystore**. They are excluded from cloud backups and device-to-device transfers.
- **Strict credential binding:** A saved token is never sent to a different host, port, or username—changing those fields requires re-entering the token.
- **Biometric & screenshot protection:** Optional **App Lock** protects access using your fingerprint, face, or screen lock, viewing a saved token requires authentication, and screenshots/recent-app previews are blocked throughout the app.
- **Google Sign-In:** Used solely to log you in. Your name and photo appear on the sign-out card. Firebase Authentication stores a basic sign-in record (name, email, photo URL, user ID, and sign-in dates). Saved cPanel accounts remain **per device**, not synced to your Google account.
- **Crash reports & support:** Crash reports are never uploaded automatically; you choose whether to share them via WhatsApp or Email. Never include passwords or API tokens in support messages.
- **Telegram note:** If you enable Telegram reporting, reports pass through Telegram's servers. Cron commands and visitor IP addresses are excluded.

---

## Changelog

- **3.0.0:** Google sign-in, Developer Area & app store, SSL/backups, FTP, cron jobs, PHP versions, logs & bandwidth, Telegram bot & phone alerts, change log, opt-in crash reports, color palettes & background styles, and refreshed icons.
- **1.1.0:** Launch animation, in-app updates & changelog, and compact web toolbar.
- **1.0.0:** Accounts, dashboard, files & editor, databases, email, domains, and DNS.

---

## Troubleshooting & FAQ

**Why are action buttons greyed out?**
Your account is likely in **Monitoring mode** (read-only). Edit the account under **More → Manage accounts** and switch to **Administration mode** to allow changes.

**`Test and save` fails—what should I check?**
Use the exact host name listed on your server's SSL certificate (without `https://` or any path), verify the port (usually `2083`), check your cPanel username, and confirm the API token is still valid. Failed logins are not retried automatically to avoid triggering server lockouts.

**Why can't I take screenshots?**
Screenshots and recent-apps previews are intentionally blocked to keep your account names, hosts, and tokens private.

**Why do downloads or certain features say they aren't available?**
File downloads are capped at **8 MB** per file and depend on your host allowing token-based downloads. Features like **Softaculous**, **Terminal**, **SSL**, and **API tokens** depend on what your hosting provider enables on your account.

**Does deleting an account in the app delete anything on my server?**
No. It only removes the saved profile and token from your device. Revoke the token in cPanel if you no longer need it.

**How do I install an older version?**
Android prevents installing an older version over a newer one. In **More → Version → Updates and changelog**, save the APK, uninstall the app (this erases all local accounts and tokens), and then open the saved APK.

---

<p align="center">
  <sub>Hosting Client for cPanel is an independent application and is not affiliated with, sponsored by, or endorsed by cPanel, L.L.C.</sub>
</p>
