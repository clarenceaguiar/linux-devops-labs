# Linux Incident Triage & Troubleshooting Guide

Practical 5-step operational runbook for diagnosing production outages, FixOps simulations, and L2/L3 Application Support incidents without guessing. Always run triage from the **outside in** (symptom -> process -> logs -> environment -> fix).

---

## 1. The 5-Step Triage Ritual

| Step | Focus | Core Question |
| :--- | :--- | :--- |
| **1. Symptom** | External behavior | What HTTP code, error message, or connection failure does the caller see? |
| **2. Process & Ports** | Runtime state | Is the daemon running, listening on the expected IP/port, and managed by `systemd`? |
| **3. Logs** | Root cause evidence | What exact exception, permission error, or missing file did the app emit? |
| **4. Environment** | Host constraints | Is disk/inodes/RAM exhausted, or are file permissions/config syntax broken? |
| **5. Fix & Verify** | Controlled recovery | Change **one** variable, reload/restart cleanly, and re-run Step 1 to confirm |

---

## 2. Step-by-Step Diagnostic Commands

### Step 1: Verify the Symptom (Network & HTTP)

| Command | Purpose |
| :--- | :--- |
| `curl -v http://localhost:<port>` | Inspect TCP connection, TLS handshake, HTTP headers, and status (`200`, `502`, `503`, `404`, `Connection refused`) |
| `curl -sS -o /dev/null -w "%{http_code}\n" http://localhost:<port>/health` | Quickly print only the HTTP status code of a health endpoint |
| `ping -c 3 <host>` | Verify basic IP reachability (ICMP may be blocked in some cloud environments) |
| `dig +short <domain>` / `getent hosts <domain>` | Confirm DNS resolution is returning the expected IP address |

### Step 2: Check Services, Processes & Listening Ports

| Command | Purpose |
| :--- | :--- |
| `systemctl status <service>` | Check if unit is `active (running)`, `failed`, or `inactive`, plus PID and last log lines |
| `systemctl --failed` | List all `systemd` units currently in a failed state across the host |
| `ps aux \| grep -i <app>` | Confirm process exists and inspect its running user and startup flags |
| `ss -tulpn` | Show all listening TCP/UDP sockets (`-tul`), numeric ports (`-n`), and owning PIDs/programs (`-p`) |

### Step 3: Inspect Logs (Where the Root Cause Usually Lives)

| Command | Purpose |
| :--- | :--- |
| `journalctl -u <service> -n 50 --no-pager` | Read the last 50 log lines for a `systemd` unit without entering a pager |
| `journalctl -u <service> --since "15 minutes ago" --no-pager` | Filter recent unit logs around the incident start window |
| `tail -n 50 /var/log/<app>.log` | Inspect recent application log entries directly |
| `grep -iE 'error\|fail\|denied\|refused\|exception' /var/log/<app>.log \| tail -n 20` | Isolate actionable error lines quickly from noisy logs |

### Step 4: Audit System Resources, Permissions & Config Syntax

| Command | Purpose |
| :--- | :--- |
| `df -h` | Check for full filesystems (`100%` usage blocks writes, DBs, and log rotation) |
| `df -i` | Check for **inode exhaustion** (many tiny files can fill a disk even with free GBs) |
| `du -sh /* 2>/dev/null \| sort -rh \| head -n 5` | Pinpoint top-level directories consuming the most disk space |
| `free -h` | Verify available RAM and swap (watch for OOM killer events in `dmesg -T \| grep -i oom`) |
| `ls -la <path>` | Inspect file ownership (`user:group`) and mode bits (e.g., `600` blocking web server reads) |
| `nginx -t` / `sshd -t` | Validate configuration syntax **before** restarting a critical daemon |

### Step 5: Apply Fix, Restart & Re-Validate

    # Reload unit definition if .service file was edited
    sudo systemctl daemon-reload

    # Restart service and immediately verify state
    sudo systemctl restart <service> && systemctl status <service> --no-pager

    # Re-run the original Step 1 check to confirm resolution
    curl -I http://localhost:<port>

---

## 3. Quick Post-Mortem Note Template (for FixOps / Tickets)

Copy and fill out after every resolved incident to build troubleshooting pattern recognition:

    ## Incident: <short title>
    - **Date:** YYYY-MM-DD
    - **Symptom:** <what failed externally, e.g., 502 Bad Gateway on port 80>
    - **Diagnostic Command:** <the exact command that revealed the root cause>
    - **Root Cause:** <concise technical reason, e.g., app bound to 127.0.0.1:8081 instead of 8080>
    - **Fix Applied:** <exact change made>
    - **Verification:** <command confirming recovery>
