# Day 18: Living Off the Land (LOTL) & LOLBins Persistence

![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-LOLBins_%7C_Sysmon_%7C_Persistence-purple)

> Reconstructed a full **Living Off the Land (LOTL)** intrusion chain where the **GET Bandits** bypassed traditional antivirus alerts by chaining trusted, Microsoft-signed Windows utilities—from a fake-CAPTCHA PowerShell lure to `certutil` staging and a persistent scheduled task logged in Sysmon.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room demonstrated how attackers abuse pre-installed Windows binaries (LOLBins) for initial execution, payload download (`certutil`), and reboot persistence (Scheduled Tasks)—and how analysts catch them using Sysmon `Event ID 1` and `Event ID 3` telemetry. |
| **What was new for me** | Tracing the full behavioral chain end-to-end across separate EVTX logs: correlating `explorer.exe` $\rightarrow$ encoded `powershell.exe` (`task3-logs.evtx`), `certutil -urlcache -split -f` staging, and `schtasks.exe` persistence masquerading as a Windows update job (`task5-logs.evtx`). |
| **Where I got stuck** | Nothing tricky—shifting from "is this binary malicious?" to "is a legitimate admin tool running with unusual parent processes, flags, or triggers?" made each stage stand out clearly. |
| **Real-life example** | Real-world intrusion sets routinely combine paste-and-run lures, encoded PowerShell, `certutil.exe`, and `schtasks.exe` to blend into normal IT administration—forcing defenders to rely on command-line logging, Sysmon correlation, and behavioral detections rather than file hashes alone. |

---

### 🔍 Core Concepts: Why LOTL Works

- **Living Off the Land Binaries (LOLBins):** Built-in, digitally signed OS tools (`powershell.exe`, `certutil.exe`, `schtasks.exe`, `rundll32.exe`, `cmd.exe`) trusted by signature-based AV and common in daily admin work.
- **Detection Shift:** Instead of hunting unknown malware hashes, defenders look for **behavioral anomalies**—unexpected parent-child process pairs, obfuscated flags, outbound connections from utilities, and suspicious persistence triggers.
- **Reference Frameworks:** The **LOLBAS** project catalogs Windows LOLBins (paired with **GTFOBins** for Unix/Linux).

---

### 🛠️ Full Attack Chain & Sysmon Investigation

#### 1. Initial Execution — Fake-CAPTCHA & Fileless PowerShell (`task3-logs.evtx`)
- **Delivery:** A fake-CAPTCHA "paste-and-run" lure copied a command to the user's clipboard and prompted them to run it via `Win + R` under an administrative session.
- **Sysmon Event ID 1 (Process Creation):** Caught `explorer.exe` spawning `powershell.exe` with hidden/non-interactive flags (`-w hidden`, `-nop`) and an encoded command (`-EncodedCommand` / `-enc` / `-ec`). Decoding **Base64 $\rightarrow$ UTF-16LE** in CyberChef revealed an in-memory download-and-execute cradle using `IEX (New-Object Net.WebClient).DownloadString(...)`.
- **Sysmon Event ID 3 (Network Connection):** Confirmed the spawned PowerShell process made an outbound connection to the attacker's server.

#### 2. Staging — Abusing `certutil.exe`
- Instead of using a custom downloader, attackers abused `certutil.exe` with **`-urlcache -split -f`** to retrieve and save a remote payload (`stage2.exe`) into `C:\Windows\`:
  - `-urlcache` — interacts with the URL cache to fetch the remote resource.
  - `-split` — saves the retrieved content as a file.
  - `-f` — forces overwrite without prompting.

#### 3. Persistence — Malicious Scheduled Task (`task5-logs.evtx`)
- Filtered `task5-logs.evtx` for **Sysmon Event ID 1** (Process Creation) to inspect how the attacker kept `stage2.exe` alive across reboots and cleanup attempts.
- Identified a scheduled task registration disguised with a name resembling a legitimate Windows update process, configured to execute automatically **every time a user logs on**.

---

### 🛡️ Defensive Takeaways

- **Enable Full Command-Line & Sysmon Logging:** Capture `Event ID 1` (process creation with full command lines) and `Event ID 3` (network connections) across endpoints, plus PowerShell Script Block Logging.
- **Hunt Behavioral Signatures:** Alert on `explorer.exe` $\rightarrow$ `powershell.exe` with `-enc`/`-w hidden`/`-nop`, `certutil.exe` paired with `-urlcache -split -f`, and `schtasks.exe` creating logon/startup tasks pointing to writable or suspicious paths like `C:\Windows\stage2.exe`.
- **Restrict Exposure & Enforce Least Privilege:** Avoid daily-driver Administrator accounts, apply AppLocker/WDAC rules where practical, and block unnecessary outbound HTTP/HTTPS egress from LOLBins.
