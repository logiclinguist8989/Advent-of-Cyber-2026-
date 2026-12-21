# Advent of Cyber 2026 – Day 21: Top of the Stairs

## Room Overview

| Category | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | Day 21 |
| Room | Top of the Stairs |
| Difficulty | Beginner |
| Focus | Linux Privilege Escalation |
| Vulnerability | CVE-2025-32463 |
| Tools | SSH, Linux Terminal, sudo |
| Target Machine | techo-relay |
| Status | Completed |

## Introduction

Day 21 of Advent of Cyber 2026 focused on Linux privilege escalation. The objective was to gain root access to a compromised Linux machine by identifying and exploiting a vulnerability in the sudo utility.

In this scenario, Techo had regained control of a relay machine named `techo-relay`. A low-privileged account was provided as an initial foothold. The challenge was to investigate the system, identify the weakness, escalate privileges, and retrieve the final flag.

This room demonstrated how vulnerabilities in trusted system utilities can allow an ordinary user to obtain complete administrative control over a Linux system.

## Learning Objectives

- Understand Linux privilege escalation.
- Differentiate between vertical and horizontal privilege escalation.
- Understand root privileges and UID 0.
- Learn about SUID permissions.
- Enumerate Linux systems to identify vulnerabilities.
- Understand CVE-2025-32463 affecting sudo.
- Exploit a vulnerable sudo installation in an authorized lab.
- Verify root access and retrieve the final flag.

---

## Task 1: The Final Stand Begins

### Objective

Understand the scenario and establish an SSH connection to the target machine using the provided low-privileged account.

### Initial Access

The room provided the following credentials:

- Username: `bandit-hunter`
- Password: `CatchMeIfYouCan`
- Target IP: `10.49.190.229`

### Connecting through SSH

I connected to the target machine using:

```bash
ssh bandit-hunter@10.49.190.229
```

After entering the provided password, I successfully established an SSH connection.

SSH (Secure Shell) provides an encrypted connection for remotely accessing and managing Linux systems.

### Key Takeaway

Having access to a Linux machine does not necessarily mean having administrative privileges. A standard user can execute permitted commands but cannot automatically access protected system resources.

---

## Task 2: From Foothold to Root

### Understanding Privilege Escalation

Privilege escalation is the process of obtaining higher permissions than those initially assigned to a user.

There are two major types:

**1. Vertical Privilege Escalation**

Moving from a lower-privileged account to a higher-privileged account, such as a standard user becoming root.

**2. Horizontal Privilege Escalation**

Moving from one user account to another account with similar privilege levels to access additional resources.

### Understanding the Root Account

In Linux, `root` is the superuser account.

- Username: `root`
- User ID (UID): `0`
- Permissions: Full administrative control.

The root account can access and modify almost every resource on the system.

### Understanding SUID Permissions

SUID (Set User ID) is a special Linux file permission.

When SUID is enabled on an executable, the program runs with the effective privileges of its file owner rather than the user who launched it.

Example:

```bash
ls -l /usr/bin/passwd
```

Example output:

