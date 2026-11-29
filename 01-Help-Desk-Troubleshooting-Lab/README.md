# Help Desk Troubleshooting Lab

**Status:** In progress

## Overview

A Windows domain built in Microsoft Azure and used to work through simulated help desk tickets. Each ticket is documented the way it would be in a real service desk: the reported issue, the investigation, the root cause, the fix and how I verified it.

## Environment

The lab runs in Microsoft Azure and is managed from a MacBook over Remote Desktop.

| Component | Details |
|---|---|
| Platform | Microsoft Azure, resource group `rg-helpdesk-lab`, virtual network `vnet-lab` |
| Management Host | MacBook (Apple Silicon) using Windows App (Remote Desktop) |
| Domain Controller | Windows Server 2022 Datacenter, AD DS + DNS, hostname `DC01` |
| Client | Windows Server 2022, domain-joined workstation, hostname `CLIENT01` |
| Domain | `lab.local` |
| Structure | OUs: Users, Computers, Groups. Security groups: Finance-Users, HR-Users |

**Security notes**
- RDP access to both VMs is restricted to my own IP address with a network security group rule.
- Auto-shutdown is enabled, and VMs are deallocated when not in use to control cost.
- All users, passwords and data in this lab are fictional.

## Why Azure

My MacBook uses an Apple Silicon chip, and the Windows Server preview image I had access to was x64 only, so it would not boot in a local ARM virtual machine. Hosting the domain in Azure removed that limitation and gave me a cloud-based environment closer to what many organizations run.

## Troubleshooting Methodology

1. Identify the reported issue and gather details from the user
2. Reproduce the problem
3. Identify the root cause
4. Apply the fix
5. Verify from the user's perspective
6. Document the ticket

## Lab Build Summary

| Step | Task |
|---|---|
| 1 | Created the resource group and virtual network |
| 2 | Deployed DC01 and set a static private IP |
| 3 | Installed AD DS and promoted DC01 to a domain controller for `lab.local` |
| 4 | Pointed the virtual network's DNS to DC01 |
| 5 | Created OUs, test users and security groups |
| 6 | Deployed CLIENT01 and joined it to the domain |
| 7 | Created the Finance share, NTFS permissions and a GPO drive map |

![Resource group overview](screenshots/01-resource-group.png)
![Network security group restricted to my IP](screenshots/02-nsg-rdp-rule.png)
![AD DS and DNS running in Server Manager](screenshots/03-server-manager.png)
![OU structure in ADUC](screenshots/04-aduc-ous.png)
![CLIENT01 joined to lab.local](screenshots/05-domain-joined.png)

## Tickets

| # | Ticket | Category | Status |
|---|---|---|---|
| 1 | Locked-out account | Active Directory account support | Not started |
| 2 | Forgotten password | Password reset | Not started |
| 3 | Access denied to shared folder | Permissions | Not started |
| 4 | Missing mapped drive | Group Policy | Not started |
| 5 | Group access request | Service request | Not started |
| 6 | Temporary user profile | Profile issue | Not started |

## Ticket Write-Ups

### Ticket 1: Locked-out account

**Reported issue:** User cannot sign in and sees a message saying the account is locked.

**Investigation:** ...

**Root cause:** ...

**Resolution:** ...

**Verification:** ...

![Lockout message](screenshots/ticket1-lockout-message.png)
![Account tab showing locked](screenshots/ticket1-account-locked.png)
![Successful sign-in](screenshots/ticket1-success.png)

### Ticket 2: Forgotten password

**Reported issue:** User forgot their password and cannot sign in.

**Investigation:** ...

**Root cause:** ...

**Resolution:** ...

**Verification:** ...

### Ticket 3: Access denied to shared folder

**Reported issue:** User receives "Access denied" when opening `\\DC01\Finance`.

**Investigation:** ...

**Root cause:** ...

**Resolution:** ...

**Verification:** ...

### Ticket 4: Missing mapped drive

**Reported issue:** The F: drive does not appear for the user.

**Investigation:** ...

**Root cause:** ...

**Resolution:** ...

**Verification:** ...

### Ticket 5: Group access request

**Reported issue:** A manager requests HR folder access for a new employee.

**Investigation:** ...

**Resolution:** ...

**Verification:** ...

### Ticket 6: Temporary user profile

**Reported issue:** User signs in and sees a temporary profile, with their files and settings missing.

**Investigation:** ...

**Root cause:** ...

**Resolution:** ...

**Verification:** ...

## Skills Demonstrated

- Active Directory user, group and OU management
- Password resets and account unlocks
- NTFS and share permissions
- Group Policy troubleshooting (`gpupdate`, `gpresult`)
- Azure virtual machine and virtual network setup
- Network security group configuration
- Root cause analysis and ticket documentation

## Lessons Learned

- ...

[Back to portfolio](../README.md)
