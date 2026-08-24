# Initial Configuration — Proxmox VE Setup

This document covers the initial post-install configuration decisions made on the Proxmox VE host. Proxmox was installed via the standard graphical installer onto the NVMe drive. For the installation steps, see [Proxmox's own installation docs](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#chapter_installation). This doc picks up from the first post-install configuration issue. For the high-level overview, hardware, and architecture, see the main [README](./README.md).

---

## 1. Fixing the APT repositories

Ran an initial update and hit an error: `TASK ERROR: command 'apt-get update' failed: exit code 100'`.

**Diagnosis:** the node use by default the `pve-enterprise` and `ceph-squid` (enterprise) repositories that are enabled but both require a paid Proxmox subscription and fail without one.

**Fix:**
* Navigated to **Node → Updates → Repositories**.
* Disabled the `pve-enterprise` repository (`/etc/apt/sources.list.d/pve-enterprise.sources`).
* Disabled the `ceph-squid` enterprise repository, unused on a single-node setup without Ceph.
* Added the **No-Subscription** repository via **Add**, giving APT a free source to pull Proxmox updates from.
* Re-ran the update, which then succeeded.

![update-error](/docs/images/proxmox-initial-configuration/update-error.png)
![disable-repo](/docs/images/proxmox-initial-configuration/disable-repo.png)
![adding-no-sub-repo](/docs/images/proxmox-initial-configuration/adding-no-sub-repo.png)

## 2. Network configuration


* Host IP: `192.168.0.50/24`, gateway `192.168.0.1`
* Static IP set in Proxmox network config chosen so the web UI stays reachable at a fixed address.

![network-config](/docs/images/proxmox-initial-configuration/network-config.png)
---

## 3. Mounting the SATA SSD (media storage)

The media library was previously stored on a separate SATA SSD used as data storage under Ubuntu Server. It was left physically connected throughout the Proxmox install rather than disconnected.

Original plan was to preserve the existing ext4 partition and its data untouched. While identifying the drive, found it had two partitions: a 930.5G ext4 data partition and a leftover 1GB vfat EFI System Partition from an earlier OS install on the same disk. Reclaiming that 1GB into the data partition would have meant shifting the entire 930GB filesystem (the EFI partition sat before the data partition on disk). Not worth the risk for 1GB. So rather than keep the odd two-partition layout, I decided to wipe the disk entirely and start with a clean single partition instead. The media library can be re-added afterward, so preserving the existing data wasn't essential.

Steps taken, from the shell :

* Identified the drive and confirmed it wasn't touched by the install:
  
```bash
lsblk
```

* Wiped filesystem signatures from both existing partitions and the disk itself:
  
```bash
wipefs -a /dev/sda1
wipefs -a /dev/sda2
wipefs -a /dev/sda
```

* Created a fresh GPT partition table with a single partition spanning the full disk:
  
```bash
parted /dev/sda mklabel gpt
parted /dev/sda mkpart primary ext4 0% 100%
```

* Formatted the new partition as ext4:
  
```bash
mkfs.ext4 /dev/sda1
```

* Retrieved the new filesystem UUID:
  
```bash
blkid /dev/sda1
```

* Created a mount point and mounted it:
  
```bash
mkdir /mnt/media
mount /dev/sda1 /mnt/media
```

* Made the mount persistent across reboots by adding it to /etc/fstab, using the filesystem's UUID rather than the device name, since device letters can shift between boots :

```bash  
UUID=126670ac-f8a0-469e-ac9f-0a2d90768a08 /mnt/media ext4 defaults 0 2
```

* Verified mount clean, ~931G available, empty:

```bash
mount -a
df -h
ls /mnt/media
```

![wiped-disk](/docs/images/proxmox-initial-configuration/wiped-disk-sda.png)
![create-partition](/docs/images/proxmox-initial-configuration/create-format-partition.png)
![UUID](/docs/images/proxmox-initial-configuration/UUID-verification.png)


