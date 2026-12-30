# SOC Cyber Range Lab

A virtual cybersecurity lab built to practice Blue Team operations, SIEM monitoring, security event investigation, attack simulation, and incident response.

## 1. Lab Architecture

The environment was created using Oracle VirtualBox.

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | 192.168.58.103 |
| Windows 10 | Monitored Endpoint | 192.168.58.101 |
| Ubuntu Server | Wazuh SIEM | 192.168.58.10 |
| Ubuntu Desktop | DVWA Host | 192.168.58.104 |

**Architecture:** [View Lab Architecture](Architecture/Lab-Architecture.md)

## 2. Tools and Technologies

- Wazuh SIEM

- Sysmon

- Kali Linux

- Windows 10

- Ubuntu Linux

- Nmap

- Docker

- DVWA

- VirtualBox

## 3. Attack Simulations and Detection

| Activity | Evidence / Event | Result |
|---|---|---|
| Failed login attempts | Windows Event ID 4625 | Detected in Wazuh |
| Account creation | Windows Event ID 4720 | Detected in Wazuh |
| Administrator group modification | Windows Event ID 4732 | Detected in Wazuh |
| Privileged logon activity | Windows Event ID 4672 | Observed in Wazuh |
| SQL injection | DVWA and Apache logs | Simulated and investigated |
| Network reconnaissance | Nmap | Scan completed; automatic detection unverified |

## 4. Incident Response and Remediation

- Investigated Windows authentication failures.

- Monitored local account creation and administrator group changes.

- Removed the simulated account from the Administrators group.

- Verified the account's reduced privileges.

- Simulated SQL injection against DVWA.

- Changed DVWA security from Low to Impossible and retested the payload.

## 5. Incident Reports

- [IR-01: Windows Account Privilege Escalation](Incident-Reports/IR-01-Privilege-Escalation.md)

- [IR-02: Windows Failed Login Investigation](Incident-Reports/IR-02-Failed-Login.md)

- [IR-03: SQL Injection Investigation](Incident-Reports/IR-03-SQL-Injection.md)

- [IR-04: Network Reconnaissance](Incident-Reports/IR-04-Network-Reconnaissance.md)

## 6. Project Limitations

- Automatic Nmap scan detection through Wazuh was not verified.

- Outbound HTTPS connectivity was tested, but SIEM detection was not verified.

- SQL injection requests were captured in Apache logs, but automatic Wazuh detection was not verified.

- Additional network log integration and custom detection rules remain future improvements.

## 7. Skills Demonstrated

- SIEM Monitoring and Investigation

- Windows Security Event Analysis

- Endpoint Monitoring

- Network Reconnaissance

- Web Application Security Testing

- Incident Response

- Security Remediation

- Log Analysis

## 8. Project Workflow

[View Project Workflow](Project-Workflow.md)

## 9. Project Objective

To develop practical SOC analyst skills through a controlled virtual environment involving security monitoring, attack simulation, investigation, and remediation.


