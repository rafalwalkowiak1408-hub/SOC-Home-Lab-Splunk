# SPL queries – SOC home lab

These files reproduce the searches used in my Splunk Enterprise 10.6.2.5 lab on 26 and 28 November 2026. They use SPL (not SPL2). The monitored source was `/var/log/auth.log`, indexed in `linux_auth` with sourcetype `linux_secure`.

## Query index

| File | Purpose | Observed result |
| --- | --- | --- |
| 01 | Confirm log ingestion | 87 events in initial search |
| 02 | Find successful password logins | 2 initial events |
| 03 | Find failed password logins | 0 at baseline, then 1 after test |
| 04 | Extract username and source IP | 1 failed login displayed in a table |
| 05 | Count failures by IP, username and host | 1 initial failed attempt |
| 06 | Detect five or more failures in five minutes | Manual positive and negative tests; scheduled alert triggered at 09:28 UTC on 28 November |
| 07 | Compare successful and failed logins | 1 successful login before 5 failures in visible timeline |
| 08 | Inspect raw SSH session events | Successful session opened and closed before failed attempts |
| 09 | Check later accepted authentication events | 0 matching events in the specified interval |
| 10 | Verify SSH hardening and log ingestion | 1 success, 3 failures, 1 authentication-limit error |
| 11 | Check alert scheduler | 6 successful searches with 0 results each (11:06–11:11 UTC) |

## Running the searches

Open Search & Reporting, paste the contents of an individual `.spl` file into the search bar and run it. Use All time for queries containing explicit time modifiers; for 07 and 08 use a relevant historical time range (the original investigation used a 60-minute window). For other searches choose a suitable time range. Query 06 uses a rolling five-minute interval; replaying it later will not reproduce the historical alert without changing the time bounds. Queries 09–11 preserve the original date syntax; use a UTC search timezone to reproduce the lab, and replace `latest=now` with a fixed end time for historical replay (11:08:45 for 10, 11:11:54 for 11, on 28 November 2026). Results depend on the data retained in the index. These are saved text copies, not a new execution or a deployable Splunk app.

## Alert settings used in the lab

- Name: Potential SSH Brute Force Detection
- Search: 06_ssh_brute_force_detection.spl
- Type: Scheduled, cron `* * * * *` (every minute)
- UI time range: Last 15 minutes; explicit SPL time modifiers set the search to the last five minutes.
- Trigger: Number of Results greater than 0; Once per search
- Throttle: 5 minutes
- Action: Add to Triggered Alerts; Severity: Medium
- Expiry: 24 hours; Permissions: Private

## Limitations

The threshold is grouped by source IP, username and host. It detects repeated failed password logins matching the observed log format, not every authentication failure, distributed attack or password-spraying pattern. A match indicates potential brute force, not proof of account compromise. The negative test and scheduler results apply only to the controlled lab. The scheduled alert depends on a Splunk licence supporting alerting. The search in 09 checks a limited time interval and log source, not all possible evidence of compromise.
