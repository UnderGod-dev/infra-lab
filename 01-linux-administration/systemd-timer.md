# Custom `systemd` Service, Timer, and `journalctl` Failure Analysis

**Phase:** 01 — Linux Administration  
**Distros:** Ubuntu Server  
**Date:** December 2026  

## Symptom
After deploying a broken script revision to `/usr/local/bin/hello.sh`, `systemctl start hello.service` failed immediately with:
`Job for hello.service failed because the control process exited with error code.`
Running `systemctl reset-failed` and `systemctl restart hello.service` continued to fail until the underlying script was repaired.

## Diagnosis
* Inspected service status and detailed `systemd` journal logs using `journalctl -u hello.service -xe --no-pager`.
* Located the exact root cause in the unit log stream:
  `hello.sh[7160]: /usr/local/bin/hello.sh: line 3: /nonexistent/broken-command: No such file or directory`
  `hello.service: Main process exited, code=exited, status=127/n/a`
* Confirmed that `systemctl reset-failed` only clears `systemd`’s in-memory failure counter—it does not revert or fix broken files on disk.

![journalctl output capturing exit code 127 failure](../assets/01-linux/systemd-journalctl-failure.png)

## Fix
1. Restored `/usr/local/bin/hello.sh` with a valid executable command (`echo "Hello from systemd! Host=$(hostname) Time=$(date -Is)"`).
2. Cleared the failed unit state using `sudo systemctl reset-failed hello.service`.
3. Triggered `sudo systemctl start hello.service` and verified `status=0/SUCCESS` in `systemctl status hello.service` and `systemctl list-timers --all`.

## Prevention
* Validate shell scripts with `bash -n /path/to/script.sh` (syntax check) and test manual execution before reloading or restarting `systemd` units.
* Include `OnFailure=` alerting hooks or `Restart=` policies when deploying critical production services.
* Always use `journalctl -u <unit> -xe` rather than guessing from generic `systemctl` exit messages.

## Commands
```bash
# 1. Create executable worker script
sudo tee /usr/local/bin/hello.sh > /dev/null << 'SCRIPT'
#!/usr/bin/env bash
echo "Hello from systemd! Host=(hostname) Time=(date -Is)"
SCRIPT
sudo chmod 755 /usr/local/bin/hello.sh

# 2. Reload systemd, enable timer, and verify schedule
sudo systemctl daemon-reload
sudo systemctl enable --now hello.timer
systemctl list-timers --all | grep hello

# 3. Inspect logs and recover from failed state (exit status 127)
journalctl -u hello.service -xe --no-pager
sudo systemctl reset-failed hello.service
sudo systemctl start hello.service
```
