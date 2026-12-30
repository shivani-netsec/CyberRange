# Incident Report 04: Network Reconnaissance


## 1. Incident Overview


| Field | Details |
|---|---|
| Incident ID | IR-04 |
| Activity | Network Reconnaissance |
| Severity | Informational |
| Attacker Machine | Kali Linux |
| Target Machine | Windows 10 |
| Target IP | 192.168.58.101 |
| Tool | Nmap |
| Status | Completed |



## 2. Objective

To perform network reconnaissance against a Windows endpoint and examine the network exposure visible to an attacker.


## 3. Reconnaissance Activity

The following Nmap command was executed from Kali Linux:

`nmap -Pn 192.168.58.101`


## 4. Results

- Target host was identified as active.
- All 1,000 scanned TCP ports were reported as filtered.
- No open TCP ports were identified in this scan.
- The results indicate that network filtering or firewall controls prevented Nmap from determining the state of the scanned ports.


## 5. Investigation Findings

The scan demonstrated that Nmap could identify the target host, but the filtered ports prevented service enumeration. Automatic Nmap detection through Wazuh was not verified.

## 6. Conclusion

The reconnaissance exercise demonstrated basic network scanning and interpretation of filtered TCP ports.


## 7. Evidence

 `07-Nmap-Reconnaissance.png`


## 8. Skills Demonstrated

- Nmap Network Scanning
- Network Reconnaissance
- Port State Analysis
- Firewall Behaviour Analysis
- Security Assessment

