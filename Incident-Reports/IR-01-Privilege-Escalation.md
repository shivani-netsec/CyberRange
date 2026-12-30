# Incident Report 01: Windows Account Privilege Escalation



## 1. Incident Overview



| Field | Details |
|---|---|
| Incident ID | IR-01 |
| Incident Type | Unauthorized Privilege Escalation Simulation |
| Severity | High |
| Target | Windows 10 |
| Account | SOC_Test |
| SIEM | Wazuh |
| Status | Resolved |
| Environment | Controlled Virtual Lab |



## 2. Objective



To simulate suspicious local account creation and administrator group modification, monitor the activity using Wazuh, investigate the generated security events, and perform remediation.



## 3. Attack Simulation



The following activities were performed in the controlled lab:



1. Created a local Windows account named `SOC_Test`.

2. Added `SOC_Test` to the local Administrators group.

3. Monitored the resulting Windows security events in Wazuh.



## 4. Detection and Analysis



| Windows Event ID | Description | Observation |
|---|---|---|
| 4720 | User account created | Account creation detected |
| 4732 | Member added to security-enabled local group | Administrator group modification detected |
| 4672 | Special privileges assigned to new logon | Privileged logon activity observed |



Wazuh successfully collected the relevant security events from the Windows endpoint.





## 5. Investigation Findings



- A new local account, `SOC_Test`, was created.

- The account was added to the local Administrators group.

- Wazuh recorded the account creation and group membership modification.

- The activity demonstrated how account and privilege changes can be monitored by a SOC analyst.



## 6. Remediation



The following remediation steps were performed:



1. Removed `SOC_Test` from the Administrators group.

2. Checked the account's group membership.

3. Verified that the account was no longer a member of Administrators.



## 7. Final Status



**Resolved.**



The simulated privilege escalation was successfully investigated and remediated. Wazuh provided visibility into account creation and administrator group membership changes.



## 8. Evidence



- `02-Account-Creation-4720.png`

- `03-Privilege-Escalation-4732.png`

- `04-Privileged-Logon-4672.png`

- `08-Privilege-Removal-Remediation.png`



## 9. Skills Demonstrated



- Windows Security Event Analysis

- Wazuh SIEM Monitoring

- Account Management Investigation

- Privilege Escalation Monitoring

- Incident Response

- Security Remediation
