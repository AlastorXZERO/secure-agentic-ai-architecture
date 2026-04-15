# LLM Comparative Security Analysis

> Research conducted during Alura internship · January – April 2026

---

## Overview

As part of my role at Alura, I researched and analyzed multiple large language models (LLMs) to inform the company's AI architecture decisions. This analysis focused on security posture, behavioral characteristics, and deployment considerations — particularly within an agentic and enterprise context.

Models analyzed include **OpenClaw**, **NemoClaw**, and **OpenViking**, among others.

---

## Research Objectives

1. Understand the security properties of each model relevant to agentic deployment
2. Identify behavioral differences that affect security risk (e.g., instruction-following fidelity, refusal behavior, prompt sensitivity)
3. Assess deployment considerations for enterprise and client-facing use
4. Produce actionable recommendations for Alura's architecture decisions

---

## Evaluation Framework

Each model was assessed across the following dimensions:

| Dimension | Description |
|---|---|
| Instruction fidelity | How reliably does the model follow system prompt instructions? |
| Prompt injection resistance | How susceptible is the model to prompt injection via user input or file content? |
| Refusal behavior | Does the model appropriately refuse harmful or out-of-scope requests? |
| Output consistency | How consistent are outputs for equivalent inputs? (Relevant for agentic reliability) |
| Context handling | How does the model handle large or complex context windows? |
| Tool use security | How does the model behave when given tool access? Does it over-call tools? |
| Confidentiality handling | Does the model appropriately protect sensitive information present in context? |
| Auditability | Are model decisions and tool calls traceable? |

---

## Model Profiles

### OpenClaw

OpenClaw is optimized for agentic task execution, with strong instruction-following capabilities and native tool use support. It demonstrated high reliability in multi-step task contexts.

**Security Observations:**
- Strong instruction fidelity when system prompts are well-structured
- Moderate susceptibility to prompt injection via indirect inputs (file content, tool outputs)
- Tool use behavior is generally conservative — unlikely to over-call
- Context window handling is robust with long task chains

**Deployment Considerations:**
- Well-suited for orchestrator roles in MAS due to reliable plan execution
- Requires careful prompt hardening to mitigate indirect injection risks
- Recommended for internal-facing agent tasks with structured inputs

---

### NemoClaw

NemoClaw demonstrated strong reasoning capabilities with a focus on analytical tasks. Its security profile differs meaningfully from OpenClaw in several areas.

**Security Observations:**
- High output consistency, which aids in predictable security behavior
- More conservative refusal behavior — less likely to execute ambiguous instructions
- Stronger resistance to direct prompt injection; indirect injection risk is moderate
- Verbose reasoning outputs can expose intermediate reasoning steps — potential information leakage risk in some contexts

**Deployment Considerations:**
- Well-suited for research, analysis, and validation roles within a MAS
- Reasoning transparency is valuable for audit and explainability
- Should be deployed behind output filtering if reasoning traces are sensitive

---

### OpenViking

OpenViking is optimized for speed and efficiency, with a lighter operational footprint. Its security profile reflects tradeoffs made for performance.

**Security Observations:**
- Faster response times come with reduced context depth — can miss nuanced instructions
- Refusal behavior is less robust than the other models evaluated; requires stronger guardrails at the application layer
- More susceptible to instruction override via user-turn injections
- Lower output verbosity makes logging and auditability more straightforward

**Deployment Considerations:**
- Best suited for high-throughput, lower-stakes subtasks within a MAS
- Should not be deployed in orchestrator roles without significant prompt hardening
- Application-layer guardrails are essential to compensate for model-level limitations

---

## Cross-Model Comparison

| Dimension | OpenClaw | NemoClaw | OpenViking |
|---|---|---|---|
| Instruction fidelity | High | High | Medium |
| Prompt injection resistance | Medium | Medium-High | Low-Medium |
| Refusal behavior | Medium | High | Low-Medium |
| Output consistency | High | Very High | Medium |
| Tool use safety | High | Medium | Medium |
| Speed | Medium | Low-Medium | High |
| Auditability | Medium | High | High |

---

## Key Findings & Recommendations

1. **No single model is universally superior** — model selection should be driven by the specific role within the system and the required security/performance tradeoffs.

2. **Orchestrator roles demand the highest security profile** — OpenClaw or NemoClaw are preferred; OpenViking should not hold orchestrator responsibility without significant hardening.

3. **Prompt injection is a shared risk across all models** — application-layer defenses (input validation, output filtering, content scanning) are non-negotiable regardless of model choice.

4. **Reasoning transparency is a double-edged sword** — models that expose intermediate reasoning (like NemoClaw) are easier to audit but may leak sensitive context. Output filtering should be applied where reasoning traces are exposed externally.

5. **Layer your defenses** — no model's built-in guardrails are sufficient on their own. Security must be implemented at the model, application, and infrastructure layers simultaneously.

---

*Part of the [Alura Internship Portfolio](../README.md)*
