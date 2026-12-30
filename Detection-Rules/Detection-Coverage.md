# SOC Cyber Range - Detection Coverage



## 1. Windows Security Event Monitoring



The following Windows Security Event IDs were monitored through Wazuh.



| Event ID | Security Activity | Verification |
|---|---|---|
| 4625 | Failed login attempt | Detected |
| 4720 | User account creation | Detected |
| 4732 | Local security group membership change | Detected |
| 4672 | Special privileges assigned to a logon | Observed |



## 2. Additional Telemetry



| Source | Activity | Verification |
|---|---|---|
| Sysmon | Process creation (Event ID 1) | Present |
| Sysmon | Process termination (Event ID 5) | Present |
| Sysmon | Network connections (Event ID 3) | Enabled; outbound event observed |
| Apache | Web application requests | Captured in Apache logs |



## 3. Detection Limitations



- Automatic Nmap scan detection was not verified.

- Outbound HTTPS traffic detection in Wazuh was not verified.

- Automatic SQL injection detection in Wazuh was not verified.

- Custom Wazuh detection rules were not developed as part of this project.





## 4. Conclusion



The project successfully demonstrated monitoring of Windows authentication and account-management events through Wazuh. Additional detection capabilities remain future improvements.
