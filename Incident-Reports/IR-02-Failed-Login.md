# Incident Report 02: Windows Failed Login Investigation



## 1. Incident Overview



| Field | Details |
|---|---|
| Incident ID | IR-02 |
| Incident Type | Repeated Failed Authentication |
| Severity | Medium |
| Target | Windows 10 |
| SIEM | Wazuh |
| Event ID | 4625 |
| Status | Investigated |
| Environment | Controlled Virtual Lab |



## 2. Objective



To simulate failed Windows login attempts, detect authentication failures through Wazuh, and investigate the generated security events.



## 3. Attack Simulation



Three incorrect login attempts were performed against the Windows endpoint using an invalid password.



## 4. Detection and Analysis



Windows Security Event ID **4625** (An account failed to log on) was generated and successfully collected by Wazuh.



The investigation identified:

- Failed authentication attempts.

- The affected Windows endpoint.

- The attempted username.

- The failure reason: incorrect password.



## 5. Investigation Findings



- Three failed login attempts were observed.

- Wazuh displayed the corresponding security events.

- The events demonstrated visibility into Windows authentication failures.





## 6. Response



The failed login events were reviewed in Wazuh. No account compromise was established by this simulation.



## 7. Final Status



**Investigated.**



Wazuh successfully monitored and collected Windows failed authentication events.



## 8. Evidence



- `01-Failed-Login-4625.png`



## 9. Skills Demonstrated



- Authentication Log Analysis

- Windows Event ID Investigation

- Wazuh SIEM Monitoring

- Security Event Correlation

- Basic Incident Investigation
