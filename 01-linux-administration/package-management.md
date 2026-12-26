# Package Management (`apt` vs. `dnf`) and Local HTTP Repository Mirror

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server · Rocky Linux  
**Date:** December 2026  

## Symptom
Hosts in isolated or air-gapped environments need to install packages and resolve dependencies without internet access, while administrators must reliably audit installed package files and binary ownership across both Debian-based (`apt`/`dpkg`) and RHEL-based (`dnf`/`rpm`) distributions.

## Diagnosis
* Package manager syntax and low-level inspection tools differ across distributions (`apt`/`dpkg` on Ubuntu vs. `dnf`/`rpm` on Rocky Linux).
* Pointing a host to an internal package directory requires generating valid repository metadata (`repodata/` via `createrepo_c` on Rocky Linux, or `Packages.gz` via `dpkg-scanpackages` on Ubuntu) and serving it over HTTP so package managers can resolve dependencies cleanly.
* External repositories remain enabled by default in `/etc/yum.repos.d/`, which can mask whether a package actually came from a local mirror unless explicitly isolated during testing.

## Fix
1. **Cross-Distro Package Auditing (`apt`/`dpkg` vs. `dnf`/`rpm`):** Verified metadata refresh, installation, removal, installed file listing (`dpkg -L` vs. `rpm -ql`), and binary-to-package ownership lookups (`dpkg -S` vs. `dnf provides`).
2. **Downloaded RPMs & Built Local Metadata (`createrepo_c`):** Downloaded `tree` and its dependencies locally, indexed the directory with `createrepo_c`, and served it over HTTP using `python3 -m http.server 8080`.
3. **Configured Client Repo (`/etc/yum.repos.d/local-http.repo`):** Added a custom `[local-http-mirror]` repository definition pointing `baseurl` to the Rocky VM's internal HTTP endpoint.
4. **Isolated & Verified Installation:** Cleared `dnf` cache (`dnf clean all`) and installed `tree` using `--disablerepo="*" --enablerepo="local-http-mirror"` to prove 100% of packages came from the local mirror, then verified installed files with `rpm -ql tree`.

![Local HTTP repository mirror install and package verification](../assets/01-linux/package-repo-mirror.png)

## Prevention
* **Test local mirrors with `--disablerepo="*"`:** Always isolate the target repository during validation so `dnf` cannot silently fall back to public internet mirrors.
* **Regenerate repository metadata after adding packages:** Re-run `createrepo_c --update <repo-dir>` whenever new `.rpm` files are added, or clients will not see the updated packages.
* **Enable `gpgcheck=1` in production:** While `gpgcheck=0` works for quick internal lab testing, always sign custom RPMs or import vendor GPG keys in production repositories to prevent tampered package installs.

## Commands
```bash
# 1. Cross-distro package inspection comparison
# Ubuntu (apt / dpkg)               # Rocky Linux (dnf / rpm)
sudo apt update                     sudo dnf makecache
sudo apt install -y tree            sudo dnf install -y tree
dpkg -L tree                        rpm -ql tree
dpkg -S /usr/bin/ls                 dnf provides /usr/bin/ls

# 2. Download RPMs, generate repo metadata, and serve over HTTP (Rocky Linux)
sudo dnf install -y createrepo_c yum-utils
mkdir -p /srv/local-repo && cd /srv/local-repo
dnf download --resolve tree
createrepo_c /srv/local-repo
python3 -m http.server 8080 &

# 3. Configure local HTTP repository client
sudo tee /etc/yum.repos.d/local-http.repo > /dev/null << 'REPO'
[local-http-mirror]
name=Local HTTP Mirror
baseurl=http://<YOUR-ROCKY-IP>:8080
enabled=1
gpgcheck=0
REPO

# 4. Clear cache, install exclusively from local mirror, and verify
sudo dnf clean all
sudo dnf --disablerepo="*" --enablerepo="local-http-mirror" install -y tree
rpm -ql tree
dnf provides /usr/bin/ls
```
