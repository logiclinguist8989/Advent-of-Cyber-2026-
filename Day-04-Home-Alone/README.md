# Day 4: `/home Alone`

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Event:** Advent of Cyber 2026  
**Room:** `/home Alone`  
**Difficulty:** Easy  
**Target Host:** `ECTO1-WEB`  
**Operating System:** Ubuntu 24.04.4 LTS  
**User:** `mcskidy`  
**Category:** Linux CLI, System Health Monitoring & Web Directory Enumeration

---

## 1. Overview

Day 4 of Advent of Cyber 2026 focused on Linux command-line fundamentals, system health checks, service inspection, and web directory enumeration.

The challenge, **`/home Alone`**, involved investigating a forgotten Linux machine named `ECTO1-WEB`. After accessing the system using the provided credentials, I explored its environment, checked system resources, reviewed running services, and investigated an old web application.

The objective was to understand the system's current state, identify the forgotten project, and locate a secret hidden inside its Bash script.

## 2. Learning Objectives

Through this challenge, I learned how to:

- Identify the current user, hostname, and working directory.
- Inspect Linux system uptime and operating system information.
- Check memory and disk utilization.
- Examine system and service status using `systemctl`.
- Navigate Linux directories and inspect files.
- Understand Apache web server directory structures.
- Investigate Bash scripts and application files.
- Identify hardcoded secrets in application scripts.

## 3. Linux Commands Covered

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Displays the current working directory | `pwd` |
| `ls` | Lists directory contents | `ls -la` |
| `whoami` | Displays the current username | `whoami` |
| `hostname` | Displays the system hostname | `hostname` |
| `uptime -p` | Displays system uptime in readable format | `uptime -p` |
| `cat` | Displays file contents | `cat notes.txt` |
| `lsb_release -a` | Displays Linux distribution information | `lsb_release -a` |
| `free -h` | Displays memory and swap usage | `free -h` |
| `df -h` | Displays filesystem disk usage | `df -h` |
| `systemctl status` | Displays system or service status | `systemctl status apache2` |
| `cd` | Changes the current directory | `cd /var/www/ecto1` |
| `less` | Opens text in a scrollable viewer | `less call-ecto1.sh` |
| `\|` | Passes command output to another command | `cat file.sh \| less` |

## 4. Walkthrough and Investigation

### Task 1: Initial System Reconnaissance

After connecting to the target machine, I started by identifying the current user, working directory, hostname, and system uptime.

```bash
pwd
ls
whoami
hostname
uptime -p
```

**Observed results:**

| Command | Result |
|---|---|
| `pwd` | `/home/mcskidy` |
| `ls` | `notes.txt` |
| `whoami` | `mcskidy` |
| `hostname` | `ECTO1-WEB` |
| `uptime -p` | 397 days, 16 hours, 51 minutes |

The system had been running for approximately 397 days without interruption.

This immediately raised an interesting operational concern because a server running for such a long period may require maintenance, monitoring, and security updates.

### Task 2: Investigating McSkidy's Notes

Next, I inspected the `notes.txt` file in the user's home directory.

```bash
cat notes.txt
```

The notes contained development information from November 2025.

They revealed that McSkidy had created a project named **ECTO1** and left it running without properly configuring maintenance safeguards or log rotation.

This provided an important clue for locating the forgotten application.

### Task 3: System Health and Resource Monitoring

I then checked the operating system version, memory usage, disk utilization, and service status.

**Operating System Information**

```bash
lsb_release -a
```

**Observed result:** Ubuntu 24.04.4 LTS (Noble).

**Memory Usage**

```bash
free -h
```

The system reported approximately:

- Total RAM: 435 MiB
- Used RAM: 282 MiB
- Available RAM: 153 MiB

The `-h` option displays memory values in human-readable units.

**Disk Utilization**

```bash
df -h
```

The root filesystem showed:

