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

## Package Management & Local Repositories

| Task | Ubuntu (`apt` / `dpkg`) | Rocky Linux (`dnf` / `rpm`) |
| :--- | :--- | :--- |
| **Refresh repo metadata** | `sudo apt update` | `sudo dnf makecache` |
| **Install package** | `sudo apt install -y <pkg>` | `sudo dnf install -y <pkg>` |
| **Remove package** | `sudo apt remove -y <pkg>` | `sudo dnf remove -y <pkg>` |
| **List files in package** | `dpkg -L <pkg>` | `rpm -ql <pkg>` |
| **Find package owning a file** | `dpkg -S /usr/bin/ls` | `dnf provides /usr/bin/ls` |
| **Clean package cache** | `sudo apt clean` | `sudo dnf clean all` |
| **Repo configuration path** | `/etc/apt/sources.list.d/*.list` | `/etc/yum.repos.d/*.repo` |
| **Generate local repo index** | `dpkg-scanpackages . /dev/null \| gzip -9c > Packages.gz` | `createrepo_c /path/to/rpms` |
| **Install from single repo** | `sudo apt -o Dir::Etc::sourcelist="sources.list.d/local.list" update` | `sudo dnf --disablerepo="*" --enablerepo="<repo-id>" install -y <pkg>` |

## Networking, DNS & Packet Inspection

| Task | Ubuntu Server | Rocky Linux |
| :--- | :--- | :--- |
| **Show interfaces & IPs** | `ip -br a` | `ip -br a` |
| **Show routing table** | `ip route show` | `ip route show` |
| **List listening TCP/UDP ports** | `ss -tulnp` | `ss -tulnp` |
| **Network configuration tool** | `netplan` (`/etc/netplan/*.yaml`) | `nmcli` (`/etc/NetworkManager/system-connections/`) |
| **Apply network changes** | `sudo netplan apply` | `sudo nmcli con up <conn-name>` |
| **Query DNS A record** | `dig +short example.com A` | `dig +short example.com A` |
| **Capture packets on interface** | `sudo tcpdump -i ens160 -nn 'port 53 or port 443'` | `sudo tcpdump -i ens160 -nn 'port 53 or port 443'` |
