# Help Desk Troubleshooting Lab

**Status:** In progress

## Overview
A virtualized Windows domain used to work through simulated help desk tickets. Each ticket is documented from the reported issue to root cause, resolution and verification.

## Environment
| Component | Details |
|---|---|
| Host | MacBook ([chip]) running [VMware Fusion / UTM] |
| Domain Controller | Windows Server [version], AD DS + DNS, hostname DC01 |
| Client | Windows 11, domain-joined, hostname CLIENT01 |
| Domain | [yourdomain.local] |
| Structure | OUs: [list], Security groups: [list] |

## Methodology
1. Identify the reported issue
2. Gather information and reproduce
3. Identify the root cause
4. Apply the fix
5. Verify with the user's perspective
6. Document

## Tickets
| # | Ticket | Category | Result |
|---|---|---|---|
| 1 | Locked-out account | AD account support | Resolved |
| 2 | Forgotten password | Password reset | Resolved |
| 3 | "Access denied" to shared folder | Permissions | Resolved |
| 4 | Missing mapped drive | Group Policy | Resolved |
| 5 | Group access request | Service request | Resolved |
| 6 | Temporary user profile | Profile issue | Resolved |

## Ticket Write-Ups
### Ticket 1: Locked-out account
**Reported issue:** ...
**Investigation:** ...
**Root cause:** ...
**Resolution:** ...
**Verification:** ...
![Account locked](screenshots/01-account-locked.png)

(Repeat for tickets 2-6)

## Skills Demonstrated
- Active Directory user and group management
- Password resets and account unlocks
- NTFS and share permissions
- Group Policy troubleshooting (gpupdate, gpresult)
- Ticket documentation and root cause analysis

## Lessons Learned
- ...
