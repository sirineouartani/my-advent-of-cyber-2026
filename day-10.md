# 🎄 Day 10: Authentication Bypass via SQL Injection

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-SQL_Injection_%26_Auth_Bypass-orange)

> In Day 10, we followed the **GET Bandits'** trail into the **Bank of Wareville** admin portal—breaking down how unsanitized login inputs let an attacker rewrite backend SQL syntax, bypass authentication, and why parameterized queries close the flaw.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room explored how string concatenation in a login query lets an attacker inject SQL (`' OR 1=1 --`) to alter query logic, bypass authentication without credentials, and recover intel—and how prepared statements prevent it. |
| **What was new for me** | Watching a live **Query Preview** panel expose how single quotes separate string literals from SQL operators in real time, and digging into the nuances of how SQLi behaves across different backend auth checks and query types. |
| **Where I got stuck** | Nothing technical—seeing where the input sat inside `'...'` made closing the string and commenting out the password check straightforward. |
| **Real-life example** | Legacy login forms or internal admin portals that build SQL queries through string interpolation remain vulnerable to authentication bypasses and data extraction unless every query uses parameterized statements. |

---

### 🧑‍🏫 Deep Dive: How SQL Injection Breaks the Query

#### 1. Context Switching (Data vs. SQL Syntax)
When a backend builds a login check via string concatenation:

```sql
SELECT * FROM users WHERE username = 'INPUT_USER' AND password = 'INPUT_PASS';
