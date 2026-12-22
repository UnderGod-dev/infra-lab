# SSH Lockout and Service Recovery

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
Remote SSH connections from the macOS host (`ssh user@<vm-ip>`) failed immediately with `Connection refused`.

## Diagnosis
* Connected locally via the **VMware Fusion console** (out-of-band access) and verified network interface IP assignment with `ip -br a`.
* Checked `systemd` service status and discovered a key distro difference:
  * **Rocky Linux** manages SSH through a traditional daemon (`sshd.service`).
  * **Ubuntu Server** uses `systemd` socket activation (`ssh.socket` + `ssh.service`). Stopping only `ssh.service` on Ubuntu allows `systemd` to respawn the daemon automatically upon incoming port 22 traffic unless `ssh.socket` is also stopped and disabled.

## Fix
1. Logged into each VM through the VMware Fusion graphical/serial console.
2. Verified current unit state (`systemctl status ssh` / `sshd`).
3. Re-enabled and started the SSH service immediately:
   * **Ubuntu:** `sudo systemctl enable --now ssh.socket ssh.service`
   * **Rocky Linux:** `sudo systemctl enable --now sshd`
4. Verified remote connectivity from macOS Terminal (`ssh user@<vm-ip>`).

## Prevention
* Never modify remote access daemons (`sshd`, firewall rules, network interfaces) without verified out-of-band console access.
* Take a clean baseline VM snapshot prior to service disruption testing.
* Use `systemctl status` to verify both `.service` and `.socket` units when managing services on Debian/Ubuntu systems.

## Commands
```bash
# Check VM IP address
ip -br a

# Ubuntu: simulate full lockout & recover
sudo systemctl disable --now ssh.service ssh.socket
sudo systemctl enable --now ssh.socket ssh.service

# Rocky Linux: simulate lockout & recover
sudo systemctl disable --now sshd
sudo systemctl enable --now sshd
```
