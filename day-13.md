# 🎄 Day 13: SOC Triage & SIEM Investigation in Wareville Watch

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-SIEM_Triage_%26_Alert_Investigation-blue)

> In Day 13, Wareville went dark and we stepped into McSkidy's SOC console (**Wareville Watch**)—distinguishing raw events from alerts, weighing maintenance context against anomalies, and writing an evidence-backed escalation hand-off for the grid blackout.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room walked through core SOC triage—collecting host and network logs into a SIEM, separating expected maintenance alerts from suspicious anomalies, and escalating confirmed leads with objective hand-off notes. |
| **What was new for me** | Practicing disciplined analyst hand-offs—separating verified timeline observations from unconfirmed attribution guesses before escalating an active power-grid anomaly. |
| **Where I got stuck** | Nothing tricky—filtering out background noise (the approved update check and context-only test login) made the three unapproved outbound connections right before the heartbeat loss stand out clearly. |
| **Real-life example** | Tier-1 SOC analysts triage thousands of SIEM alerts daily by cross-referencing scheduled change windows, pinning high-signal indicators on a timeline, and escalating unexplained anomalies to Tier-2 responders without jumping to premature conclusions. |

---

### 🧑‍🏫 Teacher's Breakdown: From Raw Events to Escalation

#### 1. How a SIEM Connects the Dots
Instead of checking individual machines one by one, a **SIEM (Security Information and Event Management)** centralizes telemetry from two main categories:
- **Host Sources:** Endpoints and servers generating local authentication, process, and file records.
- **Network Sources:** Firewalls, DNS servers, and proxies recording traffic flows (`Source` $\rightarrow$ `Destination` and `Action`, such as `Allowed` or `Blocked`).

Understanding the lifecycle of a signal keeps triage disciplined:
- **Event:** A single action occurring on a system or network (e.g., a controller access at `08:05`).
- **Log:** The stored record capturing one or more events.
- **Alert:** A question raised when a SIEM detection rule matches a pattern—never an automatic verdict.
- **Incident:** A security event confirmed through investigation to impact confidentiality, integrity, or availability.

#### 2. Context Changes Everything (Alert Triage in Practice)
- **Expected Activity (`HOUSE-GENERATOR`):** The `08:05` controller access alert matched a scheduled daily generator status check. Documenting the schedule and closing the alert prevents alert fatigue without ignoring the signal.
- **Suspicious Lead (`GRID-TRAIN-01` Blackout):** At `08:15`, the grid controller lost its heartbeat. Reconstructing the timeline separated routine baseline traffic (`updates.wareville.local`) from the real anomaly: three `Allowed` connections to an unapproved IP (`10.10.24.19`) at `08:13`, followed one minute later by the heartbeat dropping.

---

### 📋 Writing a Clean SOC Hand-Off

When evidence proves abnormal behavior (`GRID-TRAIN-01` contacted an unapproved destination three times right before losing its heartbeat) without yet proving root cause or threat actor identity:
- **Escalate as a Lead:** Do not close a genuine anomaly, and do not declare full attribution before deeper forensics.
- **Stick to Facts:** State the affected asset, the pinned timeline observations, and the recommended next step so the next analyst can pick up the investigation immediately without repeating initial triage.
