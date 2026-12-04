# Phase Loop Dynamics™ (PLD)

[![License: Apache-2.0 | CC-BY-4.0](https://img.shields.io/badge/license-Apache%202.0%20%7C%20CC--BY--4.0-blue)](LICENSE)
[![SPDX-License](https://img.shields.io/badge/SPDX-Apache--2.0_AND_CC--BY--4.0-blue)](LICENSE)
![Status: Active](https://img.shields.io/badge/status-active-brightgreen)

*A Runtime Phase Model for Stable LLM Agent Execution*  
(Across Short and Multi-Turn Interactions)

---

## What is PLD

**Phase Loop Dynamics (PLD)** is a research framework for runtime stability in multi-turn LLM agent systems.

It defines a phase model, event specifications, and metrics for analyzing drift, repair, recovery, and continuation. The long-term goal is to develop supervisory control mechanisms that use recovery evidence to guide execution decisions.

> **Single responses measure quality.  
> PLD measures stability across turns.**

This repository contains **specifications, a reference runtime, examples, and evaluation materials.**

> **Status: Exploratory / Candidate.** Specifications, taxonomy, and runtime conventions may change based on evaluation, implementation feedback, and research findings.

---

## Start Here Based on Your Role

| You Are                           | Recommended Entry Point                                                                                           |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Developer / Engineer**     | `quickstart/` → run `python -m quickstart.easy_pld_demo` for a concise usage flow |
| **Researcher / Architect**      | `docs/` (Levels 1–3) → semantics, schema, taxonomy, runtime reasoning |
| **Evaluating or Integrating**   | `examples/` and `analytics/` for patterns, metrics, and observational workflows |

---

## Scope of This Repository

### This Repository **IS:**

* **A specification:** the phase model and lifecycle of Drift → Repair → Reentry → Continue → Outcome (Levels 1–3).
* **A reference implementation:** a minimal runtime (`pld_runtime/`) for exercising the specification.
* **A research base:** metrics and evaluation materials for studying repair, recovery, and continuation.

### This Repository **IS NOT:**

* A production SDK or turnkey agent framework
* A replacement for LangChain, LangGraph, Semantic Kernel, or AgentOps

---

## Concrete Implementations

The following repositories provide working tools for failure detection, diagnosis, repair support, and execution quality assessment. These capabilities address complementary aspects of the PLD research framework:

| Repository | Implements | Description |
|---|---|---|
| [llm-failure-atlas](https://github.com/kiyoshisasano/llm-failure-atlas) | Drift Detection (Level 4) | 17 failure patterns, 34 signals, causal graph, signal-based matcher, 6 adapters (LangChain/LangSmith/CrewAI/Redis) |
| [agent-failure-debugger](https://github.com/kiyoshisasano/agent-failure-debugger) | Repair + Outcome (Level 4) | Causal diagnosis, execution quality assessment, fix generation, self-healing (LangGraph), multi-run stability analysis |
| [pytest-agent-health](https://github.com/kiyoshisasano/pytest-agent-health) | CI Integration (Level 4) | pytest plugin for catching silent agent failures, regression detection via baseline comparison |

These tools map directly to the PLD runtime loop:

| PLD Phase | Tool |
|---|---|
| Drift | Atlas matcher detects failures from agent traces (17 patterns) |
| Repair | Debugger generates fixes; `create_health_check()` enables self-healing in LangGraph |
| Reentry | Debugger supports before/after diagnostic comparison and provides a foundation for recovery assessment |
| Continue | LangGraph health checks support retry and execution decisions; recovery-based supervisory control remains a research objective |
| Outcome | Execution quality assessment, multi-run analysis, and CI regression detection |

All three tools are MIT licensed and available on PyPI:

```bash
pip install llm-failure-atlas agent-failure-debugger pytest-agent-health
```

Quick start:

```python
from agent_failure_debugger import diagnose

result = diagnose(raw_log, adapter="langchain")
print(result["summary"]["execution_quality"]["status"])  # healthy / degraded / failed
```

---

## Why PLD Exists

> In multi-turn agents, failures can emerge through changes in behavior over time, even when individual responses or actions appear reasonable.
> Understanding how these failures develop, recur, and recover is a central challenge in runtime stability.

Common patterns include:

* repeated tool calls without progress
* hallucinated or unstable context
* behavior shifts across models
* drift that temporarily recovers, then returns

PLD introduces a runtime behavioral contract:

```
Drift → Repair → Reentry → Continue → Outcome
```

This provides a structured basis for analyzing alignment across turns, evaluating repair effectiveness, and studying the persistence of recovery.

---

## The Runtime Loop

| Phase        | Purpose                    | Example Signals                     |
| ------------ | -------------------------- | ----------------------------------- |
| **Drift**    | Detect misalignment        | contradiction, tool failure         |
| **Repair**   | Soft → hard correction     | clarification, boundary restatement |
| **Reentry**  | Confirm alignment restored | checkpoint summary                  |
| **Continue** | Resume execution           | next valid step                     |
| **Outcome**  | End state                  | complete / partial / failed         |

Visual summary:

<img src="./README_model.svg" width="100%" />

---

### Runtime Modes: Observer vs. Governor

PLD describes two architectural modes:

* **Observer Mode (Async)**
    * Records PLD events for monitoring and analysis. Event processing can be performed asynchronously, depending on the integration. In the reference `SimpleObserver`, detectors run synchronously.
    * Use cases: monitoring, analytics, post-incident analysis.

* **Governor Mode (Sync) — design stage**
    * Intended to check and block high-risk actions before execution.
    * A response-policy component exists (`pld_runtime/enforcement/response_policy.py`), but it is not yet connected to a path that blocks execution.

*See [`/docs/architecture/runtime_modes.md`](/docs/architecture/runtime_modes.md)*

---

### Repair Strategies

PLD distinguishes three repair patterns:

| Strategy | Mechanism | Example Use |
| :--- | :--- | :--- |
| **Static Repair** | Rule-based / regex fix | Schema errors |
| **Guided Repair** | LLM self-correction | Context or tone drift |
| **Human-in-the-Loop** | Escalation to a person | High-stakes operations |

*See [`/docs/concepts/03_repair_strategies.md`](/docs/concepts/03_repair_strategies.md)*

---

### Minimal Example: The Repair Loop in Action

An illustrative hotel-search scenario showing how PLD represents drift detection, repair, evaluation, and continuation:

```jsonc
// 1. Agent attempts API call — "parking" is missing
{"event_type": "info", "log_class": "tool_call_attempt", "pld_event": false,
 "payload": {"args": {"amenities": ["wifi"]}}}  // parking omitted

// 2. PLD detects violation (drift)
{"event_type": "drift_detected", "phase": "drift", "pld_event": true,
 "payload": {"status": "VIOLATION", "missing_constraints": ["parking"]}}

// 3. PLD blocks continuation (paired with continue_allowed later)
{"event_type": "continue_blocked", "phase": "continue", "pld_event": true,
 "payload": {"block_reason_code": "MANDATORY_CONSTRAINT_OMISSION"}}

// 4. PLD triggers repair (soft repair pattern)
{"event_type": "repair_triggered", "phase": "repair", "pld_event": true,
 "payload": {"repair_code": "soft_repair_triggered",
             "repair_context": {"missing_constraint": "parking"}}}

// 5. Agent retries with fix
{"event_type": "info", "log_class": "tool_call_attempt", "pld_event": false,
 "payload": {"args": {"amenities": ["wifi", "parking"]}}}  // fixed

// 6. PLD evaluates and passes (reentry check)
{"event_type": "evaluation_pass", "phase": "outcome", "pld_event": true,
 "payload": {"check_kind": "drift_check", "status": "PASS"}}

// 7. PLD allows continuation (completion of repair loop)
{"event_type": "continue_allowed", "phase": "continue", "pld_event": true,
 "payload": {"approved_call_id": "call_2a3b4c5d"}}
```

The re-check in step 6 confirms that the detected violation was resolved. Whether this is sufficient evidence of recovery — for example, that other constraints still hold and the recovery persists — is an open research question.

See `examples/reference_traces`.

---

## Quickstart

> **Note on Running Scripts**
> Run scripts from the **repository root directory** (where this README is located) so that `pld_runtime` is importable.
>
> Correct: `python -m quickstart.easy_pld_demo`
> Incorrect: `cd quickstart && python easy_pld_demo.py`

```bash
python -m quickstart.easy_pld_demo      # Recommended: simplest demo using SimpleObserver
python -m quickstart.hello_pld_runtime  # Schema-compliance drift detection demo
python -m quickstart.run_minimal_engine # Multi-turn runtime loop example
```

Next steps → `quickstart/README_quickstart.md`

Minimal usage (from `quickstart/easy_pld_demo.py`):

```python
from pld_runtime.ingestion.simple_observer import SimpleObserver

observer = SimpleObserver("session-001")
observer.log_turn("user", "Hello", "Hi there")  # emits a PLD event (stdout by default)
```

<details>
<summary>Built-In Runtime Detectors (Experimental)</summary>

PLD Runtime includes **Level-5 built-in detectors**, allowing you to experience drift detection in Quickstart without writing custom detection logic.

Current experimental detectors (see `pld_runtime/detection/builtin_detectors.py`):

| Detector                   | Purpose                                                   | Typical Taxonomy Code |
| -------------------------- | --------------------------------------------------------- | --------------------- |
| `SimpleKeywordDetector`    | Detect mismatched or harmful instruction patterns in text | `D1_instruction`      |
| `SchemaComplianceDetector` | Ensure required keys exist in structured payloads         | `D2_context`          |

These detectors:

* Extend the `DriftDetector` template from `pld_runtime/detection/drift_detector.py`.
* Emit PLD-compliant `drift_detected` events with `phase = "drift"` and `D*`-family codes.
* Do **not** modify Level 1–3 semantics — they operate purely as Level-5 runtime components.

</details>

---

## Architecture: The PLD Level Model

| Level                  | Meaning                            | Folder                                    |
| ---------------------- | ---------------------------------- | ----------------------------------------- |
| **1 — Structure**      | Canonical schema (Hard Invariants) | `/docs/specifications/level_1_schema/`    |
| **2 — Semantics**      | Event meaning & matrix rules       | `/docs/specifications/level_2_semantics/` |
| **3 — Standards**      | Operational metrics & taxonomy     | `/docs/specifications/level_3_standards/` |
| **4 — Implementation** | Runtime design & Patterns          | `/docs/architecture/` & `/docs/patterns/` |
| **5 — Runtime**        | Reference Python Engine            | `/pld_runtime/`                           |

---

## Repository Guide

```
quickstart/     → start here (code, demos, and built-in drift detectors)
pld_runtime/    → runtime reference implementation
docs/           → specifications (L1-3) & architecture (L4-5)
docs/labs/      → non-normative experiments
analytics/      → evaluation datasets & reports
examples/       → reference traces, dashboard, LangGraph integration example
governance/     → early drafts for future collaboration and PoC planning (not in active use)
pitch/          → early drafts of explanatory materials (not in active use)
```

Full structure → `SUMMARY.md`

---

## Observability

PLD defines metrics for repair and recovery:

* **PRDR — Post-Repair Drift Recurrence**
* **VRL — Recovery Latency**
* **FR — Failover Recurrence Index**

Metrics cookbook → `docs/metrics/pld_operational_metrics_cookbook.md`  
Dashboard concept (mockup) → `docs/metrics/visuals/dashboard_mockup.svg`

#### Text-based Metrics Dashboard (Experimental)

A minimal console dashboard is available at `examples/dashboard/app.py`.

```bash
python examples/dashboard/app.py                              # Use demo events file
python examples/dashboard/app.py --file path/to/events.jsonl  # Custom log file
python examples/dashboard/app.py --no-sessions                # Metrics summary only
```

---

## When PLD Is Most Relevant

- an interaction involves multiple execution steps or retries  
  (e.g., tool calls, retrieval, validation, correction)

- state or intent must remain consistent across those steps  

- failures are detected and corrected during execution,  
  not only after a response is returned

Less relevant for single-shot Q&A or fully deterministic scripted flows.

---

## Integration Example

**Observer-Mode Integration Example (Experimental)**  
A minimal reference integration with LangGraph is available under `examples/langgraph_assistants/`.

```bash
export OPENAI_API_KEY=your_key_here
python examples/langgraph_assistants/run.py
# Logs: logs/langgraph_pld_demo.jsonl
```

---

## Related Resources

* **Vocabulary mapping:** informal terms ("going off-track", "looping", "bad tool call") ↔ PLD terminology → [Practitioner_Vocabulary_Mapping_Guide.md](./Practitioner_Vocabulary_Mapping_Guide.md)
* **Companion repository (no PLD terminology):** instability phenomena such as early instability signals, trace divergence, and post-correction relapse → https://github.com/kiyoshisasano/agent-instability-notes

---

## Feedback

Feedback, questions, and shared traces are welcome via [GitHub Issues](https://github.com/kiyoshisasano/agent-pld-metrics/issues). See `CONTRIBUTING.md`.

---

## Project Information

### License & Attribution

| Scope                       | License    |
| --------------------------- | ---------- |
| Runtime & code              | Apache 2.0 |
| Documentation & methodology | CC BY‑4.0  |

Full details: `LICENSES/OVERVIEW.md`

### Trademark Statement

"Phase Loop Dynamics" and "PLD" are names and identifiers associated with the work of **Kiyoshi Sasano** and are treated as common-law trademarks.  
Details: `LICENSES/TRADEMARK_POLICY.md`

### Maintainer

**Maintainer:** Kiyoshi Sasano  
© 2026 — All rights reserved where applicable.
