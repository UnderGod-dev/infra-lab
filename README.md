# infra-lab

A hands-on logbook of my path from Linux administration to cloud, DevOps and SRE. I break systems on purpose, recover them, and write up what I learned.

Started: December 2026 · Weekly notes in [`journal/`](./journal/)

## Start here
- [SSH lockout and service recovery](./01-linux-administration/ssh-lockout.md)
- [Corrupt fstab and boot recovery](./01-linux-administration/fstab-recovery.md)
- [Shared team directory: permissions, sticky bit, and ACLs](./01-linux-administration/permissions-acl.md)
- [Custom systemd service, timer, and journalctl failure analysis](./01-linux-administration/systemd-timer.md)
- [Virtual disks, LVM, fstab mounts, and live volume expansion](./01-linux-administration/lvm-storage.md)
- [Package management (apt vs. dnf) and local HTTP repository mirror](./01-linux-administration/package-management.md)
- [Subnetting by hand and end-to-end HTTPS packet trace](./01-linux-administration/networking-trace.md)

## Phases

| Phase | Focus | Status |
| :--- | :--- | :--- |
| 01 [Linux Administration](./01-linux-administration/) | systemd, boot recovery, storage, networking, SELinux, SSH hardening | In progress |
| 02 [Cloud Infrastructure](./02-cloud-infrastructure/) | VPC, IAM, compute, Terraform | Planned |
| 03 [DevOps Automation](./03-devops-automation/) | Docker, CI/CD, Ansible, Kubernetes | Planned |
| 04 [SRE & Reliability](./04-sre-reliability/) | Observability, SLOs, chaos, postmortems | Planned |

## Projects
Linked here as they ship.

## Lab environment
VMware Fusion on Apple Silicon (ARM64) · Ubuntu Server and Rocky Linux (SELinux enforcing) · baseline snapshot and `.bak` copies before every break-fix.
Note: images are built multi-arch so they also run on x86 cloud hosts.

## How each lab is written
Symptom → Diagnosis → Fix → Prevention → Commands. See [`templates/lab.md`](./templates/lab.md).

## Reference
[Ubuntu vs. Rocky Linux cheat sheet](./cheat-sheets/ubuntu-vs-rocky.md)
