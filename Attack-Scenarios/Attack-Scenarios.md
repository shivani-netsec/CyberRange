# SOC Cyber Range - Attack Scenarios

These scenarios were performed in a controlled VirtualBox lab for defensive security practice.

## Scenario 1: Failed Windows Login

- **Objective:** Generate failed authentication events.
- **Source:** Windows 10
- **Activity:** Three incorrect login attempts.
- **Event ID:** 4625
- **Result:** Events detected in Wazuh.

## Scenario 2: Local Account Creation

- **Objective:** Monitor creation of new local accounts.
- **Target:** Windows 10
- **Activity:** Created account `SOC_Test`.
- **Event ID:** 4720
- **Result:** Account creation detected in Wazuh.

## Scenario 3: Administrator Group Modification

- **Objective:** Monitor administrator group modifications.
- **Target:** Windows 10
- **Activity:** Added `SOC_Test` to the Administrators group.
- **Event ID:** 4732
- **Result:** Group membership modification detected in Wazuh.

## Scenario 4: SQL Injection

- **Objective:** Test a vulnerable web application.
- **Attacker:** Kali Linux
- **Target:** DVWA
- **Payload:** `1' OR '1'='1`
- **Result:** Multiple user records returned; request captured in Apache logs.

## Scenario 5: Network Reconnaissance

- **Objective:** Identify the target's network exposure.
- **Attacker:** Kali Linux
- **Target:** Windows 10
- **Tool:** Nmap
- **Result:** Host identified as active; all 1,000 scanned TCP ports filtered.

## Scenario 6: Outbound HTTPS Connectivity

- **Objective:** Test outbound network connectivity.
- **Tool:** curl
- **Activity:** HTTPS request to example.com.
- **Result:** Successful connectivity; automatic Wazuh detection not verified.

