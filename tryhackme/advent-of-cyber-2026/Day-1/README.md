# Windows User Accounts & Account Security

## Overview

This lab focuses on Windows User Account Management and Security Auditing. I explored how Windows manages user accounts, groups, administrative privileges, and login activities.

The main objective was to identify suspicious user accounts, investigate account creation and login events, and disable an unauthorized account.

## Learning Objectives

- Understand Windows User Accounts.
- Learn the difference between Standard Users and Administrators.
- Understand Windows built-in accounts (Administrator and Guest).
- Explore Local Users and Groups.
- Identify administrative users through group membership.
- Investigate account creation events using Event Viewer.
- Monitor successful login events.
- Identify and disable suspicious user accounts.

## Key Concepts Learned

| Event ID | Description |
|---|---|
| 4720 | A user account was created |
| 4624 | An account successfully logged in |

### Windows Account Types

**1. Standard User**
- Can run applications.
- Can manage personal files.
- Cannot normally make system-wide administrative changes.

**2. Administrator**
- Can install software.
- Can modify system settings.
- Can create, modify, and disable user accounts.
- Has elevated privileges.

### Important Windows Tools

**Local Users and Groups**
- View existing user accounts.
- Check account properties.
- Identify administrator group members.
- Disable suspicious accounts.

**Event Viewer**
- Investigate account creation activities.
- Monitor successful login events.
- Review Windows Security logs.

## Practical Tasks Performed

1. Opened Local Users and Groups to inspect existing accounts.
2. Checked the Administrators group to identify privileged users.
3. Used Event ID 4720 to investigate newly created accounts.
4. Used Event ID 4624 to investigate successful login activities.
5. Reviewed the Notice Board and Mail to verify suspicious accounts.
6. Identified an unauthorized account.
7. Disabled the suspicious account without deleting it.

## Screenshots

Screenshots demonstrating the practical activities will be added here.

| Screenshot | Description |
|---|---|
| 01-Local-Users.png | Existing Windows user accounts |
| 02-Administrators-Group.png | Members of the Administrators group |
| 03-Event-ID-4720.png | Account creation events |
| 04-Event-ID-4624.png | Successful login events |
| 05-Account-Disabled.png | Disabling the suspicious account |

## Security Lessons Learned

- Unused accounts can become security risks.
- Unauthorized administrator privileges can compromise a system.
- Regular account auditing helps identify suspicious activities.
- Event Viewer is useful for investigating security-related events.
- Suspicious or inactive accounts should be disabled when appropriate.
- Following the Principle of Least Privilege reduces security risks.

## Conclusion

This lab helped me understand Windows User Account Management and basic security auditing. I learned how to inspect user accounts, identify administrative privileges, investigate account creation and login events, and disable an unauthorized account.

These skills are useful for Windows System Administration, Cybersecurity, and Security Operations Center (SOC) activities.

## Platform

- **Platform:** TryHackMe
- **Room/Topic:** User Accounts
- **Category:** Windows Security
- **Tools:** Local Users and Groups, Event Viewer
