# Day 3: Gone Phishing

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Event:** Advent of Cyber 2026  
**Room:** [Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)  
**Difficulty:** Easy  
**Category:** Phishing Analysis, Social Engineering & Email Security

---

## 1. Overview

Day 3 of Advent of Cyber 2026 focused on phishing attacks and the techniques attackers use to manipulate people into performing unsafe actions.

The challenge, **Gone Phishing**, presented a scenario in which everyone in Wareville received the same suspicious email, except McSkidy.

The objective was to investigate the suspicious message, understand the psychological techniques used in social engineering, and identify technical indicators that distinguish legitimate emails from phishing attempts.

This challenge demonstrated that email security is not only about detecting malicious links or attachments. It also requires understanding attacker behavior, examining message details, and evaluating the authenticity of the sender.

## 2. Learning Objectives

Through this challenge, I learned how to:

- Understand the fundamentals of phishing attacks.
- Identify common social engineering techniques.
- Recognize suspicious email characteristics.
- Examine sender addresses and email headers.
- Understand the purpose of SPF, DKIM, and DMARC.
- Identify suspicious links and attachments.
- Evaluate email authenticity using technical and behavioral indicators.
- Develop safer email-handling practices.

## 3. Walkthrough and Investigation

### Task 1: Home Alone in Wareville

The challenge began with the Wareville scenario, where everyone received the same suspicious email except McSkidy.

This introduced an important security consideration: attackers may deliberately exclude IT personnel, security teams, or incident responders from targeted email campaigns.

The purpose may be to reduce the likelihood of early detection and allow the attack to continue without immediate investigation.

**Key observation:** Unusual recipient patterns and the exclusion of security personnel can provide useful context during a phishing investigation. However, recipient exclusion alone is not sufficient evidence to confirm an attack.

### Task 2: Why Phishing Works

I explored how phishing attacks exploit human behavior and psychological weaknesses rather than relying exclusively on technical vulnerabilities.

Common social engineering techniques include:

**1. Urgency and Fear**

Attackers create pressure by claiming that immediate action is required.

Examples include:
- Account suspension warnings.
- Urgent security notifications.
- Unexpected payment requests.
- Time-sensitive messages.

This pressure can cause recipients to act without verifying the message.

**2. Authority and Trust**

Attackers may impersonate trusted individuals or organizations, such as:

- Company management.
- IT support teams.
- Financial departments.
- Familiar service providers.

By appearing trustworthy, they attempt to convince recipients to reveal information or perform unauthorized actions.

**3. Curiosity and Rewards**

Phishing messages may use attractive offers, exclusive rewards, holiday promotions, or unexpected announcements to encourage users to open links or attachments.

**Key observation:** Phishing succeeds by influencing human decisions. Awareness and verification are important defenses against social engineering.

### Task 3: Reading the Red Flags

This task focused on identifying suspicious characteristics within an email before interacting with its contents.

I explored several indicators that can help identify phishing attempts.

**1. Sender Address and Spoofing**

The display name shown in an email client does not necessarily identify the actual sender.

It is important to inspect:

- The complete sender address.
- The sender's domain.
- The `Reply-To` header.
- The `Return-Path` header.

Lookalike domains, spelling variations, and unexpected sender addresses can indicate impersonation attempts.

**2. Generic Greetings and Unusual Language**

Phishing messages may contain:

- Generic greetings.
- Unexpected language or formatting.
- Grammatical errors.
- Unusual requests.
- Messages inconsistent with normal organizational communication.

These characteristics can provide clues, although professionally written phishing emails may contain none of these obvious mistakes.

**3. Suspicious Links and Attachments**

Before interacting with links or attachments, examine their characteristics.

Potential warning signs include:

- Links that lead to unrelated domains.
- URL shorteners hiding the destination.
- Misspelled or lookalike website addresses.
- Unexpected file attachments.
- Unusual executable or script file extensions.

The visible hyperlink text may differ from the actual destination URL.

**4. Email Authentication Checks**

Email authentication mechanisms help receiving mail servers evaluate whether a message is associated with an authorized sending source.

| Mechanism | Purpose |
|---|---|
| SPF | Identifies mail servers authorized to send email for a domain. |
| DKIM | Uses a digital signature to help verify message integrity and domain association. |
| DMARC | Defines how receiving servers should handle messages that fail SPF and DKIM alignment checks. |

These mechanisms help reduce email spoofing, but passing authentication checks does not automatically prove that an email is safe.

### Task 4: The Verdict

After examining the social engineering techniques and suspicious email characteristics, the message was classified as a **phishing attempt**.

The investigation highlighted the importance of identifying suspicious indicators before interacting with potentially malicious content.

The appropriate response is to avoid clicking suspicious links, opening unexpected attachments, or submitting credentials through unverified pages.

Suspicious messages should be reported through the organization's approved security reporting process.

## 4. Common Phishing Indicators

| Indicator | Potential Security Risk |
|---|---|
| Suspicious sender domain | Sender impersonation |
| Urgent requests | Social engineering |
| Unexpected attachments | Malware delivery |
| Mismatched hyperlinks | Credential harvesting |
| Requests for credentials | Account compromise |
| Unusual recipient patterns | Targeted email campaigns |
| Failed authentication checks | Possible sender spoofing |

## 5. Defensive Takeaways

- Always inspect the complete sender email address.
- Do not trust display names alone.
- Verify urgent or unusual requests through a separate, trusted communication channel.
- Inspect suspicious links before visiting them.
- Avoid opening unexpected attachments.
- Understand SPF, DKIM, and DMARC authentication results.
- Report suspicious emails to the appropriate security team.
- Provide regular phishing-awareness training to employees.
- Avoid assuming that an email is legitimate simply because authentication checks pass.

## 6. Skills and Knowledge Practiced

- Phishing Awareness
- Social Engineering Analysis
- Email Security Fundamentals
- Sender Address Inspection
- Email Header Analysis Concepts
- SPF, DKIM, and DMARC
- Suspicious Link Identification
- Security Awareness and Incident Reporting

## 7. Conclusion

Day 3 demonstrated how phishing attacks exploit human trust, curiosity, and urgency to compromise accounts and systems.

I learned that identifying phishing emails requires evaluating both behavioral and technical indicators. Examining sender information, email headers, links, attachments, and authentication results can help determine whether a message is suspicious.

The most important lesson is to verify unexpected requests before taking action. A careful user and an informed security team can significantly reduce the risk of successful phishing attacks.

**Status:** Completed  
**Learning Progress:** Day 3 of Advent of Cyber 2026
