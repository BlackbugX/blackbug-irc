# 🐞 Blackbug.IRC

**вℓα¢квυg.org** — a modern, good-looking IRC experience across desktop, mobile and the web, backed by an always-on 24/7 bouncer with history.

> This repository ships **downloads only** — the compiled apps and installers.
> The source is not published here. Grab a build from the [**Releases**](../../releases) page.

---

## What's in the family

| App | Platform | What it is |
|-----|----------|------------|
| **Blackbug.IRC Neo** | Linux · Windows | The flagship native desktop client (frameless, line-icon UI, themes, avatars, link previews, notifications). |
| **Blackbug.IRC Mobile** | Android | Native mobile client (`.apk`). Also runs in the browser at **mobile.blackbug.org**. |
| **Blackbug.IRC Web** | Any browser | The full web desktop + IRC app, no install — **app.blackbug.org**. |

All of them connect to the same account and the same 24/7 bouncer, so your channels, history and identity follow you everywhere.

---

## Downloads

Latest builds are on the [**Releases**](../../releases) page. Current versions: **Neo 1.4.23** · **Mobile 1.0.17**.

### 🖥️ Desktop (Neo)

| File | For |
|------|-----|
| `blackbug-neo-linux-x64.deb` | Debian / Ubuntu / Mint |
| `blackbug-neo-linux-x64.rpm` | Fedora / RHEL / openSUSE |
| `blackbug-neo-setup-win-x64.exe` | Windows installer |
| `blackbug-neo-win-x64-portable.zip` | Windows portable (no install — unzip & run) |
| `blackbug-installer.run` | One-file Linux installer (self-contained, auto-detects deb/rpm) |

**Install — Linux:**
```bash
# Debian/Ubuntu
sudo dpkg -i blackbug-neo-linux-x64.deb

# Fedora/RHEL
sudo rpm -i blackbug-neo-linux-x64.rpm

# or the universal one-file installer
chmod +x blackbug-installer.run && ./blackbug-installer.run
```

**Install — Windows:** run `blackbug-neo-setup-win-x64.exe`, or unzip the portable build and launch `Blackbug.IRC Neo.exe`.

> Every install starts clean and an uninstall removes everything — no leftover settings.

### 📱 Mobile (Android)

Download `webirc.apk`, allow installs from your browser/file manager, and open it. Or just use **mobile.blackbug.org** in any phone browser.

### 🌐 Web

Nothing to install — open **app.blackbug.org**.

---

## Verify your download

Each release includes a `SHA256SUMS` file. Check your download before running it:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

---

## Features

- **24/7 bouncer with history** — stay connected, catch up on everything you missed.
- **Themes everywhere** — Midnight, Nord, Forest, Lilac, Sakura, and Auto (follows the time of day). Same themes on desktop, mobile and web.
- **Minimalist line-icon UI** that recolors with your theme.
- **IRCCloud-style avatars**, link preview cards, emoji, colorful WHOIS cards, and a mentions/notices notification center.
- **Direct IRC mode** — connect to any network without an account, TLS-verified by default.
- **App lock** — the desktop client is protected by a password (stored only as an Argon2id hash).
- Full **mIRC-style `/commands`** and aliases.

---

## Support

Found a bug or need help? **prostitute@live.com**

---

<sub>🐞 Blackbug.IRC — вℓα¢квυg.org</sub>
