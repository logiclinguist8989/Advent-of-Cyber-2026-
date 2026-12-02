# Day 2: Key Under the Mat

**Platform:** [TryHackMe](https://tryhackme.com/dashboard)  
**Event:** Advent of Cyber 2026  
**Difficulty:** Easy  
**Category:** Password Security, Credential Hygiene & Password Management

---

## 1. Overview

Day 2 of Advent of Cyber 2026 focused on password security and the importance of protecting user credentials.

The challenge, **Key Under the Mat**, explored how weak, predictable, reused, or improperly stored passwords can expose accounts to unauthorized access.

Using Wareville's security scenario, I explored common password weaknesses, learned how to create stronger passphrases, and examined practical methods for managing and protecting credentials.

The main objective was to understand how attackers exploit poor password practices and how individuals and organizations can reduce credential-related security risks.

## 2. Learning Objectives

Through this challenge, I learned how to:

- Identify characteristics of weak passwords.
- Understand password guessing, dictionary, and brute-force attacks.
- Recognize the importance of password length and unpredictability.
- Create strong and unique passwords or passphrases.
- Understand the role of password managers.
- Apply Multi-Factor Authentication (MFA).
- Understand secure password storage and credential hygiene.
- Improve account security through appropriate password practices.

## 3. Walkthrough and Investigation

### Task 1: Introduction

I started by reviewing the Day 2 briefing, which introduced password-related security risks affecting accounts across Wareville.

The scenario highlighted how poorly protected credentials can provide attackers with an easy entry point into systems and services.

It established the importance of strong passwords, secure credential storage, and responsible password management.

### Task 2: What Makes a Password Weak?

I explored common password practices that make accounts vulnerable to guessing and cracking attempts.

Some important weaknesses include:

**1. Predictable and Common Passwords**

Frequently used passwords, default credentials, dictionary words, and simple keyboard patterns are easier for attackers to guess.

**2. Personal and Contextual Information**

Passwords containing names, birthdays, job roles, organization names, or other publicly available information can be vulnerable to targeted guessing.

**3. Insufficient Password Length**

Short passwords generally provide a smaller search space, making them easier to guess through automated attacks.

**4. Password Reuse**

Using the same password across multiple services creates a significant security risk. If one service is compromised, attackers may try the exposed credentials against other accounts.

**Key observation:** A password can contain uppercase letters, numbers, and symbols while still being predictable. Complexity alone does not guarantee security.

### Task 3: A Password Nobody Can Guess

This task focused on creating strong credentials that are difficult to predict or crack.

I explored several important password-strength principles:

**1. Prioritize Length**

Longer passwords and passphrases generally provide stronger protection when they are generated unpredictably.

**2. Use Unpredictable Combinations**

Avoid predictable patterns and common character substitutions such as:

- `@` instead of `a`
- `1` instead of `i`
- `0` instead of `o`

These substitutions are commonly considered by password-cracking tools.

**3. Create Unique Passwords**

Every account should have a different password. This reduces the impact of credential leaks and password reuse attacks.

**4. Use Passphrases**

A passphrase made from several randomly selected, unrelated words can provide a useful balance between security and memorability.

### Task 4: Managing and Protecting Passwords

I explored practical methods for securely managing credentials and protecting accounts.

**1. Password Managers**

Password managers help generate, store, and manage unique passwords for different accounts.

They reduce the need to memorize multiple complex passwords and help prevent password reuse.

**2. Multi-Factor Authentication (MFA)**

MFA adds an additional verification requirement beyond a password.

Even if an attacker obtains a password, an additional authentication factor can help prevent unauthorized access.

**3. Secure Password Storage**

Passwords should never be stored in plain-text files, unsecured notes, or publicly accessible locations.

From a system administration perspective, passwords should be stored using appropriately configured password-hashing mechanisms rather than reversible plaintext storage.

### Task 5: Save Wareville Passwords

The final task focused on applying password security principles to protect the accounts in Wareville.

I applied the password hygiene and account-hardening concepts covered throughout the challenge.

The objective was to address weak or exposed credentials and improve account security through appropriate password management practices.

---

## 4. Key Password Security Concepts

| Concept | Description | Security Benefit |
|---|---|---|
| Password Length | Using sufficiently long credentials | Increases resistance to guessing |
| Unpredictability | Avoiding common words and patterns | Reduces predictability |
| Password Uniqueness | Using different passwords for each account | Limits the impact of credential leaks |
| Password Manager | Securely generating and storing credentials | Reduces password reuse |
| MFA | Requiring additional authentication | Adds another layer of protection |
| Password Hashing | Storing password verifiers using secure hashing algorithms | Protects stored credentials if a database is exposed |

## 5. Common Password Attack Techniques

| Attack | Description |
|---|---|
| Brute-Force Attack | Attempts many possible password combinations. |
| Dictionary Attack | Tests passwords from predefined wordlists. |
| Credential Stuffing | Uses previously leaked username and password combinations against other services. |
| Password Spraying | Tries a small number of common passwords against many accounts. |

Understanding these techniques helps explain why weak, reused, and predictable passwords remain a significant security risk.

## 6. Defensive Takeaways

- Use long, unpredictable, and unique passwords.
- Avoid personal information and common password patterns.
- Never reuse passwords across important accounts.
- Use a trusted password manager to generate and store credentials.
- Enable MFA wherever available, preferably using phishing-resistant authentication methods when supported.
- Never store passwords in plain-text files or unsecured notes.
- Organizations should enforce secure password-storage practices.
- Regularly review account security and respond to exposed credentials.

## 7. Skills and Knowledge Practiced

- Password Security Fundamentals
- Credential Hygiene
- Password Strength Assessment
- Password Manager Concepts
- Multi-Factor Authentication
- Common Password Attack Techniques
- Secure Credential Storage
- Account Security Hardening

## 8. Conclusion

Day 2 demonstrated how weak password practices can create opportunities for unauthorized access.

I learned that effective password security is not simply about combining uppercase letters, numbers, and special characters. Password length, unpredictability, uniqueness, and secure management are equally important.

The challenge also highlighted how password managers and Multi-Factor Authentication can strengthen account protection.

**Status:** Completed  
**Learning Progress:** Day 2 of Advent of Cyber 2026
