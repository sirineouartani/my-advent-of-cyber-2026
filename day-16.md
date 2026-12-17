# 🎄 Day 16: SSH Brute-Force Investigation & `auth.log` Analysis

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-SSH_Brute_Force_%26_Log_Analysis-orange)

> In Day 16, we connected to a compromised Wareville server and investigated `/var/log/auth.log.1` to trace an automated SSH brute-force attack—identifying the attacker's source IP, distinguishing real accounts from invalid usernames, and confirming the exact timestamp of initial access.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room covered investigating SSH password brute-force attacks in Linux authentication logs (`/var/log/auth.log.1`)—using `grep` to isolate failed bursts, spot existing accounts, and pinpoint the successful `Accepted password` entry. |
| **What was new for me** | Confirming the subtle `auth.log` wording distinction during triage: `Failed password for invalid user` marks nonexistent accounts, whereas omitting `invalid user` confirms the targeted account actually exists on the host. |
| **Where I got stuck** | Nothing tricky—filtering `/var/log/auth.log.1` separately for `"Failed password"` and `"Accepted password"` mapped the full brute-force-to-foothold timeline immediately. |
| **Real-life example** | Internet-facing Linux SSH services face constant automated Hydra/botnet sprays; defenders detect and block them by alerting on high-frequency `Failed password` bursts from a single IP, enforcing SSH key authentication, and deploying rate-limiting tools like Fail2ban. |

---

### 🔍 Core Concepts: SSH Auth & Brute-Force Mechanics

- **Password vs. Key-Based Auth:** Password authentication validates knowledge of a shared secret (vulnerable to automated wordlist attacks with tools like `hydra -l <user> -P <wordlist> ssh://<target>`). SSH key authentication (`ssh -i id_rsa.pem user@host`) proves possession of a cryptographic private key, neutralizing password-guessing attacks.
- **High-Signal `auth.log` Patterns:**
  - `Failed password for invalid user ...` — Automated probe against a username that **does not exist** on the system.
  - `Failed password for <user> ...` — Attempt against a **valid local account** (higher priority signal when paired with volume).
  - `Accepted password for <user> ...` — Successful authentication; paired immediately after a burst of failures from the same source IP, it confirms a compromised foothold.

---

### 🛠️ Investigation Trail (`/var/log/auth.log.1`)

1. **Host Access:** Connected via SSH (`analyst@MACHINE_IP`) and checked execution context (`id` $\rightarrow$ UID `1002`).
2. **Isolating Failed Attempts:**
   ```bash
   grep "Failed password" /var/log/auth.log.1
