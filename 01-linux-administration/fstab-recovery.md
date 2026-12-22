# Corrupt `/etc/fstab` and Boot Recovery

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
After injecting a non-existent `UUID` entry into `/etc/fstab` and rebooting:
* **Ubuntu Server** timed out waiting for the block device and dropped into Emergency Mode (`Give root password for maintenance` / press Enter for shell).
* **Rocky Linux** dropped into Emergency Mode, but pressing Enter looped endlessly without opening a shell because the `root` account was locked (`Cannot open access to console, the root account is locked`).

## Diagnosis
* `systemd` blocks normal multi-user boot when a non-`nofail` filesystem entry in `/etc/fstab` cannot be mounted within the 90-second device timeout.
* In Emergency Mode, the root filesystem (`/`) is mounted **read-only**, preventing edits to `/etc/fstab` until remounted read-write.
* On Rocky Linux, because no `root` password was set during installation, `sulogin` refused console access—requiring a GRUB boot parameter override (`init=/bin/bash`) to bypass `systemd` and drop directly into a root shell.

## Fix

### Ubuntu Server (Emergency Mode)
1. Entered the emergency shell from the VMware console.
2. Remounted root filesystem as read-write:
   ```bash
   mount -o remount,rw /
   ```
3. Restored the backup configuration (`cp /etc/fstab.bak /etc/fstab`) and rebooted.

### Rocky Linux (GRUB `init=/bin/bash` Override)
1. Restarted the VM and interrupted the GRUB menu countdown (`e` to edit boot entry).
2. Located the `linux` kernel line and appended `init=/bin/bash` (replacing `ro` with `rw` or remounting after boot), then booted with `Ctrl + x`.
3. Remounted `/` as read-write (`mount -o remount,rw /`) and restored `/etc/fstab` from `/etc/fstab.bak`.
4. Set a `root` password (`passwd root`) to prevent future `sulogin` lockouts, and created `/.autorelabel` so SELinux contexts stay valid on reboot.
5. Force-restarted the VM cleanly from VMware Fusion after exiting `init=/bin/bash` (which intentionally triggers an `Attempted to kill init!` panic once changes are flushed to disk).

## Prevention
* Always create a backup (`sudo cp /etc/fstab /etc/fstab.bak`) before modifying filesystem mounts.
* Always test changes with `sudo mount -a` before rebooting—any syntax or UUID errors appear immediately while the system is still online.
* Append `nofail` to non-critical secondary mounts in `/etc/fstab` so missing external disks never stall OS boot.

## Commands
```bash
# Backup and validate fstab safely
sudo cp /etc/fstab /etc/fstab.bak
sudo mount -a

# Recovery inside Emergency Mode or init=/bin/bash
mount -o remount,rw /
cp /etc/fstab.bak /etc/fstab
touch /.autorelabel   # Rocky Linux / RHEL SELinux relabeling
```
