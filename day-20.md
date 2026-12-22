# ❄️ Day 20: Offensive Recon, Banner Grabbing & Port Knocking

![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Nmap_%7C_UDP_Beacon_%7C_Port_Knocking-blue)

> Started Week 3 on the offensive side of Wareville's grid outage—mapping TCP/UDP attack surface with Nmap, grabbing raw banners with Netcat, uncovering a beacon clue on UDP, and sequencing a port knock to unlock a gated control channel.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | Systematic reconnaissance—combining TCP/UDP Nmap scans, version probing, Netcat banner grabs, and an ordered port knock (`24` $\rightarrow$ `12` $\rightarrow$ `2026`)—exposes hidden relays and gated management ports behind a firewall. |
| **What was new for me** | Chaining passive UI/source inspection (`curl` / View-Source) with a targeted UDP probe (`sudo nmap -sUVC -p 40311`) and fast non-discovering knocks (`-Pn -n` chained with `&&`) to open a `filtered` TCP port (`1225`). |
| **Where I got stuck** | Port knocking is timing- and order-sensitive: skipping host discovery (`-Pn`) and DNS lookups (`-n`) keeps the sequence tight enough that the knock daemon honors it. |
| **Real-life example** | Defenders and red teams run staged discovery to catch outdated management panels (`GridManager`), chatty internal daemons, silent UDP listeners, and firewall-gated administration ports before attempting remediation or exploitation. |

---

### 🔍 Core Concepts: Staged Recon Workflow

- **Layered TCP Scanning:** Top-1,000 defaults (`nmap <IP>`) establish a baseline fast, while full-range scans (`nmap -p- <IP>`) catch non-standard or `filtered` ports (`1225/tcp`).
- **Service Fingerprinting vs. Banner Grabbing:** Targeted `-sV` probes identify software versions (such as `GridManager/1.6.1` on `8080/tcp`), while raw `nc <IP> <port>` connections read whatever greeting a service emits on connect.
- **UDP & Port Knocking:** Connectionless UDP scans (`-sUVC`) are slower and more ambiguous than TCP. Port knocking watches for an exact sequence of probes across closed ports to dynamically allow traffic to a gated port for the caller's IP.

---

### 🛠️ Investigation Trail

1. **TCP Baseline & Full Sweep:** Default Nmap surfaced `22`, `80`, `3000`, and `8080`; `-p-` also flagged `1225/tcp` as `filtered`.
2. **Web Source & Version Checks:** Inspected port `80` HTML/source for operational hints pointing to a UDP broadcast on `40311`, and ran `nmap -sV -p 8080` to fingerprint the exposed management software.
3. **Banner Grabbing & UDP Beacon:** Connected directly to `3000/tcp` with `nc` to inspect the relay banner, then ran `sudo nmap -sUVC -p 40311` to read the beacon response containing the knock order (`24`, `12`, `2026`).
4. **Knock & Verification:** Executed `nmap -Pn -n -p 24 <IP> && nmap -Pn -n -p 12 <IP> && nmap -Pn -n -p 2026 <IP>`, re-checked `1225/tcp` until `open`, and connected via `nc <IP> 1225`.

---

### 🛡️ Defensive Takeaways

- **Inventory & Patch Exposed Panels:** Track externally or internally reachable versions (`-sV` equivalents in asset management) and retire legacy daemons that leak banners or credentials.
- **Harden Gated Channels:** Treat port knocking as obscurity rather than strong authentication—pair restricted ports with mutual TLS, MFA/SSH keys, IP allowlists, and centralized alerting on unusual scan/knock patterns.
