# Incident Report: SSH Failed Logons Followed by Success

- **Date:** Dec 29, 2026
- **Analyst:** Carlos Calderon
- **Type:** Lab exercise (simulated, triggered on purpose)
- **Severity:** Medium (a success followed repeated failures)

## Summary
Wazuh detected a sequence of failed SSH logons against host
ubuntu-lab, first against a non-existent user and then against a
valid account, followed by a successful logon about 90 seconds
later. All activity came from my Windows 11 lab VM
(192.168.1.153). I triggered it myself to practice detection
and triage.

## Timeline
- 02:36:38-02:36:59 - 5 events: login attempts using a
  non-existent user (rule 5710)
- 02:37:29-02:37:39 - 3 events: authentication failed for a
  valid account (rule 5760)
- 02:37:44 - Connection reset (rule 5762)
- 02:39:08 - Authentication success for the same account
  (rule 5715)

## Evidence
- Wazuh rules 5710, 5760, 5762, and 5715 on agent ubuntu-lab
- Raw /var/log/auth.log lines match the Wazuh events
- Source IP: 192.168.1.153 (private lab address)

![SSH events in Wazuh](screenshots/ssh-failed-logins-wazuh.png)

![Raw auth.log lines, username and hostname redacted](screenshots/ssh-failed-logins-redacted.png)

## Analysis
The attempts moved from a made-up username to a real account and
ended in a success. This fits password guessing: first test
whether accounts exist, then guess passwords for one that does.
A success right after repeated failures is the highest-priority
signal, because it can mean the guessing worked. Here the cause
is known, so this is a benign true positive.

Wazuh's MITRE ATT&CK view lists Credential Access as the top
tactic for this host. The behavior maps to technique T1110
(Brute Force).

## Recommended actions (if this were real)
1. Confirm whether the successful logon came from the same
   source as the failures.
2. Review what the account did after logging in: new sessions,
   sudo use, file changes.
3. Reset the account's password and review other logins from
   that source.
4. Disable SSH password logins in favor of keys, and limit SSH
   access by firewall.
5. Add alerting that correlates a success following repeated
   failures.
