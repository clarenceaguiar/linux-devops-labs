# HTTP CLI Tools, RPM/DNF Package Management & `systemd` Services

Reference guide covering command-line HTTP requests/downloads (`curl` and `wget`), RHEL-based package management (`rpm`, `yum`, `dnf`), and service lifecycle management with `systemd` and custom unit files.

---

## 1. HTTP Clients & File Retrieval (`curl` & `wget`)

| Command | Tool | Description |
| :--- | :--- | :--- |
| `curl -I https://example.com` | `curl` | Fetch **HTTP response headers only** (`HEAD` request) to check status codes (`200`, `301`, `404`) |
| `curl -sSL https://example.com/install.sh -o install.sh` | `curl` | Silent mode (`-s`), show errors (`-S`), follow redirects (`-L`), and save to output file (`-o`) |
| `curl -X POST -H "Content-Type: application/json" -d '{"key":"val"}' http://localhost:8080/api` | `curl` | Send an HTTP `POST` request with custom headers and JSON payload |
| `wget https://example.com/archive.tar.gz` | `wget` | Download a file directly to the current working directory |
| `wget -O custom-name.tar.gz <url>` | `wget` | Download file and save it with a specific filename (`-O`) |
| `wget -c <url>` | `wget` | Resume (`-c`) an interrupted partial file download |
| `wget -q <url>` | `wget` | Quiet mode (`-q`) — suppress progress output (useful inside automation scripts) |

---

## 2. Package Management (`rpm`, `yum` & `dnf`)

On RHEL, CentOS, Rocky Linux, and Fedora systems:
* **`rpm`** is the low-level package manager (operates on local `.rpm` files without resolving external dependencies).
* **`yum` / `dnf`** are high-level repository managers that automatically resolve dependencies and download packages (`dnf` is the modern successor to `yum`).

| Command | Description |
| :--- | :--- |
| `rpm -ivh package.rpm` | Install (`-i`) a local `.rpm` file with verbose output (`-v`) and progress hash marks (`-h`) |
| `rpm -qa` / `rpm -qa \| grep nginx` | Query all (`-qa`) installed RPM packages on the system |
| `rpm -qf /etc/nginx/nginx.conf` | Identify which installed package owns a specific file (`-qf`) |
| `rpm -e package_name` | Erase/uninstall (`-e`) an RPM package |
| `dnf search nginx` | Search configured repositories for packages matching a keyword |
| `dnf install -y nginx` | Install a package and automatically resolve dependencies (`-y` skips confirmation) |
| `dnf remove -y nginx` | Uninstall a package and unused dependencies |
| `dnf update -y` | Upgrade all installed packages to their latest repository versions |
| `dnf repolist` | List all enabled package repositories |

---

## 3. Service Management with `systemd` (`systemctl`)

`systemd` is the init system and service manager (`PID 1`) responsible for booting the OS and managing background daemons.

| Command | Description |
| :--- | :--- |
| `systemctl status nginx` | Check service state (`active/running`, `inactive`, `failed`), PID, and recent log lines |
| `systemctl start nginx` / `systemctl stop nginx` | Start or stop a service immediately for the current session |
| `systemctl restart nginx` | Stop and start a service (kills active connections) |
| `systemctl reload nginx` | Reload configuration files without dropping active connections (if supported) |
| `systemctl enable nginx` | Enable service to start automatically at **system boot** (creates symlink) |
| `systemctl enable --now nginx` | Enable at boot **and** start the service immediately in one command |
| `systemctl disable nginx` | Prevent service from starting automatically at boot |
| `systemctl daemon-reload` | Reload `systemd` manager configuration after creating or editing a `.service` unit file |
| `journalctl -u nginx -f` | Follow (`-f`) live logs for a specific `systemd` unit (`-u`) |

---

## 4. Anatomy of a Custom `systemd` Unit File

Custom service definitions are placed in `/etc/systemd/system/<service-name>.service` (e.g., `/etc/systemd/system/myapp.service`):

```ini
[Unit]
Description=Custom Java / Python Backend Application
After=network.target postgresql.service

[Service]
Type=simple
User=webapp
Group=webapp
WorkingDirectory=/opt/myapp
Environment="APP_ENV=production"
ExecStart=/usr/bin/java -jar /opt/myapp/app.jar
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
* **`[Unit]`:** Metadata and startup ordering (`After=network.target` ensures networking is up first).
* **`[Service]`:** Execution behavior — unprivileged user (`User=`), working directory, environment variables, startup command (`ExecStart`), and automatic crash recovery (`Restart=on-failure`).
* **`[Install]`:** Defines the target runlevel (`multi-user.target` = standard multi-user non-graphical boot) when `systemctl enable` is executed.
