# Software Installation on Linux (`apt`, `dpkg`, `.deb`)

Reference guide covering Debian/Ubuntu package repositories, refreshing local indexes (`apt update`), querying installed state vs. repository candidates (`dpkg-query`, `apt-cache`), installing/removing packages, dry-running cleanup (`autoremove`), and inspecting/installing local `.deb` packages.

---

## 1. Repository Configuration & Local Indexes

Repository definitions live in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`. Running `apt update` refreshes the cached index files stored under `/var/lib/apt/lists/`.

| Command | Description |
| :--- | :--- |
| `grep -RhsE '^(deb \|Types:\|URIs:\|Suites:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null` | List active repository entries across both legacy (`.list`) and deb822 (`.sources`) formats |
| `sudo apt update` | Refresh local package indexes from configured mirrors without upgrading packages |
| `find /var/lib/apt/lists -maxdepth 1 -type f \| wc -l` | Count cached repository index files currently stored on disk |

---

## 2. Inspecting Installed State vs. Repository Metadata

* **`dpkg-query` / `dpkg`:** Reads the **local installed database** (`/var/lib/dpkg/status`).
* **`apt` / `apt-cache`:** Queries **repository metadata** alongside installed versions to determine upgrade candidates.

| Command | Description |
| :--- | :--- |
| `dpkg-query -W -f='package=${Package} version=${Version} status=${db:Status-Status}\n' bash` | Query exact installed package name, version, and status in a script-friendly format |
| `apt-cache policy bash` | Compare currently installed version, candidate version, and repository priorities (`500`, `100`) |
| `apt search '^tree$'` | Search package indexes using regex anchors (`^...$`) for an exact package name |
| `apt show tree` | Inspect package details (size, dependencies, section, source repository, description) before installing |
| `dpkg -L tree` | List all files installed on the filesystem by an installed package |

---

## 3. Installing, Removing & Auditing Repository Packages

| Command | Description |
| :--- | :--- |
| `sudo apt install -y tree` | Install a package and resolve dependencies (`-y` confirms automatically) |
| `command -v tree` | Verify the resolved binary path in `$PATH` (`/usr/bin/tree`) |
| `sudo apt remove -y tree` | Remove a package while leaving configuration files behind |
| `sudo apt autoremove --dry-run` | Preview orphaned automatically installed dependencies **without** removing them |
| `hash -r` | Clear the shell's cached command path table after installing or removing binaries |

---

## 4. Inspecting & Installing Local `.deb` Packages (`dpkg-deb`)

Always inspect local `.deb` archives **before** installing them to verify metadata and payload paths.

| Command | Description |
| :--- | :--- |
| `dpkg-deb -I labex-greeter_1.0_all.deb` | Display package control metadata (`Package`, `Version`, `Architecture`, `Description`) |
| `dpkg-deb -c labex-greeter_1.0_all.deb` | List archive contents and target filesystem paths before extraction |
| `sudo apt install -y ./labex-greeter_1.0_all.deb` | Install a local `.deb` file using `apt` (using `./` tells `apt` it is a file path and resolves dependencies) |
| `sudo apt remove -y labex-greeter` | Uninstall the locally installed package by its package name |

* **Note on `_apt` sandbox warning:** When installing a `.deb` inside a user's home directory, `apt` usually emits `N: Download is performed unsandboxed as root...` because the unprivileged `_apt` user lacks read permission inside that folder. The installation still succeeds normally.

---

## 5. Safe Package Verification Workflow

    # 1. Inspect local .deb metadata and payload before installing
    dpkg-deb -I ./app.deb
    dpkg-deb -c ./app.deb

    # 2. Install via apt (resolves dependencies automatically)
    sudo apt install -y ./app.deb

    # 3. Verify installed state and executable lookup
    dpkg-query -W -f='${Package} ${Version} ${db:Status-Status}\n' app
    hash -r && command -v app
