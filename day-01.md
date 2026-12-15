# Day 1: Who’s Home?

Today I started Advent of Cyber 2026! I joined a bit late, so I am catching up now. The room design is super cozy and gamified—I really loved the vibe.

**In one sentence:** This beginner room was about checking Windows user accounts and security logs to find an intruder.

**What was new for me:** Honestly, nothing was new because I already studied Windows logs at uni, so this room was very easy for me. Still, it was fun to play through.

**What I did:** I looked at the local users and administrator groups on the workstation, checked Event Viewer for Event IDs `4720` (account created) and `4624` (successful login) after work hours, and disabled the suspicious account.

**Where I got stuck:** Nowhere! Everything was smooth and clear.

**Real-life example:** In a real SOC, analysts check account creation and login logs during off-hours to catch attackers who make hidden admin accounts.
