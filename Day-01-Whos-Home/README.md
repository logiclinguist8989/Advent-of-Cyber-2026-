# Day 1: Who's Home?

**Platform:** [TryHackMe](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)  
**Event:** Advent of Cyber 2026  
**Difficulty:** Easy  
**Category:** Windows Security, User Account Auditing, Event Log Analysis

## 1. Overview

Day 1 of Advent of Cyber 2026 focused on identifying suspicious user accounts and investigating Windows security events in a simulated environment called ElfOS.

The challenge introduced the importance of monitoring user accounts, reviewing administrative privileges, and analyzing login activity to identify potentially unauthorized access.

The main objective was to investigate suspicious account activity, verify user activity against available information, and disable an unauthorized account.

## 2. Learning Objectives

Through this challenge, I learned how to:

- Enumerate local Windows user accounts.
- Identify members of the Administrators group.
- Investigate account creation events using Windows Event Viewer.
- Analyze successful login events.
- Understand Windows Security Event IDs 4720 and 4624.
- Recognize Logon Type 10 (Remote Interactive).
- Investigate suspicious accounts and disable unauthorized access.

## 3. Investigation and Analysis

### Task 1: Enumerating Local User Accounts

I started by examining the local user accounts in the simulated Windows environment.

The purpose was to identify existing accounts and understand which users had access to the system.

I also reviewed the local Administrators group to identify accounts with elevated privileges.

During this investigation, I found an unexpected account named `betti_user` with administrative privileges.

Administrative access should be granted only to authorized users because it provides significant control over the system.

### Task 2: Investigating Account Creation Events

Next, I examined the Windows Security logs to identify when user accounts were created.

**Important Event ID:**

- **4720 – A user account was created.**

This event helps administrators identify newly created accounts and investigate who created them.

During the investigation, I observed that `betti_user` was created late at night on November 29, while accounts such as `buzz` and `holly` had been created earlier by `vihari`.

The unexpected creation time of `betti_user` raised concerns and required further investigation.

### Task 3: Analyzing Successful Logon Events

I then reviewed successful login events to investigate account activity.

**Important Event ID:**

- **4624 – An account was successfully logged on.**

I focused on login activity between November 30 at 18:00 and December 1 at 08:00.

One important detail was:

**Logon Type 10 – Remote Interactive**

This indicates a remote interactive login, commonly associated with Remote Desktop connections.

I investigated the available login records and compared the activity with the information provided through the Notice Board and Mail.

### Task 4: Verifying User Activity

After reviewing the account creation and login events, I compared the findings with the available information to determine whether the activities were legitimate.

The investigation provided the following context:

| Account | Investigation findings |
|---|---|
| `vihari` | Remote work activity was explained. |
| `holly` | Was reported to be out of the office. |
| `svc_backup` | Associated with scheduled backup activity. |
| `betti_user` | Unexpected administrative account with suspicious overnight remote login activity. |

The available information helped distinguish expected system and user activity from suspicious behavior.

### Task 5: Disabling the Suspicious Account

Based on the investigation, `betti_user` was identified as an unauthorized or suspicious administrative account.

I accessed the Local Users and Groups management interface and opened the properties of `betti_user`.

I selected the **Account is disabled** option and applied the changes.

I chose to disable the account rather than delete it because disabling preserves the account for potential investigation while preventing further login access.

## 4. Key Windows Security Event IDs

| Event ID | Description | Purpose |
|---|---|---|
| 4720 | A user account was created | Detect newly created accounts |
| 4624 | An account was successfully logged on | Investigate successful login activity |

**Important Logon Type:**

- **Type 10:** Remote Interactive Logon, commonly associated with Remote Desktop access.

## 5. Security Concepts Learned

### Principle of Least Privilege

Users should receive only the permissions required to perform their responsibilities. Unnecessary administrative privileges increase security risks.

### Account Auditing

Regularly reviewing local user accounts and group memberships helps identify unauthorized accounts and excessive privileges.

### Event Log Monitoring

Windows Security logs provide valuable information about account creation and login activity. Monitoring these events helps administrators investigate suspicious behavior.

### Context-Based Investigation

A login event alone does not necessarily indicate malicious activity. It is important to compare event records with user responsibilities, schedules, and other available information.

### Account Disabling vs. Deleting

Disabling a suspicious account is often a suitable initial response because it prevents access while retaining the account for further investigation.

## 6. Key Takeaways

- Regularly audit local user accounts and administrative group membership.
- Monitor Event ID 4720 for unexpected account creation.
- Monitor Event ID 4624 for successful login activity.
- Investigate unusual remote login activity, especially when it involves privileged accounts.
- Verify suspicious activity using multiple sources of information.
- Disable unauthorized accounts and investigate the root cause.
- Follow the principle of least privilege.

## 7. Skills Practiced

- Windows User Account Management
- Local Group Auditing
- Windows Event Viewer
- Security Event Log Analysis
- Login Activity Investigation
- Basic Incident Response
- Access Control Management

## 8. Conclusion

Day 1 provided practical experience in Windows user account auditing and security event investigation.

I learned that monitoring account creation, administrative privileges, and login activity is essential for identifying potentially unauthorized access.

The challenge also demonstrated that effective security investigation requires more than simply identifying unusual events. It involves correlating log information with available context before taking appropriate action.

**Status:** Completed  
**Learning Progress:** Day 1 of Advent of Cyber 2026
