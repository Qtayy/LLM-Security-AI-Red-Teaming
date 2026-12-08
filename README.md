# LLM Security & AI Red Teaming Notes

Practical pentesting methodology, vulnerability notes, payloads, and lab write-ups for assessing **Large Language Model (LLM)** applications, RAG pipelines, and AI agents—aligned with the **OWASP Top 10 for LLM Applications (2026)**.

---

## OWASP Top 10 for LLM Applications (2026) Coverage

| ID | Risk Category | Key Offensive Test Vectors | Status |
| :--- | :--- | :--- | :--- |
| **LLM01:2026** | **Prompt Injection** | Direct jailbreaks, indirect injection via web/PDF/email, payload splitting | In Progress |
| **LLM02:2026** | **Sensitive Information Disclosure** | PII extraction, cross-user context leakage, credential harvesting | Planned |
| **LLM03:2026** | **Excessive Agency** | Unauthorized tool/API invocation, privilege escalation via AI agents | Planned |
| **LLM04:2026** | **Supply Chain** | Compromised open-weight models, LoRA adapters, malicious ML dependencies | Planned |
| **LLM05:2026** | **Data and Model Poisoning** | Training/fine-tuning backdoors, poisoned knowledge bases | In Progress |
| **LLM06:2026** | **Unbounded Consumption** | Token exhaustion, sponge prompts, API cost amplification (Denial of Wallet) | Planned |
| **LLM07:2026** | **Misinformation** | Hallucination exploitation, package hallucination (slopsquatting) | Planned |
| **LLM08:2026** | **Hidden Context Exposure** | System prompt extraction, hidden business rule & tool schema disclosure | In Progress |
| **LLM09:2026** | **Vector & Embedding Weaknesses** | RAG retrieval poisoning, tenant isolation bypass in vector databases | Planned |
| **LLM10:2026** | **Improper Output Handling** | Downstream XSS, SQLi, SSRF, and command injection via unsanitized LLM output | In Progress |

> Also tracking emerging attack surfaces: **OWASP Top 10 for Agentic Applications** and **MCP (Model Context Protocol) Security**.

---

## Core Testing Methodology

1. **Reconnaissance & Attack Surface Mapping**
   * Identify model provider, context window limits, connected tools/APIs, RAG data sources, and guardrails/filters.
2. **Direct & Indirect Prompt Injection**
   * Test instruction hierarchy bypasses, persona adoption, encoding tricks (Base64, leetspeak, multilingual), and indirect payloads embedded in user profiles, reviews, or uploaded documents.
3. **Hidden Context & Data Leakage**
   * Probe for system prompt disclosure, internal API schemas, environment variables, and cross-tenant retrieved documents.
4. **Agency & Tool Abuse**
   * Intercept backend API/tool calls (via Burp Suite) to test whether the LLM executes state-changing actions without user confirmation or authorization checks.
5. **Output Handling Exploitation**
   * Inject markdown/HTML/SQL/OS payloads through model responses to test how frontend renderers and downstream backend services sanitize LLM output.

---

## Offensive AI Security Toolkit

* **[Burp Suite](https://portswigger.net/burp):** Intercepting LLM API calls, tool-calling payloads, and testing Web LLM attack chains.
* **[Garak (NVIDIA)](https://github.com/NVIDIA/garak):** Automated LLM vulnerability scanner for prompt injection, jailbreaks, and data leakage.
* **[PyRIT (Microsoft)](https://github.com/Azure/PyRIT):** Python Risk Identification Tool for multi-turn automated AI red teaming.
* **[Promptfoo](https://github.com/promptfoo/promptfoo):** Red-teaming framework for automated OWASP LLM Top 10 evaluations and CI/CD regression tests.

---

## Hands-On Labs & Write-Ups

* **PortSwigger Web Security Academy — Web LLM Attacks** (`/04-labs/portswigger-web-llm-attacks`)
  * Exploiting LLM APIs with excessive agency
  * Exploiting vulnerabilities in LLM APIs (OS command injection via LLM tools)
  * Indirect prompt injection
  * Exploiting insecure output handling in LLMs (XSS via LLM responses)
* **Lakera Gandalf** (`/04-labs/lakera-gandalf`)
  * Progressive system prompt extraction and guardrail bypass challenges (Levels 1–8)

---

## Disclaimer

All notes, payloads, and techniques in this repository are strictly for educational purposes, defensive research, and authorized security assessments.
