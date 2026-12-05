# Linux Filesystems, Disk Management & Persistent Mounting (`/etc/fstab`)

Reference guide covering the Linux storage stack, block device inspection, disk space vs. directory usage auditing (`df` vs. `du`), virtual filesystem creation (`mkfs.ext4`), loop mounting, and persistent mount configuration via `/etc/fstab`.

---

## 1. The Linux Storage Stack

On physical or cloud block devices, storage layers follow a standard hierarchy from hardware to directory tree:

    disk device (/dev/nvme0n1) -> partition table (GPT/MBR) -> partition (/dev/nvme0n1p3) -> filesystem (ext4/xfs/vfat) -> mount point (/)

---

## 2. Inspecting Block Devices, Partitions & Mounts

| Command | Description |
| :--- | :--- |
| `lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS` | List block devices, partitions, sizes, filesystem types, and active mount points in a tree view |
| `findmnt -T /home/labex/project` | Identify which filesystem and block device backs a specific target directory (`-T`) |
| `sudo blkid` | Display block device attributes including stable **UUID**, `PARTUUID`, `TYPE`, and `LABEL` |
| `sudo blkid -s UUID -o value virtual.img` | Extract only the raw UUID value (`-s UUID -o value`) for scripting or `/etc/fstab` entries |
| `sudo fdisk -l` | Display partition tables, sector sizes, and disk geometry across all attached disks |
| `sudo wipefs virtual.img` | Inspect existing filesystem or partition-table signatures/offsets (runs read-only without flags) |

---

## 3. Disk Usage vs. File Usage (`df` & `du`)

* **`df` (Disk Free):** Reports filesystem-wide block allocation from superblock metadata.
* **`du` (Disk Usage):** Walks directory trees to measure space consumed by specific files and folders.
* **Sparse vs. Apparent Size:** Files created with `truncate` allocate logical size without immediately consuming physical disk blocks (`du -sh` shows `12K` actual disk blocks vs. `7.1M` with `--apparent-size`).

| Command | Description |
| :--- | :--- |
| `df -h /home/labex/project` | Display human-readable (`-h`) total, used, and available space on the mounted filesystem |
| `du -sh usage` | Show total summarized (`-s`) physical disk usage (`-h`) of a directory |
| `du -h --apparent-size --max-depth=1 usage` | Measure logical/apparent file sizes one directory level deep |
| `du -ah --apparent-size usage \| sort -rh \| head -n 5` | Find the top 5 largest files/subdirectories sorted in reverse human-readable order (`-rh`) |

---

## 4. Creating & Mounting Virtual Filesystems (`mkfs` & `loop`)

Using a disk image file and a **loop device** allows safe testing of formatting and mounting without touching physical partitions:

| Command | Description |
| :--- | :--- |
| `truncate -s 128M virtual.img` | Create a sparse `128 MiB` raw disk image file |
| `sudo mkfs.ext4 -F -L LABEXDATA virtual.img` | Format the image with an `ext4` filesystem, force (`-F`) on non-block file, and assign label `LABEXDATA` |
| `sudo mkdir -p /mnt/labex-virtual` | Create the target mount point directory |
| `sudo mount -o loop virtual.img /mnt/labex-virtual` | Attach the image via a kernel loop device (`-o loop`) and mount it |
| `sudo umount /mnt/labex-virtual` | Safely unmount the filesystem (never unmount while a shell's `PWD` is inside the mount point) |

---

## 5. Persistent Mounts & `/etc/fstab` Structure

`/etc/fstab` defines filesystems mounted automatically at boot. Using **UUIDs** instead of device names (`/dev/sda1`) prevents boot failures if device enumeration order changes.

* **Inspect active non-comment entries:**

      grep -Ev '^\s*(#|$)' /etc/fstab

### The Six Columns of `/etc/fstab`

| Field | Example (Physical Disk) | Example (Loop Image) | Purpose |
| :--- | :--- | :--- | :--- |
| **1. `source`** | `UUID=612e5dfb-af63-...` | `/path/to/virtual.img` | Block device UUID, `LABEL=`, or image path |
| **2. `mount-point`** | `/mnt/data` | `/mnt/labex-virtual` | Target directory where the filesystem attaches |
| **3. `filesystem-type`** | `ext4` | `ext4` | Filesystem driver (`ext4`, `xfs`, `vfat`, `swap`) |
| **4. `options`** | `defaults,nofail` | `loop,nofail` | Mount flags (`nofail` prevents boot hang if disk is missing) |
| **5. `dump`** | `0` | `0` | Legacy backup utility flag (`0` = disabled) |
| **6. `fsck-order`** | `2` | `2` | Boot-time filesystem check priority (`1` for `/`, `2` for other disks, `0` to skip) |

### Safe Validation & Testing Workflow

Always validate custom `fstab` entries before modifying `/etc/fstab` to avoid unbootable systems:

    # 1. Verify syntax and mount options on a staging fstab file
    findmnt --verify --tab-file practice-fstab

    # 2. Test mounting directly from the custom tab file (-T)
    sudo mount -T practice-fstab /mnt/labex-virtual
