# Day 17 – Unwrap the Evidence

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room:** [Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)  
**Room Code:** `digitalforensics-aoc2026-0hl4xr6ed8`  
**Difficulty:** Easy  
**Focus Areas:** Digital Forensics, File Signature Analysis, Embedded Archives, ZIP Extraction

---

## 1. Room Overview

In Day 17 of Advent of Cyber 2026, I investigated a suspicious evidence file associated with the GET Bandits and the Wareville power blackout.

The challenge focused on digital forensic techniques for examining files that contain embedded data and unusual file structures. Although the evidence file appeared to contain additional data beyond its primary content, forensic inspection revealed an embedded, password-protected ZIP archive.

The objective was to identify the embedded archive, extract its contents, and recover information relevant to the investigation.

### Learning Objectives

- Understand file signatures and file structure analysis.
- Identify embedded data using hexadecimal offsets.
- Recognize ZIP archives embedded within other file formats.
- Extract password-protected archives using command-line tools.
- Interpret recovered evidence without making unsupported assumptions.

---

## 2. Lab Environment

| Component | Details |
|---|---|
| Platform | TryHackMe |
| Lab Environment | `AocDigitalForensics2026v0.1` |
| Target IP | `10.49.172.233` |
| Working Directory | `~/Desktop` |
| Evidence File | `grid_dump` |
| Recovered File | `orders.txt` |

---

## 3. Investigation Process

### Step 1: Access the Lab Environment

I accessed the provided digital forensics environment and opened a terminal.

The investigation was performed from the desktop directory:

```bash
cd ~/Desktop
```

The evidence file, `grid_dump`, was the primary artifact examined during the investigation.

### Step 2: Inspect File Signatures and Embedded Data

The initial forensic inspection revealed multiple data structures within the evidence file.

Notable findings included:

| Offset | Identified Data |
|---|---|
| `0x1E` | TIFF image data |
| `0x92A0B` | Encrypted ZIP archive entry containing `orders.txt` |
| `0x92B05` | Approximate end offset reported for the archive entry |

These findings indicated that the file contained more than one data structure.

**Technical Insight:** File signatures, also known as magic bytes, help identify file formats independently of file extensions. Examining hexadecimal offsets can help investigators locate embedded content that may not be immediately visible through normal file operations.

### Step 3: Extract the Embedded ZIP Archive

The investigation identified a password-protected ZIP archive embedded within `grid_dump`.

I used the following command to extract its contents:

```bash
unzip -P bl4ck0ut grid_dump
```

The command produced a warning:

```text
600587 extra bytes at beginning or within zipfile
```

Despite the warning, the extraction process continued and successfully recovered:

```text
inflating: orders.txt
```

**Technical Insight:** ZIP archives can sometimes be recovered even when additional data exists before or around the archive structure. A warning about extra bytes does not automatically mean that extraction has failed.

### Step 4: Examine the Recovered Evidence

After extraction, I inspected the contents of `orders.txt`:

```bash
cat orders.txt
```

The recovered file contained the following information:

```text
GET Bandits C2 server: 10.10.13.37 | disable grid lockout to restore power
```

This revealed a command-and-control (C2) server address and an instruction related to the power grid lockout.

---

## 4. Key Findings

| Finding | Recovered Information |
|---|---|
| Original evidence | `grid_dump` |
| Embedded archive | Password-protected ZIP |
| Archive password | `bl4ck0ut` |
| Extracted file | `orders.txt` |
| C2 server address | `10.10.13.37` |
| Recovered instruction | `disable grid lockout to restore power` |

The recovered information provides an investigative lead connecting the GET Bandits to the power grid incident.

However, the presence of a C2 address and an instruction in the recovered file should be treated as evidence requiring further investigation, rather than independent proof of who operated the server or carried out the activity.

---

## 5. Tools and Commands Used

| Tool / Command | Purpose |
|---|---|
| Terminal | Interacting with the lab environment |
| File signature inspection | Identifying embedded file formats |
| Hexadecimal offset analysis | Locating embedded data structures |
| `unzip` | Extracting the password-protected archive |
| `cat` | Reading the recovered text file |

### Important Commands

```bash
# Navigate to the working directory
cd ~/Desktop

# Extract the password-protected archive
unzip -P bl4ck0ut grid_dump

# Read the recovered evidence
cat orders.txt
```

---

## 6. Security Concepts Learned

### File Signature Analysis

File extensions are not reliable indicators of actual file content. Investigators can inspect file signatures and magic bytes to identify the underlying format.

### Embedded Files and Data Carving

A single file can contain multiple embedded data structures. Examining file offsets and signatures can help locate hidden or appended content.

### ZIP Archive Structure

ZIP archives have identifiable structural signatures. Additional data surrounding an archive may cause extraction warnings, but recovery can still be possible.

### Digital Evidence Handling

Forensic findings should be documented carefully. Original evidence should be preserved, and investigative work should ideally be performed on verified copies. Record hashes, commands, offsets, and extraction results to support reproducibility and evidence integrity.

---

## 7. Defensive Recommendations

Based on the concepts explored in this challenge, organizations should consider the following practices:

- Inspect suspicious files using trusted forensic tools.
- Validate file types instead of trusting file extensions.
- Use file integrity hashes such as SHA-256 to track evidence.
- Preserve original evidence and perform analysis on working copies.
- Restrict access to sensitive archives and protect encryption credentials.
- Investigate recovered C2 indicators through authorized threat intelligence and network monitoring.
- Maintain documented evidence-handling procedures.

---

## 8. Key Takeaways

This challenge demonstrated that suspicious files may contain embedded content that is not immediately apparent through ordinary file inspection.

The most important lessons from this investigation were:

1. File signatures help identify the actual structure of a file.
2. Hexadecimal offsets can reveal embedded data and archives.
3. ZIP extraction may succeed even when additional bytes trigger warnings.
4. Recovered files can provide valuable investigative leads.
5. Evidence should be preserved, documented, and interpreted carefully.

---

## 9. Challenge Status

**Status:** Completed

**Room:** [TryHackMe – Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)

**Advent of Cyber:** Day 17 of 24

---

*Disclaimer: This write-up documents my learning experience in an authorized TryHackMe training environment. All investigation and command execution were performed within the provided lab.*
