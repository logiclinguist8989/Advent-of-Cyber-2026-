# Day 18 – Homemade

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** [Homemade](https://tryhackme.com/room/livingoffthe-land-aoc2026-c6bd7rx4o6)  
**Room Code:** `livingoffthe-land-aoc2026-c6bd7rx4o6`  
**Date:** December 18, 2026  
**Difficulty:** Medium  
**Estimated Time:** 40 minutes  
**Focus Areas:** Living Off the Land (LOTL), Digital Forensics and Incident Response (DFIR), Windows Event Logs, PowerShell, Scheduled Tasks

---

## 1. Executive Summary

Day 18 focused on investigating a Living Off the Land (LOTL) attack against the Wareville Power Grid.

Instead of relying on custom malware, the attackers abused legitimate Windows utilities already available on the system. These tools are commonly used for administrative tasks, but they can also be misused to download payloads, execute scripts, stage malicious files, and establish persistence.

The investigation examined Windows Event Log (`.evtx`) files to reconstruct the attack activity, from the initial social-engineering technique to payload staging and scheduled-task persistence.

The investigation highlighted an important security challenge: legitimate, digitally signed system utilities can be abused for malicious purposes, making behavioral monitoring and event correlation essential for effective detection.

### Investigation Objectives

- Understand Living Off the Land techniques.
- Identify suspicious PowerShell execution.
- Analyze process creation and network activity.
- Investigate the abuse of legitimate Windows utilities.
- Identify persistence mechanisms involving scheduled tasks.
- Apply DFIR techniques to reconstruct an attack timeline.

---

## 2. Lab Environment

| Component | Details |
|---|---|
| Platform | TryHackMe |
| Lab Name | `aoc-day-18-living-off-the-land-v1` |
| Target IP | `10.48.136.186` |
| AttackBox IP | `10.48.144.99` |
| Event Logs | `task3-logs.evtx`, `task4-logs.evtx`, `task5-logs.evtx` |
| Operating System | Windows |

---

## 3. Understanding Living Off the Land (LOTL)

Living Off the Land is an attack technique in which threat actors misuse legitimate tools and utilities already available in an operating system.

Rather than introducing unfamiliar executables, attackers use trusted system components to perform malicious operations.

Examples of commonly abused Windows utilities include:

| Utility | Legitimate Purpose | Potential Abuse |
|---|---|---|
| `powershell.exe` | Automation and system administration | Script execution and payload retrieval |
| `certutil.exe` | Certificate management | Downloading or manipulating files |
| `bitsadmin.exe` | Background file transfers | Downloading malicious payloads |
| `curl.exe` | Data transfer | Retrieving external payloads |
| `mshta.exe` | Running HTML applications | Executing malicious scripts |

### Reference Resources

- [LOLBAS – Living Off the Land Binaries and Scripts](https://lolbas-project.github.io/)
- [GTFOBins – Unix/Linux Binary Abuse Reference](https://gtfobins.org/)

**Key Concept:** The presence of a legitimate system utility does not automatically indicate malicious activity. Detection requires examining how the utility was executed, its parent process, command-line arguments, network connections, and resulting file activity.

---

## 4. Investigation and Attack Chain

### Task 2 – Understanding LOTL Concepts

The first part of the investigation introduced the principles behind Living Off the Land attacks.

The main challenge with detecting LOTL activity is that attackers use tools that are already trusted by the operating system.

Traditional signature-based antivirus may struggle to distinguish legitimate administrative activity from malicious use of the same utilities.

This makes behavioral analysis important.

Investigators should examine:

- Parent and child process relationships.
- Command-line arguments.
- Unusual execution parameters.
- External network connections.
- Files created or modified by suspicious processes.
- Newly registered scheduled tasks.

### Task 3 – Initial Access and PowerShell Execution

**Evidence File:** `task3-logs.evtx`

The investigation revealed a social-engineering technique known as **ClickFix**.

The victim was presented with a fake CAPTCHA prompt that instructed them to execute a command through the Windows Run dialog (`Win + R`).

This technique relies on user interaction rather than exploiting a software vulnerability directly.

#### Process Execution Analysis

The event records showed suspicious process activity involving:

```text
explorer.exe
    └── powershell.exe
```

PowerShell was launched with hidden and non-interactive execution options and a Base64-encoded command.

The encoded command was decoded during the investigation, revealing an in-memory script retrieval and execution pattern involving:

- `DownloadString` – retrieves script content from a remote location.
- `IEX` (`Invoke-Expression`) – evaluates and executes the retrieved content.

The external destination identified in the evidence was:

```text
179[.]197[.]236[.]7/update.ps1
```

The use of in-memory execution can reduce the amount of script content written directly to disk, making investigation more dependent on process and script-execution telemetry.

**Finding:** The evidence showed that a user-initiated command led to suspicious PowerShell activity and remote script retrieval.

### Task 4 – Payload Staging Through Built-In Utilities

**Evidence File:** `task4-logs.evtx`

The next stage of the investigation focused on how the attackers retrieved and staged an additional executable.

The recovered activity showed the use of:

```text
certutil.exe
```

`certutil.exe` is a legitimate Windows certificate-management utility. However, it can also be abused to retrieve files from remote locations.

Other utilities commonly associated with LOTL activity include:

- `bitsadmin.exe`
- `curl.exe`
- `mshta.exe`

The investigation correlated three types of telemetry:

1. Process-creation events.
2. Outbound network connections.
3. File-creation events.

The combined evidence confirmed that a second-stage executable named:

```text
stage2.exe
```

was written to:

```text
C:\Windows\
```

**Finding:** The attackers abused a built-in Windows utility to retrieve and stage an executable in a system directory.

This demonstrates why monitoring only unfamiliar executables is insufficient. Legitimate tools can become part of a malicious execution chain.

### Task 5 – Persistence Through Scheduled Tasks

**Evidence File:** `task5-logs.evtx`

The final investigation stage examined how the attackers maintained access after a system restart or user logon.

Process-creation records showed the use of a native Windows scheduling utility to register a scheduled task.

The task was configured to execute at user logon and launch the previously staged binary.

The relevant persistence mechanism was:

**Windows Scheduled Tasks**

Scheduled tasks are legitimate Windows features used for automation, maintenance, and administrative operations. Attackers can abuse them to execute malicious programs automatically.

**Finding:** A scheduled task was registered with a logon trigger to execute the staged payload, providing a persistence mechanism.

---

## 5. Reconstructed Attack Chain

The investigation established the following high-level sequence:

```text
Fake CAPTCHA (ClickFix)
          |
          v
User executes command
          |
          v
PowerShell launched
          |
          v
Encoded command decoded
          |
          v
Remote script retrieved
          |
          v
certutil.exe abused
          |
          v
stage2.exe written to C:\Windows\
          |
          v
Scheduled task registered
          |
          v
Payload configured to execute at logon
```

This sequence illustrates how multiple legitimate Windows components can be combined into a malicious execution chain.

---

## 6. MITRE ATT&CK Mapping

The observed behaviors can be associated with the following MITRE ATT&CK techniques:

| Observed Behavior | ATT&CK Technique |
|---|---|
| ClickFix and user-executed command | T1204 – User Execution |
| PowerShell execution | T1059.001 – PowerShell |
| Abuse of signed system utilities | T1218 – System Binary Proxy Execution (context-dependent) |
| Remote payload retrieval | T1105 – Ingress Tool Transfer |
| Scheduled-task persistence | T1053.005 – Scheduled Task |

**Note:** These mappings describe the observed behaviors at a high level. A technique should only be assigned when the available evidence supports it. In particular, not every use of a signed Windows binary is automatically T1218.

Reference: [MITRE ATT&CK](https://attack.mitre.org/)

---

## 7. Detection and Defensive Recommendations

LOTL attacks require defenders to focus on behavior and context rather than relying exclusively on executable signatures.

### 7.1 Process Monitoring

Monitor unusual parent-child process relationships, especially:

- `explorer.exe` launching suspicious PowerShell commands.
- PowerShell using hidden or non-interactive execution options.
- Unexpected use of `certutil.exe`, `bitsadmin.exe`, and `mshta.exe`.
- Unusual command-line arguments and encoded commands.

### 7.2 PowerShell Logging

Enable appropriate PowerShell logging, including:

- Script Block Logging.
- Module Logging.
- PowerShell operational event monitoring.

These records can provide useful visibility into script activity that may otherwise be difficult to reconstruct.

### 7.3 Network Monitoring

Monitor outbound connections for:

- Unexpected external destinations.
- Unusual connections initiated by scripting utilities.
- Suspicious file downloads.
- Connections to destinations inconsistent with normal administrative activity.

DNS monitoring and network telemetry can help correlate process execution with external communication.

### 7.4 Persistence Monitoring

Audit scheduled-task creation and modification.

Investigate:

- Unexpected logon-triggered tasks.
- Tasks executing binaries from unusual locations.
- Tasks created by unexpected parent processes.
- Newly registered tasks with suspicious executable paths or arguments.

### 7.5 Least Privilege

Avoid running routine user sessions with unnecessary administrative privileges.

Limiting administrative access reduces the potential impact of successful social-engineering attacks.

### 7.6 Endpoint Detection and Response

Use endpoint monitoring to correlate:

- Process execution.
- Command-line arguments.
- File creation.
- Network activity.
- Scheduled-task registration.

A combination of these signals provides stronger detection than relying on any single event.

---

## 8. Key Lessons Learned

This challenge strengthened my understanding of Windows attack techniques and forensic investigation.

The most important takeaways were:

1. **LOTL attacks abuse trusted utilities:** Legitimate system tools can be misused to carry out malicious operations.
2. **ClickFix relies on social engineering:** Attackers can persuade users to execute commands themselves.
3. **PowerShell requires behavioral monitoring:** Encoded commands and in-memory script execution can make investigations more challenging.
4. **Event correlation matters:** Process, network, and file-creation records provide a clearer picture when analyzed together.
5. **Scheduled tasks are a persistence mechanism:** Legitimate automation features can be abused to execute payloads automatically.
6. **Defense should focus on behavior:** A trusted executable is not necessarily performing a trusted action.

---

## 9. Conclusion

Day 18 demonstrated how attackers can use built-in Windows utilities to avoid relying on custom malware and blend their activity into normal system operations.

By analyzing Windows Event Logs and correlating process creation, network connections, file activity, and scheduled-task registration, I reconstructed the major stages of the attack.

The investigation reinforced an important DFIR principle: understanding the context and behavior of system activity is essential for identifying threats that traditional signature-based detection may overlook.

---

## 10. Challenge Information

| Field | Value |
|---|---|
| Challenge | Homemade |
| Advent of Cyber | Day 18 of 24 |
| Difficulty | Medium |
| Status | Completed |
| Primary Focus | Living Off the Land and DFIR |

**Disclaimer:** This write-up documents analysis performed in an authorized TryHackMe training environment. All investigative activities were conducted within the provided lab.
