# 🎄 Day 9: Broken Access Control & IDOR on the Gazette Portal

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-IDOR_%26_Access_Control-orange)

> In Day 9, we audited **The Wareville Gazette's** subscriber portal alongside McSkidy to see how a missing ownership check turns a simple URL parameter into full account enumeration.

---

### 🧑‍🏫 How This Vulnerability Works

An **IDOR (Insecure Direct Object Reference)** happens when an application exposes an internal record identifier directly in a request and trusts the user not to tamper with it:

- **Authentication vs. Authorization:** Logging in proves *who you are* (**authentication**). Checking whether you actually own the requested record proves *what you are allowed to view* (**authorization**).
- **The Flaw on the Portal:** After signing in as `mcskidy`, the profile route loaded via `account.php?user_id=54`. Because the backend only verified that a session was active—and never compared `user_id` against the logged-in user—changing `54` to `1` immediately exposed the head of security's private account notes.
- **Why Enumeration Scales:** Sequential IDs (`1, 2, 3...`) let an attacker script requests across the entire subscriber table in minutes without triggering obvious exploit signatures.

---

### 🛡️ Why "Hiding" the ID Fails & What Actually Fixes It

- **Base64 Encoding (`user_id=NTQ=`) is Obscurity, Not Security:** Encoding `54` into Base64 only disguises the value; anyone can decode it (`base64 -d`), increment the integer, and re-encode it.
- **Random Identifiers (UUIDs) Help, But Don't Solve Authorization:** Unpredictable IDs stop simple sequential guessing, yet if a valid ID leaks via a shared link or log, an unauthorized user can still fetch the record.
- **Proper Remediation:** Enforce **server-side authorization** on every request—verifying on the backend that the authenticated session owns (or has explicit permission for) the target `user_id` before returning data.
