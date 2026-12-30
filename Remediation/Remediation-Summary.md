# Remediation Summary



## 1. Windows Administrator Group Modification



**Issue:** The simulated account `SOC_Test` was added to the local Administrators group.



**Remediation performed:**

- Removed `SOC_Test` from the Administrators group.

- Verified that the account was no longer an administrator.



**Verification:** Successful.



## 2. SQL Injection



**Issue:** DVWA at Low security allowed the SQL injection payload to return multiple user records.



**Remediation performed:**

- Changed DVWA security level from Low to Impossible.

- Retested the same payload.



**Verification:** The payload no longer returned the multiple user records observed during the initial test.



## 3. Network Reconnaissance



**Observation:** Nmap identified the Windows host, but all 1,000 scanned TCP ports were filtered.



**Remediation:** No firewall changes were made. Automatic Nmap detection remains a documented limitation.



## 4. Summary



The lab demonstrated two successful remediation exercises: removing unnecessary administrator privileges and increasing DVWA application security. Network reconnaissance detection remains an area for future improvement.

