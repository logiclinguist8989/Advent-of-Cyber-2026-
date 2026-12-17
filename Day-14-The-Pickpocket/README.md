# Day 14: The Pickpocket

**Advent of Cyber 2026 – TryHackMe**

![TryHackMe](https://img.shields.io/badge/TryHackMe-Advent%20of%20Cyber-red?logo=tryhackme)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Topic](https://img.shields.io/badge/Topic-Malware%20Awareness-blue)

## Room Overview

| Detail | Information |
|---|---|
| Challenge | The Pickpocket |
| Event | Advent of Cyber 2026 – Day 14 |
| Room Code | `malwareawareness-aoc2026-593d0b1e31` |
| Difficulty | Easy |
| Primary Topics | Malware, Information Stealers, Credential Security |

### Learning Objectives

By completing this challenge, I learned how to:

- Understand common malware categories and their behaviour.
- Identify how information stealers compromise user credentials.
- Understand the security risks of saving passwords in web browsers.
- Compare browser credential storage with dedicated password managers.
- Recognize the importance of MFA and safe software-download practices.
- Analyse simulated credential-stealing activity in a controlled lab environment.

---

## Task 2: What Is Malware?

**Malware**, short for *Malicious Software*, refers to software intentionally designed to harm, disrupt, exploit, or gain unauthorized access to computer systems and data.

Malware does not always produce visible symptoms. Some threats operate silently in the background, collecting information or maintaining unauthorized access while allowing the system to appear normal.

### Common Malware Misconceptions

| Misconception | Reality |
|---|---|
| Malware always makes a computer behave strangely. | Some malware operates silently without obvious symptoms. |
| Malware only comes from suspicious websites. | It can also spread through compromised installers, phishing attachments, and malicious advertisements. |
| Antivirus provides complete protection. | Antivirus helps detect threats, but it cannot guarantee protection against every attack. |
| Only large organizations are targeted. | Individuals are also targets because personal accounts and credentials have value. |

### Common Types of Malware

| Malware Type | Description |
|---|---|
| Virus | Attaches itself to files or programs and spreads when the infected content is executed. |
| Worm | Replicates and spreads across systems or networks, often without requiring user interaction. |
| Trojan | Disguises itself as legitimate software to trick users into executing it. |
| Ransomware | Encrypts or restricts access to files and demands payment for recovery. |
| Spyware | Secretly monitors user activity and collects information. |
| Information Stealer | Targets sensitive information such as saved credentials, browser data, and session information. |
| Adware | Displays unwanted advertisements and may track browsing activity. |

### Task 2 – Answers

| Question | Answer |
|---|---|
| What two words is "malware" short for? | `Malicious Software` |
| Which type of malware pretends to be something safe so that you will open it? | `Trojan` |
| Which type of malware quietly watches and steals your data? | `Spyware` |

---

## Task 3: There's No Such Thing as Free Software

This task explores how information stealers spread and why browser-stored credentials can become an attractive target.

### How Information Stealers Spread

Information stealers commonly reach systems through:

1. **Cracked software:** Pirated applications, unauthorized activators, and modified installers.
2. **Fake download websites:** Websites impersonating legitimate software vendors.
3. **Malicious advertisements:** Deceptive advertisements and search results that redirect users to harmful downloads.
4. **Phishing campaigns:** Malicious links and email attachments designed to trick users into executing malware.

Once executed, an information stealer may attempt to collect sensitive data available to the compromised user account.

### How Browser Credential Theft Works

Modern browsers protect stored passwords using operating-system security mechanisms and encryption. However, when a user is logged in, the browser must be able to retrieve credentials for autofill.

Depending on the operating system, browser, and security configuration, malware running with the user's privileges may abuse access to the browser's credential store or its decryption mechanisms.

This creates a security risk: encrypting credentials at rest does not necessarily protect them from malware already operating within the same user session.

### Browser Password Storage vs. Password Managers

| Feature | Browser Password Storage | Dedicated Password Manager |
|---|---|---|
| Credential storage | Integrated into the browser | Dedicated encrypted vault |
| Access protection | Depends on browser and OS protections | Usually protected by a separate master password or authentication mechanism |
| Password generation | Available in many browsers | Commonly includes advanced password generation |
| Cross-platform management | Depends on browser synchronization | Often supports multiple browsers and devices |
| Malware resistance | Can be exposed to malware in the user session | Provides additional protection, but is not immune to active malware |

**Important security note:** A password manager is not a complete defence against malware. A compromised session may still expose credentials after the vault is unlocked through keylogging, screen capture, clipboard monitoring, or session theft.

### Three Essential Defensive Habits

**1. Use a Dedicated Password Manager**

- Store credentials in an encrypted password vault.
- Protect the vault with a strong, unique master password.
- Generate unique passwords for individual accounts.
- Enable additional authentication protections where supported.

**2. Enable Multi-Factor Authentication (MFA)**

MFA requires additional verification beyond a password. Examples include:

- Authenticator applications.
- Hardware security keys.
- Device-based authentication prompts.

MFA reduces the risk of password-only account compromise, although it cannot prevent every form of session theft.

**3. Download Software from Trusted Sources**

- Use official vendor websites and trusted application stores.
- Avoid cracked applications and unauthorized software activators.
- Verify download sources before installing software.
- Keep operating systems, browsers, and security tools updated.

### Task 3 – Answers

| Question | Answer |
|---|---|
| What should you use instead of your browser to store your passwords? | `Password Manager` |
| What security habit requires a second thing besides your password to log in? | `Multi-Factor Authentication` |
| The decryption key is kept on the same ______ as the passwords. | `Computer` |
| Is a cracked copy of expensive software a safe way to save money? | `Nay` |

---

## Task 4: Catch It in the Act

This task demonstrates credential-stealing behaviour using simulated tools and test data in the TryHackMe lab environment.

The objective is to compare the information accessible from browser-stored credentials with the protection provided by a password-manager vault.

### Step 1: Navigate to the Recovered Tool Directory

Open a terminal in the practice environment and navigate to the provided directory:

```bash
cd ~/recovered-tool
```

### Step 2: Inspect the Directory

List the available files:

```bash
ls
```

The directory contains the simulated tool and its helper script:

- `peek-passwords.sh`
- `peek-passwords.py`

### Step 3: Examine Simulated Browser Credentials

Execute the provided lab script:

```bash
./peek-passwords.sh
```

The script demonstrates how information stealers can target browser-stored login data.

Review the simulated output and identify the hidden challenge flag.

### Step 4: Test the Password Manager Vault

Run the script against the simulated password-manager vault:

```bash
./peek-passwords.sh --target vault
```

Observe the output and compare it with the previous result.

In this exercise, the tool was unable to retrieve any credentials from the protected vault.

### Task 4 – Answers

| Question | Answer |
|---|---|
| What is the flag hidden among the stolen logins? | `THM{y0ur_br0ws3r_sp1lls_secr3ts}` |
| What did the tool manage to steal from the password manager vault? | `Nothing` |

---

## Key Technical Takeaways

This challenge reinforced several important cybersecurity concepts:

1. **Malware can operate silently:** The absence of visible symptoms does not guarantee that a system is safe.
2. **Information stealers target valuable data:** Browser credentials, session information, and personal data can be attractive targets.
3. **Encryption at rest has limitations:** Credentials may become accessible when the legitimate user session can decrypt them.
4. **Password managers add a security layer:** A separately protected vault can reduce exposure, but cannot guarantee protection against malware running on an already compromised device.
5. **MFA strengthens account security:** A second authentication factor helps reduce the impact of stolen passwords.
6. **Software sources matter:** Installing cracked or untrusted applications significantly increases exposure to malware.

## Defensive Recommendations

| Security Area | Recommended Practice |
|---|---|
| Password Security | Use unique, strong passwords stored in a reputable password manager. |
| Authentication | Enable MFA, preferably phishing-resistant authentication where supported. |
| Software Installation | Download applications from official and trusted sources. |
| Endpoint Protection | Keep operating systems, browsers, and security software updated. |
| User Awareness | Recognize phishing attempts, suspicious downloads, and fake installers. |
| Incident Response | If credential theft is suspected, use a clean device to change affected passwords, revoke active sessions, and investigate the compromised endpoint. |

## Conclusion

Day 14, **The Pickpocket**, demonstrated how malware and information stealers can compromise personal information by targeting credentials stored on a user's computer.

The practical exercise highlighted the difference between browser-stored credentials and a separately protected password-manager vault. It also reinforced that no single security control is sufficient when a device is already compromised.

The most effective approach combines secure password management, multi-factor authentication, trusted software sources, endpoint protection, and informed user behaviour.

**Challenge Status:** Completed

**Flag:** `THM{y0ur_br0ws3r_sp1lls_secr3ts}`

---

*Disclaimer: All practical activities described in this write-up were performed in the authorized TryHackMe Advent of Cyber 2026 training environment using its provided simulated tools and data.*
