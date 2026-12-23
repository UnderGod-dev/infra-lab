# Provisioning Virtual Disks, LVM, Persistent `fstab` Mounts, and Live Volume Expansion

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
Application storage needed to be provisioned on a secondary virtual disk with the ability to expand capacity online without unmounting filesystems or causing application downtime.

## Diagnosis
* Verified the newly attached `10 GB` block device using `lsblk` (`/dev/sdb` / `/dev/nvme0n2`).
* Standard static partitions cannot easily grow across devices or resize cleanly without manual partition-table surgery; **LVM (`PV → VG → LV`)** abstracts physical storage so logical volumes can expand dynamically while mounted.
* Directly editing `/etc/fstab` without validation risks dropping the host into Emergency Mode on reboot (as seen in Lab 02).

## Fix
1. **Partitioned the Secondary Disk (`fdisk`):** Created a primary Linux LVM partition (`8e` / LVM type).
2. **Built the LVM Stack (`pvcreate` → `vgcreate` → `lvcreate`):** Initialized the physical volume, created volume group `vg_data`, and provisioned a `4G` logical volume (`lv_app`).
3. **Formatted & Mounted Persistently:** Formatted `/dev/vg_data/lv_app` with `mkfs.ext4`, retrieved its `UUID` via `blkid`, backed up `/etc/fstab` (`/etc/fstab.bak`), added the persistent mount entry for `/mnt/app-data`, and validated with `sudo mount -a` prior to any reboot.
4. **Expanded Live Online (`lvextend -r`):** Grew `lv_app` by `+4G` (`4G → 8G`) while mounted and verified zero data loss on `/mnt/app-data/test.txt`.

![lsblk and live lvextend -r output expanding /mnt/app-data to 8G](../assets/01-linux/lvm-live-extend.png)

## Prevention
* **Always pass `-r` (`--resizefs`) to `lvextend`:** Expanding the logical volume without resizing the underlying filesystem (`resize2fs` / `xfs_growfs`) leaves `df -h` unchanged.
* **Always validate `/etc/fstab` with `sudo mount -a` before rebooting** to catch UUID or syntax errors while the host is still reachable.
* **Leave unallocated headroom in Volume Groups** so emergency disk growth takes seconds instead of waiting on hypervisor disk attachment.

## Commands
```bash
# 1. Inspect block devices & partition disk
lsblk
sudo fdisk /dev/sdb          # n -> p -> defaults -> t (8e / Linux LVM) -> w

# 2. Build LVM stack (PV -> VG -> LV)
sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -L 4G -n lv_app vg_data

# 3. Format, get UUID, and test persistent /etc/fstab mount
sudo mkfs.ext4 /dev/vg_data/lv_app
sudo blkid /dev/vg_data/lv_app
sudo mkdir -p /mnt/app-data
sudo cp /etc/fstab /etc/fstab.bak
# Add: UUID=<uuid>  /mnt/app-data  ext4  defaults  0 2
sudo mount -a
df -h /mnt/app-data

# 4. Expand volume + filesystem live while mounted
sudo lvextend -r -L +4G /dev/vg_data/lv_app
df -h /mnt/app-data
```
