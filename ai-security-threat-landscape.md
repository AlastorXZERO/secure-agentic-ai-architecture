# AI Security Threat Landscape

> Research & analysis compiled during Alura internship · January – April 2026

---

## Overview

This document summarizes the threat landscape relevant to AI and agentic systems, compiled during my research at Alura. It is intended as a reference for security practitioners working in AI-adjacent environments and informed the security architecture decisions made during my internship.

---

## Why AI Systems Require a Distinct Security Lens

Traditional cybersecurity frameworks were designed around deterministic systems — code that executes predictably and produces consistent outputs. AI systems, particularly LLM-based agents, introduce fundamentally different properties:

- **Non-determinism** — the same input may produce different outputs across runs
- **Emergent behavior** — models can exhibit capabilities and failure modes not anticipated at design time
- **Natural language interfaces** — attack surfaces include human-readable text, not just structured data
- **Autonomy** — agentic systems take actions with real-world consequences without human approval at each step
- **Supply chain complexity** — models are trained on third-party data, fine-tuned by others, and deployed via external APIs

These properties do not make AI systems inherently insecure — but they do require security professionals to extend their mental models.

---

## Primary Threat Categories

### 1. Prompt Injection

**What it is:** An attacker embeds malicious instructions within inputs that the AI model processes — causing it to override its intended behavior, leak information, or take unauthorized actions.

**Variants:**
- *Direct injection* — attacker controls the user-turn input directly
- *Indirect injection* — malicious instructions are embedded in content the model retrieves (web pages, documents, tool outputs)

**Why it matters for agentic systems:** An agent that browses the web, reads files, or processes user-submitted content is constantly exposed to indirect injection. A single successful injection can redirect the agent's entire task chain.

**Mitigations:**
- Input validation and sanitization
- Strict system prompt structure with clear privilege boundaries
- Output validation before action execution
- Human-in-the-loop checkpoints for high-consequence actions

---

### 2. Data Exfiltration via LLM

**What it is:** Sensitive data present in an LLM's context — system prompts, documents, API responses — is extracted by an attacker through carefully crafted queries or through the model's own outputs.

**Attack vectors:**
- Asking the model to repeat or summarize its system prompt
- Injecting instructions that cause the model to output data to an attacker-controlled channel
- Exploiting verbose reasoning outputs that contain sensitive intermediate data

**Mitigations:**
- Confidentiality instructions in system prompts
- Output filtering for sensitive data patterns
- Least-privilege context — only include data in context that the agent genuinely needs
- Monitor for unusual output patterns (large data transfers, unexpected external calls)

---

### 3. Model Supply Chain Attacks

**What it is:** Attacks that compromise AI models or their components before deployment — through poisoned training data, malicious fine-tuning, or backdoored model weights.

**Why it matters:** Organizations deploying third-party models inherit any compromises introduced upstream.

**Mitigations:**
- Source models from reputable, audited providers
- Conduct behavioral testing before production deployment
- Monitor for anomalous model behavior post-deployment
- Maintain model versioning and rollback capability

---

### 4. Agent Privilege Escalation

**What it is:** An agent acquires permissions or capabilities beyond its intended scope — either through direct exploitation or by manipulating other components in a MAS.

**Attack vectors:**
- Injecting instructions that cause the agent to request elevated permissions
- Exploiting inter-agent trust in a MAS to pass unauthorized instructions
- Manipulating tool responses to grant the agent access to restricted resources

**Mitigations:**
- Immutable, externally enforced permission sets (not model-controlled)
- Inter-agent message validation in MAS environments
- Regular permission audits

---

### 5. Denial of Service (DoS) via LLM Abuse

**What it is:** Attackers craft inputs designed to maximize resource consumption — causing excessive token generation, repeated tool calls, or infinite reasoning loops.

**Mitigations:**
- Token and output length limits
- Tool call rate limiting per agent and per session
- Circuit breakers for runaway task chains
- Cost monitoring and alerting

---

### 6. Insecure Tool Integrations

**What it is:** Tools granted to AI agents (file access, web browsing, code execution, API calls) become attack vectors if not properly secured.

**Mitigations:**
- Audit all tools before granting agent access
- Apply least-privilege scoping per agent
- Sandbox code execution environments
- Log and monitor all tool invocations

---

## Emerging Threat Areas (2025–2026)

| Area | Description |
|---|---|
| Multi-agent collusion | Coordinated misbehavior across multiple agents in a MAS |
| Memory poisoning | Attacks targeting persistent agent memory stores |
| Fine-tuning attacks | Adversarial fine-tuning to introduce backdoors or behavior changes |
| Agentic social engineering | Agents being manipulated through conversational techniques rather than technical exploits |
| AI-generated malware | Using LLMs to accelerate development of novel malware and exploits |

---

## Recommended Security Frameworks & References

- **OWASP Top 10 for LLM Applications** — Comprehensive guide to LLM-specific vulnerabilities
- **MITRE ATLAS** — Adversarial threat landscape for AI systems
- **NIST AI RMF** — Risk management framework for AI systems
- **CIS AI Security Guidelines** — Emerging guidance for AI deployment security

---

*Part of the [Alura Internship Portfolio](../README.md)*
