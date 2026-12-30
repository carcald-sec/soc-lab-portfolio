# Incident Report: Account Lockout After Repeated Failed Logons

- **Date:** Dec 30, 2026
- **Analyst:** Carlos Calderon
- **Type:** Lab exercise (simulated, triggered on purpose)
- **Severity:** Medium (Wazuh rule level 9)

## Summary
Wazuh alerted on host dc01 that a domain account was locked out after multiple failed logons from my Windows 11 lab VM. I triggered it myself by entering wrong passwords at the login screen to test the lockout policy.

## Timeline
- Repeated wrong passwords entered for a lab user at the Windows 11 login screen
- 03:08:02 - Wazuh rule 60115 fires on dc01: "User account locked out (multiple login errors)"
- Afterward - I unlocked the account on the domain controller, reset the password, and confirmed a successful login

## Evidence
- Wazuh rule 60115 (level 9) on agent dc01
- Lockout policy: 5 failed attempts, 15-minute lockout

![Lockout alert in Wazuh](screenshots/ad-wazuh-lockout-alert.png)

![Lockout policy settings](screenshots/ad-policies-check.png)

## Analysis
A lockout means the failure threshold was reached, which happens with repeated password guessing or with a mistyped or outdated saved password. Here the cause is known, so this is a benign true positive. It maps to MITRE ATT&CK technique T1110 (Brute Force), under Credential Access.

In a real incident I would also check:
- Which host the attempts came from
- Whether other accounts were targeted from the same source, which would suggest password spraying
- Whether a successful logon (Event ID 4624) followed the failures

## Recommended actions (if this were real)
1. Identify the source of the failed attempts.
2. Confirm with the user whether they caused the lockout.
3. Reset the password and review recent logins for the account.
4. Alert on lockouts across multiple accounts from one source.
5. Keep the lockout policy in place as a defense against guessing.
