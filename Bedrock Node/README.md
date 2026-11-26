> ⚠️ **CRITICAL PREREQUISITE WARNING:** 
> Before launching Bedrock Node, you **must** have **Python (v3.10 or newer)** installed on your system. 
> 
> **Step 1: Install Python**
> If you don't have it installed yet, open **PowerShell** and run:
> ```powershell
> winget install Python.Python.3.12
> ```
> *(After running this, close and reopen your terminal. If downloading manually from python.org, make sure to check the box for **"Add python.exe to PATH"**).*
> 
> **Step 2: Install Requirements**
> Once Python is ready, open a terminal inside the `Bedrock Node` folder and install the required packages by running:
> ```bash
> pip install -r requirements.txt
> ```

---

# Bedrock Node Hub 🚀
A lightweight, source-available web dashboard and server management utility for Minecraft Bedrock dedicated servers. 

Designed for server administrators who want powerful automation, live metrics, and remote control with full code transparency and zero bloat.

---

## ✨ Key Features
- **Interactive Setup Wizard:** A clean graphical desktop wizard that configures your admin logins, security codes, and network tunnels on first launch.
- **Flask Web Dashboard:** Monitor CPU, RAM, disk space, uptime, and online players in real-time. Run console commands remotely from any device.
- **Blacklist & Whitelist Management:** Secure ban system protected by a secondary security code with automated brute-force lockouts, plus allowlist and `server.properties` management.
- **Automated Backups & Restarts:** Scheduled raw world backups with automatic retention cleanup and custom storage path support.
- **Crash Detection & Prevention:** Detects if the server goes down and automatically triggers a recovery countdown to bring it back online.
- **Discord Integration:** Push instant notifications for player joins/leaves, unique milestones, and bans, plus live status/player count voice channels.
- **Historical Metrics & Graphs:** Matplotlib-powered player statistics tracking across day, month, and year views.

---

## 📦 Installation & First Run

1. **Verify Python & Dependencies:** Ensure Python 3.10+ is installed and run `pip install -r requirements.txt` (see the warning banner at the top).
2. **Place the Folder:** Drop the `Bedrock Node` folder directly into your root Bedrock server folder (right next to your `bedrock_server.exe` and `worlds` folder).
3. **Launch:** Double-click `Bedrock Node.py` (or run `python "Bedrock Node.py"` in your terminal).
4. **Configure:** The graphical **Setup Wizard** will open automatically. Walk through the steps to set up your administrator credentials, connection preferences, and optional Discord webhooks.
5. **Shortcuts:** Quick-access web panel shortcuts will be automatically saved inside your `server_vault` folder and on your Desktop.
6. **Access the Dashboard:** Once finished, your browser will open the local admin web panel automatically at `http://localhost:5000`.

---

## 🔒 Security Features & Hardening
Bedrock Node is built with multi-layered security protections:
- **Hashed Passwords:** Admin passwords use secure cryptographic hashing (Werkzeug security).
- **Session Isolation:** Flask cookies are hardened with `HttpOnly`, `Secure` (configurable), and `SameSite=Lax` flags.
- **Brute-Force Lockout:** Username-based tracking locks out specific accounts after 3 failed login attempts.
- **Ban Matrix Security Pin:** Banning or pardoning players from the web panel requires a secondary secret security code.
- **Settings Wall:** Modifying critical integrations, bot tokens, whitelist, properties, or admin credentials requires a dedicated settings password.

---

## 📂 Data Structure & Server Vault
All sensitive tokens, configuration files, logs, and database metrics are isolated inside a dedicated folder called `server_vault`, which is automatically created inside your script directory:
- `securekeys.env` — Local configuration parameters and tokens (keep private).
- `secureaccounts.json` — Hashed administrator login credentials.
- `blacklist.json` — Active Ban Matrix records.
- `unique_players.json` — Permanent tracking database for unique joins.
- `admin_notes.txt` — Persistent admin scratchpad & watchlist.
- `command_logs/` — Daily archives of all executed server commands.
- `metrics_archive/` — Monthly CSV logs for player counts & graphs.
- `daily_backup/` — Default folder for automated raw world backups with auto-purge.

---

## 📄 Terms & Distribution Policy
This source code is provided under the **Bedrock Node Source-Available License** (see the `LICENSE` file) for transparency so you can inspect how it operates and run it for personal, non-commercial use. However, **modification, re-hosting, or redistribution of this software is strictly prohibited.** All official updates and versions must be obtained directly from the author.

---

## 💬 Need Help or Support?
Bedrock Node is built with transparency and security in mind. If you encounter issues, run into bugs, or need assistance configuring your server, reach out via our official Discord community:

- **Creator:** Nutcrustys420
- **Official Discord Support:** https://discord.gg/aSVPbEpkuA

> ⚠️ **DISCLAIMER:**  
> Bedrock Node is provided as-is under our Source-Available license. We will never ask for your server passwords, private tokens, or admin credentials. Always download official updates directly from our primary release page.
