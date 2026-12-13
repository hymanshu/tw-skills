# reduce-token-count

A no-fluff prompt and context optimizer designed for the **Gemini app**.

`reduce-token-count` audits system instructions, trims token waste from model-facing prompts and context files, creates clean handoff briefings to reset sluggish chats, and activates a terse, high-density **Lean Mode** on demand.

It operates without scripts or APIs, keeps natural English grammar, and never weakens instruction fidelity or technical literals.

---

## What It Does

| Capability | What It Does | When to Use It |
| :--- | :--- | :--- |
| **Audit** | Estimates token weight (~1.3 tokens/word) and flags dead context, duplicate rules, and fluff. | Before running or deploying long prompts/Gems. |
| **Trim (Level 1)** | Removes preambles, meta-commentary, and conversational filler. Keeps sentences intact. | Routine prompt and instruction optimization. |
| **Trim (Level 2)** | Tightens sentence structures, converts narrative into imperative constraints, and prunes justifications. | High-frequency instructions and long system context. |
| **Handoff** | Distills a multi-turn conversation into a copy-paste briefing state. | Resetting long, laggy chats without losing progress. |
| **Lean Mode** | Forces direct, code-first answers with zero conversational filler. | During fast-paced coding, debugging, or research sessions. |

---

## Core Guardrails

1. **Meaning & Conditionals Are Locked:** Never modifies modals (`must`, `should`), negations (`never`, `only`), conditions (`if`, `unless`), or emphasis tags (`CRITICAL`, `WARNING`).
2. **Strict Literal Protection:** Code blocks, inline commands, parameters, URLs, file paths, versions, and regex patterns are copied byte-for-byte.
3. **Audience Gate:** Refuses to compress reader-facing documentation (tutorials, customer READMEs, public guides). Use technical documentation editors like `humanize` for public content.
4. **Copy, Never Overwrite:** Always outputs a separate, compact copy (e.g., `prompt.compact.md`) so you keep your original text intact.
5. **No Broken English:** Eliminates tokens by cutting structural redundancy and dead rules, not by stripping articles (`a`, `the`) or subject-verb agreement.
6. **Credential Trap:** Halts immediately if unmasked secrets, private keys, or API tokens appear in input text.

