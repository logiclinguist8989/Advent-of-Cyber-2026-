# Advent of Cyber 2026 — Day 7: Home (Page) Alone

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Event:** Advent of Cyber 2026 — Day 7  
**Room:** [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an)  
**Category:** Web Fundamentals & Threat Investigation  
**Difficulty:** As listed on TryHackMe  
**Completion:** 100%

---

## Overview

Day 7, *Home (Page) Alone*, introduces fundamental web technologies and explores how browsers communicate with web servers.

The scenario involves a suspicious holiday-themed email sent to employees in Wareville. The message directs recipients to a website designed to collect confidential information, including installed security software, tools used, and employee roles.

As McSkidy investigates the suspicious website, the challenge explores HTML, CSS, JavaScript, DNS resolution, HTTP requests, request headers, and server response codes.

This exercise demonstrates why understanding web fundamentals is important when investigating phishing campaigns and suspicious websites.

## Learning Objectives

- Understand the basic structure of a web page.
- Differentiate between HTML, CSS, and JavaScript.
- Understand how DNS resolves domain names into IP addresses.
- Learn how browsers communicate with web servers.
- Identify common HTTP request methods.
- Understand HTTP headers and response status codes.
- Recognize suspicious websites used in phishing campaigns.

---

## Technical Walkthrough

### Task 1: Introduction

The challenge begins with a scenario involving a suspicious holiday-themed email sent to employees in Wareville.

The email promises an opportunity to enjoy holidays and directs recipients to the following URL:

```text
https://tbfc-holiday-2026.thm/confirm
```

The website is designed to collect potentially sensitive organizational information, including:

- Tools used by employees.
- Installed security software.
- Employee roles and responsibilities.

**Security Insight:** Attackers can use attractive offers, urgency, and curiosity to encourage employees to visit malicious websites and disclose sensitive information.

---

### Task 2: How a Web Page Is Made

The website interface contains multiple tabs that allow investigation of the phishing form, underlying page code, and browser requests.

This task introduces the three fundamental technologies used to build modern web pages.

**1. HTML — HyperText Markup Language**

HTML defines the structure and content of a web page using elements such as:

```html
<html>
<head>
    <title>Example Website</title>
</head>
<body>
    <h1>Welcome</h1>
    <p>This is a sample webpage.</p>
</body>
</html>
```

**2. CSS — Cascading Style Sheets**

CSS controls the appearance and layout of a web page, including colors, fonts, spacing, alignment, and positioning.

Example:

```css
body {
    background-color: #fdf6e3;
}
```

**3. JavaScript**

JavaScript adds dynamic behavior and interactivity, including animations, pop-ups, form validation, and interactive elements.

#### Questions and Answers

| Question | Answer |
|---|---|
| What language defines the structure of web pages and uses tags like `<p>`? | `HTML` |
| What is the hex value of the website's background? | `#fdf6e3` |
| What language can be used for web page animation and interactivity? | `JavaScript` |

**Key Observation:** HTML provides structure, CSS controls presentation, and JavaScript adds behavior. Understanding these technologies helps security analysts inspect suspicious web pages and identify potentially malicious functionality.

---

### Task 3: GET Bandits and Their Site

This task explores how a browser communicates with a web server and investigates the infrastructure behind the suspicious holiday website.

The investigation focuses on two important concepts: DNS resolution and HTTP communication.

#### 1. DNS Resolution

Domain Name System (DNS) translates human-readable domain names into IP addresses that computers use to communicate.

During the investigation, the suspicious domain resolved to:

```text
Domain: tbfc-holiday-2026.thm
IP Address: 10.10.87.42
```

DNS resolution allows browsers to locate the server hosting a website.

#### 2. HTTP and HTTPS Communication

HTTP (Hypertext Transfer Protocol) defines how clients and servers exchange requests and responses.

HTTPS provides HTTP communication protected by TLS encryption.

Common HTTP request methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource from a server |
| POST | Submit data to a server |
| DELETE | Request removal of a resource |

For example, a browser may use GET to load a web page and POST to submit information through a form.

#### 3. HTTP Headers

HTTP headers provide additional information about requests and responses.

One important request header is:

```http
User-Agent: Mozilla/5.0
```

The User-Agent header identifies information about the client making the request, such as the browser and operating system. The value observed in this challenge was `Mozilla/5.0`.

#### 4. HTTP Status Codes

Servers return status codes to indicate the result of a request.

| Status Code | Meaning |
|---|---|
| 200 | OK — Request succeeded |
| 404 | Not Found — Requested resource could not be found |

The investigation identified the server response status code as:

```text
200 OK
```

#### Questions and Answers

| Question | Answer |
|---|---|
| What is the IP address of the malicious `tbfc-holiday-2026.thm` domain? | `10.10.87.42` |
| What `User-Agent` header did the browser provide? | `Mozilla/5.0` |
| What status code did the web server return? | `200` |

**Key Observation:** DNS, HTTP methods, headers, and response codes provide useful information when investigating suspicious websites and understanding browser-server communication.

---

## Findings and Analysis

The investigation demonstrated how a phishing website can use ordinary web technologies and protocols to collect information from unsuspecting visitors.

| Investigation Area | Finding |
|---|---|
| Suspicious Domain | `tbfc-holiday-2026.thm` |
| Resolved IP Address | `10.10.87.42` |
| Background Color | `#fdf6e3` |
| Web Page Structure | HTML |
| Page Styling | CSS |
| Interactive Behavior | JavaScript |
| User-Agent | `Mozilla/5.0` |
| HTTP Response | `200 OK` |

## Key Takeaways

1. **Inspect suspicious URLs:** Do not trust links simply because they appear in attractive or legitimate-looking emails.
2. **Understand web technologies:** HTML, CSS, and JavaScript are essential for understanding how websites are structured and operate.
3. **Understand DNS:** Domain resolution can help identify the infrastructure behind suspicious websites.
4. **Analyze HTTP traffic:** Request methods, headers, and status codes provide useful information during web investigations.
5. **Do not trust successful responses:** An HTTP `200 OK` response only indicates that the request succeeded; it does not establish that a website is safe.
6. **Protect sensitive information:** Avoid submitting organizational or personal information to unverified websites.

## Tools and Technologies

- **Web Browser:** Inspecting the suspicious website.
- **Browser Developer Tools:** Reviewing page structure and browser request information.
- **HTML:** Understanding web page structure.
- **CSS:** Inspecting website styling.
- **JavaScript:** Understanding interactive website behavior.
- **DNS:** Understanding domain-to-IP resolution.
- **HTTP/HTTPS:** Analyzing browser-server communication.

## Conclusion

Day 7, *Home (Page) Alone*, provided practical exposure to web fundamentals through the investigation of a suspicious phishing website.

The challenge strengthened my understanding of HTML, CSS, JavaScript, DNS resolution, HTTP methods, request headers, and server response codes.

These concepts provide an important foundation for future cybersecurity activities, particularly web application security, phishing investigations, network traffic analysis, and threat detection.

**Challenge Status:** Completed  
**Completion:** 100%  
**Learning Focus:** Web Fundamentals, DNS, HTTP/HTTPS, and Phishing Investigation.
