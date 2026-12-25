# Incident Report: Repeated Failed Windows Logons

- **Date:** Dec 25, 2026
- **Analyst:** Carlos Calderon
- **Type:** Lab exercise (simulated, triggered on purpose)
- **Severity:** Low (Wazuh rule level 5)

## Summary
Wazuh recorded 6 failed logons on host win11-lab: one isolated
failure, then a burst of 5 within about 6 seconds. I triggered
them myself to practice detection and triage.

## Timeline
- 01:59:23 - Isolated failed logon recorded
- 02:01:34 - First failed logon of the burst
- 02:01:40 - Fifth failed logon of the burst
- All events came from agent win11-lab

## Evidence
- Wazuh rule 60122: "Logon Failure - Unknown user or bad password"
- Matches Windows Event ID 4625
- Logon Type: 2 (interactive, at the machine's console)

![Failed logons in Wazuh](screenshots/wazuh-failed-logons.png)

## Analysis
Five failures in quick succession is the pattern of password
guessing. In a real incident I would check whether a successful
logon (4624) followed, which could mean the guessing worked.
Here the cause is known, so this is a benign true positive.
The isolated failure before the burst is consistent with a single
mistyped password, while the burst of 5 within seconds fits
automated guessing.

Logon Type 2 means the attempts were made locally at the console,
not over the network. Failures with Type 3 (network) or Type 10
(remote desktop) would point to a remote attacker, which is
usually more concerning.

## Recommended actions (if this were real)
1. Check for a 4624 from the same account after the failures.
2. Identify the source of the attempts.
3. Lock or reset the account if compromise is suspected.
4. Enable account lockout and alerting for repeated failures.