- Used storage: 17 GB
- Total storage: 20 GB
- Utilization: 88%

High disk utilization can affect system stability and application performance, particularly when logs and temporary files are not managed properly.

**System Status**

```bash
systemctl status
```

The system reported a degraded state with one failed unit.

I then checked the Apache service:

```bash
systemctl status apache2
```

**Observed result:**

Apache HTTP Server was active and running.

The service had been running since November 2, 2025.

This indicated that the forgotten ECTO1 project was still being served through Apache.

### Task 4: Exploring the Apache Web Directory

After identifying Apache as an active service, I investigated its web directory.

I navigated to `/var/www`:

```bash
cd /var/www/
ls
```

**Observed directories:**

```text
ecto1
html
```

I entered the `ecto1` directory:

```bash
cd ecto1
ls
```

**Files discovered:**

```text
call-ecto1.sh
index.html
quotes.txt
```

The directory contained a Bash script, an HTML file, and a text file.

The presence of `call-ecto1.sh` made it an important file to inspect.

### Task 5: Inspecting the Bash Script

I used `cat` with `less` to inspect the script:

```bash
cat call-ecto1.sh | less
```

The pipe operator (`|`) passes the output of `cat` into `less`, allowing the file to be viewed page by page.

While examining the script, I discovered a hardcoded secret left behind in the application.

This demonstrated why sensitive information should never be embedded directly in application source code.

## 5. Task Answer

**Question: What is the secret revealed in the script file?**

<escape>```text
THM{m3rry_chr1stm4s_mcsk1dy}
```</escape>

## 6. Important Findings

| Finding | Observation |
|---|---|
| Hostname | `ECTO1-WEB` |
| Logged-in user | `mcskidy` |
| Operating System | Ubuntu 24.04.4 LTS |
| System Uptime | 397 days, 16 hours, 51 minutes |
| Memory Usage | 282 MiB used |
| Root Filesystem | 88% utilized |
| System State | Degraded |
| Web Server | Apache HTTP Server |
| Apache Status | Active and running |
| Project Directory | `/var/www/ecto1` |
| Secret Location | `call-ecto1.sh` |

## 7. Security and System Administration Takeaways

### System Enumeration

Commands such as `pwd`, `whoami`, `hostname`, and `uptime` provide essential information about an unfamiliar Linux system.

### System Health Monitoring

The `free -h` and `df -h` commands help identify memory and disk resource constraints.

Regular monitoring helps administrators detect potential problems before they affect services.

### Service Management

The `systemctl` command is useful for checking service status and identifying failed system units.

Understanding which services are running also helps identify potential entry points for further investigation.

### Web Directory Enumeration

Apache commonly serves website content from directories under `/var/www`.

Inspecting these directories can reveal application files, configuration mistakes, exposed scripts, and other security weaknesses.

### Hardcoded Secrets

Storing credentials, tokens, or other sensitive information directly in source code creates security risks.

Secrets should be managed through appropriate secret-management mechanisms and should not be exposed through publicly accessible application files.

## 8. Skills and Knowledge Practiced

- Linux Command Line Fundamentals
- Linux System Enumeration
- System Uptime and Health Checks
- Memory and Disk Monitoring
- Linux Service Inspection
- Apache Web Server Investigation
- Web Directory Enumeration
- Bash Script Inspection
- Sensitive Information Identification

## 9. Conclusion

Day 4 provided practical experience with Linux system administration and basic web server investigation.

I learned how to inspect an unfamiliar Linux machine, identify its operating system and resource utilization, examine running services, and investigate application files within Apache's web directory.

The challenge also highlighted important security practices, particularly regular system maintenance, log management, service monitoring, and avoiding hardcoded secrets in application scripts.

These skills provide a useful foundation for Linux administration, cybersecurity investigations, and server security assessment.

**Status:** Completed  
**Learning Progress:** Day 4 of Advent of Cyber 2026
