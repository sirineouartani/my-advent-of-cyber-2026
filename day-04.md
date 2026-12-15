# 🎄 Day 4: [Room Name]

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)

> Day 4 was a super easy review for me since I already use Linux all the time! Still, it was fun stepping into the dusty Wareville Data Centre to check an old forgotten server. ✨

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This beginner room was about navigating a Linux server, checking system resources and services, and inspecting old files and Bash scripts. |
| **What was new for me** | Nothing was new because I already know Linux CLI basics, so it was a quick and easy review. |
| **Where I got stuck** | Nowhere! All the commands were familiar and straightforward. |
| **Real-life example** | During an asset inventory or incident response, defenders audit forgotten legacy servers to spot outdated OS versions, running web services, and hardcoded secrets inside scripts. |

---

### 🛠️ What I Did
- Checked basic system info and resources using `pwd`, `ls -la`, `whoami`, `hostname`, `uptime -p`, `lsb_release -a`, `free -h`, and `df -h`.
- Inspected background services with `systemctl status` to see what was still running on the machine.
- Explored `/var/www/` and read an old Bash script using `cat` and `less` with pipes (`|`).
