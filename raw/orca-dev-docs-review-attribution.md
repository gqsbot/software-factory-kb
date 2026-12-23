---
title: "Attribution (Orca docs)"
source: https://orca.dev/docs/review/attribution
author: Stably AI (Orca)
date: 2026-12-23
fetched: 2026-12-23
type: article
status: compiled
source_method: orca_docs_raw_markdown
license: MIT (docs/site in stablyai/orca)
note: "Vendor documentation, a snapshot of a page that changes often."
compiled_to:
  - wiki/persistent-bot-workspaces-orca.md
compiled_date: 2026-12-22
---

# Attribution

Source: https://orca.dev/docs/review/attribution

Orca tracks provenance on every line it sees an agent touch, so when you read a diff you can tell at a glance which lines were written by a human and which came from an AI.

## How it works

When an agent writes to a file through its tooling, Orca records the ranges. The diff viewer renders AI-originated lines with a subtle marker in the gutter. Human edits on top of AI code flip the attribution back to human.

## Why it matters

- You know which parts of a PR deserve extra scrutiny.
- Security and compliance audits can separate AI-written from human-written code.
- Reviews get faster — you don't re-read code you just wrote by hand.

## Scope

Attribution is local to Orca — it doesn't get committed to git. If you want persistent attribution, export the diff metadata from the diff toolbar.
