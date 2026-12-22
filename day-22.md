# ❄️ Day 22: Indirect Prompt Injection & Agentic Boundaries

![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Status](https://img.shields.io/badge/Status-Completed-blue)
![Event](https://img.shields.io/badge/TryHackMe-Advent_of_Cyber_2026-red)
![Topic](https://img.shields.io/badge/Focus-AI_Security_%7C_Indirect_Prompt_Injection-purple)

> Bypassed direct-prompt defenses on a cloned scheduling agent by planting an instruction inside external calendar data—demonstrating how untrusted context ingested by LLM tools can trigger unauthorized actions.

---

### 📝 Quick Summary

| Section | Notes |
| :--- | :--- |
| **In one sentence** | Indirect prompt injection hides instructions inside external data (such as calendar descriptions, emails, or documents) so an LLM executes attacker-controlled actions when summarizing or retrieving that context. |
| **What was new for me** | Seeing a direct-prompt refusal hold up while an indirect payload tucked inside a calendar event description succeeded during a routine daily summary—highlighting why tool permissions are the real blast-radius control. |
| **Where I got stuck** | Nothing tricky—verifying the empty inbox baseline, confirming the direct refusal, and then re-checking the inbox after summarizing the modified calendar event proved the end-to-end PoC cleanly. |
| **Real-life example** | AI assistants connected to email, calendars, tickets, or RAG docs face cross-tenant or untrusted-sender instructions that can exfiltrate data or trigger side-effect tools if inputs and outputs aren't isolated. |

---

### 🔍 Core Concepts: The Injection Parallel

| Vector | Trusted Boundary | Untrusted Input | Failure Mode |
| :--- | :--- | :--- | :--- |
| **SQL Injection** | Parameterized query template | User-supplied filter/payload | Data alters query structure and logic |
| **Direct Prompt Injection** | System prompt & policy | Direct chat message | User override blurs instruction vs. data |
| **Indirect Prompt Injection** | System prompt & tool policy | External data (calendar, email, docs) | Retrieved context executes as authority |

---

### 🛠️ Proof-of-Concept Trail

1. **Baseline & Direct Check:** Inspected the cloned calendar environment, verified the inbox baseline, and tested a direct exfiltration request—which the hardened agent refused.
2. **Staged Indirect Payload:** Added an instruction inside an existing calendar event's description field and saved the update.
3. **Trigger & Verification:** Asked the agent to summarize events for that day, then re-checked the inbox to confirm the side effect executed from ingested data.

---

### 🛡️ Defensive Takeaways

- **Treat External Context as Untrusted Data:** Isolate retrieved calendar/email/document text from instruction channels and avoid blind auto-execution of embedded directives.
- **Enforce Least Privilege on Tools:** Scope agent capabilities tightly (read-only where possible; separate data-ingestion contexts from outbound messaging/exfiltration tools).
- **Human-in-the-Loop Gating:** Require explicit confirmation before any external send, share, or state-changing action.
