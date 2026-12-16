---
title: "Software factory needs from 139 Hacker News threads (Dec 2025 to Dec 2026): what ClickHouse Loom is missing and what it covers"
source: https://github.com/ClickHouse/loom/issues/3498
author: zlareb1
date: 2026-12-12
fetched: 2026-12-15
type: github-issue
status: compiled
source_method: gh_api
issue_state: closed
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/case-studies-and-implementations.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/factory-reference-architecture.md
  - wiki/hpma-runtime-design.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/outer-loop-improving-the-factory.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

# Software factory needs from 139 Hacker News threads (Dec 2025 to Dec 2026): what ClickHouse Loom is missing and what it covers

ClickHouse/loom#3498, opened by @zlareb1 on 2026-12-12 (state: closed).

## Issue body

This issue collects the software factory needs that came out of a full read of 139 popular Hacker News threads from the past year about running coding agents as a production line: orchestrators, parallel agents and worktrees, agent task tracking, handoffs between sessions and tools, sessions kept with commits, and review of agent-written code. Only needs that fit ClickHouse Loom's own use cases are kept: memory, documents, the code index, knowledge linked to code, handoff and working state, decisions and provenance. For each need it gives the number of people who raised it, what they said, where ClickHouse Loom is today, and, where something is missing, a proposed scope with acceptance criteria.

The needs with the most people behind them that ClickHouse Loom does not fully cover are: one view of every active agent (97 people), joining runs, decisions and sessions to the commits and PRs they produced so blame can reach the why (95 people), keeping people's understanding of code that agents wrote (86 people), warning parallel agents before they change the same code (64 people) and questions an agent needs a person to answer (56 people). Specs and plans linked to code (122 people) is the largest theme overall, and it is already filed in #3462. Doc links are pinned to main at 9245011.

See also #3429 (memory), #3462 (documents), #3463 (code index), #3495 (knowledge factory) and #1232. Needs already filed there are named in one line and not repeated.

## Method

