# Day 16: Footprints in the Snow

**Advent of Cyber 2026 – TryHackMe**

![TryHackMe](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber-red?logo=tryhackme)
![Topic](https://img.shields.io/badge/Topic-SSH%20Security-blue)
![Focus](https://img.shields.io/badge/Focus-Log%20Analysis-purple)

## Room Overview

| Detail | Information |
|---|---|
| Challenge | Footprints in the Snow |
| Event | Advent of Cyber 2026 – Day 16 |
| Room Code | `loganalysis-aoc2026-84rlodr7fx` |
| Primary Tool | Linux CLI, Hydra |
| Main Topics | SSH, Brute-Force Attacks, Linux Authentication Logs |

### Learning Objectives

By completing this challenge, I learned how to:

- Understand SSH and remote authentication mechanisms.
- Differentiate password-based and SSH key-based authentication.
- Understand how automated brute-force attacks work.
- Recognize the role of Hydra in password auditing.
- Analyse Linux authentication logs using command-line tools.
- Identify failed and successful SSH authentication attempts.
- Correlate source IP addresses, usernames, and timestamps.
- Investigate suspicious authentication activity using log evidence.

---

## Task 1 & Task 2: Incident Detection and SSH Fundamentals

### What Is SSH?

**SSH (Secure Shell)** is a network protocol that provides encrypted communication between a client and a remote system.

It is commonly used by system administrators and security professionals for:

- Remote server administration.
- Secure command execution.
- File transfers using SCP and SFTP.
- Remote troubleshooting.
- Managing Linux servers and network devices.

SSH normally operates over TCP port `22`, although administrators can configure it to use another port.

### SSH Authentication Process

A typical SSH password-authentication process follows these stages:

1. The client establishes a connection to the SSH server.
2. The client provides a username.
3. The server requests authentication.
4. The client supplies the required authentication information.
5. The server verifies the credentials.
6. If authentication succeeds, an authorized session is established.

### Password Authentication vs. SSH Key Authentication

| Feature | Password Authentication | SSH Key Authentication |
|---|---|---|
| Authentication method | Username and password | Public-private key pair |
| Security dependency | Password strength and account protections | Private-key protection and server configuration |
| Brute-force exposure | Vulnerable to password guessing | Not vulnerable to ordinary password guessing |
| Administration | Simple to configure | Requires key generation and management |
| Recommended use | Carefully controlled environments | Preferred for many administrative deployments |

SSH key authentication uses a private key held by the client and a corresponding public key configured on the server. The private key should never be shared.

### Inspecting the Compromised Host

After connecting to the target host as the `analyst` user, the following command was used:

```bash
id
```

The `id` command displays information about the current user's identity, including:

- UID: User ID.
- GID: Primary group ID.
- Supplementary groups.

The output identified the user's UID as `1002`.

### Task 2 – Answer

| Question | Answer |
|---|---|
| What UID number appears after running the `id` command on the compromised host? | `1002` |

---

## Task 3: Threat Actor's Side – Brute-Force Attacks and Hydra

### Understanding SSH Brute-Force Attacks

A brute-force attack is an authentication attack in which an automated tool repeatedly tests possible passwords against a target account.

Rather than exploiting a vulnerability in SSH itself, an attacker attempts to discover valid credentials through repeated authentication attempts.

Common reasons these attacks succeed include:

- Weak or commonly used passwords.
- Reused passwords across multiple services.
- Exposed usernames and organizational information.
- Lack of authentication rate limiting.
- Insufficient monitoring and account protection.

### Hydra

**Hydra** is a command-line tool used for testing authentication security across supported network services.

In authorized security assessments, it can help evaluate whether password policies and authentication controls resist automated guessing.

A general SSH testing command has the following structure:

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

| Option | Description |
|---|---|
| `-l` | Specifies a single username. |
| `-P` | Specifies a password-list file. |
| `ssh://server_ip` | Identifies the SSH service and target address. |

This command illustrates the structure of an authorized lab test. Password auditing should only be performed against systems for which permission has been granted.

### Task 3 – Answer

| Question | Answer |
|---|---|
| Which tool do attackers regularly use for brute-force attacks? | `hydra` |

---

## Task 4: Ready to Detect – Linux Authentication Log Analysis

This task focuses on investigating SSH authentication activity through Linux system logs.

Linux systems commonly record authentication events in:

```text
/var/log/auth.log
```

Older or rotated authentication records may be stored in files such as:

```text
/var/log/auth.log.1
```

These logs provide valuable evidence for identifying failed login attempts, invalid usernames, and successful authentication events.

### Important Authentication Log Entries

| Log Entry | Meaning |
|---|---|
| `Failed password` | An authentication attempt using an incorrect password. |
| `invalid user` | The attempted username does not correspond to a valid local account. |
| `Accepted password` | Password-based authentication succeeded. |
| `Accepted publickey` | Public-key authentication succeeded. |

### Step 1: Connect to the Target Host

From the TryHackMe AttackBox terminal, connect to the provided machine:

```bash
ssh analyst@<MACHINE_IP>
```

For this lab session, the target IP address was:

```text
10.49.166.149
```

Enter the credentials provided by the challenge when prompted.

### Step 2: Inspect Failed SSH Authentication Attempts

Search the rotated authentication log for failed password attempts:

```bash
grep "Failed password" /var/log/auth.log.1
```

This helps identify:

- Repeated authentication failures.
- Source IP addresses.
- Targeted usernames.
- Attempts against invalid accounts.

### Step 3: Identify Successful SSH Logins

Search for successful password authentication events:

```bash
grep "Accepted password" /var/log/auth.log.1
```

A successful authentication entry is important because it can indicate that an attempted password guess eventually succeeded.

However, a successful login alone does not prove malicious activity. It should be correlated with the surrounding events and the account's expected behaviour.

### Step 4: Correlate the Evidence

The investigation identified repeated SSH authentication attempts originating from:

```text
192.168.130.54
```

The targeted usernames, arranged alphabetically, were:

```text
it-admin
it-backup
it-support
```

Further log inspection established that `it-support` was the account that actually existed on the system.

The first successful password authentication for the active account occurred at:

```text
2026-07-28 10:27:29
```

### Investigation Summary

| Investigation Item | Finding |
|---|---|
| Brute-force activity | Confirmed by repeated failed attempts |
| Source IP address | `192.168.130.54` |
| Targeted usernames | `it-admin`, `it-backup`, `it-support` |
| Existing account | `it-support` |
| First successful authentication | `2026-07-28 10:27:29` |

The combination of repeated failed attempts and a subsequent successful login provides strong evidence of a successful password-guessing incident in the lab.

### Task 4 – Answers

| Question | Answer |
|---|---|
| Was the server actually under a brute-force attack? | `Yea` |
| Which IP address was used for the brute-force attack? | `192.168.130.54` |
| Which users were targeted? List alphabetically. | `it-admin, it-backup, it-support` |
| Which user account actually exists on the system? | `it-support` |
| When was the active user's password first cracked? | `2026-07-28 10:27:29` |

---

## Key Technical Takeaways

This challenge reinforced several important SSH security and log-analysis concepts.

1. **SSH provides encrypted remote access:** It is an essential protocol for administering Linux servers securely.
2. **Password authentication has limitations:** Weak or reused passwords can expose accounts to automated guessing.
3. **Hydra can automate authentication testing:** Security professionals can use it in authorized environments to assess password security.
4. **Authentication logs provide attack evidence:** Failed and successful login entries help reconstruct suspicious authentication activity.
5. **Source IP correlation matters:** Repeated attempts from the same source can help identify suspicious patterns.
6. **Timestamps establish event sequences:** Correlating failed and successful attempts helps analysts understand how an incident developed.
7. **Log analysis supports incident response:** Accurate evidence helps determine which accounts require further investigation.

---

## Defensive Recommendations

| Security Area | Recommended Practice |
|---|---|
| Authentication | Prefer SSH public-key authentication for administrative access. |
| Password Security | Enforce strong, unique passwords and prevent password reuse. |
| Access Control | Restrict SSH access to authorized users and trusted network locations. |
| SSH Configuration | Disable password authentication where key-based access is appropriately configured and tested. |
| Rate Limiting | Use appropriate connection limits and tools such as Fail2ban. |
| Monitoring | Monitor repeated failed logins, invalid usernames, and unusual successful logins. |
| Logging | Retain authentication logs and forward important records to a centralized logging or SIEM platform. |
| Incident Response | Investigate suspicious successful logins, rotate compromised credentials, and review active sessions. |

### Useful Linux Log-Analysis Commands

These commands are useful for further practice when investigating authentication events:

```bash
# Search failed password attempts
grep "Failed password" /var/log/auth.log

# Search successful password authentication
grep "Accepted password" /var/log/auth.log

# Search invalid usernames
grep "Invalid user" /var/log/auth.log

# Display the latest authentication log entries
tail -n 50 /var/log/auth.log

# Count failed password attempts
grep -c "Failed password" /var/log/auth.log
```

Log locations and formats can vary across Linux distributions. On systems using systemd's journal, authentication events may also be available through `journalctl`.

---

## Conclusion

Day 16, **Footprints in the Snow**, demonstrated how SSH brute-force attacks can be investigated through Linux authentication logs.

The practical exercise connected offensive security concepts with defensive monitoring. By examining failed login attempts, identifying targeted usernames, correlating source IP addresses, and locating successful authentication events, I gained a better understanding of how security analysts investigate suspicious remote access.

The most important lesson is that authentication logs are valuable sources of evidence. Proper monitoring, secure SSH configuration, strong authentication, and timely investigation help protect systems against unauthorized access.

**Challenge Status:** Completed

**Key Account Investigated:** `it-support`

**Attack Source:** `192.168.130.54`

---

*Disclaimer: This write-up documents activities performed in the authorized TryHackMe Advent of Cyber 2026 training environment. All testing was conducted against the provided lab systems.*
