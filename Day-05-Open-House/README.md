# Advent of Cyber 2026 – Day 5: Open House

**OSINT | Web Enumeration | Metadata Analysis | Phishing Reconnaissance**

[![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square&logo=tryhackme)](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square)
![Day](https://img.shields.io/badge/Advent%20of%20Cyber-2026-blue?style=flat-square)

## Challenge Overview

| Detail | Information |
|---|---|
| Event | Advent of Cyber 2026 |
| Day | 05 |
| Challenge | Open House |
| Lab Title | `AoC.2026.D5.v.1.2` |
| Platform | TryHackMe |
| Difficulty | Easy |
| Target | `10.49.145.161` |
| AttackBox IP | `10.49.188.98` |
| Primary Focus | Open Source Intelligence (OSINT) |

**Room:** [TryHackMe – Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)

## Scenario

Every targeted phishing campaign begins with reconnaissance.

In this challenge, the investigation focuses on **The Wareville Gazette**, a fictional organization whose publicly accessible information reveals more than it initially appears to.

The objective is to understand how seemingly harmless information—staff directories, unlinked web pages, document metadata, and reused usernames—can be collected and correlated to construct a convincing spear-phishing pretext.

The investigation demonstrates how attackers can gather intelligence without exploiting software vulnerabilities or directly compromising accounts.

## Learning Objectives

- Understand the role of OSINT in phishing reconnaissance.
- Identify publicly exposed organizational information.
- Discover unlinked web directories and resources.
- Inspect `robots.txt` for publicly disclosed paths.
- Extract document metadata using `exiftool`.
- Correlate usernames with publicly available identities.
- Understand how reconnaissance supports targeted phishing campaigns.

## Technical Walkthrough

### Task 1: Everybody Got the Same Email

This task introduces the relationship between reconnaissance and phishing.

A convincing phishing campaign often relies on information collected before an email is sent. Understanding an organization's employees, responsibilities, communication patterns, and publicly available resources can make malicious messages appear more legitimate.

**Key concept:** Targeted phishing becomes more convincing when attackers use relevant organizational context.

### Task 2: Looking Up Wareville

#### 1. Staff and Email Format Enumeration

Started by accessing The Wareville Gazette website:

```text
http://10.49.145.161
```

Navigated to the **Our Team** section and examined the publicly available staff information.

The investigation revealed:

- Employee names
- Professional roles and responsibilities
- Reporting areas
- Organizational information
- Email address naming convention

The observed email format was:

```text
firstname.lastname@gazette.thm
```

**Security observation:** Public staff directories can expose information that helps attackers identify potential targets and construct believable email addresses.

#### 2. Discovering Unlinked Paths Through `robots.txt`

Next, inspected the website's `robots.txt` file:

```text
http://10.49.145.161/robots.txt
```

Reviewed the `Disallow:` directives to identify paths that website administrators had requested search engine crawlers not to index.

Navigated directly to the discovered path using the browser.

**Important security concept:**

A `robots.txt` file is not an access-control mechanism. Its directives provide crawling guidance to compliant search engine bots. They do not prevent users or attackers from accessing publicly available resources.

Sensitive resources should be protected through proper authentication and authorization controls.

#### 3. Extracting Document Metadata with `exiftool`

Downloaded the following document from the discovered location:

```text
WarevilleGazetteAnnualReport2025.pdf
```

Used `exiftool` to inspect its metadata:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

The metadata contained an important field:

| Metadata Field | Finding |
|---|---|
| Author | `jfrostwood` |

The author field exposed a username that could be used for further investigation.

**Security observation:** Documents can contain metadata that reveals information about their creators, software, and internal document properties.

#### 4. Username Correlation and Contributor Investigation

Searched for the discovered username:

```text
jfrostwood
```

Correlated the username with publicly available contributor information on The Wareville Gazette website.

The investigation identified:

**Jamie Frostwood**

- Features desk lead since 2023.
- Covers town council activities.
- Reports on harbour redevelopment.
- Covers winter markets.

Additional contributor information was also reviewed:

| Contributor | Publicly Available Information |
|---|---|
| Jamie Frostwood | Features desk lead; town council, harbour redevelopment, and winter markets |
| Danniston | Harbour and fishing fleet reporting since 2022 |
| Marchetti | Business, local economy, and annual circulation figures |

This information demonstrates how a single metadata value can become a starting point for broader intelligence gathering.

### Task 3: What the Town Gave Away

The final task highlights the security implications of combining publicly available information.

Individually, the exposed details may appear harmless:

- A public employee directory.
- An uploaded annual report.
- A document author field.
- A reused username.
- Public contributor profiles.

However, when correlated, these details can reveal organizational structure, employee responsibilities, email conventions, and relevant topics.

An attacker could use this information to create a phishing message that appears relevant to a particular employee or department.

**Further practice:** [TryHackMe – OhSINT](https://tryhackme.com/room/ohsint)

## Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Web Browser | Website reconnaissance and manual enumeration |
| `robots.txt` | Identifying crawler-disallowed paths |
| `exiftool` | Extracting document metadata |
| Username Correlation | Connecting exposed identifiers with public profiles |
| OSINT | Collecting and analyzing publicly available information |

## Key Findings

The investigation demonstrated several ways publicly accessible information can expose an organization's internal context.

| Finding | Security Implication |
|---|---|
| Public staff directory | Exposes employee names and responsibilities |
| Email naming convention | Helps predict organizational email addresses |
| `robots.txt` directives | May reveal interesting unlinked paths |
| PDF author metadata | Can disclose usernames and document creators |
| Reused usernames | Can connect separate public information sources |
| Contributor profiles | Provide context for convincing spear-phishing messages |

## Defensive Takeaways

### 1. Audit Public Information

Regularly review publicly accessible employee profiles, staff directories, organizational charts, and documents.

### 2. Sanitize Document Metadata

Before publishing documents, inspect and remove unnecessary metadata, including:

- Author names
- Internal file paths
- Usernames
- Software and document properties
- Other sensitive identifying information

### 3. Protect Unlinked Resources

Do not rely on hidden URLs or `robots.txt` directives to protect sensitive content. Implement proper authentication and authorization.

### 4. Reduce Username Exposure

Avoid unnecessary reuse of usernames across public platforms where possible, especially when they can reveal employee identities or organizational relationships.

### 5. Strengthen Phishing Awareness

Train employees to recognize targeted phishing attempts that reference real colleagues, organizational activities, and familiar business contexts.

### 6. Treat Public Information as Persistent

Information published online may be copied, indexed, archived, or collected by third parties. Removing the original resource does not guarantee that all copies disappear.

## Key Learning Outcomes

Through this challenge, I learned that:

- OSINT plays an important role in the early stages of targeted attacks.
- Publicly accessible information can expose organizational details.
- `robots.txt` does not provide access protection.
- Document metadata can reveal information that is not visible in the document itself.
- Username correlation helps connect information across different sources.
- Multiple harmless-looking details can collectively create a convincing phishing pretext.

## Conclusion

Day 5 demonstrated that cybersecurity risks do not always begin with software vulnerabilities or direct system compromise.

Information exposed through websites, documents, and public profiles can provide attackers with valuable intelligence. By combining web enumeration, metadata extraction, and username correlation, an attacker can develop a detailed understanding of an organization and its employees.

The key lesson is that **information exposure is a security risk, even when the information is publicly available by design.**

---

*Documenting the process. Understanding the threats. Building practical security skills.*
