# ❄️ Day 21: Local Privilege Escalation & `sudo` `CVE-2025-32463` (Full Lab Walkthrough)

![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-PrivEsc_%7C_SUID_%7C_CVE-2025-32463-red)

> Escalated from `bandit-hunter` (`UID 1001`) to `root` (`UID 0`) on `techo-relay`—confirming `sudo 1.9.15p5` despite a `sudo -l` denial, understanding how `--chroot` path resolution before policy validation enables `CVE-2025-32463`, and verifying remediation via `1.9.17p1`.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | Vertical privilege escalation on `techo-relay` turned a `bandit-hunter` SSH foothold into `root` (`UID 0`) by exploiting the `CVE-2025-32463` ordering flaw in `sudo 1.9.15p5`. |
| **What was new for me** | Confirming that a `sudo -l` refusal does not rule out escalation when a SUID binary's argument-parsing order (`--chroot` / `-R`) resolves paths and loads lookup logic before policy enforcement. |
| **Where I got stuck** | Nothing tricky—running `id`, `sudo --version`, and `sudo -l` first anchored the enumeration-before-exploitation workflow, and inspecting `library.c` + `exploit.sh` clarified the constructor trigger. |
| **Real-life example** | Legacy SUID utilities and policy bugs—from `pkexec` (`CVE-2021-4034`) and `sudo` Baron Samedit (`CVE-2021-3156`) to `CVE-2025-32463`—show why decommissioning old relays and patching core packages is essential. |

---

### 🔍 Core Mechanics

- **Vertical vs. Horizontal Escalation:** Horizontal moves between peer accounts; vertical moves from a standard account to `root` (`UID 0`).
- **SUID Mode Semantics:** Lowercase `s` (`-rwsr-xr-x`) indicates SUID set with execute permission; uppercase `S` marks SUID set without execute permission for that class.
- **Root Cause (`CVE-2025-32463`):** Affected builds (`1.9.14`–`1.9.17`) could resolve paths inside a user-controlled `--chroot` (`-R`) directory—allowing crafted `nsswitch.conf` / shared-object loading—before completing authorization checks. Fixed in **`1.9.17p1`**.

---

### 🛠️ Execution & Verification Summary

1. **Access & Enumeration:** Logged in via SSH (`bandit-hunter`), verified `id` (`uid=1001`, no `sudo` group), checked `sudo --version` (`1.9.15p5`), and noted `sudo -l` denied direct execution.
2. **Exploit Review & Trigger:** Reviewed `library.c` (constructor setting UID/GID `0` and spawning `/bin/bash`) and `exploit.sh` (`chroot` staging, `nsswitch.conf`, shared library, `sudo -R`), then ran `./exploit.sh`.
3. **Post-Escalation Verification:** Confirmed `root@techo-relay:/#` and `id` returning `uid=0(root)` before reading restricted artifacts.

---

### 🛡️ Defensive Controls

- **Patch Immediately:** Upgrade `sudo` to **`1.9.17p1`** or newer and enforce automated vulnerability tracking on relay hosts.
- **Decommission & Monitor:** Retire unused relays (`techo-relay`), audit SUID binaries, and alert on anomalous `sudo -R` / `--chroot` invocations and unexpected `nsswitch` / library loads.
