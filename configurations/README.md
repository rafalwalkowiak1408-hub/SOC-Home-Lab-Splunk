# SSH hardening configuration

## Purpose

This directory contains the OpenSSH server configuration I applied and tested on the Ubuntu SOC lab server (`soc-splunk`) on 28 November 2026. The aim was to reduce authentication attempts per connection and prevent direct root login while retaining authorised administrative access and Splunk monitoring.

## Before and after

| Setting | Before | After |
| --- | --- | --- |
| MaxAuthTries | 6 | 3 |
| PermitRootLogin | prohibit-password | no |
| PubkeyAuthentication | yes | yes |
| PasswordAuthentication | yes | yes |

`00-lab-hardening.conf` reproduces the four settings entered in the lab. It is not a full copy of the server configuration and contains no credentials or keys.

## Deployment (lab procedure)

The following commands were used during the exercise. For a repeat deployment, keep a local VM console open, check that the backup and drop-in names will not overwrite existing files, and confirm that the main configuration includes `/etc/ssh/sshd_config.d/*.conf`. Other settings and Match blocks can affect the effective configuration.

1. Back up the main configuration before making changes:

   ```bash
   sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
   ls -l /etc/ssh/sshd_config*
   ```

2. Create the drop-in with the contents of `00-lab-hardening.conf`:

   ```bash
   sudo nano /etc/ssh/sshd_config.d/00-lab-hardening.conf
   ```

3. Check syntax and effective settings before reloading:

   ```bash
   sudo sshd -t
   sudo sshd -T | grep -E 'maxauthtries|passwordauthentication|permitrootlogin|pubkeyauthentication'
   ```

   Expected effective values:

   ```text
   maxauthtries 3
   permitrootlogin no
   pubkeyauthentication yes
   passwordauthentication yes
   ```

4. Only if validation succeeds, reload SSH and check service status:

   ```bash
   sudo systemctl reload ssh
   sudo systemctl status ssh --no-pager
   ```

5. Test a new authorised SSH connection from the Windows host. Keep the local console available until connectivity is confirmed.

## Observed validation results

| Test | Observed result |
| --- | --- |
| Configuration syntax and effective values | Passed |
| Service reload | Successful; active (running) |
| Authorised SSH login | Successful |
| Three failed password attempts in one connection | Server disconnected the client: Too many authentication failures |
| Splunk ingestion after hardening | One accepted password, three failed passwords and a maximum authentication attempts exceeded event |
| Negative detection test (threshold of five failed passwords in five minutes) | No additional alert |
| Scheduler verification, 11:06–11:11 UTC | Six successful runs; zero result rows each |

Evidence: screenshots 34–42 in the original lab archive; the public evidence selection contains a subset of these. Direct root login denial was verified through the effective configuration, not through a separate root login attempt.

## Rollback (documented, not performed)

The main configuration was not edited in this exercise. To reverse only this lab change, move the drop-in outside the included configuration directory, validate, then reload from the local console. Check that the previous settings are restored before testing a new authorised connection. Do not overwrite an existing rollback file.

```bash
sudo mv /etc/ssh/sshd_config.d/00-lab-hardening.conf /root/00-lab-hardening.conf.rollback
sudo sshd -t
sudo sshd -T | grep -E 'maxauthtries|passwordauthentication|permitrootlogin|pubkeyauthentication'
# Reload only after successful validation and review.
sudo systemctl reload ssh
sudo systemctl status ssh --no-pager
```

The main configuration backup is available separately on the lab VM. Restoring that backup is unnecessary for the drop-in-only change unless the main file was also changed.

## Limitations and future improvements

- MaxAuthTries limits authentication attempts per connection, not per source IP. It does not stop repeated connections or distributed attacks.
- Password authentication remains enabled deliberately for the lab. In a production environment, test key-based authentication and recovery access before considering disabling password authentication.
- The source address was an authorised Windows host; it was not blocked.
- Consider rate limiting, source-based access restrictions, and stronger authentication in an appropriate production design. These are recommendations, not changes implemented in this lab.
- The existing Splunk rule detects failed passwords for the same source IP, account and host; it does not cover every authentication method or attack pattern.
