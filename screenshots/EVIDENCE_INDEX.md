# Evidence index

SOC Home Lab — SSH Brute Force Detection and Incident Response Using Splunk

These 19 screenshots document the authorized lab exercise of 26–28 November 2026. Original evidence numbering is retained; gaps are intentional. Screenshots were cropped where appropriate to improve readability or remove unrelated desktop/browser information. The technical contents were not changed. All IP addresses shown are lab addresses. Evidence 31 is a search preview, not a completed search; evidence 32 is the completed follow-up check.

| Evidence | Description |
|---|---|
| [03_Ubuntu_Server_Network_Configuration.png](03_Ubuntu_Server_Network_Configuration.png) | Ubuntu interface addressing and routing for NAT and host-only networks. |
| [07_Splunk_Package_Integrity_Verification.png](07_Splunk_Package_Integrity_Verification.png) | Downloaded package SHA-512 digest compared with the published digest. |
| [12_Splunk_Least_Privilege_Verification.png](12_Splunk_Least_Privilege_Verification.png) | Splunk daemon running under the dedicated splunk account. |
| [14_Authentication_Log_Access_Denied.png](14_Authentication_Log_Access_Denied.png) | Initial access-denied result when the service account tried to read auth.log. |
| [15_Authentication_Log_ACL_Configuration.png](15_Authentication_Log_ACL_Configuration.png) | Read-only ACL granted to splunk and successful read test. |
| [17_Splunk_Log_Monitoring_Configuration.png](17_Splunk_Log_Monitoring_Configuration.png) | File monitor settings: auth.log, linux_secure and linux_auth. |
| [18_Splunk_First_SPL_Search.png](18_Splunk_First_SPL_Search.png) | Initial indexed authentication events returned by SPL. |
| [23_Splunk_Regex_Field_Extraction.png](23_Splunk_Regex_Field_Extraction.png) | Regex extraction of username and source IP from a failed SSH login. |
| [27_Splunk_Alert_Configuration.png](27_Splunk_Alert_Configuration.png) | Alert trigger condition, five-minute throttling and Medium severity action. |
| [28_Splunk_Automated_Alert_Triggered.png](28_Splunk_Automated_Alert_Triggered.png) | Automatic alert trigger history showing 09:28 UTC. |
| [29_Splunk_Alert_Investigation_Results.png](29_Splunk_Alert_Investigation_Results.png) | Scheduled alert result: five failed attempts from the same source, user and host. |
| [31_Splunk_SSH_Session_Investigation.png](31_Splunk_SSH_Session_Investigation.png) | SSH session timeline, including session closure before the failed attempts (search preview). |
| [32_Splunk_Account_Compromise_Verification.png](32_Splunk_Account_Compromise_Verification.png) | Completed search showing no Accepted events in the specified post-test interval. |
| [33_Windows_Source_IP_Identification.png](33_Windows_Source_IP_Identification.png) | Windows VMnet1 interface matching the laboratory source IP. |
| [36_SSH_Hardening_Configuration_Validation.png](36_SSH_Hardening_Configuration_Validation.png) | SSH syntax and effective configuration checks before service reload. |
| [39_SSH_Authentication_Limit_Enforcement.png](39_SSH_Authentication_Limit_Enforcement.png) | Successful authorized login and server disconnect after three failed attempts. |
| [40_Splunk_Post_Hardening_Verification.png](40_Splunk_Post_Hardening_Verification.png) | Indexed post-hardening events including the authentication limit error. |
| [41_Splunk_Negative_Detection_Test.png](41_Splunk_Negative_Detection_Test.png) | Alert history observed at approximately 11:10 UTC; no second alert. |
| [42_Splunk_Final_Scheduler_Verification.png](42_Splunk_Final_Scheduler_Verification.png) | Six successful scheduler runs with zero matching results; confirms the negative test. |
