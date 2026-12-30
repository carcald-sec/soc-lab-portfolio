# Active Directory Lab

A Windows Server domain controller built in VirtualBox, with a Windows 11 machine joined to the domain and all machines sending logs to my Wazuh SIEM.

## Environment
- **DC01:** Windows Server 2025 Standard Evaluation (Desktop Experience), domain `lab.local`
- **Windows 11 VM:** joined to `lab.local`
- **Wazuh SIEM:** agents on `dc01` and `win11-lab`

## What I built
- Domain `lab.local` (NetBIOS name `LAB`) with DNS
- Organizational units: `LabUsers`, `LabComputers`
- Users: Jordan Smith, Maria Jones, Alex Rivera
- Groups: `Sales` (jsmith, mjones) and `Helpdesk` (arivera)
- Account lockout policy: 5 failed attempts locks an account for 15 minutes
- Group Policy "Restrict Control Panel," linked to `LabUsers`

## Key steps
1. Set a fixed IP on the server and pointed its DNS at itself.
2. Installed the role: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
3. Created the domain: `Install-ADDSForest -DomainName lab.local -DomainNetbiosName LAB -InstallDns`
4. Created OUs, users, and groups with `New-ADOrganizationalUnit`, `New-ADUser`, `New-ADGroup`, and `Add-ADGroupMember`.
5. Set the lockout policy with `Set-ADDefaultDomainPasswordPolicy` and created the policy with `New-GPO` and `New-GPLink`.
6. Joined Windows 11 to the domain with `Add-Computer -DomainName lab.local`.
7. Installed the Wazuh agent on DC01 and verified domain logins in the SIEM.

## Troubleshooting notes
- **Windows 11 could not find the domain.** Its DNS lookups were going to my ISP's IPv6 DNS server, not the domain controller. I pointed the client's DNS at DC01 and disabled IPv6 on the lab adapter.
- **Domain login rejected the password.** I checked for a lockout, unlocked the account with `Unlock-ADAccount`, and reset the password with `Set-ADAccountPassword`.

## Evidence

![Users and groups in LabUsers](screenshots/ad-users-console.png)
*Organizational unit with users and the Helpdesk and Sales groups.*

![Lockout policy and GPO status](screenshots/ad-policies-check.png)
*Lockout threshold of 5 attempts for 15 minutes, and the GPO enabled.*

![Policy linked to LabUsers](screenshots/ad-gpo-linked.png)
*"Restrict Control Panel" linked to the LabUsers OU.*

![Domain join confirmed](screenshots/ad-domain-join.png)
*Windows 11 reports it is a member of lab.local.*

![Domain login](screenshots/ad-domain-login.png)
*Logged in as the domain user lab\jsmith.*

![Policy blocking Control Panel](screenshots/ad-gpo-block.png)
*The Group Policy blocks Control Panel for a domain user.*

![Lockout alert in Wazuh](screenshots/ad-wazuh-lockout-alert.png)
*Wazuh rule 60115 detected the account lockout on dc01.*

## Skills demonstrated
Active Directory administration, Group Policy, user and group management, DNS troubleshooting, account lockout handling, and SIEM monitoring of domain activity.
