# 🎄 Day 6: AI-Powered Phishing & SOC Defense (LLMs in Security)

![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-LLM_Security_%26_SOC_Triage-purple)

> Day 6 flipped the perspective on AI in cybersecurity: first seeing how attackers weaponize Large Language Models to mass-produce hyper-personalized phishing, and then using a SOC AI assistant (**AIDE**) to dissect lures and harden critical harbor infrastructure. ✨

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | This room explored how transformer-based LLMs generate convincing text one token at a time, why hallucinations are unavoidable, and how SOC analysts use multi-stage prompting to analyze phishing and secure systems. |
| **What was new for me** | Seeing how **multi-stage prompting**—starting broad and narrowing down with specific hardware details (`DHT-058M` sensor + `PQ-08` programmer console)—keeps an AI security assistant focused and prevents vague advice. |
| **Where I got stuck** | Nothing technical—just had to feed AIDE the exact sensor model and console availability step by step before it gave the final hardening instructions. |
| **Real-life example** | In a real SOC, an LLM can triage thousands of reported phishing emails in seconds by flagging typosquatted domains and suspicious links, while the human analyst validates the findings and makes the final containment call. |

---

### 🧠 Under the Hood: How LLMs Work (and Fail)

- **Next-Token Prediction:** An LLM doesn't "understand" language or look up facts in a database. Given everything written so far, it calculates the single most probable next token (a word or word fragment), appends it, and repeats the loop *one token at a time*.
- **Why Transformers Stay Coherent:** Unlike older sequential models that read strictly left-to-right, the **Transformer architecture** processes the entire input simultaneously. That global context is why an attacker can feed in a victim's name, role, and manager and get a coherent, natural-sounding email from greeting to sign-off.
- **The Hallucination Trade-Off:** Because the model optimizes for *plausible-sounding* patterns rather than verified truth, it can invent fake URLs, nonexistent policies, or wrong technical steps with complete confidence. In security operations, fluent output never replaces verification.

---

### 🛠️ Lab Walkthrough: ELF & AIDE

#### 1. Testing Text Generation with ELF (`Everyday Language Friend`)
- Ran test prompts in **ELF** (drafting an out-of-office message and querying how next-token prediction operates) to observe how transformer models mimic professional tone from training patterns.
- Confirmed the two core mechanics: the model predicts the **next token** at every step, and confident fabrications are classified as **hallucinations**.

#### 2. Phishing Triage with AIDE (`AI Investigation and Detection Engine`)
- Primed **AIDE** to act as an email analyst, then pasted the suspicious Wareville holiday lure (`townhall@warevile.thm`).
- **Indicators of Compromise (IoCs) Flagged:**
  - **Typosquatting:** The sender domain `warevile.thm` drops an `l` from the legitimate `wareville.thm` domain to spoof internal HR.
  - **External Phishing Link:** The call-to-action points to an unverified domain (`https://tbfc-holiday-2026.thm/confirm`).
  - **Social Engineering Pressure:** Combines a high-value reward ("fully paid December off") with a Friday deadline to bypass critical thinking.

#### 3. Progressive Threat Research: Securing Wareville Harbour
Instead of asking one vague question, I used **multi-stage prompting** to map and harden the harbor's attack surface:
1. **Asset Discovery:** Mapped the harbor's three core components—the booking website, cargo tracking system, and **lighthouse sensor**.
2. **Risk Prioritization:** Identified the **lighthouse sensor** as the highest-impact target for physical/maritime disruption.
3. **Targeted Hardening:** Supplied the specific hardware context (**model `DHT-058M`** and **`PQ-08` programmer console**) so AIDE could output exact remediation steps to lock down the sensor.

---

### 🎯 Key Defensive Takeaways

- **Start broad, then drill down:** Multi-stage prompting builds context layer by layer, making it much easier to catch hallucinations before acting on bad advice.
- **Human-in-the-loop is mandatory:** Use LLMs to accelerate log summarization, phishing triage, and initial research—never hand over unverified execution or final security decisions.
