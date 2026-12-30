# Incident Report 03: SQL Injection Investigation

## 1. Incident Overview

| Field | Details |
|---|---|
| Incident ID | IR-03 |
| Incident Type | SQL Injection Simulation |
| Severity | High |
| Attacker | Kali Linux (`192.168.58.103`) |
| Target | DVWA on Ubuntu Desktop (`192.168.58.104`) |
| Application | Damn Vulnerable Web Application (DVWA) |
| SIEM | Wazuh |
| Status | Remediated at application level |
| Environment | Controlled Virtual Lab |

## 2. Objective

To test a deliberately vulnerable web application for SQL injection, review the resulting application logs, and apply an application-level security setting to prevent the same test payload from returning the records observed during the initial test.

## 3. Attack Simulation

The SQL Injection page in DVWA was tested while its security level was set to **Low**.

The following payload was submitted:

```sql
1' OR '1'='1
```

The application returned multiple user records, demonstrating that the input was being interpreted as part of the SQL query.

## 4. Detection and Analysis

The request was captured in the Apache access logs on the DVWA host. The request originated from the Kali Linux lab machine (`192.168.58.103`).

The investigation confirmed that:

- The SQL injection test was performed against the DVWA application.
- The submitted payload returned multiple user records at the Low security level.
- The corresponding HTTP request was present in the Apache access logs.
- Automatic SQL injection alerting through Wazuh was **not verified**.

## 5. Investigation Findings

The test demonstrated an application-level SQL injection weakness in the deliberately vulnerable DVWA environment. The Apache access log provided evidence of the HTTP request, but the available evidence does not establish that Wazuh generated a dedicated SQL injection alert.

## 6. Remediation

The following remediation test was performed:

1. Changed the DVWA security level from **Low** to **Impossible**.
2. Submitted the same SQL injection payload again.
3. Confirmed that the payload no longer returned the multiple user records observed during the initial test.

This verified the result of the DVWA security-level change within the lab. It does not represent a general fix to an independently developed application.

## 7. Final Status

**Application-level remediation test completed.**

The initial SQL injection test was successful at the Low security level. After changing DVWA to Impossible and retesting, the same payload no longer returned the previously observed multiple records. Wazuh SQL injection detection remains unverified.

## 8. Evidence

- `05-SQL-Injection-DVWA.png`
- `06-SQL-Injection-Remediation.png`

## 9. Skills Demonstrated

- Web Application Security Testing
- SQL Injection Identification
- Apache Access Log Analysis
- Wazuh SIEM Investigation
- Application Security Configuration
- Security Remediation Validation
