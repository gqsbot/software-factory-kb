---
title: "research(harness): compare agentic engineering controls and feedback loops"
source: https://github.com/svg153/canvas-software-factory/issues/470
author: svg153
date: 2026-12-14
fetched: 2026-12-15
type: github-issue
status: compiled
source_method: gh_api
issue_state: open
compiled_to:
  - wiki/case-studies-and-implementations.md
  - wiki/factory-reference-architecture.md
  - wiki/outer-loop-improving-the-factory.md
compiled_date: 2026-12-15
---

# research(harness): compare agentic engineering controls and feedback loops

svg153/canvas-software-factory#470, opened by @svg153 on 2026-12-14 (state: open).

## Issue body

## Goal
Study reusable patterns from OpenAI, Anthropic, Thoughtworks, GitHub Next CAO and AWS AI-DLC, StrongDM and Compound Engineering against the current Canvas control plane. Do not replace deterministic execution, signed contracts, DAG or WIP=1.

## GSD deliverables
- Source-to-claim matrix: OpenAI agent-first harness and architecture linters; Böckeler guides/sensors; Anthropic planner/generator/evaluator, externalized progress and evals; GitHub CAO campaigns/episodes/budgets; AWS AI-DLC approval and traceability; StrongDM independent scenarios and digital twins; Compound Engineering learning records.
- Inventory existing Canvas capabilities, overlaps and gaps. Separate practitioner case studies, vendor claims, research prototypes and independent empirical results. Pin repos/versions/licenses before adoption.
- Propose minimal reusable controls: independent evaluator and immutable criteria, typed receipts, risk escalation, per-feature episodes, cost/quality telemetry, reusable failure lessons. Check against #467/#468/#469 and current contracts.
- Offline public fixture for evaluator failure, spec drift, stale evidence, budget exhaustion and repeated failure. No paid runs; no new CAO infrastructure or adoption of external services by default.
- Compare outcome-level goodput and supervisory effort rather than PR count; human/agent measurements require controlled protocol and explicit approval.
## Acceptance
Gap matrix, ADR with keep/adapt/defer decisions, reproducible negative controls where feasible. Follow #453 and WIP=1. No changes to active execution.
## Sources
https://openai.com/index/harness-engineering/
https://www.anthropic.com/research/harness-design-long-running-apps
https://www.anthropic.com/research/demystifying-evals-for-ai-agents
https://martinfowler.com/articles/harness-engineering.html
https://martinfowler.com/articles/sensors-for-coding-agents.html
https://githubnext.com/projects/central-agentic-ops/
https://github.com/awslabs/aidlc-workflows
https://factory.strongdm.ai/
https://github.com/EveryInc/compound-engineering-plugin
https://metr.org/blog/2026-02-24-uplift-update/
