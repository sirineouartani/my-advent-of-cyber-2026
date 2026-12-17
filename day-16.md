# 🎄 Day 16: SSH Brute-Force Investigation & `auth.log` Analysis

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-SSH_Brute_Force_%26_Log_Analysis-orange)

> In Day 16, we connected to a compromised Wareville server and investigated `/var/log/auth.log.1` to reconstruct an automated SSH brute-force attack—identifying the attacker's source IP, separating valid local accounts from guessed usernames, pinpointing the exact timestamp of initial access, and outlining how to harden SSH against credential attacks.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room walked through how SSH password brute-force attacks work using tools like Hydra, how they appear inside Linux authentication logs (`/var/log/auth.log.1`), and how to detect and prevent them with key-based auth and hardening. |
| **What was new for me** | The subtle `auth.log` wording distinction during triage: `Failed password for invalid user` marks nonexistent accounts, whereas omitting `invalid user` confirms the targeted account actually exists on the host. |
| **Where I got stuck** | Nothing tricky—filtering `/var/log/auth.log.1` separately for `"Failed password"` and `"Accepted password"` mapped the full brute-force-to-foothold timeline immediately. |
| **Real-life example** | Internet-facing Linux SSH services face constant automated Hydra/botnet sprays; defenders detect and block them by alerting on high-frequency `Failed password` bursts from a single IP, disabling password auth in favor of SSH keys, and deploying rate-limiting tools like Fail2ban. |

---

### 🔍 Core Concepts: SSH Authentication & Brute-Force Attacks

#### 1. How SSH Authentication Works
SSH (Secure Shell) provides encrypted remote CLI access to Linux servers. During login, authentication follows five steps:
1. Client initiates a connection to the SSH daemon (`sshd`, default TCP port `22`).
2. Client supplies the target username.
3. Client presents proof of identity (password or cryptographic key).
4. `sshd` validates the credentials against system auth modules (PAM / `/etc/shadow` or `authorized_keys`).
5. On success, the server spawns an interactive shell session.

#### 2. Password Auth vs. Key-Based Auth
| Method | Command Example | How It Proves Identity | Main Risk |
| :--- | :--- | :--- | :--- |
| **Password Auth** | `ssh username@server_ip` | Knowledge of a shared secret phrase | Weak, short, or reused passwords can be guessed automatically |
| **SSH Key Auth** | `ssh -i id_rsa.pem username@server_ip` | Possession of a cryptographic private key matching the server's public key | Resistant to guessing; requires protecting the private key file |

#### 3. How Automated Brute-Force Attacks Work (Hydra)
A brute-force attack doesn't exploit a software bug in SSH—it simply automates repeated login guesses until one succeeds. Attackers only need three inputs:
- **Target IP** running SSH
- **Username** (or list of usernames)
- **Wordlist** of candidate passwords

Tools like **Hydra** automate this at scale:
```bash
hydra -l it-support -P passwords.txt ssh://MACHINE_IP
