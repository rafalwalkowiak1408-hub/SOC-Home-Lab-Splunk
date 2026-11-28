# SOC Home Lab – SSH Brute Force Detection and Incident Response

**Splunk Enterprise | Linux authentication logs | SPL | Incident triage | SSH hardening**

I built a small SOC home lab to investigate repeated SSH authentication failures. I configured continuous log monitoring in Splunk, created and tested a scheduled detection rule, investigated the resulting alert and strengthened the SSH configuration. The exercise was completed on 26–28 November 2026 in my own VMware environment, with guided learning support.

The main result was a scheduled alert for five failed SSH passwords within five minutes. I traced the activity to my authorised Windows host, found no subsequent successful login in the reviewed interval and verified that SSH security changes did not interrupt legitimate access.

[Incident report (PDF)](Incident_Report_Revised.pdf) · [Technical documentation (PDF)](Technical_Documentation.pdf) · [Evidence index](screenshots/EVIDENCE_INDEX.md)

## 1. Lab architecture

![SOC home lab network and log flow](network_diagram.png)

Ubuntu Server hosted both the SSH service and Splunk Enterprise. I used the VMware host-only network for administration and testing, and NAT for software downloads and updates. Kali Linux and Metasploitable 2 were part of the wider lab but were not used during this SOC incident simulation.

## 2. What I did and why

- Installed Splunk Enterprise on Ubuntu and compared the package SHA-512 checksum with the vendor-provided value before installation.
- Ran Splunk under its dedicated Linux service account rather than root. When access to `/var/log/auth.log` was denied, I used a read-only ACL for that specific file instead of making it publicly readable or granting broad privileges. [Access denied](screenshots/14_Authentication_Log_Access_Denied.png) | [ACL verification](screenshots/15_Authentication_Log_ACL_Configuration.png).
- Configured continuous monitoring of authentication logs in a separate `linux_auth` index using the `linux_secure` source type. The first search returned 87 events. [Input settings](screenshots/17_Splunk_Log_Monitoring_Configuration.png) | [First search](screenshots/18_Splunk_First_SPL_Search.png).
- Used SPL and regex to extract source IP addresses and usernames, group events and identify repeated failures. I chose a scheduled search rather than a real-time search to keep the resource requirements manageable on my lab server.
- Investigated the triggered alert, checked the authentication timeline and identified the source using Windows `ipconfig`. I did not block the address because it was my authorised management endpoint. [Source identification](screenshots/33_Windows_Source_IP_Identification.png) | [Post-test login check](screenshots/32_Splunk_Account_Compromise_Verification.png).
- Backed up the SSH configuration, applied a separate hardening file, validated the syntax and effective settings, reloaded the service and tested both legitimate access and failed authentication.

## 3. Detection rule

```spl
index=linux_auth "Failed password" earliest=-5m latest=now
| rex "Failed password for (?:invalid user )?(?<username>\S+) from (?<src_ip>\S+)"
| stats count as failed_attempts by src_ip username host
| where failed_attempts >= 5
```

The rule groups failures by source IP, target username and host. The threshold of five failures in five minutes was chosen for this controlled test, not as a universal production threshold. The alert runs every minute and triggers when at least one grouped result is returned. A five-minute alert-wide throttle limits duplicate alerts caused by overlapping search windows.

[Detection query](spl_queries/06_ssh_brute_force_detection.spl) | [All SPL queries and alert settings](spl_queries/README.md)

![Scheduled alert triggered](screenshots/28_Splunk_Automated_Alert_Triggered.png)

## 4. Incident investigation and response

The scheduled alert triggered at 09:28 UTC on 28 November 2026. Its results showed five failed SSH password attempts from `192.168.190.1` against `socadmin` on `soc-splunk`. An earlier legitimate session had closed before the failed attempts. A completed follow-up search found no `Accepted` events from 09:27:50 to 09:51:00 in the reviewed index and host.

I classified the alert as a true positive for the simulated detection condition, not a confirmed real-world intrusion. As a preventive improvement, I reduced `MaxAuthTries` from 6 to 3 and disabled direct root login. Password authentication remained enabled for this lab. The changes were validated before and after reloading SSH.

| Validation | Observed result |
|---|---|
| Positive detection | Five failed attempts; scheduled alert triggered |
| Alert timing | About 11 seconds from the last failure to the recorded alert time (one test, not an average) |
| Legitimate access after hardening | Successful SSH login |
| Authentication limit | Server disconnected the client after three failures in one connection |
| Log collection after hardening | Successful login, failures and limit-exceeded event indexed |
| Negative detection | Three failures produced no new alert; six scheduler searches completed successfully with zero matching results |

[Alert results](screenshots/29_Splunk_Alert_Investigation_Results.png) | [SSH settings](configurations/00-lab-hardening.conf) | [Scheduler verification](screenshots/42_Splunk_Final_Scheduler_Verification.png)

![Post-hardening verification in Splunk](screenshots/40_Splunk_Post_Hardening_Verification.png)

## 5. What I learned and what I would improve

The project helped me understand the difference between an authentication failure, an alert and a confirmed compromise. It also showed why checking the service account's permissions and validating changes before reloading a service are important.

For a future version, I would test SSH key-only authentication, cross-connection rate limiting, HTTPS for Splunk Web and ACL persistence after log rotation. I would also add separate detections for password spraying and distributed failures, and review alert-wide suppression so independent events are not missed. MaxAuthTries only limits attempts per connection; it does not prevent all brute-force attempts. The scheduled alert also depends on an eligible Splunk licence. None of these proposed improvements was implemented in this exercise.

## 6. Project files

| File or folder | Contents |
|---|---|
| [Incident_Report_Revised.pdf](Incident_Report_Revised.pdf) | Incident timeline, triage, response and validation |
| [Technical_Documentation.pdf](Technical_Documentation.pdf) | Lab setup, commands, configuration and limitations |
| [network_diagram.png](network_diagram.png) | Network architecture and data flow |
| [screenshots/](screenshots/) | 19 selected evidence captures; original numbering retained |
| [spl_queries/](spl_queries/) | 11 SPL searches and alert documentation |
| [configurations/](configurations/) | SSH hardening configuration and rollback guidance |

All activity was performed against my own laboratory systems. The screenshots are selected from the original captures, with cropping where appropriate. Gaps in the evidence numbering are intentional. The results are specific to this lab and do not represent production SOC experience or a guarantee of detection performance.
