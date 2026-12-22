# Ubuntu Server vs. Rocky Linux Cheat Sheet

A running reference of operational differences observed across Debian-based (**Ubuntu Server**) and RHEL-based (**Rocky Linux**) systems.

| Area | Ubuntu Server | Rocky Linux |
| :--- | :--- | :--- |
| **Default Server ISO** | CLI / terminal only | DVD ISO defaults to GNOME GUI (`graphical.target`); Minimal ISO is CLI-only |
| **Switch to Headless CLI** | Default (`multi-user.target`) | `sudo systemctl set-default multi-user.target` |
| **SSH Service Unit** | `ssh.service` + `ssh.socket` (socket-activated) | `sshd.service` (standard daemon) |
| **Mandatory Access Control** | AppArmor | SELinux (`enforcing` by default; requires `touch /.autorelabel` after offline file edits) |
| **Emergency Mode (`sulogin`)** | Drops to root shell with Enter when `root` has no password | Locks console (`root account is locked`) unless a `root` password is set or bypassed via GRUB (`init=/bin/bash` / `rd.break`) |
| **Package Manager** | `apt` | `dnf` |
| **Network Configuration** | Netplan (`/etc/netplan/*.yaml`) | NetworkManager (`nmcli` / `/etc/NetworkManager/system-connections/`) |
