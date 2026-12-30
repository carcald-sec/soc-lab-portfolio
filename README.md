# SOC Lab Portfolio

Hands-on home lab for entry-level SOC analyst skills, built by
Carlos Calderon.

## What I built
A home SIEM lab in VirtualBox:
- Wazuh SIEM server (v4.14.11)
- Windows 11 VM with a Wazuh agent sending logs to the SIEM
- Ubuntu VM with a Wazuh agent
- Windows Server domain controller (lab.local) with users, groups, and Group Policy.

## Skills practiced
- Reading Windows security logs (Event IDs 4624 and 4625)
- Spotting repeated failed logons in a SIEM
- Alert triage and incident documentation

## Labs
- [Active Directory Lab](active-directory-lab.md) - Windows Server domain controller, users, groups, Group Policy, and domain join

## Incident reports
- [Repeated Failed Windows Logons](incident-report-failed-logons.md) - Wazuh detected 6 failed logons on a Windows 11 host (lab exercise)
- [SSH Failed Logons Followed by Success](incident-report-ssh-failed-logons.md) - Failed SSH logins against an Ubuntu host, then a success (lab exercise)
- [Account Lockout After Repeated Failed Logons](incident-report-account-lockout.md) - Wazuh rule 60115 on the domain controller (lab exercise)

## Background
- CompTIA Security+
- BA in Computer Information Science

Connect with me on LinkedIn: www.linkedin.com/in/cac31
