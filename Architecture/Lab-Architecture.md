# SOC Cyber Range Lab Architecture



## 1. Project Overview



This project uses a virtualized environment to simulate security incidents and practice Blue Team monitoring, investigation, and remediation.



## 2. Lab Components



| Machine | Role | Tools |
|---|---|---|
| Kali Linux | Attacker machine | Nmap, curl |
| Windows 10 | Monitored endpoint | Wazuh Agent, Sysmon |
| Ubuntu Server | SIEM server | Wazuh Manager, Indexer, Dashboard |
| Ubuntu Desktop | Vulnerable web application host | Docker, DVWA |



## 3. Network Configuration



The lab uses VirtualBox NAT and Host-only networking.



| Machine | Host-only IP |
|---|---|
| Ubuntu Server | 192.168.58.10 |
| Kali Linux | 192.168.58.103 |
| Windows 10 | 192.168.58.101 |
| Ubuntu Desktop | 192.168.58.104 |



## 4. Monitoring Architecture



- Windows Security events are collected through the Wazuh Agent.

- Sysmon provides additional endpoint telemetry.

- Wazuh Manager processes and analyzes collected security events.

- Wazuh Dashboard provides a central interface for security monitoring and investigation.

- DVWA runs in Docker on Ubuntu Desktop.

- Apache access logs provide evidence of web application requests.



## 5. Lab Workflow



1. Generate controlled security activities from Kali Linux or Windows.

2. Collect endpoint security events.

3. Review available events in Wazuh.

4. Investigate suspicious activities.

5. Perform remediation where applicable.

6. Verify remediation results.

7. Record findings and evidence.



## 6. Project Scope



The lab demonstrates:

- Authentication monitoring

- Local account creation monitoring

- Administrator group membership monitoring

- Web application attack simulation

- Network reconnaissance

- Incident investigation

- Security remediation



## 7. Limitations



Some network activities were successfully simulated but automatic detection through Wazuh was not verified. These limitations are documented in the project README.



## 8. Tools and Technologies



VirtualBox, Kali Linux, Windows 10, Ubuntu Linux, Wazuh, Sysmon, Docker, DVWA, Nmap.
