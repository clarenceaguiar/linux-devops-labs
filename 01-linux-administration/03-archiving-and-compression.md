# File Archiving & Compression (`.tar`, `.gz`, `.zip`)

Reference guide covering Linux archiving vs. compression workflows, directory-relative packaging (`-C`), non-destructive archive inspection (`-t`), extraction (`-x`), and round-trip integrity verification.

---

## 1. Archiving vs. Compression Concepts

* **Archiving (`tar`):** Bundles multiple files and directory trees into a single uncompressed container (`.tar`) while preserving permissions, ownership, and timestamps.
* **Compression (`gzip`):** Reduces file size of a single stream/file (`.gz`) using DEFLATE compression (replaces original file in place unless piped).
* **Combined (`tar.gz` / `.tgz`):** First bundles the directory tree with `tar`, then compresses the resulting archive with `gzip` in a single pass (`-z`).

---

## 2. Uncompressed Archives (`tar`)

| Command | Description |
| :--- | :--- |
| `tar -cf project.tar -C /path/to/parent source` | Create (`-c`) archive file (`-f`) after changing to parent directory (`-C`) so paths inside stay clean and relative |
| `tar -tf project.tar` | List (`-t`) archive contents without extracting files to disk |
| `tar -xf project.tar -C tar-restore` | Extract (`-x`) archive contents directly into target directory (`-C tar-restore`) |

---

## 3. Single-File Compression (`gzip` & `gunzip`)

| Command | Description |
| :--- | :--- |
| `gzip sample-copy.csv` | Compress file in place, replacing it with `sample-copy.csv.gz` |
| `gunzip sample-copy.csv.gz` | Decompress `.gz` archive back to its original uncompressed file (`gzip -d` also works) |
| `file sample-copy.csv.gz` | Inspect compression metadata, original filename, timestamp, and uncompressed size |

---

## 4. Compressed Tarballs (`tar.gz`)

| Command | Description |
| :--- | :--- |
| `tar -czf project.tar.gz -C /path/to/parent source` | Create (`-c`) a gzip-compressed (`-z`) tarball (`-f`) using clean relative paths (`-C`) |
| `tar -tzf project.tar.gz` | List (`-t`) contents of a gzip-compressed (`-z`) tarball without extracting |
| `tar -xzf project.tar.gz -C targz-restore` | Extract (`-x`) and decompress (`-z`) a tarball into a specific destination directory (`-C`) |

---

## 5. Cross-Platform Archives (`zip` & `unzip`)

| Command | Description |
| :--- | :--- |
| `zip -r project.zip source` | Recursively (`-r`) package and compress a directory tree into a `.zip` archive |
| `unzip -l project.zip` | List (`-l`) contents, sizes, and timestamps inside a `.zip` archive without extracting |
| `unzip -q project.zip -d zip-restore` | Quietly (`-q`) extract a `.zip` archive into target directory (`-d zip-restore`) |

---

## 6. Clean Tree Listing & Backup Verification

| Command | Description |
| :--- | :--- |
| `find source -type f -printf "%P\n" \| sort` | Print relative file paths (`%P` strips the leading `source/` prefix) sorted alphabetically |
| `diff -r source tar-restore/source` | Recursively verify that extracted directory contents match the original source tree |
