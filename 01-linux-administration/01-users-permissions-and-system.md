# Linux System Diagnostics, Users & Permissions

## 1. System & Kernel Diagnostics
| Command | Description |
| :--- | :--- |
| `uname` / `uname -a` | Display kernel name / full system and kernel details |
| `uptime` | Show how long the system has been running and load averages |
| `top` | Real-time interactive process and resource monitor |
| `sudo dmesg \| grep -Ei "error\|fail"` | Inspect kernel ring buffer for hardware or boot errors (case-insensitive) |

---

## 2. User & Group Management (IAM)
| Command | Description |
| :--- | :--- |
| `whoami` | Print the effective username of the current session |
| `id` | Display UID, GID, and all group memberships for a user |
| `who` | Show who is currently logged into the machine |
| `sudo useradd -m -U -s /bin/bash <user>` | Create user with home dir (`/home/<user>`), private group (`-U`), and Bash shell |
| `sudo useradd -m -d /home/<user> -u 5001 <user>` | Create user specifying custom home directory and explicit UID (`5001`) |
| `sudo usermod -d /home/other <user>` | Change an existing user's home directory |
| `sudo usermod -s /bin/bash <user>` | Change user login shell (e.g., from `sh` to `bash`) |
| `sudo usermod -aG docker alice` | Append user to a supplementary group (`-aG` prevents overwriting existing groups) |
| `grep -w "<user>" /etc/passwd` | Verify user account entry in `/etc/passwd` (exact word match) |
| `sudo passwd <user>` | Set or update a user's password |
| `sudo passwd -l alice` | Lock a user account to disable password login |

---

## 3. Permissions, Ownership & Archiving
| Command | Description |
| :--- | :--- |
| `ls -ld /home/<user>` | Inspect permissions and ownership of the directory itself (`-d`) |
| `chmod u+x deploy.sh` | Grant execute (`+x`) permission to the file owner (`u`) |
| `sudo chown -R webapp:webapp /var/log/webapp` | Recursively (`-R`) change owner and group of a directory |
| `tar -czf archive.tar.gz file1 file2` | Create (`-c`) a gzip-compressed (`-z`) archive (`-f`) containing `file1` and `file2` |
