# Day 6: hLLM Alone

**Platform:** [TryHackMe](https://tryhackme.com/)  
**Event:** Advent of Cyber 2026  
**Room:** [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)  
**Difficulty:** Easy  
**Category:** LLM Fundamentals, AI Security, Phishing Analysis & Security Research

---

## 1. Overview

Day 6 of Advent of Cyber 2026 explored the fundamentals of Large Language Models (LLMs) and their practical applications in cybersecurity investigations.

The challenge, **hLLM Alone**, introduced two AI assistants, ELF (Everyday Language Friend) and AIDE (AI Investigation and Detection Engine), through an interactive workspace called *The Machine Behind the Message*.

The scenario involved a highly personalized phishing campaign targeting the residents of Wareville. McSkidy needed to investigate how the campaign was generated, identify suspicious email indicators, and prepare security measures for Wareville Harbour.

The challenge demonstrated how LLMs generate text, how hallucinations occur, and how AI assistants can support phishing analysis and structured security research.

## 2. Learning Objectives

Through this challenge, I learned how to:

- Understand the fundamentals of Large Language Models.
- Explain next-token prediction.
- Understand the role of transformer architecture.
- Identify and understand LLM hallucinations.
- Use AI assistants for phishing email analysis.
- Recognize typosquatting and lookalike domains.
- Apply multi-stage prompting for security research.
- Evaluate AI-generated information before using it in security investigations.

## 3. Walkthrough and Investigation

### Task 1: Introduction

The challenge introduced the Wareville incident, where a personalized phishing campaign convinced residents to leave their posts by offering a fully paid December holiday.

The scenario highlighted how attackers can use AI-generated content to produce convincing and personalized phishing messages at scale.

McSkidy needed assistance investigating the campaign and securing Wareville Harbour.

### Task 2: The Machine Behind the Message

This task introduced the fundamentals of LLMs through ELF, an interactive AI assistant.

I explored how language models generate responses and how their predictions work.

**1. Next-Token Prediction**

LLMs generate text by predicting the next token based on the preceding context.

A token can represent a complete word, part of a word, or an individual character.

The model repeatedly predicts and appends tokens until it generates a complete response.

**Question:** What does an LLM predict at each step to generate its output?

**Answer:** `next token`

**2. LLM Hallucination**

An LLM hallucination occurs when a model generates information that sounds convincing but is incorrect, fabricated, or unsupported.

This happens because generating plausible text does not guarantee that the information is factually accurate.

**Question:** What do we call it when an LLM produces something that sounds correct but is actually wrong?

**Answer:** `hallucination`

**3. Understanding the Generation Process**

I asked ELF how next-token prediction works and explored its explanation of the text-generation process.

**Question:** What phrase did ELF use to end its explanation?

**Answer:** `one token at a time`

**Key observation:** LLMs generate responses through repeated token prediction. Their outputs should be evaluated rather than automatically treated as verified information.

### Task 3: Helping McSkidy With LLMs

This task demonstrated how AI assistants can support security investigations and research.

#### Part A: LLM-Assisted Email Analysis

I used AIDE to investigate a suspicious email sent to:

`	sarah@wareville.thm`

The email contained the following indicators:

| Attribute | Observed Value |
|---|---|
| Recipient | `sarah@wareville.thm` |
| Sender | `townhall@warevile.thm` |
| Subject | You've Earned It: A Fully Paid December Off! |
| Suspicious URL | `https://tbfc-holiday-2026.thm/confirm` |

**1. Suspicious URL Identification**

AIDE highlighted the following URL as suspicious:

`https://tbfc-holiday-2026.thm/confirm`

**2. Sender Domain Investigation**

The sender address used:

`warevile.thm`

The legitimate domain was:

`wareville.thm`

The suspicious domain omitted one `l`, making it visually similar to the legitimate domain.

This is an example of **typosquatting**, where attackers register or use lookalike domain names to deceive users.

**Investigation finding:** The sender address contained a suspicious domain variation, and the email included an unexpected link associated with the phishing campaign.

#### Part B: Multi-Stage Security Research

The second part focused on using AIDE to understand and secure an unfamiliar environment: Wareville Harbour.

Instead of asking a single broad question, I used a multi-stage prompting approach to build an understanding of the environment progressively.

**Stage 1: Understand the Environment**

I started by asking:

`What is Wareville Harbour?`

The objective was to establish the environment's purpose and understand its operational context.

**Stage 2: Identify Critical Assets**

Next, I asked:

`What services are most critical to protect there?`

This helped identify important services and infrastructure components that required security attention.

**Stage 3: Explore Attack Vectors and Defensive Measures**

I then investigated:

`How can attackers exploit each of these services?`

I also explored specific components, including the lighthouse sensor, to understand potential security weaknesses and appropriate hardening measures.

**Final Result:**

After completing the investigation and learning how to secure the lighthouse sensor, I obtained the challenge flag:

`THM{lighthouse_secured!}`

**Key observation:** Breaking a complex security research task into smaller, connected prompts helps build context and produces more focused investigation results.

## 4. Core Technical Concepts

| Concept | Description | Security Relevance |
|---|---|---|
| LLM | AI model trained to understand and generate language | Supports automated analysis and assistance |
| Next-Token Prediction | Predicting the next token based on preceding context | Explains how LLMs generate text |
| Transformer | Neural network architecture based on attention mechanisms | Enables models to process contextual relationships |
| Hallucination | Generation of incorrect or unsupported information | Requires human verification |
| Typosquatting | Use of lookalike domain names to deceive users | Helps identify phishing indicators |
| Multi-Stage Prompting | Breaking complex tasks into progressive prompts | Improves structured investigation |
| AI-Assisted Analysis | Using AI to support investigation and research | Can improve analysis workflows when outputs are verified |

## 5. Security Takeaways

- **AI-Generated Phishing:** LLMs can help attackers create personalized and convincing phishing messages at scale.
- **Domain Verification:** Small spelling differences in sender domains can indicate impersonation attempts.
- **Human Verification:** AI-generated analysis should always be checked against reliable evidence.
- **Structured Prompting:** Breaking complex investigations into smaller questions helps develop a clearer understanding of unfamiliar environments.
- **AI as an Investigation Assistant:** AI can support phishing analysis and security research, but it should not replace security professionals' judgment.
- **Infrastructure Security:** Identifying critical services and understanding their attack surfaces are important steps in securing operational environments.

## 6. Skills and Knowledge Practiced

- Large Language Model Fundamentals
- Next-Token Prediction
- Transformer Architecture Concepts
- AI Hallucination Awareness
- AI-Assisted Phishing Analysis
- Email and Domain Investigation
- Typosquatting Detection
- Multi-Stage Prompt Engineering
- Security Research
- Infrastructure Security Awareness

## 7. Conclusion

Day 6 demonstrated how Large Language Models can be used in both everyday applications and cybersecurity investigations.

I learned how LLMs generate responses through next-token prediction, why hallucinations occur, and how AI assistants can support phishing analysis and security research.

The challenge also highlighted the importance of identifying lookalike domains and using structured prompts to investigate unfamiliar infrastructure.

Most importantly, AI should be treated as an assistant rather than an unquestionable source of truth. Effective security investigations still require evidence-based analysis, verification, and human judgment.

**Status:** Completed  
**Learning Progress:** Day 6 of Advent of Cyber 2026
