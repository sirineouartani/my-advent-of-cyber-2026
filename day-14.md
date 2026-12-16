# 🎄 Day 14: Malware Awareness & Info Stealers in Wareville

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-Info_Stealers_%26_Credential_Defense-orange)

> In Day 14, McSkidy uncovered a silent background program left behind by the **GET Bandits** during Blackout week—breaking down how info stealers harvest browser-saved credentials on a compromised host and how layered personal security habits shut them down.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room explored how info-stealer malware silently extracts saved passwords from web browsers using local user-session access, and why dedicated password managers, MFA, and safe download habits neutralize the threat. |
| **What was new for me** | Contrasting a browser's local credential store against an encrypted password-manager vault (`./peek-passwords.sh` vs. `./peek-passwords.sh --target vault`) to see firsthand why keeping the decryption key off-disk stops credential dumping. |
| **Where I got stuck** | Nothing tricky—comparing the plaintext output from browser storage against the empty result on a locked vault illustrated the architectural difference right away. |
| **Real-life example** | Commodity info stealers (often bundled inside cracked software, malvertising links, or fake installers) routinely dump browser password databases and session tokens in seconds—making dedicated vaults and MFA essential even on personal machines. |

---

### 🧑‍🏫 Teacher's Breakdown: Why Browser Passwords Are Easy Targets

#### 1. Malware Categories at a Glance
Not all malicious software behaves noisily—in fact, credential thieves aim to stay invisible while the system runs normally:
- **Virus:** Attaches to a host file or executable and spreads when that file is shared and run.
- **Worm:** Self-replicates across networks automatically without requiring user interaction.
- **Trojan:** Disguises itself as legitimate or desirable software (such as cracked tools or fake installers) to trick users into executing it.
- **Ransomware:** Encrypts local or network files and demands payment for decryption keys.
- **Spyware / Info Stealer:** Silently monitors activity or harvests saved credentials, cookies, and sensitive files.
- **Adware:** Injects unwanted advertisements and tracks browsing habits.

#### 2. The Local Decryption Key Problem
Web browsers encrypt saved passwords on disk so raw database files aren't immediately readable at rest. However, because the browser must auto-fill logins seamlessly without asking for a separate vault password, the decryption key is accessible within the logged-in user's OS context.

When an info stealer executes under your user account, it inherits those same user-level privileges—allowing it to request the local key and dump every browser-saved password in plain text without brute-forcing anything.

---

### 🔍 Lab Walkthrough & Layered Defense

- **Testing the Quarantined Stealer:** Running `./peek-passwords.sh` inside `~/recovered-tool` quickly extracted all browser-saved resident credentials in plain text. Pointing the same script at a dedicated password manager vault (`--target vault`) returned nothing because the vault stays encrypted behind a master password held only in the user's memory.
- **Three Habits That Break the Attack Chain:**
  1. **Dedicated Password Manager:** Stores credentials in an encrypted vault unlocked only by a strong master password—and remember to clear legacy passwords already saved in browsers.
  2. **Multi-Factor Authentication (MFA):** Requires a second verification factor (authenticator app, hardware key, or push prompt) so a leaked password alone cannot open an account.
  3. **Strict Download Hygiene:** Avoid pirated/cracked software, sponsored search-ad traps, and unexpected attachments; download software strictly from verified vendor sites or official stores.
