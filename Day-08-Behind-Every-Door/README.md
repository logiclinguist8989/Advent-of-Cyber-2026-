# Advent of Cyber 2026 — Day 8: Behind Every Door

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Event:** Advent of Cyber 2026 — Day 8  
**Category:** Web Enumeration & Web Application Security  
**Difficulty:** As listed on TryHackMe  
**Target:** `10.48.179.17`  
**Tool:** Gobuster  
**Completion:** Completed

---

## Overview

Day 8, *Behind Every Door*, focuses on discovering hidden web directories and exposed configuration files through directory and file enumeration.

In this challenge, McSkidy investigates The Wareville Gazette before the GET Bandits, Echo and Techo, discover an exposed entry point.

The investigation uses Gobuster to identify unlinked web directories, uncover an administrative login page, and locate a publicly accessible `config.env` file containing CMS credentials.

Using the exposed credentials, the admin dashboard can be accessed to retrieve the challenge flag.

This exercise demonstrates how poor web server configuration and exposed sensitive files can provide attackers with an opportunity to compromise web applications.

## Learning Objectives

- Understand directory and file enumeration.
- Learn how to use Gobuster for web content discovery.
- Identify hidden administrative endpoints.
- Understand HTTP response codes during enumeration.
- Discover publicly exposed environment configuration files.
- Recognize the risks of storing credentials inside the web root.
- Understand the importance of authentication and access control.

---

## Technical Walkthrough

### Task 1: Start the Environment and Inspect the Target

Start the TryHackMe target machine and AttackBox.

**Target URL:**

```text
http://10.48.179.17
```

The target hosts *The Wareville Gazette*, a website containing articles and a search interface.

Initial inspection does not reveal any visible links to an administrative login page or staff portal.

However, the absence of a visible link does not mean that the corresponding resource does not exist.

**Security Insight:** Web applications may contain unlinked directories, administrative interfaces, backup files, and configuration files that can be discovered through automated enumeration.

---

### Task 2: Directory Enumeration with Gobuster

Gobuster is a command-line tool used for discovering directories, files, DNS subdomains, and other resources through wordlist-based enumeration.

For this challenge, directory enumeration was performed using the `common.txt` wordlist.

**Command:**

```bash
gobuster dir -u http://10.48.179.17 -w /usr/share/wordlists/dirb/common.txt
```

**Command Breakdown:**

| Option | Description |
|---|---|
| `gobuster` | Starts Gobuster |
| `dir` | Enables directory and file enumeration |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

The scan tests candidate directory and file names against the target web server.

During enumeration, the following endpoint was discovered:

```text
/admin
```

The server returned an HTTP `301` response, indicating that the resource redirects to:

```text
http://10.48.179.17/admin/
```

This revealed an administrative endpoint that was not linked from the homepage.

**Security Insight:** Unlinked administrative paths can still be discovered through automated directory enumeration. Sensitive endpoints must be protected through authentication and authorization rather than relying on hidden URLs.

---

### Task 3: Discover Exposed Environment Files

After discovering the admin directory, the investigation continued by searching for exposed environment configuration files.

Gobuster supports extension-based enumeration through the `-x` option.

**Command:**

```bash
gobuster dir -u http://10.48.179.17 -w /usr/share/wordlists/dirb/common.txt -x env
```

**Additional Option:**

| Option | Description |
|---|---|
| `-x env` | Tests candidate filenames with the `.env` extension |

The scan discovered:

```text
/config.env
```

The server returned:

```text
Status: 200
```

This indicated that the configuration file was publicly accessible.

**Security Insight:** Environment files frequently contain sensitive application configuration, including database credentials, API keys, authentication secrets, and other environment variables. Such files should never be publicly accessible.

---

### Task 4: Retrieve Credentials and Access the Admin Dashboard

The exposed configuration file was accessed through the browser:

```text
http://10.48.179.17/config.env
```

Its contents revealed CMS authentication variables:

```env
CMS_USERNAME=<lab-provided username>
CMS_PASSWORD=<lab-provided password>
```

The credentials were then used to authenticate through the administrative interface:

```text
http://10.48.179.17/admin/
```

After successful authentication, the admin dashboard displayed the challenge flag.

**Important:** The CMS password and flag are generated or provided by the running lab environment. They are intentionally not hardcoded in this write-up.

**Security Insight:** Exposing configuration files can turn a simple information-disclosure vulnerability into an authentication compromise.

---

## Findings and Analysis

| Investigation Area | Finding |
|---|---|
| Target Website | The Wareville Gazette |
| Target IP | `10.48.179.17` |
| Enumeration Tool | Gobuster |
| Wordlist | `common.txt` |
| Hidden Directory | `/admin/` |
| Admin Discovery Status | HTTP `301` |
| Exposed Configuration File | `/config.env` |
| Configuration File Status | HTTP `200` |
| Exposed Information | CMS username and password |
| Final Access | Admin dashboard |

## Core Technical Concepts

### 1. Directory and File Enumeration

Directory enumeration identifies resources that may not be directly linked from a website.

Common wordlists contain candidate names such as:

```text
admin
login
config
backup
uploads
```

Automated tools test these names and analyze server responses to identify potentially interesting resources.

### 2. Understanding HTTP Status Codes

| Status Code | Meaning | Enumeration Significance |
|---|---|---|
| `200` | OK | Resource exists and the request succeeded |
| `301` | Moved Permanently | Resource redirects to another location |
| `403` | Forbidden | Access is denied |
| `404` | Not Found | Requested resource was not found |

A `403` response can still reveal that a resource or endpoint exists, even though its contents cannot be accessed.

### 3. Environment Configuration Files

Environment files such as `.env` or custom files such as `config.env` are commonly used to store application configuration.

They may contain:

- Database usernames and passwords.
- API keys.
- Application secrets.
- Authentication credentials.
- Service configuration variables.

These files should be stored outside publicly served directories and protected through appropriate file permissions and secret-management practices.

---

## Defensive Takeaways

1. **Do not rely on security through obscurity:** Hidden or unlinked directories can be discovered through automated enumeration.
2. **Protect administrative interfaces:** Enforce strong authentication, authorization, and access restrictions.
3. **Remove exposed configuration files:** Never leave `.env`, `config.env`, backups, or temporary files accessible through the public web root.
4. **Use proper secret management:** Store sensitive credentials securely and rotate any secrets that have been exposed.
5. **Monitor web server logs:** Repeated requests to numerous directories and filenames may indicate automated enumeration.
6. **Apply least privilege:** Ensure web server processes cannot unnecessarily access sensitive system files.

## Tools and Technologies

- **Gobuster:** Directory and file enumeration.
- **AttackBox:** Environment used to conduct the investigation.
- **Common Wordlists:** Candidate paths used for content discovery.
- **Web Browser:** Inspecting exposed configuration files and accessing the admin dashboard.
- **HTTP:** Understanding server responses and resource availability.

## Conclusion

Day 8, *Behind Every Door*, demonstrated how directory and file enumeration can uncover hidden administrative endpoints and publicly accessible configuration files.

Using Gobuster, I discovered an administrative interface and an exposed `config.env` file. The credentials stored in the file provided access to the CMS dashboard, demonstrating how information disclosure can lead to unauthorized access.

The main lesson is that web application security requires more than hiding sensitive URLs. Proper authentication, secure configuration, restricted file access, and continuous monitoring are essential to protecting web applications.

**Challenge Status:** Completed  
**Learning Focus:** Web Enumeration, Gobuster, HTTP Status Codes, Information Disclosure, and Web Application Security.
