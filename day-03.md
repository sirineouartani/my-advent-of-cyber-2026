# 🎄 Day 3: Gone Phishing

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)

> Day 3 was a super smooth and easy review! Even though I already know phishing basics, investigating the Wareville inbox and checking every sender and link felt like a fun mini detective game. ✨

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This beginner room was about spotting phishing emails by checking sender addresses, lookalike domains, masked links, and social engineering tricks. |
| **What was new for me** | Nothing was new because I already know social engineering and email security basics, so it was an easy review. |
| **Where I got stuck** | Nowhere! It was quick and straightforward. |
| **Real-life example** | Attackers register typosquatted domains (like swapping an `l` for a capital `I`) and send urgent fake HR emails to steal employee login credentials. |

---

### 🛠️ What I Did
- Reviewed the three psychological levers of phishing (**authority**, **tempting offers**, and **urgency**) and the five red flags (**spoofed display names**, **lookalike domains**, **masked links**, **pressure**, and **generic greetings**).
- Inspected every message in the Wareville inbox—checking true sender addresses and hovering over links—to separate real emails from phishing traps.
- 💡 *Extra challenge to try later:* Inspect raw `.eml` headers on Linux (`grep -E "From:|Return-Path:|Authentication-Results:"`) or check `SPF`, `DKIM`, and `DMARC` records with `dig TXT`.
