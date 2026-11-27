# Linux Filesystem Hierarchy, File Inspection & Links

Reference notes covering the Linux Filesystem Hierarchy Standard (FHS), metadata/inode inspection, hard vs. symbolic links, and file comparison workflows.

---

## 1. Linux Filesystem Hierarchy Standard (FHS)

Every file and device in Linux resides under a single inverted tree rooted at `/`:

| Directory | Purpose & Contents |
| :--- | :--- |
| **`/`** | Root directory — top-level entry point of the entire filesystem |
| **`/etc`** | System-wide configuration files (e.g., `/etc/passwd`, `/etc/fstab`, Nginx/SSH configs) |
| **`/home`** | Personal home directories for standard non-root users (`/home/<username>`) |
| **`/tmp`** | Temporary files created by applications and users (usually cleared on reboot) |
| **`/usr`** | Userland read-only binaries, libraries, and shared system resources (`/usr/bin`, `/usr/local`) |
| **`/var`** | Variable data that changes continuously during operation, such as logs (`/var/log`), caches, and spool files |

---

## 2. File Content Preview & Identification

| Command | Description |
| :--- | :--- |
| `nl -ba file.txt` | Number all lines (`-b a`, including empty lines) in a file |
| `head -n 2 file.txt` | Output the first `2` lines of a file |
| `tail -n 1 file.txt` | Output the last `1` line of a file (use `-f` to follow live log updates) |
| `find . -type f -name "*.txt"` | Recursively search from current directory (`.`) for regular files (`-type f`) matching `*.txt` |
| `file file.txt` | Determine actual file type via magic bytes rather than file extension |

---

## 3. Metadata, Inodes & File Links

In Linux, filenames are pointers mapped to an **inode** (which stores ownership, permissions, timestamps, size, and disk block pointers).

| Command | Description |
| :--- | :--- |
| `stat file.txt` | Display complete file metadata, timestamps (`Access`, `Modify`, `Change`), size, and inode number |
| `stat -c 'name=%n type=%F size=%s inode=%i links=%h' file.txt` | Custom-formatted metadata output using format specifiers |
| `ls -li file.txt` | List file details including its **inode number** (`-i`) and hard link count |
| `ln source.txt hard-link.txt` | Create a **Hard Link** pointing directly to the same inode as `source.txt` (survives if `source.txt` is deleted) |
| `ln -s source.txt symbolic-link.txt` | Create a **Symbolic (Soft) Link** pointing to the path of `source.txt` (breaks if target is moved/deleted) |
| `readlink symbolic-link.txt` | Print the resolved target path of a symbolic link |

---

## 4. Configuration Generation & Diff Comparison

| Command | Description |
| :--- | :--- |
| `printf 'mode=production\nport=8080\n' > app.conf` | Reliably write formatted multi-line configuration strings to a file |
| `diff -u version-a/app.conf version-b/app.conf` | Compare two files in **Unified format** (`-u`), standard for Git patches (`-` removed, `+` added) |
| `diff -q version-a/app.conf version-b/app.conf` | Brief output (`-q`): report only whether files differ without printing line changes |
| `diff -r version-a version-b` | Recursively (`-r`) compare all files across two directories |
