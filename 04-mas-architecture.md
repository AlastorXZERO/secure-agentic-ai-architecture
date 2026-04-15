# Project 04 — Multi-Agent System (MAS) Architecture & Security

## Overview

A **Multi-Agent System (MAS)** is an environment in which multiple AI agents operate — potentially in parallel, in sequence, or in a hierarchical structure — to accomplish complex tasks that exceed the capability of any single agent. At Alura, I contributed to the finalization of the company's MAS and was responsible for ensuring the architecture was designed and implemented securely.

---

## MAS vs. SAS: Key Distinctions

| Dimension | Single-Agent System (SAS) | Multi-Agent System (MAS) |
|---|---|---|
| Architecture | One model, one context | Multiple models, distributed contexts |
| Communication | Model ↔ Tools | Agent ↔ Agent + Agent ↔ Tools |
| Trust Model | Single trust boundary | Multiple inter-agent trust relationships |
| Failure Modes | Isolated | Cascading — one agent's failure can affect others |
| Attack Surface | Single model surface | Multiplied; inter-agent channels add new vectors |
| Coordination | N/A | Requires orchestration logic (planner, router, etc.) |

---

## Architecture Overview

Alura's MAS followed a **hierarchical orchestration model**:

```
┌─────────────────────────────────────────┐
│           Orchestrator Agent            │
│  (Task planning, agent routing, control)│
└────────────────┬────────────────────────┘
                 │
     ┌───────────┼───────────┐
     ▼           ▼           ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│ Agent A │ │ Agent B │ │ Agent C │
│(Research│ │ (Code   │ │ (Data   │
│ / LLM)  │ │ Exec)   │ │ Access) │
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┴───────────┘
                 │
         Shared Tool Layer
    (Filesystem, APIs, External Services)
```

---

## Security Responsibilities

### Inter-Agent Trust Boundaries
Defined explicit trust boundaries between agents. Agents cannot implicitly trust instructions from other agents — all inter-agent communications are validated against expected message schemas and authorization rules.

### Orchestrator Security
The orchestrator agent is the highest-privilege component in the system and therefore the highest-value target. Applied strict input validation, rate limiting on task injection, and anomaly detection on orchestrator behavior.

### Privilege Isolation
Each agent operates with the minimum permissions required for its role. Agent A cannot access the tools or data sources of Agent C unless explicitly granted and logged.

### Cascading Failure Prevention
Designed circuit-breaker patterns to prevent a compromised or misbehaving agent from propagating failures or malicious instructions across the system.

### Audit Trail Across Agents
Extended the log wrapper architecture (see [Project 03](./03-log-wrappers.md)) to capture inter-agent communications and orchestration decisions, enabling full reconstruction of any task execution chain.

---

## Key Threat Vectors in MAS

| Threat | Description | Mitigation |
|---|---|---|
| Agent impersonation | Malicious input mimics a trusted agent's message format | Message schema validation + agent identity tokens |
| Prompt injection via agent output | One agent's output becomes a malicious prompt for another | Output sanitization between agent hops |
| Privilege escalation via orchestrator | Attacker hijacks orchestrator to grant elevated permissions | Orchestrator input hardening + immutable permission sets |
| Cascading hallucination | One agent's incorrect output propagates and compounds | Cross-agent output validation + human-in-the-loop checkpoints |
| Shared tool abuse | One agent misuses a shared tool affecting all agents | Per-agent tool scoping + rate limiting |

---

## Outcomes

- Successfully contributed to the finalization and secure deployment of Alura's MAS
- Established a reusable inter-agent security framework
- Documented threat model and mitigations for future MAS development
- Architecture decisions informed overseas client security reviews

---

## Key Takeaways

In a MAS, security is not just about protecting the system from the outside — it's about protecting agents from each other. The trust model between agents is as important as the perimeter. A single compromised or misbehaving agent should never be able to take down or subvert the whole system.

---

*Part of the [Alura Internship Portfolio](../README.md)*
