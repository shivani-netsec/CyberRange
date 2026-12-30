# SOC Cyber Range Lab - Project Workflow



## 1. Lab Preparation

- Created four virtual machines using VirtualBox.

- Configured NAT and Host-only networking.

- Installed and configured Wazuh SIEM.

- Connected the Windows endpoint to Wazuh.

- Installed Sysmon for additional endpoint monitoring.

- Deployed DVWA using Docker.



## 2. Attack Simulation



| No. | Activity | Tool |
|---|---|---|
| 1 | Failed Windows login attempts | Windows |
| 2 | Local account creation | Windows |
| 3 | Administrator group modification | Windows |
| 4 | Network reconnaissance | Nmap |
| 5 | SQL injection | Kali Linux / DVWA |
| 6 | Outbound HTTPS connectivity test | curl |



## 3. Detection and Investigation



- Investigated failed authentication events (4625).

- Investigated account creation events (4720).

- Investigated administrator group changes (4732).

- Reviewed privileged logon events (4672).

- Examined Apache access logs for SQL injection requests.

- Reviewed network reconnaissance results.
- Automatic Wazuh detection of SQL injection and Nmap activity was not verified.



## 4. Remediation



- Removed the simulated account from the Administrators group.

- Verified the account's reduced privileges.

- Changed DVWA security from Low to Impossible.

- Retested the SQL injection payload.



## 5. Evidence Collection



Screenshots and investigation reports were organized into dedicated project folders.



## 6. Project Outcome



The project provided practical experience in:

- SIEM monitoring and investigation.

- Windows security event analysis.

- Endpoint telemetry.

- Web application security testing.

- Network reconnaissance.

- Incident response and remediation.

