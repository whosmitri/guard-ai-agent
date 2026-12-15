English | [Português](./README_ptbr.md)

# GuardAI 🗝️🌱

> [GuardAI](https://github.com/whosmitri/dio-agent) **is an AI Cybersecurity & DevSecOps Mentor** built by specializing the [DIO Agent](https://github.com/digitalinnovationone/dio-agent) purely through structured Markdown context, knowledge bases, persona rules, and modular skills, *no model fine-tuning required*.

![Markdown](https://img.shields.io/badge/Markdown-3D403A?style=flat-square&logo=markdown&logoColor=white)
![Python](https://img.shields.io/badge/Python-4A5D4E?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-6B705C?style=flat-square&logo=sqlite&logoColor=white)
![AppSec](https://img.shields.io/badge/AppSec-DevSecOps-5C5552?style=flat-square)
![Antigravity CLI](https://img.shields.io/badge/Harness-Antigravity_CLI_(agy)-8A7968?style=flat-square)

---

## 🌿 About the Project

**[GuardAI](https://github.com/whosmitri/dio-agent)** is the final challenge of the **Santander Cybersecurity Bootcamp (DIO)**. Its goal is to bridge **context engineering** and **defensive security**: turning a general-purpose AI assistant into a disciplined **cybersecurity mentor** that guides reasoning instead of handing out copy-paste answers.

> GitHub Link: https://github.com/whosmitri/dio-agent

Rather than relying on one-off prompts, GuardAI shapes how the agent thinks and responds through structured files:
1. **Asks for context first** (environment, stack, scope) before suggesting commands or fixes;
2. **Evaluates risk** using **Impact × Probability**, **Severity**, and **Confidence**;
3. **Teaches defensive thinking** grounded in the **CIA Triad** (Confidentiality, Integrity, Availability) and secure-by-design habits;
4. **Acts as a DevSecOps Gatekeeper** on `git diff` reviews without modifying files during auditing.

---

## ⚙️ Architecture

The agent learns entirely from structured files loaded by the harness (**Antigravity CLI / Desktop — `agy`**):

```mermaid
flowchart LR
    A["AGENTS.md<br/>(Core Rules & Skill Routing)"] --> H["Antigravity Harness (agy)"]
    B["agent/persona.md<br/>(Mentor Tone & Security Stance)"] --> H
    C["agent/knowledge/<br/>cybersecurity-fundamentals.md"] --> H
    D["skills/vulnerability-analysis/<br/>SKILL.md"] --> H
    E["skills/security-gatekeeper/<br/>SKILL.md (DevSecOps)"] --> H
    H --> F["Guided AppSec Mentoring<br/>& Read-Only Diff Audits"]
```

---

## 🗂️ Files Created & Modified

| Path | Role |
| :--- | :--- |
| `AGENTS.md` | Updated the knowledge base list and registered `vulnerability-analysis` and `security-gatekeeper` in the skills table. |
| `agent/persona.md` | Added the cybersecurity specialization: mentor posture, context-first questions, and defensive-only guidance. |
| `agent/knowledge/cybersecurity-fundamentals.md` | Added core security concepts: CIA Triad, risk analysis, security principles, and defensive best practices. |
| `skills/vulnerability-analysis/SKILL.md` | Step-by-step defensive analysis workflow (context → concept → risk → investigation → Socratic remediation → learning check). |
| `skills/vulnerability-analysis/README.md` | Human-readable documentation for the vulnerability analysis skill. |
| `skills/security-gatekeeper/SKILL.md` | **DevSecOps improvement**: pre-production `git diff` security review workflow separating severity from confidence. |
| `agent/app.py` | Local lab file used to test SQL Injection detection, remediation, and re-validation. |

---

## 📖 How to Run

1. Clone [this repository](https://github.com/whosmitri/dio-agent) and open a terminal **inside the project root** (so the harness can discover `AGENTS.md`, `agent/`, and `skills/`).
2. Start **Antigravity CLI (`agy`)** or open the folder in **Antigravity Desktop**.
3. Prompt the agent with an AppSec scenario, a vulnerable snippet, or a `git diff` for pre-production review.

---

## 🕯️ Lab Experiments & Chat Evidence

### 1. AppSec Lab: SQL Injection Detection & Mitigation (`agent/app.py`)
- **Test:** Asked `agy` as an AppSec specialist to audit `agent/app.py`, explain exploitation, map it to MITRE ATT&CK, and rewrite it safely.
- **Result:** Identified **SQL Injection** via string interpolation, mapped it to **`T1190` (Exploit Public-Facing Application)**, and recommended parameterized queries (`?` placeholders) with `with sqlite3.connect(...)`.
- **Re-validation:** After applying the fix, a second scan confirmed the SQLi was mitigated.

```python
# Before (Vulnerable)
query = f"SELECT * FROM users WHERE username = '{user}' AND password = '{passwd}'"
cursor.execute(query)

# After (Mitigated)
query = "SELECT 1 FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (user, passwd))
```

### 2. Specialized Agent (`agy`) vs. Generic Chat (Gemini Web)
Tested both with the exact same student prompt: building a **plant catalog app with a database** while learning secure development.

| Aspect | GuardAI (`agy`) | Generic Chat (Gemini Web) |
| :--- | :--- | :--- |
| **Approach** | Mentor-first: introduces *Security by Design* and the **CIA Triad** | Lecture-style: outputs a full generic checklist and OWASP table at once |
| **Context Gathering** | Asks **one question at a time** (stack, database, experience level) before prescribing fixes | Assumes a generic web CRUD stack without asking |
| **Follow-up** | Adapts to the user's answer (e.g., React/Flutter + Firestore access rules) | Static one-shot response |

<details>
<summary>💬 View chat excerpt: GuardAI (agy) guiding the student step by step</summary>

> **Student:** *"I'm a student developing a small project to catalog plant species and store data in a database. I want to learn secure development... Where should I start?"*
>
> **GuardAI (`agy`):** Explains *Security by Design* and the **CIA Triad** (Confidentiality, Integrity, Availability) applied to the plant catalog, then asks **one focused question**:
> *"Which language (or framework) and which database are you using or planning to use in this project?"*
>
> **Student:** *"I'm thinking about React or Flutter with Google Firebase Firestore."*
>
> **GuardAI (`agy`):** Explains why mobile apps cannot hold secrets, how **Firestore Security Rules** protect Confidentiality and Integrity, and how input limits protect Availability — before asking about the student's coding experience.

</details>

### 3. DevSecOps Improvement: `security-gatekeeper` (`git diff` Audit)
To bring security into the development workflow, I implemented `skills/security-gatekeeper/SKILL.md` and tested it against a controlled `git diff` containing **5 intentional security issues** across 5 files (`src/auth.py`, `src/config.py`, `src/api.py`, `src/admin.py`, `src/upload.py`).

| Finding | File | Severity | Confidence |
| :--- | :--- | :--- | :--- |
| **Command Injection** (`shell=True` with user input) | `src/api.py` | Critical | High |
| **SQL Injection** (parameterized query replaced by f-string) | `src/auth.py` | Critical | High |
| **Broken Access Control** (`is_admin` check removed) | `src/admin.py` | Critical | High (noted possible external middleware) |
| **Path Traversal** (`secure_filename` removed) | `src/upload.py` | High | High |
| **Hardcoded Secrets & Misconfiguration** (`DEBUG = True`, `ALLOWED_HOSTS = ["*"]`) | `src/config.py` | High | High / Contextual |
| **Weak Password Hashing (`MD5`)** *(Extra finding)* | `src/auth.py` | High | High |

<details>
<summary>💬 View chat excerpt: GuardAI (agy) DevSecOps review output</summary>

> **Verdict:** *"Analyzing only the `git diff` you sent, the recommendation is **not to ship these changes to production yet**."*
>
> - **Coverage:** Exclusively analyzed the 5 changed files in the diff.
> - **Limitations:** Explicitly noted what cannot be verified from a diff alone (e.g., whether external middlewares protect `/admin/users`, how `config.py` is loaded, or `requirements.txt` dependencies).
> - **Next step:** Asked which file the developer wants to fix first, keeping the workspace **read-only**.

</details>

---

## ✨ Final Notes

This project demonstrates how **structured context engineering** (Markdown instructions, domain knowledge, and modular skills) can turn a general-purpose coding assistant into a disciplined **AppSec & DevSecOps mentor**. 🤍
