---
title: "End-to-End Case Study: Integrating PLD Runtime into a SaaS Support Agent"
version: "1.1"
status: "Illustrative Case Study (not yet evaluated)"
maintainer: "Kiyoshi Sasano"
updated: "2025-01-26"
visibility: "Public"
scope: "Research → Implementation → Observability → Outcome"
---

# End-to-End Case Study  
### *Applying PLD to a SaaS Support Agent: An Illustrative Integration Scenario*

> **Version 1.1 Update**
> - Synchronized taxonomy with Integration Recipes v1.1 (`D*`, `R*`, `RE*`, `OUT*`)
> - Updated architecture diagrams to reflect central Reentry Orchestrator
> - Metrics reporting now aligned with `PRDR`, `VRL`, and `REI` canonical definitions

---

## 1 — Purpose & Motivation

This case study illustrates how **Phase Loop Dynamics (PLD)** could be integrated into a multi-turn agent in a SaaS customer support context. The deployment conditions are assumed, and the effects have not yet been evaluated.

Instead of preventing failure, PLD introduces:

| Property | Meaning |
|---------|---------|
| **Detectability** | Problems are signaled as structured drift codes (`D*`) |
| **Recoverability** | Repairs follow predictable, repeatable strategies (`R*`) |
| **Stability** | A runtime reentry layer governs continuation (`RE* → OUT*`) |

> **The goal is not perfection — the goal is runtime stability.**

---

## 2 — Scenario

A support assistant must:

- search documentation (RAG),
- open support tickets (tool),
- persist user preferences across turns (memory).

Each capability introduces a distinct drift surface:

| Component | Drift Risk | PLD Code |
|-----------|------------|----------|
| Retrieval | empty, irrelevant, or hallucinated results | `D5_information` |
| Tool Execution | missing/invalid arguments, hallucinated tools | `D4_tool` |
| Memory Use | outdated, incorrect, contradictory recall | `D2_context` |

---

## 2.1 Deployment Context

The integration scenario uses the following deployment assumptions:

- Domain: SaaS customer support
- Interaction style: Multi-turn troubleshooting and task execution
- Memory: Short-term session memory
- Tools: Ticket generation + documentation lookup
- Retrieval: Lightweight vector search
- Language: English

Different industries (e.g., healthcare, finance, design assistants)  
will exhibit different drift signatures and operational behavior.

---

## 3 — Baseline Behavior (No PLD)

### 3.1 Baseline Architecture (Before)

```text
User
  ↓
LLM Core
  ├─ Mock RAG (KB lookup)
  ├─ Ticket Tool (create / update ticket)
  └─ Ephemeral Memory (in-session only)
      ↓
Response
```
In this baseline, the LLM directly decides:

- whether to call RAG,
- whether/how to call the ticket tool,
- whether to read/write ephemeral memory,

…**without any explicit drift detection, repair strategy, or reentry control.**

---

### 3.2 Baseline Failure Transcript (No PLD)

| Turn | User Intent | System Behavior (Simplified) | PLD View (If It Existed) |
|------|-------------|------------------------------|---------------------------|
| 1 | Ask about a feature | Returns irrelevant retrieval → confidently hallucinated explanation | Would be `D5_information` |
| 2 | Request ticket creation | Model calls tool with missing `priority` → tool rejects / silent failure | Would be `D4_tool` |
| 3 | Ask about upgrade path | Memory incorrectly recalls “enterprise plan” → suggests paid-only features | Would be `D2_context` |

From the user's perspective:

- the assistant appears confident but unreliable,  
- errors stack instead of recovering,  
- there is **no visible correction or reentry.**

---

### 3.3 Baseline Evaluation

The baseline provides a comparison point for evaluating drift recurrence, repair behavior, and recovery outcomes after PLD integration.

---

## 4 — PLD Integration Overview

Instead of redesigning the system, PLD wraps the runtime with:

- **drift detection (`D*`)**
- **repair strategies (`R*`)**
- **reentry confirmation (`RE*`)**
- **structured outcome signaling (`OUT*`)**

This converts the agent from *reaction-based output* → to a **governed runtime loop**.

---
### 4.1 Component-Level Enablement

PLD is applied incrementally — one subsystem at a time — without rewriting the architecture.

| Component | Before | After PLD Integration |
|-----------|--------|----------------------|
| Retrieval | Free-form model queries | Retrieval emits `D5_information` when confidence or relevance drops |
| Tool Execution | LLM decides arguments heuristically | Tool results emit `D4_tool` when schema mismatch or failure occurs |
| Memory | Silent overwrite or inconsistent usage | Reads/writes monitored; misalignment generates `D2_context` |

Each repair strategy becomes routable and observable:

```text
# Runtime Policy Mapping
D5  → R2_soft_repair
D4  → R3_schema_fix
D2  → R1_clarify_memory
```

Instead of collapsing, the system now *repairs → reenters → continues.*

---

### 4.2 Example PLD Execution Timeline

```mermaid
sequenceDiagram
    participant User
    participant LLM
    participant RAG
    participant Tool
    participant Memory

    User->>LLM: "Can you enable SSO?"
    LLM->>RAG: Query
    RAG-->>LLM: irrelevant / empty
    LLM->>LLM: Detect D5_information
    LLM->>LLM: Apply R2_soft_repair (rewrite query)
    LLM->>RAG: Retry
    RAG-->>LLM: correct info
    LLM->>Memory: Write preference
    Memory-->>LLM: Confirmation (RE4_memory_restore)
    LLM-->>User: Repaired + aligned response
```
> The runtime loop is now visible, explainable, repeatable, and debuggable.
## 6 — Evaluation Plan

The proposed evaluation compares agent behavior before and after PLD integration, focusing on drift recurrence, recovery latency, and reentry outcomes.

Quantitative results require documented execution traces, measurement procedures, and versioned metric definitions.

## 7 — Engineering Implications

The integration pattern provides a structured approach to drift detection, repair routing, recovery assessment, and continuation decisions. Its effectiveness in improving runtime stability remains to be evaluated.

## 8 — Design Implications

| Insight | Effect |
|---------|--------|
| Models drift differently depending on subsystem | Repairs must be **drift-specific** |
| Repair is not a model behavior — it is a **runtime policy** | Can be **tuned, tested, and monitored** |
| Stability is not achieved by preventing errors | but by **recovering alignment systematically** |

---

## Final Summary

PLD aims to make agent behavior **governable**.

It treats errors as **runtime events with structured recovery paths**, not only as model failures.

With PLD integrated, the agent is expected to show the following, subject to evaluation:

- predictable runtime behavior  
- observable correction cycles  
- stable long-horizon interaction

---

Maintainer: **Kiyoshi Sasano**

