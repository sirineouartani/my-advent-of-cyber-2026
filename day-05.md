# 🎄 Day 5: [Room Name]

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)

> Day 5 was a great reminder that attackers don't always need a technical exploit—sometimes public pages, forgotten files, and reused usernames hand them everything they need for convincing spear-phishing. ✨

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This OSINT room showed how attackers combine public staff pages, `robots.txt` paths, hidden PDF metadata, and reused usernames to craft targeted phishing emails. |
| **What was new for me** | Seeing how small, harmless pieces of public data connect together into a complete target profile—and remembering that you can't "patch" information once it's published online. |
| **Where I got stuck** | Nowhere on the technical steps, though my AttackBox timed out right before the final check so I finished the last questions today. |
| **Real-life example** | Before publishing reports, resumes, or images on a company site, security teams strip file metadata (using tools like `exiftool`), audit `robots.txt` so it doesn't leak unlinked paths, and train staff on spear-phishing risks. |

---

### 🛠️ What I Did
- Checked the public **Our Team** page on the Wareville Gazette site to map names, job roles, and the `firstname.lastname@gazette.thm` email format.
- Visited `/robots.txt` and followed a `Disallow:` entry to find an unlinked page hosting an old annual report PDF.
- Extracted hidden metadata from the PDF with `exiftool` to uncover the author's system username, then traced that reused handle back to a staff member's public bio.
