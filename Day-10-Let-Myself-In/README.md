# TryHackMe Write-up: Let Myself In

**Advent of Cyber 2026 — Day 10**

**SQL Injection (SQLi) | Authentication Bypass | Parameterised Queries**

![Platform](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square&logo=tryhackme)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

## Challenge Overview

| Detail | Information |
|---|---|
| Event | Advent of Cyber 2026 |
| Day | 10 |
| Challenge | Let Myself In |
| Room ID | `sqli-aoc2026-doaxahxvpp` |
| Platform | TryHackMe |
| Difficulty | Easy |
| Primary Focus | SQL Injection and Authentication Bypass |
| Status | Completed |

**Room:** [TryHackMe — Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp)

## Story and Scenario

McSkidy is holding down the Wareville SOC alone after a fake holiday giveaway email emptied the town. Alerts indicate that the **GET Bandits** have targeted the **Bank of Wareville Admin Portal**.

The attackers used an authentication bypass to reach the admin dashboard and leave behind operation files. This challenge explores how SQL injection can manipulate a vulnerable login query, how the bypass works, and how parameterised queries prevent this class of vulnerability.

## Learning Objectives

1. Understand authentication bypasses and why login pages are high-value targets.
2. Understand SQL injection and the risks of placing unsanitised user input directly into SQL statements.
3. Demonstrate a basic SQL injection authentication bypass in the authorised lab.
4. Understand how parameterised queries (prepared statements) separate SQL code from user-supplied data.

---

## Vulnerability Analysis

### What Is SQL Injection?

SQL injection occurs when an application incorporates untrusted input into a SQL statement in a way that allows the input to change the intended query structure.

A vulnerable login implementation might construct a query through string concatenation:

```sql
SELECT * FROM users
WHERE username = '<USER_INPUT>'
  AND password = '<PASSWORD_INPUT>';
```

If the application does not separate SQL code from data, specially crafted input can alter the query's logic.

### How the Authentication Bypass Works

The lab payload used in the username field is:

```text
' OR 1=1 --
```

In the vulnerable query structure, this changes the condition into the following illustrative SQL:

```sql
SELECT * FROM users
WHERE username = '' OR 1=1 -- ' AND password = '';
```

The important parts are:

- **Single quote (`'`):** Closes the original username string literal.
- **`OR 1=1`:** Adds a condition that is always true. The `OR` means the overall WHERE condition can match even when the username is empty.
- **Comment marker (`--`):** Causes the rest of the SQL line to be treated as a comment in SQL dialects that recognise this syntax. This removes the remaining password condition from the illustrative query.

As a result, the application may receive matching database rows without validating the supplied password and incorrectly treat the login as successful.

> **Note:** SQL comment syntax and whitespace requirements can vary by database engine. The query above illustrates the vulnerable construction used to explain the lab; actual behaviour depends on the SQL dialect and application implementation.

---

## Exploitation Walkthrough

The challenge provides the Bank of Wareville Admin Portal in a split-screen lab environment. No separate AttackBox or external virtual machine is required.

1. Open the Bank of Wareville Admin Portal from the TryHackMe room.
2. Inspect the login form and the **Query Preview** panel.

   ![Figure 1: Bank of Wareville Admin Portal login form with the live Query Preview panel](images/bank-of-wareville-login.svg)

   *Figure 1: The login form and Query Preview, which shows how username and password input is concatenated into the SQL query.*

3. Enter sample values in the username and password fields and observe how the application builds its SQL query.
4. Enter the following payload in the username field:

   ```text
   ' OR 1=1 --
   ```

5. Submit the login form in the authorised lab environment.
6. The vulnerable application allows access to the **Bank of Wareville Admin Dashboard** without the expected password verification.
7. Retrieve the challenge flag and inspect the GET Bandits' Operation Files and the query comparison shown in the lab.

   ![Figure 2: Access Granted dashboard showing the captured flag and the start of the GET Bandits operation files](images/bank-of-wareville-flag.svg)

   *Figure 2: The authentication bypass succeeds and the dashboard displays the flag.*

   ![Figure 3: GET Bandits operation files table and the "How to Fix This" vulnerable code comparison](images/bank-of-wareville-dashboard.svg)

   *Figure 3: The GET Bandits operation files (SQLi attempts against Town Hall Records, the TBFC HR Portal and the Bank of Wareville) and the vulnerable query shown in the "How to Fix This" section.*

## Answers and Flag

| Question / Concept | Answer |
|---|---|
| Vulnerability that allows SQL query manipulation through user input | SQL Injection |
| Dashboard flag | `THM{SN34K3D_P45T_TH3_FR0NT_D00R}` |
| Defence that treats user input as data rather than executable SQL | Parameterised Queries |
| SQL sequence (`--`) used to comment out the remainder of a line | Comment |

---

## Remediation and Prevention

### 1. Use Parameterised Queries

Use prepared statements and bind user-supplied values as parameters. Do not build SQL statements by concatenating untrusted input.

For example, a parameterised query keeps the SQL structure separate from the values:

```python
# Conceptual Python example using a DB-API cursor

query = """
    SELECT id, username, password_hash
    FROM users
    WHERE username = %s
"""

cursor.execute(query, (username,))
user = cursor.fetchone()
```

The placeholder syntax varies between database drivers. The key principle is that the username is supplied as a parameter, not inserted into the SQL command as executable syntax.

A secure login flow should then verify the submitted password against the stored password hash using an appropriate password-hashing library. Parameterisation prevents SQL injection; it does not replace password verification.

### 2. Avoid Exposing Query Previews in Production

Do not expose live SQL construction, database details, stack traces, or verbose database errors to ordinary users. Such information can reveal implementation details that help attackers understand the application.

### 3. Apply Strong Authentication and Access Controls

- Store passwords using a suitable password-hashing algorithm such as Argon2id or bcrypt.
- Use secure session management and appropriate session expiration.
- Apply least privilege to database accounts.
- Enforce authorisation checks for protected application functions.
- Log and monitor suspicious authentication activity.

---

## Key Findings

| Finding | Security Impact |
|---|---|
| User input was incorporated into a SQL query | Input could alter the intended query structure |
| Login query was vulnerable to SQL injection | Authentication could be bypassed |
| Password condition could be commented out | The application could accept a login without valid password verification |
| Query Preview exposed query construction in the lab | Demonstrated how input affected the SQL statement |

## Tools and Techniques

| Tool / Technique | Purpose |
|---|---|
| TryHackMe split-screen lab | Accessing and testing the training application |
| SQL Injection payload | Demonstrating authentication bypass |
| Query Preview | Observing how user input changed the SQL query |
| Parameterised Queries | Understanding the primary prevention technique |

## Key Takeaways

- Login forms are high-value targets because successful authentication may provide access to privileged functionality.
- SQL injection occurs when untrusted input is allowed to change the structure of a database query.
- The payload `' OR 1=1 --` demonstrates how Boolean logic and SQL comments can bypass a vulnerable login query.
- Parameterised queries are the primary defence because they keep SQL instructions separate from user-supplied values.
- Secure authentication also requires proper password hashing, session management, and access controls.

## Conclusion

Day 10 demonstrated how unsafe SQL query construction can turn a login form into an authentication-bypass vulnerability. By observing the query preview and testing the supplied payload in the authorised lab, I understood how SQL injection changes query logic.

The key defensive lesson is to use parameterised queries and combine them with secure password verification and appropriate access controls.

---

*Documenting the process. Understanding the vulnerabilities. Building practical security skills.*
