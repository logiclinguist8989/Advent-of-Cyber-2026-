# TryHackMe Write-up: Next Door Neighbour

**Advent of Cyber 2026 — Day 9**

**IDOR | Broken Access Control | Web Application Security**

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square&logo=tryhackme)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

---

## Table of Contents

- [Challenge Overview](#challenge-overview)
- [Scenario Overview](#scenario-overview)
- [Learning Objectives](#learning-objectives)
- [Task 1: The Portal Has Been Busy](#task-1-the-portal-has-been-busy)
- [Task 2: One Number Away](#task-2-one-number-away)
- [Task 3: Hiding the Number Is Not a Fix](#task-3-hiding-the-number-is-not-a-fix)
- [Proper Remediation](#proper-remediation)
- [Key Findings](#key-findings)
- [Tools and Techniques](#tools-and-techniques)
- [Key Takeaways](#key-takeaways)
- [Conclusion](#conclusion)

---

## Challenge Overview

| Detail | Information |
|---|---|
| Event | Advent of Cyber 2026 |
| Day | 09 |
| Challenge | Next Door Neighbour |
| Room ID | `idor-aoc2026-n8fbmwsa5v` |
| Platform | TryHackMe |
| Target IP | `10.49.158.115` |
| AttackBox IP | `10.49.184.27` |
| Status | Completed (100%) |
| Primary Focus | IDOR and Broken Access Control |

**Room:** [TryHackMe – Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v)

---

## Scenario Overview

McSkidy continues investigating **The GET Bandits** and turns her attention to **The Wareville Gazette** subscriber portal.

The portal stores subscriber information, including names, delivery addresses, and account details. The investigation begins with a legitimate subscriber session to determine whether the application properly enforces access controls when retrieving individual account records.

The central vulnerability explored in this challenge is **Insecure Direct Object Reference (IDOR)**.

> IDOR occurs when an application uses a user-controlled identifier to retrieve an object without verifying whether the authenticated user is authorized to access that object.

---

## Learning Objectives

- Understand Insecure Direct Object Reference (IDOR).
- Identify insecure object references in web applications.
- Examine URL parameters used to retrieve account information.
- Understand the difference between authentication and authorization.
- Recognize the risks of sequential identifiers.
- Understand why encoding and identifier obscurity do not fix access-control vulnerabilities.
- Learn appropriate server-side authorization practices.

---

## Task 1: The Portal Has Been Busy

The investigation introduces The Wareville Gazette subscriber portal:

```text
http://10.49.158.115
```

The application contains subscriber records with information such as:

- Subscriber names
- Email addresses
- Delivery addresses
- Account and membership details
- Private account notes

Starting with a valid subscriber session provides an opportunity to investigate how the application handles requests for individual account records.

**Core concept: IDOR**

An application may authenticate a user successfully but still fail to verify whether that user has permission to access a particular resource. This creates an opportunity for unauthorized access to other users' information.

---

## Task 2: One Number Away

### 1. Accessing the Sign-In Portal

Opened the target application in the browser:

```text
http://10.49.158.115
```

The website displayed The Wareville Gazette subscriber sign-in page.

![Sign-in screen for The Wareville Gazette subscriber portal](screenshots/01-login-portal.svg)

*Figure 1: Subscriber portal sign-in page.*

I signed in using the credentials provided by the TryHackMe challenge for McSkidy's account. After successful authentication, the application displayed McSkidy's subscriber profile.

| Field | Value |
|---|---|
| Subscriber | McSkidy |
| Subscriber Reference | `54` |
| Email | `mcskidy@tbfc.thm` |
| Address | `14 Frostmill Road, Wareville` |
| Member Since | November 2019 |

![McSkidy subscriber account page showing Subscriber reference 54](screenshots/02-mcskidy-account.svg)

*Figure 2: McSkidy's authenticated subscriber account page.*

### 2. Identifying the IDOR Vulnerability

While examining the account page, I observed that the application used a URL parameter named `user_id` to determine which subscriber record was displayed:

```text
http://10.49.158.115/account.php?user_id=54
```

The application appeared to use the supplied identifier to retrieve the corresponding subscriber record. To test the access controls within the authorized lab environment, I changed the `user_id` value:

```text
http://10.49.158.115/account.php?user_id=53
```

This request returned another subscriber's account information, belonging to **Emeka Vane**.

| Field | Value |
|---|---|
| Subscriber Reference | `53` |
| Name | Emeka Vane |
| Email | `emeka.vane@wareville.thm` |
| Address | `40 The Slipway, Wareville` |
| Member Since | 2014 |

![Emeka Vane's account page showing Subscriber reference 53](screenshots/03-emeka-vane-account.svg)

*Figure 3: Accessing another subscriber's account using a modified `user_id` value.*

This demonstrated that the application was not properly restricting access to subscriber records.

### 3. Accessing the Head of Security's Account

I then tested another identifier:

```text
http://10.49.158.115/account.php?user_id=1
```

The application returned the account belonging to **Wendell Barlowe**, identified as the Head of Security.

| Field | Value |
|---|---|
| Subscriber Reference | `1` |
| Name | Wendell Barlowe |
| Email | `wendell.barlowe@gazette.thm` |
| Address | `2 Quay Cottages, Wareville` |
| Subscription | Staff account, Head of Security |
| Member Since | March 2004 |

![Wendell Barlowe's account at user_id=1 revealing private notes and the flag](screenshots/04-wendell-barlowe-flag.svg)

*Figure 4: Accessing the Head of Security's account and discovering private account notes.*

The account's private notes contained an important investigative clue:

> "Reminder to self: the pattern is the same in every case. Every household that clicked had somebody named on our own staff page, and every one of those emails quoted something the Gazette had already published itself. Whoever is doing this read the town first and then wrote to it. I have put that to the council twice now and been told both times not to alarm anyone."

This provided additional context about the targeted phishing campaign affecting Wareville.

**Flag discovered:**

```text
THM{n3v3r_ch3ck3d_th3_t1ck3t}
```

### 4. Understanding Why the Vulnerability Works

The vulnerability exists because the application does not distinguish between authentication and authorization.

| Concept | Question It Answers | Example in This Challenge |
|---|---|---|
| **Authentication** | Who are you? | McSkidy signs in with valid credentials |
| **Authorization** | What are you allowed to access? | Should McSkidy be able to view subscriber `1` or `53`? |

What happened in this challenge:

1. McSkidy successfully authenticated.
2. The application accepted requests containing different `user_id` values.
3. The server returned subscriber records without checking ownership or permissions.
4. Other users' private information became accessible.

The application authenticated the user but failed to enforce **object-level authorization**.

### Task 2 Answers

| Question | Answer |
|---|---|
| What is the URL parameter that determines which account is displayed? | `user_id` |
| What flag is stored in the Head of Security's account notes? | `THM{n3v3r_ch3ck3d_th3_t1ck3t}` |

---

## Task 3: Hiding the Number Is Not a Fix

This task explores why hiding or changing object identifiers does not solve IDOR vulnerabilities.

### 1. Encoding Identifiers

One possible approach is to encode sequential identifiers using Base64:

```text
54 → NTQ=
```

However, Base64 is an encoding mechanism, not encryption. It can be decoded easily:

```bash
echo "NTQ=" | base64 -d
```

Output:

```text
54
```

An attacker who obtains an encoded identifier can decode it and understand the underlying value.

**Why it fails:** Encoding does not enforce access permissions or protect the requested object.

### 2. Using Random or Non-Sequential Identifiers

Another approach is to replace sequential identifiers with UUIDs or other unpredictable values. For example, `54` could be replaced with:

```text
550e8400-e29b-41d4-a716-446655440000
```

This makes guessing identifiers more difficult, but it does not eliminate the underlying vulnerability. If an unauthorized user obtains a valid identifier (through a leaked link, log file, or referrer header), missing authorization checks still allow access to the record.

**Why it fails:** Unpredictable identifiers reduce discoverability but do not replace authorization.

### Comparison

| Approach | Why It Is Insufficient |
|---|---|
| Base64 encoding | Reversible and provides no access control |
| Random IDs / UUIDs | Harder to guess, but leaked identifiers may still be accessible |
| Client-side restrictions | Can be bypassed because users control their own requests |

> **Note:** Sequential identifiers are not a defense. They are the condition that makes enumeration trivial when authorization is missing.

---

## Proper Remediation

The correct solution is to implement **server-side authorization checks for every object request**. Before returning a subscriber record, the application must verify that the authenticated user has permission to access the requested resource.

```python
# Conceptual example of server-side authorization

requested_user_id = request.GET.get("user_id")
authenticated_user_id = session["user_id"]
user_role = session.get("role")

is_owner = str(requested_user_id) == str(authenticated_user_id)
is_authorized_staff = user_role in ("support_admin", "security_admin")

if not (is_owner or is_authorized_staff):
    return forbidden_response()

subscriber = get_subscriber(requested_user_id)
return render_account(subscriber)
```

This is a simplified illustration. Real applications should use a centralized authorization layer with explicit role-based or permission-based rules, and staff access should itself be logged and audited.

**Security best practices:**

- Enforce authorization on the server for every object request.
- Verify resource ownership before returning sensitive data.
- Implement role-based access control where appropriate.
- Apply least-privilege principles.
- Avoid relying on hidden URLs or unpredictable identifiers.
- Log and monitor suspicious unauthorized access attempts.
- Test object-level authorization during security assessments.

---

## Key Findings

| Finding | Security Impact |
|---|---|
| User-controlled `user_id` parameter | Allows requests for different subscriber records |
| Missing object-level authorization | Exposes other users' account information |
| Sequential identifiers | Makes record enumeration easier |
| Private account notes | Reveal sensitive organizational information |
| Authentication without authorization | Allows authenticated users to access unauthorized resources |

## Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| Web Browser | Accessing the subscriber portal |
| URL Parameter Manipulation | Testing object-level access controls |
| Base64 | Demonstrating why encoding is not a security control |
| HTTP Requests | Understanding how applications retrieve resources |
| Access Control Testing | Identifying unauthorized data exposure |

## Key Takeaways

- IDOR occurs when applications fail to enforce authorization for requested objects.
- User-controlled identifiers such as `user_id` must never be trusted without server-side validation.
- Authentication does not automatically grant permission to access every resource.
- Sequential identifiers make unauthorized record enumeration easier.
- Encoding and UUIDs do not replace proper authorization.
- Every sensitive object request should be checked against the authenticated user's permissions.
- Broken access control can expose personal information and internal organizational details.

---

## Conclusion

Day 9 demonstrated how a seemingly simple URL parameter can expose sensitive information when an application does not implement proper authorization checks.

By modifying the `user_id` parameter in the subscriber portal, I was able to access other subscriber records, including the Head of Security's account and private notes.

The most important lesson is that **authentication identifies a user, but authorization determines what that user is allowed to access.** Developers must enforce server-side access controls for every sensitive resource rather than relying on hidden identifiers, encoding, or client-side restrictions.

---

*Documenting the process. Understanding the threats. Building practical security skills.*
