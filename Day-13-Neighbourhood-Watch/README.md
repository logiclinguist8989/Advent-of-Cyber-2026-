# Neighbourhood Watch: SOC Alert Triage & Hand-off

**TryHackMe | Advent of Cyber 2026, Day 13**

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=flat-square)
![Track](https://img.shields.io/badge/Track-SOC%20%26%20SIEM-1F6FEB?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-2EA043?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-2EA043?style=flat-square)

| | |
| :--- | :--- |
| **Room** | `socfundamentals-aoc2026-ta70kvk9k1` |
| **Scenario** | Wareville power outage and grid controller investigation (`GRID-TRAIN-01`) |
| **Tooling** | Wareville Watch (simulated SIEM interface) |
| **Skills** | Log source analysis, alert triage, timeline correlation, evidence-based escalation, shift hand-off |

> **Note:** This write-up documents methodology and analyst reasoning. Flags and direct answer keys are intentionally omitted so the room remains a fair challenge for others.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Concepts](#key-concepts)
3. [Investigation Walkthrough](#investigation-walkthrough)
4. [Triage Decision](#triage-decision)
5. [Hand-off Notes](#hand-off-notes)
6. [Key Takeaways](#key-takeaways)

---

## Overview

During a town-wide blackout in Wareville, McSkidy's Security Operations Centre (SOC) remains online on backup power while municipal systems stop reporting. A **heartbeat-loss alert** for `GRID-TRAIN-01` at the Grid Training Centre surfaces in the queue.

The objective is to use a SIEM interface to:

- Understand where the data comes from (log sources)
- Separate expected activity from suspicious activity using operational context
- Reconstruct a timeline around the alert
- Make a defensible triage decision
- Write a hand-off that records facts without speculation

---

## Key Concepts

### Events vs. Logs
An **event** is a single occurrence (a sign-in, a file open, a connection attempt). A **log** is a stored record of one or more events.

### Log Sources

| Type | Description | Examples in this scenario |
| :--- | :--- | :--- |
| **Host** | Endpoints and servers recording local activity | `SCHOOL-LAPTOP-03`, `BANK-SERVER-01`, `GRID-TRAIN-01` |
| **Network** | Devices inspecting traffic between systems (firewalls, proxies, DNS) | `TOWN-DNS-01` |

### Network Connection Attributes
- **Source:** the host initiating the traffic
- **Destination:** the target host or service
- **Action:** the enforcement decision, `Allowed` or `Blocked`

### SIEM Pipeline
Agents and forwarders ship logs to a central **Security Information and Event Management (SIEM)** platform. There, logs are ingested and normalized, correlated across sources, and evaluated by **detection rules**, which raise **alerts**.

### Alert vs. Incident
An **alert** is a candidate signal that needs investigation. It is *not* proof of compromise. An **incident** is a confirmed security problem that requires response.

---

## Investigation Walkthrough

### 1. Baseline: Normal Activity
A routine connection from `SCHOOL-LAPTOP-03` to `school.wareville.local` establishes what benign, allowed traffic looks like in the interface.

### 2. Expected Activity: Generator Alert (08:05)

| Field | Value |
| :--- | :--- |
| Source | `MCSKIDY-SOC` |
| Destination | `HOUSE-GENERATOR` |
| Alert | Generator controller accessed |

**Analysis:** The alert title sounds alarming, but the maintenance schedule lists a daily generator status check at `08:05`. The timestamp, source, and destination all match the planned task.

**Disposition:** Expected activity. Closed with a documented rationale.

**Lesson:** Check operational context (schedules, change records) before assuming malice.

### 3. Primary Alert: Grid Controller Heartbeat Lost (08:15)

**Approved destinations for `GRID-TRAIN-01`:** `updates.wareville.local`, `soc.wareville.local`

| Time | Source | Destination | Result | Assessment |
| :--- | :--- | :--- | :--- | :--- |
| 08:11 | `GRID-TRAIN-01` | `updates.wareville.local` | Allowed | Approved destination; routine update traffic. |
| 08:12 | `TBFC-LAPTOP-07` | `GRID-TRAIN-01` | Test account sign-in | **Contextual lead.** Test accounts support maintenance and rehearsals. This does not prove unauthorized action or identify a user. |
| 08:13 | `GRID-TRAIN-01` | `10.10.24.19` | Allowed (3 connections) | **Pinned evidence.** Repeated contact with a destination outside the approved list. |
| 08:14 | `GRID-TRAIN-01` | `soc.wareville.local` | Heartbeat stopped | **Pinned evidence.** Telemetry loss immediately follows the repeated connections. |

**Observations:**
- The host behaved normally at `08:11`.
- At `08:13` it made repeated connections to a destination that is not on its approved list.
- The heartbeat stopped at `08:14`, one minute later, ahead of the `08:15` alert.
- The `08:12` sign-in is worth noting but is not, on its own, evidence of wrongdoing.

---

## Triage Decision

**Decision: Escalate for investigation.**

| Option | Verdict | Reasoning |
| :--- | :--- | :--- |
| Close as benign | Rejected | The unapproved destination and the heartbeat loss are a valid lead; closing would discard it. |
| Declare a confirmed attack | Rejected | Current evidence shows a suspicious sequence, not intent, cause, or impact. |
| **Escalate for investigation** | **Selected** | Evidence warrants follow-up without overstating what is proven. |

At this stage the activity is a **lead**, not a confirmed incident.

---

## Hand-off Notes

A clean hand-off separates **observed facts** from **unproven conclusions**. Speculating about who caused the activity, how access was gained, what data moved, or whether it caused the town-wide blackout can send the next analyst down the wrong path.

**Example hand-off:**

> **Affected asset:** `GRID-TRAIN-01`
>
> **Observed:** At 08:13 the host made three allowed connections to `10.10.24.19`, which is not an approved destination. The controller heartbeat to `soc.wareville.local` stopped at 08:14.
>
> **Not established:** Actor identity, access method, data movement, or any link to the wider outage.
>
> **Next action:** Escalate for follow-up across network traffic, host logs, and related systems.

---

## Key Takeaways

- **Check operational context early.** Scheduled tasks often explain alarming alert titles.
- **Alerts are leads, not verdicts.** Treat them as candidates for investigation until evidence says otherwise.
- **Escalate evidence, not assumptions.** A suspicious sequence followed by lost telemetry merits investigation without premature attribution.
- **Pin the facts that matter.** Anchor the case on specific, verifiable indicators (here: the unapproved destination and the heartbeat loss).
- **Write objective hand-offs.** Record exact indicators, affected hosts, and next steps so the next shift can continue without rework.

---

## References

- [TryHackMe: Advent of Cyber](https://tryhackme.com/)
