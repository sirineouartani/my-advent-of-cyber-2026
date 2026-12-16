# 🎄 Day 12: Race Conditions on the Wareville Incident Review Portal

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Race_Conditions_%26_Concurrency-orange)

> In Day 12, we tracked the **GET Bandits** to the **Wareville Incident Review Portal**—seeing how a timing gap during token generation lets overlapping requests issue multiple investigation tokens for a single report.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room showed how a race condition happens when concurrent requests check a report's token status before the backend records that a token was issued, allowing a one-time action to run multiple times. |
| **What was new for me** | Testing a `POST /api/reports/12/issue-token` endpoint with concurrent threads in Python (`ThreadPoolExecutor`) to trigger a timing window that sequential clicks didn't expose. |
| **Where I got stuck** | Nothing tricky—resetting the lab state before firing concurrent requests kept the test clean so duplicate tokens stood out clearly in the token history. |
| **Real-life example** | Coupon redemptions, balance transfers, or one-time access tokens that read state, decide, and update state in separate steps can be abused if rapid concurrent requests slip into the gap. |

---

### 🧑‍🏫 How This Vulnerability Works

Think of a check-and-update workflow like checking if a seat is free, sitting down, and only afterward putting a "Taken" sign on it. If two people look at the same moment before the sign goes up, both think the seat is open.

In the portal's backend, issuing a token follows three steps:
1. Check whether the report already has an investigation token.
2. Generate a new investigation token.
3. Mark the report as processed/issued.

Clicking **Issue Investigation Token** once at a time works fine because the state updates before the next click. When multiple `POST /api/reports/12/issue-token` requests arrive concurrently, several can pass step 1 before step 3 finishes—producing multiple valid tokens for one report even though the AI reviewer only gives an advisory recommendation and one token per report is the rule.

---

### 🛡️ How to Prevent Race Conditions

- **Atomic Operations & Locking:** Treat validation and state updates as a single indivisible operation or use database/row locks so concurrent requests cannot interleave between checking and updating.
- **Transactions, Uniqueness Constraints & Idempotency:** Enforce one-token-per-report rules at the database level (such as uniqueness constraints) and use idempotency controls so repeated requests for the same action don't create extra tokens.