- Threads: HN Algolia search over 172 query variants (software factory, dark factory, agent orchestration, multi-agent coding, parallel agents, git worktrees for agents, agent teams, Claude Code subagents, Codex, Gas Town, Beads, agent handoff, session transcripts in git, agent task boards, AI code review, review bottleneck, agent observability, and so on), stories created 12 Dec 2025 to 12 Dec 2026 with 20+ points: 4,214 candidates. A first cut kept 3,074 (2,850 of them with 50+ points) plus 302 threads with 20 to 49 points and 15+ comments, a title filter left 1,578, and 139 were picked by hand whose topic is how teams run, coordinate, hand off, review or audit coding agents. Seven threads were also in earlier scans and are marked in the thread list.
- Comments: every comment of all 139 threads, nested ones included, from the Algolia items API: 18,598 comments from 7,772 commenters (HN's own counts add up to 19,060; the difference is dead and deleted comments, which have no text).
- Reading: 100% of the 18,598 comments were read in full, in five shards of 3,725, 3,715, 3,720, 3,725 and 3,713 comments. Every need, complaint, workaround or setup was coded with a word-for-word quote: 1,658 codes from 1,160 commenters.
- Scope rule: kept only needs that fit ClickHouse Loom's use cases (memory, documents, code index, knowledge linked to code, handoff and working state, decisions, provenance). Left out: sandboxing and worktree isolation, deploys, CI and test running, model routing, cost and billing, permissions and hook policy, and model behaviour. See "Left out" below.
- Counting: each count is distinct commenters, not codes. Thread authors in their own thread (12 people) and people pitching their own product (19 people) are not counted. After that, 970 people in 125 threads raised at least one in-scope need.
- Every quote below was checked as an exact substring of the comment it links to. Each theme was checked against main (9245011) and the related issues above.

## Asks, ordered by people

| # | Need | People | Threads | ClickHouse Loom today |
| --- | --- | --- | --- | --- |
| 1 | Specs, plans and intent kept with the code | 122 | 51 | filed in #3462; section 1 below |
|  | Hand work to the next session or tool | 120 | 59 | covered; see the table below |
|  | Learn from repeated mistakes | 100 | 45 | covered; see the table below |
| 2 | One view of every active agent | 97 | 49 | partial; section 2 below |
| 3 | Join runs, decisions and sessions to the commits and PRs they produced | 95 | 29 | partial; section 3 below |
| 4 | Keep people's understanding of code that agents wrote | 86 | 29 | partial; section 4 below |
|  | A task tracker agents use | 73 | 35 | covered; see the table below |
|  | Shared rules and instructions | 68 | 36 | covered; see the table below |
| 5 | Warn parallel agents before they change the same code | 64 | 42 | missing; section 5 below |
| 6 | Code index needs | 60 | 22 | mostly covered, the rest filed in #3463; section 6 below |
|  | Shared context between agents | 58 | 36 | covered; see the table below |
| 7 | Questions an agent needs a person to answer | 56 | 29 | partial; section 7 below |
|  | Move between tools | 53 | 22 | covered; see the table below |
|  | Decisions kept and not reopened | 48 | 32 | covered; see the table below |
|  | Review with the reasons and rules | 33 | 14 | covered; see the table below |
|  | Memory across sessions | 26 | 16 | covered; see the table below |
| 8 | Evidence of what an agent checked, kept with the run and PR | 20 | 16 | partial; section 8 below |
|  | Share a session | 20 | 13 | covered; see the table below |
|  | Keep sessions private | 20 | 3 | covered; see the table below |
|  | Business and domain facts linked to code | 13 | 8 | covered; see the table below |
| 9 | One code index across repositories | 11 | 7 | filed in #3463; section 9 below |
| 10 | Docs that agents keep current | 7 | 7 | filed in #3462; section 10 below |
| 11 | Agent tasks synced with the team's tracker | 7 | 6 | missing; section 11 below |

## 1. Specs, plans and intent kept with the code (122 people, 51 threads)

Overlaps #3462 (sections 1, 3 and 7: flag a document when its code changes, plans with a lifecycle tied to a branch or task, find the documents that cover a file). Spec drift and stale inputs are counted here.

- [alecbz](https://news.ycombinator.com/item?id=46735284): "No artifacts exist that humans can read or verify to understand what the software is supposed to be doing."
- [jgraettinger1](https://news.ycombinator.com/item?id=47254277): "Those ephemeral plans are now gone. The effort you put into providing context within those plans is gone."
- [otar](https://news.ycombinator.com/item?id=47213983): "In the ideal world a specification file should be committed to the repository and then linked to the PR/commit."

## 2. One view of every active agent (97 people, 49 threads)

**What people said.**

- [voakbasda](https://news.ycombinator.com/item?id=50493404): "I often find an agent getting stuck somewhere somehow, and currently I must traverse the entire tree to spot them."
- [rosod](https://news.ycombinator.com/item?id=50157097): "Visual way to verify which sessions are running still, which need my assistance, and which are actually done"
- [joshstrange](https://news.ycombinator.com/item?id=49400749): "I still feel lost in what's happening and have to dig into agents too often to understand what has been farmed out to them. A LLM-generated summary of their task showing under their name would be nice."
- [laalshaitaan](https://news.ycombinator.com/item?id=47671025): "behavioral drift between parallel agent instances is nearly invisible without something aggregating what they are actually doing across runs"

**Where ClickHouse Loom is today.** `run.list` filters runs by `status`, agent and session ([runs.md#L1254](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/runs.md#L1254)); the Runs page shows each run's ledger ([dashboard.md#L108](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/dashboard.md#L108)); the Tasks page counts what needs a person ([dashboard.md#L109](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/dashboard.md#L109)); the Claude Code plugin keeps a working-memory note with the goal, files edited and the last check ([claude-code.md#L1164](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/integrations/claude-code.md#L1164)). These are separate reads. Nothing shows the active runs together with what each is doing now, when it last did anything and what it is waiting on. #3463 section 10 asks for what an agent searched and read; this is about state and progress.

**Proposed scope.**

- A read of active runs (such as `run.active`) that joins, per run: agent and client, repository and branch, goal, the working-memory note, last activity time, open intents (section 5) and open questions (section 7).
- A stuck flag: no activity for a set time, or the same check failing several times in a row.
- A dashboard board of that read, grouped by repository or project, filterable by person and client.
- A comparison of runs that share a task or goal (files touched, checks run, outcome), so drift between parallel runs shows.

**Acceptance criteria.**

- Active runs from Claude Code and Codex appear in one list with goal, branch and last activity.
- A run idle past the threshold, or failing the same check three times, is flagged stuck.
- A run with an open question shows as waiting on a person.
- The same read is available over MCP and HTTP so an orchestrator can poll it.

## 3. Join runs, decisions and sessions to the commits and PRs they produced (95 people, 29 threads)

Counted here: people asking to trace code back to why it was written (provenance, asking why, decisions and attribution to the person who started the work). People who only want raw transcripts committed to git, or a replay screen, are not counted and not in scope. Most of this comes from three threads: [If AI writes code, should the session be part of the commit?](https://news.ycombinator.com/item?id=47212355) (26 people), the Entire launch thread, [Ex-GitHub CEO launches a new developer platform for AI agents](https://news.ycombinator.com/item?id=46961345) (16 people), and [Claude Session URL appended to commit messages and PR descriptions](https://news.ycombinator.com/item?id=49498201) (11 people).

**What people said.**

- [wickedsight](https://news.ycombinator.com/item?id=47215125): "If it was written with AI and the conversation history is available, I can ask my AI: 'why is this code here?'"
- [whh](https://news.ycombinator.com/item?id=46973881): "I have a lot of concurrent agents working on things at the same time, so I'm not always sure why a piece of code is the way it is months later."
- [jlawrence6809](https://news.ycombinator.com/item?id=49498363): "It's a lifesaver when you are trying to debug an old commit to pull up the chat session that actually wrote it."
- [reflectt](https://news.ycombinator.com/item?id=47214274): "'Capture the session' doesn't compose. 'Capture the decision' does."

Sceptics: 51 people pushed back, mostly in the same threads (noise, privacy, and that commit messages already carry the why), as [cseleborg](https://news.ycombinator.com/item?id=46973864) put it: “Isn't "why" what commit message bodies are for?” So the proposal stores a short summary and the decisions, never raw transcripts in git, and does not replace the commit message.

**Where ClickHouse Loom is today.** A conversation turn can carry a `run_id` ([conversations-and-sessions.md#L45](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/conversations-and-sessions.md#L45)). A run stores its goal, model, what it relied on and its outcome, but no repository, branch, commit or PR ([runs.md#L17-L26](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/runs.md#L17-L26)). From the code side, `code.blame_range` reaches the merged PRs behind a line range ([history-and-prs.md#L221](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/history-and-prs.md#L221)), and `code.review_brief` adds a rationale section from decisions whose files touch the PR ([history-and-prs.md#L789-L795](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/history-and-prs.md#L789-L795)). Nothing records which run or session produced a commit or PR, so blame and history stop at the PR and never reach the run's summary or the decisions taken during it. #3463 lists blame to PR as covered; this is the step after it.

**Proposed scope.**

- Record the code a run produced: repository, branch, commit SHAs and PR number, set by the agent or by the coding plugins at Stop, SessionEnd and after a commit (reading HEAD), and optionally written as a commit trailer such as `Loom-Run: <run_id>` so squash merges and rebases still resolve through the PR.
- A short change summary per run, written at `run.complete`: what was asked, what was decided, what was tried and dropped. Stored apart from conversation turns.
- A read such as `code.why(path, lines)` that walks `code.blame_range` to the PR, then to the runs linked to its commits, and returns for each: the person who started it, the summary and the decisions recorded under the run with their alternatives.
- `code.history` and `code.review_brief` list the linked runs next to each PR.

**Acceptance criteria.**

- A commit made while a run is open is linked to that run with no extra step, for the Claude Code and Codex integrations.
- `code.why` on a changed line of a merged PR returns the PR, the linked run ids, the initiating user, the summary and the decisions with their alternatives.
- The link survives a squash merge (resolved through the PR number or the trailer).
- With conversation recording off, the summary and decisions are still returned; no conversation turns are stored in git or returned.

## 4. Keep people's understanding of code that agents wrote (86 people, 29 threads)

**What people said.**

- [cmrdporcupine](https://news.ycombinator.com/item?id=46771397): "a team full of people who have agentically produced a codebase that they cannot holistically understand the nuances of."
- [holtkam2](https://news.ycombinator.com/item?id=47236497): "The bottleneck isn’t how fast the code can be created, it’s how fast humans can construct their understanding before they put their careers on the line by deploying it."
- [spieden](https://news.ycombinator.com/item?id=50544215): "A big part of reviewing code to me now is just maintaining my mental model of how the system works and why so I can continue to write good prompts to evolve it."
- [stillpointlab](https://news.ycombinator.com/item?id=50126718): "One thing I do is ask the LLM to write me a walkthrough of the code."

**Where ClickHouse Loom is today.** `code.ask` answers a question about the code with citations and `code.map` gives an orientation map of a repository's modules ([operations.md#L100-L104](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/operations.md#L100-L104)). `code.review_brief` explains one merged PR ([history-and-prs.md#L244](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/history-and-prs.md#L244)), and lessons and decisions can be linked to the code they are about ([memory-linked-to-code.md#L21-L30](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/use-cases/memory-linked-to-code.md#L21-L30)). What is missing is catching a person up: what agents changed in an area since that person last looked, in an order a person can follow, with the decisions behind it.

**Proposed scope.**

- A catch-up read for a path, module or symbol and a start point (a date, a commit, or the last catch-up this person read): the merged PRs that touched it, grouped by module, each with its summary, linked decisions and the callers it changed (from `code.impact`).
- A walkthrough of one PR in reading order (entry points first, then callees, then tests), with the decisions and conventions that apply at each step, so a reviewer can follow it and ask questions with `code.ask` scoped to the PR.
- Per person, remember the last catch-up read for an area, so the next one starts there.

**Acceptance criteria.**

- A catch-up for a directory since a date lists every merged PR that touched it, grouped by module, each with its decisions.
- A second catch-up by the same person starts where the first ended.
- A PR walkthrough orders changed definitions by call order and names the decisions linked to each.

## 5. Warn parallel agents before they change the same code (64 people, 42 threads)

**What people said.**

- [ArielTM](https://news.ycombinator.com/item?id=47870607): "Agent A renames a type to X. Agent B, in a different worktree, independently renames the same type to Y because neither saw the other's decision."
- [_sinelaw_](https://news.ycombinator.com/item?id=46999625): "The harder problem is conflicting design choices, or duplicating similar infra."
- [mikestorrent](https://news.ycombinator.com/item?id=47170875): "I find myself having to work serially on tickets because two different issues might touch the same repos and so I manually maintain branches and switch around between them"
- [danielvaughn](https://news.ycombinator.com/item?id=47867754): "What I want is a stateful file-writing layer that is aware of all clients (aka agents and humans) and their activity. It provides its own locking mechanisms, and prevents agents from overwriting each others work."

**Where ClickHouse Loom is today.** Task claims have leases and fences, so two agents do not own the same task ([tasks-and-decisions.md#L194](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L194)), but nothing records which files or symbols a run is about to change. `code.impact` already computes the blast radius of a symbol, files or a diff ([operations.md#L725](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/operations.md#L725)). #3462 section 9 covers two agents editing the same document, not code.

**Proposed scope.**

- An intent an agent declares for its run: paths, symbols or a diff, a one-line summary, the branch or worktree. It lives while the run is open or the task lease is held.
- An overlap read: other active intents whose paths or symbols intersect this one, or fall inside its `code.impact` blast radius, with the other run's agent, person, branch and summary, across repositories in the same index.
- A changed-input check: the run records the trunk commit and the symbols it read; ClickHouse Loom says which of those changed since, on trunk or in another active intent.
- A coding plugin hook that runs the overlap read before the first edit of a file. Advisory by default.

**Acceptance criteria.**

- Two runs in different worktrees that declare the same symbol each see the other in the overlap read.
- A run that changes a type's signature is told about another active run whose declared files call that type.
- An intent is gone after its run closes or its lease expires.
- With nothing declared, nothing changes for existing clients.

## 6. Code index needs (60 people, 22 threads)

Overlaps #3463 (sections 1 and 2: refactors through the index, agents grepping instead of using it). Also counted here: finding an existing helper before writing a new one, the same bug elsewhere, following the codebase's patterns, reading only the part of a file that matters, and duplication and drift over time; `code.search`, `code.symbol`, `code.outline` and `code.conventions` answer most of these today ([operations.md#L90-L104](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/operations.md#L90-L104)).

- [onionisafruit](https://news.ycombinator.com/item?id=46945774): "Gopls has symbol search, but claude almost always uses grep to find uses instead."
- [zeroonetwothree](https://news.ycombinator.com/item?id=50127426): "The agent will fix a bug when I tell it to, but only in exactly one place. I'll notice that another place has that bug later and have to redo it."
- [bpeng2000](https://news.ycombinator.com/item?id=50124256): "AI tends to add new wheels for a new feature in a large codebase, because finding, understanding, and generalizing the existing code to integrate a new feature will likely break existing features"

## 7. Questions an agent needs a person to answer (56 people, 29 threads)

**What people said.**

- [joshstrange](https://news.ycombinator.com/item?id=49402939): "I want to be consulted for decisions (with context provided so I can context-switch easier)"
- [2001zhaozhao](https://news.ycombinator.com/item?id=50493172): "some kind of specialized UI where you go through a backlog of pending tasks and decisions."
- [bensyverson](https://news.ycombinator.com/item?id=50702502): "you're answering 17 questions and then immediately getting 19 new ones. You're the bottleneck."
- [kami23](https://news.ycombinator.com/item?id=50492739): "My biggest issue is that the coordinator comes back to me with a question about an idea or feature that I had thought of an hour ago and it needs to refresh me on my own thoughts..."

**Where ClickHouse Loom is today.** A task that fails its attempts is blocked on a person ([tasks-and-decisions.md#L115](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L115)), and the Tasks page counts those ([dashboard.md#L109](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/dashboard.md#L109)). `decision.record` keeps the reasoning, outcome and alternatives of a decision ([tasks-and-decisions.md#L261](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L261)). What is missing is a question an agent asks during its run, with options and its own recommendation, whose answer goes back to the waiting run and is kept so the next agent with the same question gets the answer. #3495 section 7 covers routing knowledge questions to the person who knows; this is about decisions a running agent cannot make alone.

**Proposed scope.**

- An op to ask: the run, the question, options, a recommended option with its reason, and links (files, PR, precedents). It returns an id the agent can wait on.
- The answer is recorded with `decision.record` under the asking run, with the chosen option and the rest as alternatives, and returned to the waiting run.
- Before asking, matching precedents from `decision.precedents` come back first, so a settled question is not asked again.
- Open questions show as one queue on the Tasks page and in the active runs view (section 2).

**Acceptance criteria.**

- An agent can ask, wait, and continue with the person's answer in the same run.
- The answer is a decision with the run id, the person, the chosen option and the alternatives.
- A second run asking the same question gets the earlier decision first.
- The dashboard shows how many questions are waiting and for how long.

## 8. Evidence of what an agent checked, kept with the run and PR (20 people, 16 threads)

Only people asking for evidence kept with the change are counted here; general test running and verification are out of scope.

- [pranavs98](https://news.ycombinator.com/item?id=50517899): "i'd want each one to hand back just the diff + what tests it ran, not a summary from the coordinator"
- [cdaringe](https://news.ycombinator.com/item?id=47441608): "I have my variant write a minimal explainer for every satisfied spec, aka receipts. Its pretty great, because i often review the receipts, and if imperfect, mark as NEEDS_REWORK + notes, and it’ll eventually just pick that up on a future iter"
- [Freedumbs](https://news.ycombinator.com/item?id=48418571): "a zero-failure report is a claim to be audited, not a result to be celebrated"

**Where ClickHouse Loom is today.** Runs can be graded from CI ([grade-runs-from-ci.md](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/guides/grade-runs-from-ci.md)) and the working-memory note keeps the last check ([claude-code.md#L1164](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/integrations/claude-code.md#L1164)). A run has no list of the checks it ran with their results.

**Proposed scope and acceptance.** `run.complete` takes a list of checks (name, command, result, the requirement it covers), the coding plugins fill it from the commands the session ran, and the runs linked to a PR (section 3) show them in `code.review_brief`. Done when a reviewer reading the brief of a PR made in a run sees each check that run made and its result, and a requirement with no passing check is marked.

## 9. One code index across repositories (11 people, 7 threads)

Overlaps #3463 section 7 (one map across repositories and services).

- [auszeph](https://news.ycombinator.com/item?id=47723944): "Having a proper index over hundreds of code repos so the agent can find where code is called from or work out what the user means when they use an acronym or slightly incorrect name."
- [das-bikash-dev](https://news.ycombinator.com/item?id=47165122): "the hardest part isn't the coding, it's knowing which files across which repos need to change for a given goal."

## 10. Docs that agents keep current (7 people, 7 threads)

Overlaps #3462 section 1 (flag a document when the code it describes changes).

- [redhale](https://news.ycombinator.com/item?id=46972813): "unable to leverage their deep expertise and unlimited token budget to keep the docs even close to up-to-date automatically"
- [nimblist](https://news.ycombinator.com/item?id=48477063): "ensure that claude is constantly maintaining its own project documentation so that it's not reliant on any one session context"

## 11. Agent tasks synced with the team's tracker (7 people, 6 threads)

- [giancarlostoro](https://news.ycombinator.com/item?id=46904626): "I think its more useful to have agent tasks eventually synched back up to real ticketing systems for historical reasons."
- [CuriouslyC](https://news.ycombinator.com/item?id=46967036): "I'm dubious of agent specific silo'd task management though, that should be surfaced to entire teams."

**Where ClickHouse Loom is today.** The tracker feeds copy GitHub and Linear issues into the team's ClickHouse, read only ([linear-feed.md](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tracker/linear-feed.md)). Task inboxes do not write back. **Proposed scope and acceptance:** an optional link from a task to a GitHub or Linear issue, with the task's status and result posted to it when the task closes. Done when closing a linked task updates its issue once and a failed post leaves the task closed with a retry.

## Needs ClickHouse Loom already covers

| Need | People | Threads | Where in ClickHouse Loom |
| --- | --- | --- | --- |
| Hand work to the next session or tool without losing state, and stop re-exploring the repo each session | 120 | 59 | session briefs at each compaction and session end ([claude-code.md#L116](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/integrations/claude-code.md#L116)), working-memory note ([claude-code.md#L1164](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/integrations/claude-code.md#L1164)), checkpoint and resume ([trace-and-resume.md#L7](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/guides/trace-and-resume.md#L7)) |
| Learn from repeated mistakes, and keep bad lessons out | 100 | 45 | learnings review queue ([procedures-and-learnings.md#L238](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/memory/procedures-and-learnings.md#L238)), lessons linked to code ([memory-linked-to-code.md#L21](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/use-cases/memory-linked-to-code.md#L21)); see #3429 sections 4 and 5 |
| A task tracker agents use, with claims | 73 | 35 | task inboxes with leases and fences ([tasks-and-decisions.md#L194](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L194)), Tasks board ([dashboard.md#L109](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/dashboard.md#L109)) |
| Shared rules and instructions that stay reviewed and scoped to paths | 68 | 36 | skills with revisions and publish states ([skills.md#L85](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/skills.md#L85)), `code.conventions` ([operations.md#L1031](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/operations.md#L1031)); see #3429 section 6 |
| Shared context between agents | 58 | 36 | shared namespaces ([namespaces-and-sharing.md](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/namespaces-and-sharing.md)) |
| Move between Claude Code, Codex and other tools | 53 | 22 | session import ([import-chat-history.md#L68](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/guides/import-chat-history.md#L68)); see #3429 sections 1 and 6 |
| Decisions kept and not reopened | 48 | 32 | `decision.record` ([tasks-and-decisions.md#L261](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L261)), supersede ([tasks-and-decisions.md#L328-L329](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/tasks-and-decisions.md#L328-L329)); see #3429 section 7 |
| Review with the reasons and the team's rules | 33 | 14 | `code.review_brief` rationale ([history-and-prs.md#L789-L795](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/code-index/history-and-prs.md#L789-L795)); remembering what a person already reviewed (3 people) is not there yet |
| Memory across sessions: search past sessions, conflicts, concurrent writes | 26 | 16 | memory and conflict handling ([conflicts-and-refusal.md](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/memory/conflicts-and-refusal.md)); searching past session transcripts is #3429 section 1 |
| Share a session with a colleague | 20 | 13 | conversations in a shared namespace ([conversations-and-sessions.md#L23](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/conversations-and-sessions.md#L23)) |
| Keep sessions private | 20 | 3 | recording is the owner's choice ([conversations-and-sessions.md#L23](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/conversations-and-sessions.md#L23)), high-sensitivity turns never embedded ([conversations-and-sessions.md#L130](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/features/conversations-and-sessions.md#L130)) |
| Business and domain facts linked to the code they explain | 13 | 8 | memories and decisions linked to code ([memory-linked-to-code.md#L21-L30](https://github.com/ClickHouse/loom/blob/924501108f67689ed30709ad0ccd0b6a459b6ea3/docs/use-cases/memory-linked-to-code.md#L21-L30)); chat and email as sources is #3495 section 1 |

## Left out

Out of ClickHouse Loom's scope, not counted above:

- Sandboxing and worktree isolation (18 people).
- Test running and verification loops, beyond evidence kept with the change (43 people).
- Raw transcripts committed to git, session replay, and labels for which lines a model wrote (96 people).
- Cost, token spend and context tracing in the fleet view (11 people).
- Model behaviour, such as agents ignoring rules (3 people), and doubts that agents need to share context at all (2 people).
- Deploys, CI, model routing, billing, and permissions and hook policy, which came up across many threads but are not ClickHouse Loom's job.

## Threads

<details><summary>All 139 threads, by points</summary>

| Thread | Points | Comments | Date |
| --- | --- | --- | --- |
| [The Codex App](https://news.ycombinator.com/item?id=46859054) | 805 | 638 | 2026-02-02 |
| [We tasked Opus 4.6 using agent teams to build a C Compiler](https://news.ycombinator.com/item?id=46903616) | 735 | 738 | 2026-02-05 |
| [Cursor's latest “browser experiment” implied success without evidence](https://news.ycombinator.com/item?id=46646777) | 724 | 309 | 2026-01-16 |
| [Claude Code Routines](https://news.ycombinator.com/item?id=47768133) | 720 | 413 | 2026-04-14 |
| [qm - Multiplayer agent harness for work](https://news.ycombinator.com/item?id=49126604) | 682 | 163 | 2026-07-31 |
| [AX - Google’s Open Agentic Orchestrator](https://news.ycombinator.com/item?id=49780797) | 666 | 299 | 2026-09-20 |
| [Ex-GitHub CEO launches a new developer platform for AI agents](https://news.ycombinator.com/item?id=46961345) | 611 | 577 | 2026-02-10 |
| [Ask HN: What's your current AI agentic setup?](https://news.ycombinator.com/item?id=50366117) | 573 | 718 | 2026-11-04 |
| [The creator of Claude Code's Claude setup](https://news.ycombinator.com/item?id=46470017) | 568 | 403 | 2026-01-02 |
| [Agentic Engineering Patterns](https://news.ycombinator.com/item?id=47243272) | 543 | 310 | 2026-03-04 |
| [Claude Code's new hidden feature: Swarms](https://news.ycombinator.com/item?id=46743908) | 521 | 335 | 2026-01-24 |
| [If AI writes code, should the session be part of the commit?](https://news.ycombinator.com/item?id=47212355) | 497 | 391 | 2026-03-02 |
| [How the Claude Code team does code review](https://news.ycombinator.com/item?id=50122951) | 488 | 481 | 2026-10-16 |
| [Agents that run while I sleep](https://news.ycombinator.com/item?id=47327559) | 429 | 489 | 2026-03-10 |
| [Gas Town's agent patterns, design bottlenecks, and vibecoding at scale](https://news.ycombinator.com/item?id=46734302) | 403 | 433 | 2026-01-23 |
| [Orchestrate teams of Claude Code sessions](https://news.ycombinator.com/item?id=46902368) | 396 | 224 | 2026-02-05 |
| [Why Software Factories Fail (or: harness engineering is not enough)](https://news.ycombinator.com/item?id=49023019) | 394 | 272 | 2026-07-23 |
| [Jack Dorsey launches Buzz to combine team chat, AI agents and Git hosting](https://news.ycombinator.com/item?id=48995213) | 378 | 339 | 2026-07-21 |
| [AI coding agents generate more code, but not more software](https://news.ycombinator.com/item?id=50059523) | 365 | 314 | 2026-10-12 |
| [Welcome to Gas Town](https://news.ycombinator.com/item?id=46458936) | 354 | 224 | 2026-01-01 |
| [There is an AI code review bubble](https://news.ycombinator.com/item?id=46766961) | 351 | 249 | 2026-01-26 |
| [After a year of tinkering, my factory is finally running smoothly](https://news.ycombinator.com/item?id=50736864) | 343 | 427 | 2026-12-02 |
| [Self-hosted software development factory](https://news.ycombinator.com/item?id=50693617) | 334 | 194 | 2026-11-29 |
| [Harvard researchers find AI coding agents shifted the bottleneck to code review](https://news.ycombinator.com/item?id=50538303) | 334 | 471 | 2026-11-17 |
| [AI coding has made CI a bottleneck, so we reworked ours to keep up](https://news.ycombinator.com/item?id=49792067) | 317 | 408 | 2026-09-21 |
| [Managing AI Coding Costs at Scale](https://news.ycombinator.com/item?id=49214468) | 317 | 268 | 2026-08-07 |
| [Munder Difflin - Agent harness to run an office of your clones](https://news.ycombinator.com/item?id=49398152) | 312 | 145 | 2026-08-22 |
| [Cook: A simple CLI for orchestrating Claude Code](https://news.ycombinator.com/item?id=47434024) | 307 | 97 | 2026-03-19 |
| [When AI writes the software, who verifies it?](https://news.ycombinator.com/item?id=47234917) | 305 | 298 | 2026-03-03 |
| [Software factories and the agentic moment](https://news.ycombinator.com/item?id=46924426) | 304 | 459 | 2026-02-07 |
| [GitHub Agentic Workflows](https://news.ycombinator.com/item?id=46934107) | 302 | 141 | 2026-02-08 |
| [How the Claude Code team thinks about verification](https://news.ycombinator.com/item?id=50529612) | 300 | 236 | 2026-11-17 |
| [Harness engineering: Leveraging Codex in an agent-first world](https://news.ycombinator.com/item?id=48416264) | 297 | 206 | 2026-06-05 |
| [Scaling long-running autonomous coding](https://news.ycombinator.com/item?id=46624541) | 290 | 197 | 2026-01-14 |
| [Parallel agents in Zed](https://news.ycombinator.com/item?id=47866750) | 279 | 164 | 2026-04-22 |
| [Agent swarms and the new model economics](https://news.ycombinator.com/item?id=48982535) | 278 | 143 | 2026-07-20 |
| [Levels of Agentic Engineering](https://news.ycombinator.com/item?id=47320614) | 277 | 129 | 2026-03-10 |
| [Open source Kanban desktop app that runs parallel agents on every card](https://news.ycombinator.com/item?id=48239413) | 263 | 166 | 2026-05-22 |
| [Google open-sources experimental agent orchestration testbed Scion](https://news.ycombinator.com/item?id=47675213) | 230 | 62 | 2026-04-07 |
| [Postgres 19 delayed after AI reviewers find more bugs than humans can fix](https://news.ycombinator.com/item?id=50119991) | 227 | 93 | 2026-10-16 |
| [Gas Town Decoded](https://news.ycombinator.com/item?id=46624883) | 219 | 234 | 2026-01-14 |
| [Five months treating bugs like patients and coding agents like a medical team](https://news.ycombinator.com/item?id=50021899) | 219 | 119 | 2026-10-09 |
| [Show HN: Oak - Git alternative designed for agents](https://news.ycombinator.com/item?id=48631726) | 216 | 189 | 2026-06-22 |
| [Show HN: Mysti - Claude, Codex, and Gemini debate your code, then synthesize](https://news.ycombinator.com/item?id=46365105) | 216 | 178 | 2025-12-23 |
| [Claude Session URL appended to commit messages and PR descriptions by default](https://news.ycombinator.com/item?id=49498201) | 209 | 240 | 2026-08-30 |
| [Patterns and problems in emerging multi-agent systems](https://news.ycombinator.com/item?id=49316271) | 200 | 138 | 2026-08-16 |
| [Dynamic Workflows in Claude Code](https://news.ycombinator.com/item?id=48311705) | 200 | 135 | 2026-05-28 |
| [Parallel coding agents with tmux and Markdown specs](https://news.ycombinator.com/item?id=47218318) (also in #3462) | 189 | 131 | 2026-03-02 |
| [Scaling long-running autonomous coding](https://news.ycombinator.com/item?id=46686418) | 182 | 110 | 2026-01-20 |
| [Tmux and Claude Code: Sessions, Send-Keys, and the Ceiling](https://news.ycombinator.com/item?id=50148855) | 174 | 128 | 2026-10-19 |
| [Message your other Claude Code sessions](https://news.ycombinator.com/item?id=49222824) | 173 | 72 | 2026-08-08 |
| [Ask HN: What is your (AI) dev tech stack / workflow?](https://news.ycombinator.com/item?id=48413629) | 171 | 136 | 2026-06-05 |
| [Claude Managed Agents](https://news.ycombinator.com/item?id=47693047) | 169 | 87 | 2026-04-08 |
| [What is agentic engineering?](https://news.ycombinator.com/item?id=47393908) | 165 | 94 | 2026-03-16 |
| [Show HN: Mastra Factory, the open-source software factory we use to build Mastra](https://news.ycombinator.com/item?id=50548660) | 160 | 45 | 2026-11-18 |
| [Cord: Coordinating Trees of AI Agents](https://news.ycombinator.com/item?id=47096466) | 154 | 75 | 2026-02-21 |
| [Stop sending me huge PRs; a rant](https://news.ycombinator.com/item?id=49305558) | 149 | 111 | 2026-08-14 |
| [Orchestrating AI code review at scale](https://news.ycombinator.com/item?id=48276152) | 145 | 56 | 2026-05-26 |
| [Show HN: Rudel - Claude Code Session Analytics](https://news.ycombinator.com/item?id=47350416) | 144 | 86 | 2026-03-12 |
| [All your agents are going async](https://news.ycombinator.com/item?id=47832720) | 134 | 78 | 2026-04-20 |
| [Minions - Stripe's Coding Agents Part 2](https://news.ycombinator.com/item?id=47086557) | 131 | 61 | 2026-02-20 |
| [Show HN: Stage - Putting humans back in control of code review](https://news.ycombinator.com/item?id=47796818) | 130 | 111 | 2026-04-16 |
| [Show HN: Git for AI Agents](https://news.ycombinator.com/item?id=48063548) | 129 | 67 | 2026-05-08 |
| [Agent orchestration for the timid](https://news.ycombinator.com/item?id=46746681) | 128 | 32 | 2026-01-24 |
| [Why we built our own background agent](https://news.ycombinator.com/item?id=46589842) | 122 | 27 | 2026-01-12 |
| [Multi-Agentic Software Development Is a Distributed Systems Problem](https://news.ycombinator.com/item?id=47761625) | 119 | 62 | 2026-04-14 |
| [Building an (almost) fully self-hosted, sandboxed, agentic software factory](https://news.ycombinator.com/item?id=49390463) | 119 | 67 | 2026-08-21 |
| [Launch HN: Superset (YC P26) - IDE for the agents era](https://news.ycombinator.com/item?id=48236770) | 108 | 135 | 2026-05-22 |
| [Building SQLite with a small swarm](https://news.ycombinator.com/item?id=47031268) | 106 | 120 | 2026-02-16 |
| [Show HN: Boxes.dev: ditch localhost; run Claude Code and Codex in the cloud](https://news.ycombinator.com/item?id=48399358) | 105 | 79 | 2026-06-04 |
| [Show HN: Claude-replay - A video-like player for Claude Code sessions](https://news.ycombinator.com/item?id=47276604) | 105 | 36 | 2026-03-06 |
| [/architect: Reduce Fable tokens by 80%, Fable orchestrates/reviews, Codex builds](https://news.ycombinator.com/item?id=48509133) | 104 | 41 | 2026-06-12 |
| [Ask HN: How do you manage your AI agents' context across clients and projects?](https://news.ycombinator.com/item?id=50403153) (also in #3429) | 103 | 75 | 2026-11-07 |
| [Anthropic upgrades Claude Code Projects to run parallel AI workers](https://news.ycombinator.com/item?id=50492141) | 101 | 99 | 2026-11-14 |
| [Show HN: VS Code Agent Kanban: Task Management for the AI-Assisted Developer](https://news.ycombinator.com/item?id=47307169) | 99 | 50 | 2026-03-09 |
| [Agent-Manager: A Tmux TUI for Running Claude Code, Codex and OpenCode](https://news.ycombinator.com/item?id=49107749) | 98 | 80 | 2026-07-30 |
| [Show HN: Superset - Terminal to run 10 parallel coding agents](https://news.ycombinator.com/item?id=46368739) | 96 | 90 | 2025-12-23 |
| [Show HN: Stroq - a local audit of what your coding agent did and why](https://news.ycombinator.com/item?id=50380704) | 96 | 34 | 2026-11-05 |
| [Minions: Stripe’s one-shot, end-to-end coding agents](https://news.ycombinator.com/item?id=47110495) | 93 | 81 | 2026-02-22 |
| [Show HN: Showboat and Rodney, so agents can demo what they've built](https://news.ycombinator.com/item?id=46963887) | 91 | 58 | 2026-02-10 |
| [Trying the software factory pattern](https://news.ycombinator.com/item?id=49777913) | 89 | 46 | 2026-09-20 |
| [Launch HN: StarSling (YC P25) - Self-improving CI for agent-volume repos](https://news.ycombinator.com/item?id=50536468) | 89 | 54 | 2026-11-17 |
| [Show HN: Optio - Orchestrate AI coding agents in K8s to go from ticket to PR](https://news.ycombinator.com/item?id=47520220) | 88 | 60 | 2026-03-25 |
| [Show HN: adamsreview - better multi-agent PR reviews for Claude Code](https://news.ycombinator.com/item?id=48090276) | 85 | 53 | 2026-05-11 |
| [Code Review for Claude Code](https://news.ycombinator.com/item?id=47313787) | 83 | 48 | 2026-03-09 |
| [Multiagent coding is the future](https://news.ycombinator.com/item?id=50645541) | 82 | 84 | 2026-11-25 |
| [Launch HN: Hoplite (YC S26) - Effortlessly deploy cloud coding agents](https://news.ycombinator.com/item?id=49157997) | 81 | 70 | 2026-08-03 |
| [SessionGraph: Visualize all your coding agent sessions in one interactive graph](https://news.ycombinator.com/item?id=50671651) | 81 | 39 | 2026-11-27 |
| [Show HN: Offrun - manage every coding agent from one workspace](https://news.ycombinator.com/item?id=49942434) | 78 | 68 | 2026-10-03 |
| [Launch HN: Twill.ai (YC S25) - Delegate to cloud agents, get back PRs](https://news.ycombinator.com/item?id=47720418) | 77 | 95 | 2026-04-10 |
| [Show HN: Real-time dashboard for Claude Code agent teams](https://news.ycombinator.com/item?id=47602986) | 77 | 28 | 2026-04-01 |
| [Who manages the agents?](https://news.ycombinator.com/item?id=48874182) | 75 | 94 | 2026-07-11 |
| [The Five Levels: From spicy autocomplete to the dark factory](https://news.ycombinator.com/item?id=46739117) | 74 | 71 | 2026-01-23 |
| [Cloud Agents Are Inevitable AI Prisons](https://news.ycombinator.com/item?id=49820267) | 74 | 156 | 2026-09-23 |
| [Wilson Lin on FastRender: a browser built by parallel agents](https://news.ycombinator.com/item?id=46738853) | 73 | 55 | 2026-01-23 |
| [Show HN: Ctx - a /resume that works across Claude Code and Codex](https://news.ycombinator.com/item?id=47836740) (also in #3429) | 72 | 28 | 2026-04-20 |
| [The bridge to agent-scale Git infrastructure](https://news.ycombinator.com/item?id=50183344) | 70 | 20 | 2026-10-21 |
| [Show HN: Daemons - we pivoted from building agents to cleaning up after them](https://news.ycombinator.com/item?id=47850907) (also in #3462) | 70 | 31 | 2026-04-21 |
| [Welcome to the Wasteland: A Thousand Gas Towns](https://news.ycombinator.com/item?id=47250133) | 68 | 96 | 2026-03-04 |
| [A case study in testing with 100+ Claude agents in parallel](https://news.ycombinator.com/item?id=47629485) | 68 | 54 | 2026-04-03 |
| [Launch HN: Skillsync (YC W26) - AI chat sessions made portable across agents](https://news.ycombinator.com/item?id=49743049) (also in #3429) | 68 | 62 | 2026-09-17 |
| [Show HN: ctx - Search the coding agent history already on your machine](https://news.ycombinator.com/item?id=48763462) (also in #3429) | 65 | 43 | 2026-07-02 |
| [Show HN: Druids - Build your own software factory](https://news.ycombinator.com/item?id=47695666) | 64 | 15 | 2026-04-08 |
| [Show HN: Agent Swarm - Multi-agent self-learning teams (OSS)](https://news.ycombinator.com/item?id=47165046) | 63 | 46 | 2026-02-26 |
| [Everyone’s building “async agents,” but almost no one can define them](https://news.ycombinator.com/item?id=46948533) | 63 | 42 | 2026-02-09 |
| [From one Claude Code session to a team of agents](https://news.ycombinator.com/item?id=50710011) | 62 | 38 | 2026-12-01 |
| [Show HN: Clawe - open-source Trello for agent teams](https://news.ycombinator.com/item?id=46966209) | 62 | 41 | 2026-02-10 |
| [Show HN: Baton - A desktop app for developing with AI agents](https://news.ycombinator.com/item?id=47599771) | 62 | 52 | 2026-04-01 |
| [Parallel development without the headaches using Git worktree](https://news.ycombinator.com/item?id=49413093) | 59 | 49 | 2026-08-23 |
| [How I Stopped Dreading 9000-Line PRs and Remain the Engineer](https://news.ycombinator.com/item?id=50752914) | 57 | 65 | 2026-12-03 |
| [Agent-talk: Enabling coding agents to work together](https://news.ycombinator.com/item?id=48936534) | 55 | 24 | 2026-07-16 |
| [Rift: Better Alternative to Git Worktrees](https://news.ycombinator.com/item?id=48353427) | 54 | 29 | 2026-06-01 |
| [Show HN: 20+ Claude Code agents coordinating on real work (open source)](https://news.ycombinator.com/item?id=46990733) | 53 | 39 | 2026-02-12 |
| [A real-world benchmark for AI code review](https://news.ycombinator.com/item?id=46891860) | 52 | 28 | 2026-02-04 |
| [Nobody has built a software factory](https://news.ycombinator.com/item?id=49510843) | 51 | 73 | 2026-08-31 |
| [Sashiko: An agentic Linux kernel code review system](https://news.ycombinator.com/item?id=47474323) | 51 | 3 | 2026-03-22 |
| [Asked coding agents to record the problems while working, they recorded nothing](https://news.ycombinator.com/item?id=50805448) | 50 | 27 | 2026-12-08 |
| [Show HN: Beehive - Multi-Workspace Agent Orchestrator](https://news.ycombinator.com/item?id=47135425) | 47 | 22 | 2026-02-24 |
| [Lore - Give your coding agent the decisions your team made](https://news.ycombinator.com/item?id=48714880) (also in #3495) | 47 | 54 | 2026-06-29 |
| [How we monitor internal coding agents for misalignment](https://news.ycombinator.com/item?id=49588214) | 47 | 46 | 2026-09-06 |
| [Show HN: Proliferate- open-source, self-hostable Codex for any coding agent](https://news.ycombinator.com/item?id=49390739) | 46 | 16 | 2026-08-21 |
| [Show HN: Foremerge - Catch intent conflicts between parallel coding agents](https://news.ycombinator.com/item?id=49789356) | 45 | 20 | 2026-09-21 |
| [Show HN: I built a tool to assist AI agents to know when a PR is good to go](https://news.ycombinator.com/item?id=46656759) | 45 | 35 | 2026-01-17 |
| [Show HN: Mission Control - Open-source task management for AI agents](https://news.ycombinator.com/item?id=47165602) | 45 | 21 | 2026-02-26 |
| [Show HN: Symphony - sandboxed coding agents you manage like tickets](https://news.ycombinator.com/item?id=50699367) | 44 | 21 | 2026-11-30 |
| [Show HN: A local merge queue for parallel Claude Code agents](https://news.ycombinator.com/item?id=49104747) | 42 | 22 | 2026-07-30 |
| [Ask HN: Are you using an agent orchestrator to write code?](https://news.ycombinator.com/item?id=46993479) | 41 | 60 | 2026-02-12 |
| [Show HN: Sgai - Goal-driven multi-agent software dev (GOAL.md → working code)](https://news.ycombinator.com/item?id=47153941) | 36 | 22 | 2026-02-25 |
| [Devin Review: AI to Stop Slop](https://news.ycombinator.com/item?id=46711589) | 36 | 32 | 2026-01-21 |
| [Show HN: OpenSwarm - Multi‑Agent Claude CLI Orchestrator for Linear/GitHub](https://news.ycombinator.com/item?id=47160980) | 34 | 17 | 2026-02-26 |
| [Git worktrees are not an isolation boundary for coding agents](https://news.ycombinator.com/item?id=49110389) | 32 | 35 | 2026-07-30 |
| [Affirm Retooled for Agentic Software Development in One Week](https://news.ycombinator.com/item?id=47890302) | 32 | 24 | 2026-04-24 |
| [Ask HN: Are PRs still the right way to review AI written code?](https://news.ycombinator.com/item?id=50780860) | 31 | 49 | 2026-12-06 |
| [Ask HN: What tools are you using for AI-assisted code review?](https://news.ycombinator.com/item?id=48587808) | 26 | 31 | 2026-06-18 |
| [Orchestrating Claude Code Agents: The Chief of Staff Pattern](https://news.ycombinator.com/item?id=49772806) | 25 | 23 | 2026-09-20 |
| [What Ralph Wiggum loops are missing](https://news.ycombinator.com/item?id=46750937) | 25 | 25 | 2026-01-25 |
| [Treat your coding agents like developers](https://news.ycombinator.com/item?id=48025013) | 24 | 16 | 2026-05-05 |
| [$85,000 in tokens later: What I learned from scaling agentic coding at Lovable](https://news.ycombinator.com/item?id=48789042) | 21 | 55 | 2026-07-04 |
| [The End of Code Review: Coding Agents Supersede Human Inspection](https://news.ycombinator.com/item?id=48649183) | 20 | 18 | 2026-06-23 |

</details>



## Comments

### @zlareb1 (2026-12-16)

Run coordination is on main. It covers sections 2, 3, 4, 5, 7 and 8 of this issue, and section 11 as a guide; sections 1, 6, 9 and 10 stay in #3462 and #3463. The new ops are [experimental](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/reference/status.md#operations). The commands, outputs and code below are copied from the docs and examples on main; links are pinned to 6f1aa8f.

Walkthrough: [Coordinate parallel coding agents on one repository](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/use-cases/parallel-coding-agents.md).

## Use cases, with examples

### 1. See every agent session at once (section 2)

A developer runs three sessions in three worktrees of `acme/api`, in Claude Code and Codex. Without a board, the only way to find the session stopped at a permission prompt is to visit each terminal.

```bash
loom runs                        # your active runs, one row a run
loom runs --watch                # the same, every 10 seconds
loom runs --all --state waiting  # with others' runs, only those waiting on a person
loom runs show <run>             # one run: goal, state, checks, requirements, intents, questions
```

```text
acme/api
RUN          WORKTREE    STATE                                              CLIENT       BRANCH     CHECKS
cc-1a2b3c4d  ~/wt/api    Waiting on you: permission prompt shown 5 min ago  claude-code  fix/retry  pytest failing, 3 in a row; ruff passing
cx-99887766  ~/wt/api-2  Working: last activity just now                    codex        main       -
1 run by others on acme/api: --all shows them
```

The Runs page's **Active** tab shows the same rows, and the sidebar's **Runs** badge counts the runs that need you: a question, a permission prompt, a task blocked on a person, or a stuck run. Inside a session, `/clickhouse-loom:loom-runs` (Claude Code) or `$loom-runs` (Codex) prints them.

How it helps: one list answers "which session waits on me, which is stuck, which checks fail" across clients and worktrees. A run reads stuck when it reports nothing for `run_stuck_idle_seconds`, or when the same check fails `run_stuck_fail_streak` times in a row. [Active runs](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#active-runs)

### 2. Two agents about to change the same code (section 5)

A Codex session on `feat/invoice-rename` changes `billing.models.Invoice`. A Claude Code session is about to edit a file that calls it. Before that edit, the plugin tells the second agent:

```text
Loom: your other codex run on branch feat/invoice-rename (active 2 min ago) is changing `billing.models.Invoice`, which this file calls. Keep going unless your edit changes `Invoice`'s signature or how this file calls it. If it does, tell your person first and name that run.
```

Two runs that edit the same file are told so in any repository; a symbol the file calls needs the repository in the code index. When the other run belongs to a teammate whose namespace you do not read, the line names nothing of it:

```text
Loom: Another active run on this repository is changing `billing.models.Invoice`, which this file calls (details hidden). Keep going unless your edit changes `Invoice`'s signature or how this file calls it. If it does, tell your person first that another run is changing `Invoice`. Maintainers of acme/api can see which run.
```

An orchestrator or SDK client calls `run.intent` with paths, symbols or a diff. The answer lists each overlap as `same_path`, `same_symbol` or `radius` (a symbol the file calls), and a declared call also returns the run's files that changed on trunk since its base commit.

How it helps: the collision shows up before the edit instead of at merge. Nothing is locked. The agent keeps going unless its change touches the other run's work, and then tells its person. The hook waits at most 800 ms and never stops an edit; an operator turns it off with `run_intent_hook_enabled`. [Before an edit](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#before-an-edit)

### 3. Why does this line exist? (section 3)

A reviewer reads a rounding rule that looks wrong:

```bash
loom why src/billing/rounding.py:40-60 --repo acme/api
```

```python
answer = await agent.code.why("src/billing/rounding.py", 40, 60)
```

It names the merged pull requests that last changed those lines, most lines first. Each comes with its linked runs: the goal, the summary, the requirements and whether each is covered, the checks, and the decisions the run recorded. On the dashboard, **Why** on a step of a merged PR's review brief shows the same. With no linked run the reader may see, it prints "No run you can read is linked. Runs are shared through a team namespace or a grant." With PR history off, it prints "PR history is off on this deployment: an operator sets LOOM_CODE_PR_HISTORY_ENABLED=true."

How it helps: the reviewer gets what the agent was asked to do and what it checked from the line itself, without finding the person who ran the session. A squash merge keeps the link: a PR resolves to its runs by `Loom-Run:` trailer, commit, branch or PR number. [Why a line exists](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/code-index/history-and-prs.md#why-a-line-exists)

### 4. Review a pull request with its evidence (sections 3 and 8)

```bash
loom runs --pr 812 --repo github.com/acme/api   # the runs that produced PR 812, with their state and checks
loom call code.review_brief pr_number=812 open=true --namespace <code-namespace>
```

On the dashboard, **Go to PR** in a repository's header opens the review brief, for an open PR too. The brief lists up to ten linked runs. Each has its summary (`done`, `dropped`), its requirements with `covered` true or false, and its checks by name with the newest result, the failure streak and the requirements each check named.

How it helps: before reading the diff, a reviewer sees which requirements have no passing check and which tests kept failing in the session. [Runs linked to a PR](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/code-index/history-and-prs.md#runs-linked-to-a-pr)

### 5. CI adds its checks to the runs behind a PR (section 8)

The plugins report checks without setup, from the commands a session runs: the summary lines of pytest, unittest, vitest, ruff and mypy, and the exit status of `go test`, `cargo test`, `npm test`, `tsc`, `eslint`, `make test` and the others listed in the docs. A CI job adds its own:

```console
$ loom runs --pr 851 --repo github.com/acme/api --json
$ loom call run.progress namespace=<namespace> run_id=<run_id> checks:='[{"check_id":"build-4821-pytest","name":"pytest","result":"pass","command":"pytest -q","summary":"212 passed","source":"ci","requirement":"R2"}]'
```

A `check_id` derived from the build stores one check when the job runs again, and a check lands on a closed run too.

How it helps: the brief and `loom why` show the session's checks and CI's side by side, each marked by `source` (`hook`, `agent` or `ci`), against the same requirements. [Checks](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#checks), [Post checks from CI](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/guides/grade-runs-from-ci.md#post-checks-from-ci)

### 6. Catch up after time away (section 4)

Back after a week, a developer runs this in the checkout:

```bash
loom catch-up src/billing/                # what merged here since you last caught up
loom catch-up src/billing/ --no-remember  # the same, keeping no position
```

```python
await agent.code.catch_up(prefix="src/billing/", remember=True)
```

It lists the PRs merged in that folder since the last catch-up there, oldest first and grouped by module. Each PR comes with its review brief's headline, the changed definitions others call most, the linked runs, their checks and their decisions. At a terminal it keeps the newest PR as the developer's position, so the next catch-up starts after it; in an agent's shell it keeps none unless asked. The repository's **Catch up** tab lists the same, with **Mark as caught up**.

How it helps: a person reads what agents merged in their area as a short list with its reasons, not as the full log. [Catch up on an area](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/code-index/history-and-prs.md#catch-up-on-an-area)

### 7. An unattended agent needs a decision (section 7)

A nightly job reaches a choice it should not make alone:

```python
async with agent.run_scope(goal="Migrate the billing job") as run:
    q = await run.ask(
        "Which retry policy should the billing job use?",
        [
            {"id": "a", "label": "Exponential backoff", "why": "Fewer duplicate charges"},
            {"id": "b", "label": "Fixed 30 s", "why": "Simpler to reason about"},
        ],
        recommended="a",
        recommended_reason="The upstream rate-limits bursts.",
    )
    await q.wait()  # until it is answered, settled or dismissed
    if q.status in ("answered", "settled_by_precedent"):
        policy = q.label
```

The run reads waiting on a person until someone answers. The question shows on the Tasks page's **Questions for you** tile and in the header's task bell, and a Claude Code session start tells the person, at most once a day:

```text
1 agent question for you in questions-my-team: answer it in the Loom dashboard or with `loom questions`.
```

**Accept recommendation** on the Tasks page answers it, or a terminal:

```bash
loom questions                              # the open questions for you, oldest first
loom questions show 1a2b3c4d                # the question, its numbered options, links and precedents
loom questions answer 1a2b3c4d recommended
loom questions answer 1a2b3c4d other --text "Retry twice, then page the on-call."
loom questions dismiss 1a2b3c4d --reason "Settled in the design review."
```

The answer is recorded as a decision under the asking run, with the chosen option, the alternatives and how it was answered. A later question that a person already decided returns `settled_by_precedent` and asks nobody (`question_precedent_min_similarity`; an answer an agent gave counts only with `question_precedent_from_agents`).

How it helps: the agent waits for a person instead of guessing, the person answers from the surface at hand, and nobody is asked the same question twice. [Questions](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/tasks-and-decisions.md#questions)

### 8. An orchestrator watches its workers (sections 2, 7 and 8)

`examples/run_coordination_loop.py` is a worker and an orchestrator. The worker opens a run with its task's requirements, reports checks against them and asks a question:

```python
async with agent.run.scope(
    goal="Fix the flaky upload test", task_id=TASK_ID, requirements=REQUIREMENTS
) as run:
    await run.progress(doing="Reproducing the flaky upload test")
    await run.check(
        "pytest",
        "fail",
        command="pytest tests/test_upload.py",
        summary="1 failed: test_upload_after_restart",
        requirement="R1",
    )
```

The orchestrator polls every 5 seconds for the runs that are stuck or wait on a person, with a one-hour idle window because a build can run for 40 minutes:

```python
answer = await agent.run.active(
    namespaces=namespaces, states=WATCHED, stuck_idle_seconds=IDLE_SECONDS
)
now = {r["run_id"]: f"{r['state']} ({r['reason']})" for r in answer.get("runs", [])}
```

How it helps: one call tells the orchestrator which workers need attention and why, and the orchestrator decides what to do. Loom acts on none of them. [`run.active`](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/reference/operations/run.md#runactive)

### 9. Commits name the run that made them (section 3)

```bash
loom git-hook install          # the checkout in the current directory; --path DIR for another
export LOOM_RUN_ID=triage-1234
git commit -m "Retry the export on a timeout"
git log -1 --format=%B         # ends with: Loom-Run: triage-1234
loom git-hook uninstall
```

In Claude Code the plugin sets `LOOM_RUN_ID` for the session, so with the hook installed every commit the session makes names its run. The trailer is opt-in: without it, PRs still resolve to runs by the commits, branch and PR number the plugins report. [The Loom-Run trailer](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#the-loom-run-trailer)

### 10. Post a finished task's result to its issue (section 11)

A guide and an example receiver post a finished task's result to its tracker issue: [Post task results](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/guides/post-task-results.md), `examples/task_result_receiver.py`. Loom itself writes to no tracker.

## Sections and ops

| Section | On main | Use cases |
| --- | --- | --- |
| 2. One view of every active agent | `run.active`, `run.get`, the Runs page's **Active** tab, `loom runs` | 1, 8 |
| 3. Runs joined to commits and PRs | run links resolved by trailer, commit, branch or PR number; `code.why`; linked runs in `code.history` and `code.review_brief`; `loom git-hook` | 3, 4, 9 |
| 4. Keeping up with code agents wrote | `code.catch_up`, the **Catch up** tab, `loom catch-up` | 6 |
| 5. Warn parallel agents before they change the same code | `run.intent`, the plugins' hook before an edit | 2 |
| 7. Questions an agent needs a person to answer | `question.ask`, `question.answer`, precedents, `loom questions`, the **Questions for you** tile | 7, 8 |
| 8. Evidence of what an agent checked | checks on `run.progress` and `run.complete`, requirements on `run.begin`, coverage in `run.get` and `code.review_brief` | 4, 5, 8 |
| 11. Agent tasks synced with the team's tracker | a guide and an example receiver | 10 |

## Setup

- A Loom token, plus the Claude Code or Codex plugin, or the Python SDK. With a plugin, runs, checks, commits, intents and question notices need no extra step.
- Warnings about the callers of a changed symbol need the repository in the code index.
- `code.why`, catch-up and the runs of merged PRs need PR history (`LOOM_CODE_PR_HISTORY_ENABLED=true`).
- Six live settings sit in Admin → Deployment settings: `run_stuck_idle_seconds`, `run_stuck_fail_streak`, `run_presence_scope`, `run_intent_hook_enabled`, `question_precedent_min_similarity` and `question_precedent_from_agents`.

[Before you start](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#before-you-start) lists the full requirements.

## Who sees what

A run is read in full only by readers of its namespace, or through a grant. A repository's maintainers see presence: that the run is active, its person, client, branch, checks and requirement coverage, but not its goal, summary or replies. Presence is scoped by `run_presence_scope`, and a person turns it off with the plugin's `run_presence` option or `LOOM_RUN_PRESENCE=off`. Other readers of the repository get an overlap warning that names nothing of the other run (use case 2). Code written while a session is off the record is never sent to `run.intent`. [Who sees a run](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/features/runs.md#who-sees-a-run)

## Limits

- Loom reports what runs do. It never stops, assigns or messages an agent.
- Claude Code and Codex report everything above. Codex reaches `question.ask` by name through `loom_op`, because its MCP mount lists only the `coding` toolset.
- Cline begins a run, reports prompts and records first-edit intents. It has no turn end, so its runs close through the idle sweep.
- Copilot, Cursor and MCP-only agents do not show on the board unless they call `run.begin` and report progress.
- Section 11 is a guide only: Loom does not post to a tracker itself.

Architecture: [run-coordination.md](https://github.com/ClickHouse/loom/blob/6f1aa8ff15c2ce37b280cba8284f922b2f862876/docs/architecture/run-coordination.md). Pull requests: #3820, #3821, #3845, #3847, #3864, #4013, #4014, #4020, #4036, #4087, #4093, #4104, #4148, #4165, #4166, #4170, #4171, #4175, #4202, #4206, #4210, #4241, #4243, #4245, #4248, #4264, #4276, #4285, #4298, #4303, #4308, #4311, #4315, #4317, #4321, #4337, #4341.


