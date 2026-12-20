# 🎄 Day 19: Authorized Security Testing, Scope & Safe Proof of Impact

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Rules_of_Engagement_%7C_Scope_%7C_Reporting-blue)

> Reviewed the signed assessment brief behind Wareville's grid test on the **Operation Board**—separating Echo's authorized, scoped security test from Techno's out-of-scope intrusion by walking through permission, evidence-driven path building, reversible proof of impact, and objective reporting.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | Permission and written scope separate a legal security test from a crime—this room walked through a six-step testing methodology anchored by a clear goal, strict scope boundaries, reversible proof of impact, and evidence-backed reporting. |
| **What was new for me** | Structuring a formal finding around **five parts** (`Finding`, `Evidence`, `Impact`, `Recommendation`, `Limitation`) and keeping the `Limitation` line honest about what was *not* tested (such as production systems). |
| **Where I got stuck** | Nothing tricky—pinning the signed brief above each decision made it easy to spot which actions stayed in scope versus which ones crossed into unauthorized territory. |
| **Real-life example** | Every real penetration test or red-team engagement runs under a signed Rules of Engagement (RoE) document defining exact in-scope assets, permitted actions, maintenance windows, and stop conditions—crossing that line turns testing into an unauthorized incident. |

---

### 🔍 Core Concepts: Rules of Engagement & Methodology

#### 1. Three Anchors of an Assessment Brief
- **Goal:** States the single question the owner wants answered (here: whether an approved account can interrupt the training controller).
- **Scope:** Defines exact in-scope assets/accounts/listeners (`GRID-TRAIN-01`, training portal, `test-grid-operator`, `TBFC-LAPTOP-07`, `10.10.24.19`) and strictly forbidden production systems (`WAREVILLE-GRID-PROD`, resident data, hospital/bank/school systems).
- **Stop Condition:** States when testing must halt—even if further access appears possible (here: once proof is recorded and the simulated heartbeat is restored within 60 seconds).

#### 2. The Six-Step Testing Loop
1. **Confirm permission** — Verify owner authorization, scope, and forbidden actions before starting.
2. **Define the goal** — Turn the brief into one precise question.
3. **Gather information (Reconnaissance)** — Review supplied diagrams and portals first instead of blindly scanning out-of-scope infrastructure.
4. **Build and test a path** — Use evidence from the previous step to decide the smallest safe next action (looping steps 3–4).
5. **Prove impact safely** — Demonstrate risk with the smallest **reversible** and **proportionate** action allowed.
6. **Restore, stop, and report** — Return the system to its original state, stop at the agreed boundary, and report strictly what evidence supports.

---

### 🛠️ Operation Board Walkthrough

- **Controlled Path Built from Evidence:**
  `TBFC-LAPTOP-07` $\rightarrow$ approved `test-grid-operator` account $\rightarrow$ `GRID-TRAIN-01` $\rightarrow$ approved listener `10.10.24.19` (verified with three harmless test signals).
- **Safe Proof & Restore:** Paused the simulated heartbeat (within the 60-second allowance) to record the `08:14` interruption, then immediately restored it and stopped without pivoting to unrelated systems.
- **Handling Out-of-Scope Requests:** Blocked an unapproved request targeting `WAREVILLE-GRID-PROD` (`OUT OF SCOPE`, approval: `None`)—reinforcing that technical ability or curiosity never overrides written permission.

---

### 📋 Anatomy of a Concise Security Finding

| Element | Role in the Report |
| :--- | :--- |
| **Finding** | The behavior or weakness demonstrated (an approved operator account could interrupt the training controller heartbeat). |
| **Evidence** | Direct observations supporting the finding (interruption recorded, then restored). |
| **Impact** | Risk if misused (an abused operator account could affect controller availability). |
| **Recommendation** | Practical remediation (review account permissions and brief ops teams before future exercises). |
| **Limitation** | What was *not* tested or proven (production grid and resident accounts were untouched). |
