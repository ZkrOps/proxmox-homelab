# Proxmox Homelab

A personal homelab running Proxmox VE, built to practice virtualization, Linux system administration, and  infrastructure hardening. Currently hosts a self-hosted Jellyfin media server, with more services planned.

## Why this exists

I wanted a real environment to practice server administration, virtualization, and security hardening beyond tutorials, using an old PC as a dedicated home server instead of running services directly on Vmware or VirtualBox.

## Hardware

This environment is used as a personal home server running self-hosted services.

* **OS** : [Proxmox VE 9.2](https://www.proxmox.com/en/proxmox-virtual-environment) (hypervisor), with services running in LXC containers
* **Hardware** : Physical PC (homelab)
* **Processor** : [AMD Ryzen 5 3600](https://www.amazon.ca/AMD-Ryzen-3600-12-thread-processor/dp/B07STGGQ18)
* **Memory** : G.Skill 32 GB DDR4 (2133 MHz)
* **Storage** :
   * [Western Digital 1TB WD Blue 3D NAND SSD](https://www.amazon.ca/Blue-NAND-1TB-SSD-WDS100T2B0A/dp/B073SBQMCX) — media library storage
   * [WD_BLACK 1TB SN770 NVMe](https://www.amazon.ca/WD_BLACK-SN770-Internal-Gaming-Solid/dp/B09QV692XY) — Proxmox boot/VM storage
* **Services** :
   * [Jellyfin](https://jellyfin.org/) — media server (LXC container)

## Architecture

- Proxmox VE installed on the NVMe drive (bare metal hypervisor)
- SATA SSD mounted on the host and bind-mounted into containers as needed
- Jellyfin running in an LXC container, media library mounted from the SATA drive
- Network: LAN-only for now, no ports forwarded to the internet

## Services

### Jellyfin (media server)

- Deployed as an LXC container using the [Proxmox VE Community Scripts](https://community-scripts.github.io/ProxmoxVE/) Jellyfin script
- Media library bind-mounted from the host's SATA SSD, so the container doesn't duplicate storage
- No hardware transcoding available (Ryzen 3600 has no iGPU) relies on client direct play
- Access is LAN-only for now; no reverse proxy or remote access configured yet

## Hardening decisions

<!-- Document what you did AND why, that "why" is what makes this read like engineering rather than a checklist -->

- [ ] Switched Proxmox to the no-subscription repo for updates without a paid license
- [ ] Root SSH login disabled / key-based auth enforced
- [ ] Proxmox web UI (port 8006) not exposed outside LAN
- [ ] Automatic security updates enabled on host
- [ ] `vzdump` backups scheduled for container configs
- [ ] (Later) Remote access via Tailscale/WireGuard instead of port forwarding

## Lessons learned / gotchas

- Proxmox ships with the `pve-enterprise` and `ceph-squid` repos enabled by default, both require a paid subscription and fail on `apt update` without one. Disabled both and added the free `pve-no-subscription` repo instead. See [initial-configuration.md](/docs/initial-configuration.md) for the full walkthrough.
- Device naming isn't stable: with the install USB still plugged in, it claimed `/dev/sdb`, bumping the actual media SSD to `/dev/sda`. Always confirm with `lsblk`/`blkid` before mounting, wiping, or partitioning anything, never assume the device letter.
- The media SSD had a leftover 1GB `vfat` EFI System Partition from an earlier OS install, sitting before the data partition. Reclaiming that space into the main partition would've meant shifting the entire ~930GB filesystem; decided a full wipe and fresh single partition was simpler than preserving the odd two-partition layout.
- `parted` isn't installed by default on a minimal Proxmox image (`apt install -y parted` first).

## Roadmap

- [ ] Deploy Jellyfin via the Proxmox VE Community Scripts, bind-mount `/mnt/media` into the container
- [ ] Baseline hardening: SSH key-only auth, disable root login, automatic security updates, `vzdump` backup schedule
- [ ] Remote access via Tailscale/WireGuard (LAN-only for now)
- [ ] Add a second service
- [ ] Automate config with Ansible
- [ ] Add architecture diagram

## Progress log

- **2026-07-31**: Created Proxmox install USB, began install on NVMe drive.
- **2026-07-31**: Completed Proxmox VE install on NVMe. Fixed APT repos (disabled `pve-enterprise`/`ceph-squid`, added `pve-no-subscription`), ran a full system upgrade, rebooted for kernel/microcode update.
- **2026-07-31**: Identified and wiped the SATA SSD (found a leftover EFI partition from a prior OS install), reformatted as a single ext4 partition, mounted at `/mnt/media` and made persistent via `/etc/fstab`.