---
title: "Race three agents on the same task (Orca docs)"
source: https://orca.dev/docs/recipes/parallel-agents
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

# Race three agents on the same task

Source: https://orca.dev/docs/recipes/parallel-agents

Running the same task across multiple agents in parallel is Orca's killer move. Same prompt, three branches, pick the winner.

## Steps

1. Create three worktrees from the same start-from ref. Name them `fix-bug`, `fix-bug-2`, `fix-bug-3`.
1. Launch a different agent in each — Claude Code, Codex, Cursor CLI.
1. Paste the same prompt into all three.
1. Watch the sidebar [status indicators](/docs/model/agents-sessions#state-indicators) and jump between worktrees with the [Jump Palette](/docs/model/quick-open) (`Cmd-K` on macOS or `Ctrl-K` on Windows / Linux by default) — each worktree keeps its own pane layout.
1. When they finish, review each diff. Use [Annotate AI Diff](/docs/review/annotate-ai-diff) on the winner.
1. Commit, push, open PR from the winning worktree.
1. Delete the two losers — one click removes the worktree and branch.

## Why it works

Different agents make different mistakes. Running the same task in parallel is cheaper than sequential retries and surfaces disagreement as a signal. Where three agents agree, the answer is probably right. Where they split, you've found the hard part.
