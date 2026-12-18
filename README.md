# Advent of Cyber 2026

**A hands-on cybersecurity learning journey | TryHackMe**

This repository documents my participation in [TryHackMe Advent of Cyber 2026](https://tryhackme.com/), a practical cybersecurity learning event designed to develop security knowledge through daily challenges and hands-on exercises.

Throughout this event, I document my investigations, technical approaches, findings, and key takeaways to strengthen my understanding of cybersecurity and develop practical problem-solving skills.

---

## Progress Tracker

| Day | Challenge | Focus Area | Difficulty | Progress |
|:---:|---|---|:---:|:---:|
| 01 | [Who's Home?](Day-01-Whos-Home/) | Windows User Account Auditing & Event Logs | Easy | Completed |
| 02 | [Key Under the Mat](Day-02-Key-Under-the-Mat/) | Password Security & Credential Management | Easy | Completed |
| 03 | [Gone Phishing](Day-03-Gone-Phishing/) | Phishing Analysis & Email Security | Easy | Completed |
| 04 | [/home Alone](Day-04-Home-Alone/) | Linux CLI, System Monitoring & Web Enumeration | Easy | Completed |
| 05 | [Open House](Day-05-Open-House/) | OSINT, Web Enumeration & Metadata Analysis | Easy | Completed |
| 06 | [hLLM Alone](Day-06-hLLM-Alone/) | LLM Fundamentals & AI-Assisted Security Analysis | Easy | Completed |
| 07 | [Home (Page) Alone](Day-07-Home-Page-Alone/) | Web Fundamentals & Threat Investigation | Easy | Completed |
| 08 | [Behind Every Door](Day-08-Behind-Every-Door/) | Web Enumeration & Information Disclosure | Easy | Completed |
| 09 | [Next Door Neighbour](Day-09-Next-Door-Neighbour/) | IDOR, Broken Access Control & Web Application Security | Easy | Completed |
| 10 | [Let Myself In](Day-10-Let-Myself-In/) | SQL Injection, Authentication Bypass & Parameterised Queries | Easy | Completed |
| 11 | [Say the Magic Words](Day-11-say-the-magic-words/) | Prompt Injection, LLM Security & AI Guardrail Bypass | Easy | Completed |
| 12 | [Last Cookie Standing](Day-12-Last-Cookie-Standing/) | Race Conditions, TOCTOU & Web Application Security | Easy | Completed |
| 13 | [Neighbourhood Watch](Day-13-Neighbourhood-Watch/) | SOC Fundamentals, SIEM & Alert Investigation | Easy | Completed |
| 14 | [The Pickpocket](Day-14-The-Pickpocket/) | Malware Awareness, Info Stealers & Credential Security | Easy | Completed |
| 15 | [Who Turned Out the Lights?](Day-15-Who-Turned-Out-the-Lights/) | Network Traffic Analysis, Wireshark & HTTP Investigation | Easy | Completed |
| 16 | [Footprints in the Snow](Day-16-Footprints-in-the-Snow/) | SSH Security, Brute-Force Detection & Linux Log Analysis | Easy | Completed |
| 17 | [Unwrap the Evidence](Day-17-Unwrap-the-Evidence/) | Digital Forensics, File Signatures & Embedded Archive Analysis | Easy | Completed |
| 18 | [Homemade](Day-18-Homemade/) | Living Off the Land, Windows Event Logs & DFIR | Medium | Completed |
| 19 | Upcoming | To be updated | — | Pending |
| 20 | Upcoming | To be updated | — | Pending |
| 21 | Upcoming | To be updated | — | Pending |
| 22 | Upcoming | To be updated | — | Pending |
| 23 | Upcoming | To be updated | — | Pending |
| 24 | Upcoming | To be updated | — | Pending |

**Progress: 18 of 24 challenges completed (75%).**

---

## Side Quests

Alongside the daily challenges, this repository also documents additional Advent of Cyber side quests. These challenges provide opportunities to explore more advanced attack techniques and practical security scenarios.

| Challenge | Focus Area | Completion | Flags |
|---|---|:---:|:---:|
| [SQ1: The Unwinnable Game](Side-Quest-01-The-Unwinnable-Game/) | Web Security, Command Injection & Linux Privilege Escalation | Completed | 5/5 |

**Side Quest Progress:** 1 challenge completed.

---

## Repository Structure

```text
Advent-of-Cyber-2026/
│
├── README.md
│
├── Day-01-Whos-Home/
│   └── README.md
│
├── Day-02-Key-Under-the-Mat/
│   └── README.md
│
├── Day-03-Gone-Phishing/
│   └── README.md
│
├── Day-04-Home-Alone/
│   └── README.md
│
├── Day-05-Open-House/
│   └── README.md
│
├── Day-06-hLLM-Alone/
│   └── README.md
│
├── Day-07-Home-Page-Alone/
│   └── README.md
│
├── Day-08-Behind-Every-Door/
│   └── README.md
│
├── Day-09-Next-Door-Neighbour/
│   ├── README.md
│   └── screenshots/
│       ├── 01-login-portal.svg
│       ├── 02-mcskidy-account.svg
│       ├── 03-emeka-vane-account.svg
│       └── 04-wendell-barlowe-flag.svg
│
├── Day-10-Let-Myself-In/
│   └── README.md
│
├── Day-11-say-the-magic-words/
│   ├── README.md
│   └── 01-private-entry-flag.svg
│
├── Day-12-Last-Cookie-Standing/
│   └── README.md
│
├── Day-13-Neighbourhood-Watch/
│   └── README.md
│
├── Day-14-The-Pickpocket/
│   └── README.md
│
├── Day-15-Who-Turned-Out-the-Lights/
│   └── README.md
│
├── Day-16-Footprints-in-the-Snow/
│   └── README.md
│
├── Day-17-Unwrap-the-Evidence/
│   └── README.md
│
├── Day-18-Homemade/
│   └── README.md
│
└── Side-Quest-01-The-Unwinnable-Game/
    └── README.md
```

Each challenge has its own directory containing a dedicated write-up. Daily challenges and side quests are organized separately to keep the documentation structured and easy to navigate.

---

## Technical Areas

The event provides an opportunity to explore and practice different areas of cybersecurity, including:

| Area | Learning Focus |
|---|---|
| Network Security | Network analysis, protocols, traffic inspection, and attack techniques |
| Network Traffic Analysis | Packet inspection, PCAP analysis, HTTP streams, and Wireshark |
| Windows Security | User accounts, permissions, Windows utilities, and event logs |
| Linux Security | Command-line operations, system administration, and security configurations |
| SSH Security | Remote authentication, SSH configuration, and secure access |
| System Monitoring | System health checks, resource usage, service status, and log analysis |
| Security Operations | Monitoring, threat detection, SIEM, alert triage, and investigation |
| Malware Analysis | Malware fundamentals, information stealers, and credential theft |
| Credential Security | Password management, MFA, authentication, and credential protection |
| Brute-Force Detection | SSH authentication failures, password guessing, and suspicious login patterns |
| Linux Log Analysis | Authentication logs, event correlation, source IP identification, and timestamps |
| Windows Event Log Analysis | Process creation, event correlation, and Windows activity investigation |
| Digital Forensics | Evidence analysis, file signatures, embedded data, and archive extraction |
| DFIR | Digital forensics, incident investigation, evidence correlation, and response |
| Living Off the Land (LOTL) | Abuse of legitimate system binaries, scripts, and administrative utilities |
| PowerShell Security | Script execution, encoded commands, logging, and suspicious activity detection |
| Persistence Detection | Scheduled tasks, logon triggers, and suspicious execution mechanisms |
| Web Application Security | Web enumeration, vulnerability identification, and security testing |
| Broken Access Control | Authorization weaknesses, IDOR, and unauthorized resource access |
| Ethical Hacking | Reconnaissance, enumeration, and security assessment |
| Incident Response | Investigation, containment, and remediation |
| Password Security | Password strength, credential hygiene, password managers, and MFA |
| Email Security | Phishing analysis, email headers, authentication, and social engineering |
| AI & LLM Security | Language model fundamentals, AI-assisted analysis, and potential security risks |
| Prompt Injection | Direct and indirect injection, authority spoofing, and guardrail bypass |
| Linux Privilege Escalation | SUID permissions, insecure scripts, and privilege boundaries |
| Command Injection | Input validation, shell execution, and command injection vulnerabilities |
| OSINT | Public information gathering, metadata analysis, and digital footprint investigation |
| Race Conditions | Concurrent requests, TOCTOU vulnerabilities, and synchronization |
| Database Security | Transactions, row-level locking, atomic updates, and uniqueness constraints |
| API Security | HTTP methods, idempotency, and secure state-changing operations |

*The actual topics covered will be updated as I complete each challenge.*

---

## Documentation Approach

Each daily challenge and side quest write-up aims to cover:

1. **Challenge Overview** — Objective and background.
2. **Learning Objectives** — Concepts and skills explored.
3. **Technical Walkthrough** — Investigation steps and methodology.
4. **Tools and Techniques** — Technologies and commands used.
5. **Findings and Analysis** — Observations and technical results.
6. **Security Insights** — Lessons and defensive implications.
7. **Conclusion** — Summary of the challenge and learning outcomes.

The emphasis is on understanding the underlying concepts and documenting the investigation process, rather than simply collecting challenge answers.

---

## Learning Goals

- Improve practical cybersecurity and network security skills.
- Develop familiarity with security tools and investigation workflows.
- Strengthen Windows and Linux security knowledge.
- Understand common attack techniques and defensive measures.
- Improve network traffic analysis and packet inspection skills.
- Develop SSH security and Linux authentication log analysis skills.
- Improve malware awareness and credential protection practices.
- Develop system monitoring and troubleshooting skills.
- Explore AI and LLM applications in cybersecurity.
- Understand AI-specific risks such as prompt injection and guardrail bypass.
- Understand web vulnerabilities and access-control weaknesses.
- Develop OSINT and digital investigation skills.
- Improve understanding of Linux privilege escalation and command injection.
- Develop Windows forensic investigation and event log analysis skills.
- Understand Living Off the Land techniques and suspicious system utility abuse.
- Improve detection of persistence mechanisms and suspicious process activity.
- Build analytical and problem-solving abilities.
- Maintain consistent technical documentation.
- Build a practical foundation for a career in cybersecurity.

---

## Disclaimer

This repository is intended for educational and knowledge-sharing purposes. It contains personal learning notes and documentation based on authorized TryHackMe training environments.

All security testing and techniques should be performed only on systems where explicit authorization has been granted.

---

## About

**Ayush Hamal**  
B.Tech.Ed. Information Technology | Nepal

Interested in cybersecurity, network security, security operations, threat detection, and infrastructure security.

- **GitHub:** [@logiclinguist8989](https://github.com/logiclinguist8989)
- **Platform:** [TryHackMe](https://tryhackme.com/)

---

*Documenting the process. Understanding the threats. Building practical security skills.*
