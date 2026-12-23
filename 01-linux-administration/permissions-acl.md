# Shared Team Directory: Users, Groups, `setgid`, Sticky Bit & POSIX ACLs

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
Multiple team members (`alice` and `bob` in group `devs`) needed collaborative read/write access to `/srv/shared`, while an external auditor (`charlie`) needed read-only access without joining `devs`. During testing:
1. Newly created files inside `/srv/shared` inherited the `devs` group via `setgid`, but `bob` still hit `Permission denied` when appending to `alice`’s file.
2. `setfacl` failed initially on Ubuntu Server with `command not found`.
3. `bob` could delete `alice`’s files because he had write permissions on the parent directory `/srv/shared`.

## Diagnosis
* **Default `umask 0022`:** Even with `setgid` (`2770`) forcing group ownership to `devs`, `umask 0022` creates new files with `644` (`-rw-r--r--`), stripping group write (`g+w`) permissions.
* **Missing ACL utilities:** Minimal Ubuntu Server images do not pre-install the `acl` user-space package (`setfacl`/`getfacl`).
* **Directory delete semantics:** In Linux, deleting a file is controlled by write permission on the **parent directory**, not the file itself—allowing any `devs` member to delete another member’s work unless the **sticky bit** is enabled.

## Fix
1. **Group & Directory Setup (`setgid` + Sticky Bit):**
   * Created group `devs` and users `alice`, `bob` (members of `devs`), and `charlie` (non-member).
   * Configured `/srv/shared` ownership (`root:devs`) and permissions (`chmod 3770` = `2` `setgid` + `1` sticky bit + `770` `rwxrwx---`).
2. **Group Write & Default ACLs (`setfacl`):**
   * Installed the `acl` package (`sudo apt install -y acl`).
   * Applied `chmod g+w` and configured a default group ACL (`setfacl -d -m g:devs:rwx /srv/shared`) so future files automatically grant group write access regardless of `umask`.
3. **Read-Only Access for `charlie`:**
   * Granted recursive (`-R`) and default (`-d`) `rx` ACLs for `charlie` (`setfacl -R -m u:charlie:rx /srv/shared` and `setfacl -d -m u:charlie:rx /srv/shared`).
4. **Least-Privilege `sudoers` Rule:**
   * Added a drop-in sudoers rule via `visudo -f /etc/sudoers.d/devs-acl` allowing `alice` to run `/usr/bin/setfacl` without full root privileges.

## Prevention
* Combine **`setgid` (`2`) + sticky bit (`1`) = `3770`** on all multi-user collaboration directories to enforce group inheritance while preventing accidental cross-user file deletion.
* Always configure **default ACLs (`setfacl -d`)** alongside recursive ACLs (`-R`) so newly created files inherit team permissions automatically.
* Always use `visudo -f /etc/sudoers.d/<name>` instead of editing `/etc/sudoers` directly so syntax validation prevents system-wide `sudo` lockouts.

## Commands
```bash
# 1. Create group and users
sudo groupadd devs
sudo useradd -m -s /bin/bash -G devs alice
sudo useradd -m -s /bin/bash -G devs bob
sudo useradd -m -s /bin/bash charlie

# 2. Configure /srv/shared with setgid (2) + sticky bit (1) = 3770
sudo mkdir -p /srv/shared
sudo chown root:devs /srv/shared
sudo chmod 3770 /srv/shared

# 3. Install ACL tools (Ubuntu) and configure team + read-only ACLs
sudo apt update && sudo apt install -y acl
sudo setfacl -R -m g:devs:rwx /srv/shared
sudo setfacl -d -m g:devs:rwx /srv/shared
sudo setfacl -R -m u:charlie:rx /srv/shared
sudo setfacl -d -m u:charlie:rx /srv/shared

# 4. Verify ACLs and scoped sudo access
getfacl /srv/shared
sudo visudo -f /etc/sudoers.d/devs-acl   # alice ALL=(root) NOPASSWD: /usr/bin/setfacl
sudo -l -U alice
```