```text
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

The lowercase `s` indicates that SUID is enabled in the owner's execute permission.

- `s`: SUID enabled and executable.
- `S`: SUID enabled but the owner's execute permission is missing.

SUID is necessary for certain system utilities, but vulnerable or incorrectly configured SUID programs can introduce security risks.

### Vulnerabilities Discussed

**PwnKit (CVE-2021-4034)**

A privilege escalation vulnerability affecting `pkexec`, a component of the Polkit toolkit.

**Baron Samedit (CVE-2021-3156)**

A heap-based buffer overflow vulnerability affecting sudo that could allow local privilege escalation.

### Key Takeaway

Trusted system utilities can become attack vectors when they contain security vulnerabilities or are incorrectly configured.

---

## Task 3: Finding the Weakness

### Objective

Enumerate the target machine and identify the vulnerable sudo version before attempting privilege escalation.

### Step 1: Identify the Current User

After connecting through SSH, I executed:

```bash
id
```

Output:

```text
uid=1001(bandit-hunter) gid=1001(bandit-hunter) groups=1001(bandit-hunter)
```

This confirmed that I was logged in as a standard user rather than root.

### Step 2: Identify the Installed sudo Version

Next, I checked the installed sudo version:

```bash
sudo --version
```

Output:

```text
Sudo version 1.9.15p5
```

The installed version was vulnerable to CVE-2025-32463.

### Step 3: Check sudo Permissions

I executed:

```bash
sudo -l
```

Output:

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

This confirmed that the account was not authorized to execute commands through the normal sudoers policy.

However, the vulnerability in the installed sudo version provided another route to privilege escalation.

### Step 4: Understand CVE-2025-32463

CVE-2025-32463 is a local privilege escalation vulnerability affecting sudo.

The vulnerability involves improper handling of the `--chroot` (`-R`) option.

The issue occurs because sudo can perform certain operations involving a user-controlled chroot environment before properly checking the sudoers policy.

An attacker can exploit this behavior using a specially crafted environment containing a malicious `nsswitch.conf` configuration file and an attacker-controlled shared library.

This can result in arbitrary code execution with root privileges.

### Step 5: Identify the Vulnerable Option

To understand the available sudo options, I executed:

```bash
sudo --help
```

The relevant option was:

```text
-R, --chroot
```

### Vulnerability Details

| Property | Details |
|---|---|
| CVE | CVE-2025-32463 |
| Affected Software | sudo |
| Installed Version | 1.9.15p5 |
| Vulnerable Option | --chroot (-R) |
| Configuration File | nsswitch.conf |
| Fixed Version | 1.9.17p1 |
| Impact | Local privilege escalation to root |

### Key Takeaway

Enumeration should always come before exploitation.

By checking the current user, installed software version, and available permissions, I identified the vulnerability that made privilege escalation possible.

---

## Task 4: The Climb

### Objective

Exploit the vulnerable sudo installation, obtain root privileges, verify administrative access, and retrieve the final flag.

### Step 1: Inspect the Provided Files

The room provided two files in the home directory:

- `library.c`
- `exploit.sh`

I inspected their contents to understand how the exploit worked.

```bash
cat library.c
cat exploit.sh
```

**library.c**

The C source file contained a constructor function that executed automatically when the shared library was loaded.

Its purpose was to:

- Change the process's real and effective user IDs to root using `setreuid(0,0)`.
- Change the group IDs using `setregid(0,0)`.
- Launch a Bash shell.

**exploit.sh**

The shell script automated the exploitation process.

Its main operations included:

1. Creating a temporary fake root directory.
2. Preparing the necessary configuration files.
3. Planting a malicious `nsswitch.conf`.
4. Compiling the supplied C source into a shared library.
5. Triggering the vulnerable sudo `--chroot` functionality.

### Step 2: Execute the Exploit

From the target machine's home directory, I executed the provided script:

```bash
cd ~
./exploit.sh
```

Output:

```text
root@techo-relay:/#
```

The terminal prompt changed from:

```text
bandit-hunter@techo-relay:~$
```

To:

```text
root@techo-relay:/#
```

This indicated that the privilege escalation had succeeded.

### Step 3: Verify Root Access

I verified the privileges using:

```bash
id
```

Actual output:

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

The output confirmed that the current user had UID 0, meaning I had successfully obtained root privileges.

### Step 4: Retrieve the Final Flag

With root access established, I accessed the protected flag file:

```bash
cat /root/flag.txt
```

**Actual terminal output:**

```text
THM{Priv_escing_to_the_grid}
```

<details>
<summary>Final Flag</summary>

`THM{Priv_escing_to_the_grid}`

</details>

<badge>Challenge completed</badge>

### Final Verification

| Verification | Result |
|---|---|
| SSH connection | Successful |
| Initial user | bandit-hunter |
| Initial UID | 1001 |
| Installed sudo version | 1.9.15p5 |
| Vulnerability identified | CVE-2025-32463 |
| Exploit execution | Successful |
| Root access | Confirmed |
| Root UID | 0 |
| Final flag | Captured |

---

## Security Lessons and Defensive Measures

This room demonstrated how a vulnerability in a trusted Linux utility can compromise an entire system.

The following security measures can help prevent similar attacks:

1. **Keep sudo Updated:** Upgrade vulnerable sudo installations to a patched version, such as 1.9.17p1 or a later security-supported release.
2. **Apply Security Patches:** Regularly update operating systems and installed software.
3. **Follow Least Privilege:** Give users only the permissions required for their responsibilities.
4. **Audit SUID Programs:** Regularly review SUID-enabled executables and remove unnecessary permissions.
5. **Monitor System Activity:** Monitor unusual sudo execution, privilege changes, and unexpected shared-library loading.
6. **Review System Configuration:** Check file permissions, configuration files, and privileged utilities for suspicious modifications.

## Commands Reference

| Command | Purpose |
|---|---|
| `ssh user@IP` | Connect to a remote Linux machine |
| `id` | Display current user and group IDs |
| `sudo --version` | Display installed sudo version |
| `sudo -l` | Display sudo permissions |
| `sudo --help` | Display available sudo options |
| `ls -l` | Inspect file permissions |
| `cat filename` | Display file contents |
| `./exploit.sh` | Execute the provided shell script |
| `cat /root/flag.txt` | Read the final flag after obtaining root access |

## What I Learned

Through this challenge, I gained practical experience with Linux privilege escalation and vulnerability enumeration.

My key takeaways were:

- A successful login does not mean complete control over a system.
- Root is the most privileged Linux account and has UID 0.
- SUID allows programs to execute with their owner's effective privileges.
- Enumeration helps identify vulnerable software and possible attack paths.
- CVE-2025-32463 demonstrates how a flaw in sudo's chroot handling can lead to root access.
- Verifying privileges with `id` is important after exploitation.
- Regular patching and least-privilege policies are essential for Linux security.

## Conclusion

Day 21 provided a practical introduction to Linux local privilege escalation. Starting with a standard user account, I enumerated the target system, identified an outdated sudo installation, investigated CVE-2025-32463, and successfully escalated privileges to root.

The challenge reinforced an important cybersecurity principle: understanding the underlying vulnerability is just as important as successfully exploiting it.

**Status: Completed – Successfully escalated from bandit-hunter (UID 1001) to root (UID 0) and captured the final flag.**
