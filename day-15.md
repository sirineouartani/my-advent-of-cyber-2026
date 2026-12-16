# 🎄 Day 15: Network Traffic Analysis & Packet Forensics in Wireshark

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Wireshark_%26_PCAP_Investigation-blue)

> In Day 15, we analyzed the packet capture saved right before Wareville lost power (`blackout.pcapng`)—using Wireshark display filters, HTTP stream reassembly, and header inspection to reconstruct how the **GET Bandits** authenticated and triggered the grid shutdown.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room walked through investigating PCAP files in Wireshark—filtering noisy captures down to HTTP sessions, inspecting Base64 `Authorization` headers, tracking custom `User-Agent` fingerprints, and reassembling full streams to uncover how the power grid was shut down. |
| **What was new for me** | Pivoting across three investigative angles in Wireshark—starting from a `401 Unauthorized` probe, isolating the attacker's IP and custom `GET-Bandits/1.0` `User-Agent`, and cycling through reassembled HTTP streams to trace the full intrusion sequence. |
| **Where I got stuck** | Nothing tricky—combining protocol and host filters (`http && ip.addr == 10.80.106.200` and `http.user_agent contains "GET-Bandits"`) isolated the attacker's requests cleanly from background traffic. |
| **Real-life example** | During network incident response, analysts inspect PCAP captures to recover cleartext/Base64 credentials transmitted over unencrypted HTTP, identify automated tooling via unusual `User-Agent` strings, and prove the exact `POST` payload that modified a critical system. |

---

### 🔍 Core Concepts: Packet Forensics in Wireshark

- **Three-Pane Workflow:** Wireshark splits packet captures chronologically into the **Packet List** (timestamps, source/destination IPs, protocol, summary), **Packet Details** (decoded protocol layers and HTTP headers), and **Packet Bytes** (raw hex/ASCII).
- **Display Filters:** Narrow busy captures down to relevant traffic (`http`, `http.request.uri == "/login"`, `http && ip.addr == 10.80.106.200`, or `http.user_agent contains "GET-Bandits"`).
- **Follow HTTP Stream:** Reassembles fragmented TCP/HTTP packets into a complete, readable client-server exchange.
- **HTTP Basic Auth & Base64:** Over plain HTTP, `Authorization: Basic` headers carry Base64-encoded credentials—reversible encoding rather than encryption—which Wireshark decodes automatically in the header tree.

---

### 🛠️ Investigation Trail in `blackout.pcapng`

1. **Warm-Up (`training.pcapng`):** Filtered HTTP traffic, followed streams, and decoded HTTP Basic Authentication credentials (`townhall:gingerbread`) on a successful `/login` exchange.
2. **Spotting the Intruder's Fingerprint:** Filtering `blackout.pcapng` for `http` surfaced a `401 Unauthorized` response (`No. 59`). Following its stream exposed the attacker's custom `User-Agent: GET-Bandits/1.0` from IP `10.80.106.200`.
3. **Tracing Access & Grid Shutdown:** Inspecting the subsequent `GET /admin` request (`No. 67`) revealed decoded `Authorization` credentials (`gridops:black0ut`), followed by a `POST /admin/blackout` request carrying `zone=all&action=shutdown` that cut power across Wareville.

---

### 🛡️ Defensive Takeaways

- **Enforce HTTPS/TLS:** HTTP Basic Authentication sends credentials in Base64, letting anyone capturing network traffic decode usernames and passwords immediately.
- **Monitor Auth Transitions & User-Agents:** Sequences of `401 Unauthorized` followed by `200 OK`—paired with non-browser `User-Agent` strings—are strong indicators of scripted or unauthorized access in network logs and PCAPs.
