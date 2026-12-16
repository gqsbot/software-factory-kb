---
title: "[Architecture] Highly persistent multi-agent (HPMA) runtime roadmap"
source: https://github.com/LispMachineLab/lispm/issues/221
author: RyanKung
date: 2026-11-30
fetched: 2026-12-15
type: github-issue
status: compiled
source_method: gh_api
issue_state: open
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/case-studies-and-implementations.md
  - wiki/factory-reference-architecture.md
  - wiki/factory-security-and-governance.md
  - wiki/getting-started-playbook.md
  - wiki/hpma-highly-persistent-multi-agent-models.md
  - wiki/hpma-runtime-design.md
  - wiki/multi-agent-coordination-failure-modes.md
compiled_date: 2026-12-15
---

# [Architecture] Highly persistent multi-agent (HPMA) runtime roadmap

LispMachineLab/lispm#221, opened by @RyanKung on 2026-11-30 (state: open).

## Issue body

## Summary

Umbrella tracking issue for evolving `lispm-agent` (on top of the `v0.26.1` 5-layer DAG and Phase 0–3 lock-free CSP runtime, `#203`–`#207`) into a **Highly Persistent Multi-Agent (HPMA)** runtime capable of multi-day autonomous coordination, isolated reversible turns in shared or dedicated workspaces, lease-governed task DAGs, verified landing queues, bounded token budgets, loop/stall self-recovery, and scalable episodic-to-procedural learning.

## Architectural Diagnosis

Phases 0–3 (`#203`–`#206`) solved low-level concurrency, CAS storage, isolated workspaces, and kernel CSP control-plane offloading. Four higher-order system gaps remained between `v0.26.1` and a complete HPMA runtime:

1. **Shared-Checkout Journal Attribution & Blind Revert (`lisp/lispm-journal.el`, `lisp/lispm-runtime.el`)**: Addressed in #217 (PR #222).
2. **Point-to-Point Coordination & Unverified Merges (`lisp/lispm-blackboard.el`, `lisp/lispm-tasks.el`, `lisp/lispm-merge-queue.el`)**: Addressed in #218 (PR #223).
3. **Unbounded Long-Horizon Spend, Semantic Loops & Silent Drift (`lisp/lispm-budget.el`, `lisp/lispm-monitor.el`, `lisp/lispm-conditions.el`)**: Addressed in #219 (PR #224).
4. **Coupled Retrieval & Manual-Only Skill Distillation (`lisp/lispm-index.el`, `lisp/lispm-memory-store.el`, `lisp/lispm-skill-distill.el`)**: Addressed in #220 (PR #225).

## Dependency Graph

```mermaid
flowchart LR
    P1["HPMA Phase 1 #217<br/>Turn Provenance, 3-Way Revert & Role Workspaces"] --> P2["HPMA Phase 2 #218<br/>Shared Blackboard, Leased Task DAG & Merge Queue"]
    P2 --> P3["HPMA Phase 3 #219<br/>Budget Quotas, Loop/Stall Monitor & Escalation"]
    P1 -.-> P4["HPMA Phase 4 #220<br/>Layer-2 Hybrid Retrieval & Skill Distillation"]
    P3 -.-> P4
```

## Phased Tracking Checklist

- [x] **HPMA Phase 1**: #217 — Per-turn provenance attribution, 3-way CAS revert isolation, and role workspace policy (Merged in #222)
- [x] **HPMA Phase 2**: #218 — Shared blackboard, lease-backed task DAG, and verified workspace merge queue (Merged in #223)
- [x] **HPMA Phase 3**: #219 — Persistent budget quotas, semantic loop/stall monitor, and calibrated escalation (Merged in #224)
- [x] **HPMA Phase 4**: #220 — Unified Layer-2 hybrid retrieval (`BM25` + embeddings) and procedural skill distillation (Merged in #225)

## Cross-Cutting Invariants

- **Minimal Orthogonal Basis (`model-basis`)**: Zero generative, state-space, coupling, or path redundancy; pure state transitions separated from buffer/process/filesystem effects.
- **Lisper & Layer Discipline**: Strict `lexical-binding: t`, `<1000` LoC per file, `<80` LoC per `defun` body, structured `define-error` conditions, zero compiler/checkdoc warnings, and 100% pass on `make check-layers` (`test/check-boundaries.el`).
- **Host Independence (`lispm-dev-skill`)**: Full operation in clean `emacs -Q` with zero `lispm-desktop` runtime dependencies.
- **Strict CI Green-Before-Merge**: Every phase landed via an isolated branch/PR with 100% green CI before merging.



## Comments

### @RyanKung (2026-11-30)

All 4 HPMA phases (#217 -> #222, #218 -> #223, #219 -> #224, #220 -> #225) have landed on main with 100% green CI.

