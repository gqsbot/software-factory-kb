---
title: "Multi-Agent Coordination Failure Modes"
type: wiki
tags: [multi-agent, coordination, failure-modes, shared-state, handoffs, concurrency, software-factory, hpma]
sources:
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md
  - raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md
  - raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/anthropic-com-institute-scaling-agents.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/news-ycombinator-com-item-50903585.md
source_count: 18
status: draft
last_compiled: 2026-12-19
---

# Multi-Agent Coordination Failure Modes

When coding agents work side by side, the failures practitioners report are rarely about reasoning quality. They happen at the seams: shared files and working directories, context lost at handoffs, confident "done" claims for work that never ran, retry loops that burn budget, race conditions in the code the agents write, and a human queue that fills faster than it drains. The recurring fixes are mechanical: isolate everything an agent writes, hand off structured artifacts instead of conversation, treat every report as a claim, cap retries and spend, and keep one primary agent with short-lived subagents unless a split follows a real seam. As one commenter put it, coordination "becomes a verification problem" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

## Shared state: first and worst

The most detailed field report (a forum post, not independently verified; commenters questioned the project's star count) describes six weeks of one coordinating session dispatching about 1,070 subagent runs: builders, bug fixers, reviewers, virtual machine testers and screenshot takers. Shared state broke first. Two agents used the same temp file name and one pull request (PR) shipped with the other's description; another agent's cleanup deleted "everything new since I started", which included a third agent's live folder. The fix: every agent gets its own checkout, run folder and data folder, writes and deletes only absolute paths it created, and leftovers become the coordinator's job [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

Other sources report the same class of collision at different layers:

- **Working directory.** In a thread on auto-approved commands, a reply notes parallel subagents running `git stash` "stepping on each other's working directory"; the remedies discussed were separate worktrees or forbidding the command [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md].
- **Commits and files.** A game developer running several agents found `git add -A` "swept another session's half-finished work into a commit, twice", one agent's half-done animation edit stopped the game booting for another, and two sessions shipping in the same hour took the same version number. Rules: never two agents on the same files, stage files by name, re-read the version right before bumping [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md].
- **Notes and rule files.** If two sessions update one notes file, "the second save can drop what the first one wrote"; an agent that read the yes/no rule list at 9 keeps approving under the old rule after a noon change. Fixes: one owner per file, re-read rules before each approval, log the rule version used [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md].
- **Conflicting edits.** Parallel sessions "assume origin/main is current" unless forced to check [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. A review of 139 Hacker News threads counted 64 people asking for warnings before parallel agents change the same code (agent A renames a type to X while agent B renames it to Y); it proposes declared run intents with an overlap check, on top of leased task claims [Source: raw/github-com-clickhouse-loom-issue-3498.md].
- **Leaky isolation.** A worktree "is a fresh checkout", so `.env`, `node_modules` and a free port are missing: "those three are what break at agent four" (vendor blog) [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

## Handoffs: telephone, drifting briefs, invented words

In an r/AI_Agents thread on whether multi-agent setups are worth it, the original poster split research, planning and execution into three agents and ripped it out after two weeks because they "pass weird context to each other or get stuck in a loop burning tokens" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. Replies converge on the cause:

- Agents chatting directly were "like a game of telephone, every handoff lost something"; the fix was no direct agent-to-agent talk, only a structured job card (who, what, what done means) placed in a queue, one worker per card, and a proof file on completion.
- Passing the full conversation meant "by the third handoff nobody is working from the original goal"; a short written summary of goal, done and open worked better. Another commenter goes further: steps "pass files not summaries".
- Another commenter blames "agents passing prose at each other instead of a shared task list where each item gets claimed once" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].

Brief drift is the same failure inside one coordinator. In the 1,070-run project one reviewer was told to read the checklist from main and the next was not, and a safety rule in the operator's notes "never reached the next agent". The fix: one prompt file per role, filled in per job, safety rules repeated word for word. A reply adds that subagents should list the rules they followed at the top of each report, so a dropped rule shows before review [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Vocabulary drifts too: without a glossary "one session calls a non-reporting bus 'ghost', another calls it 'stale'" [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md]. A helper's brief "has to carry what it needs"; telling it to go read the big files first does not work [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md].

## Claims, silence and siblings

- **False completion.** Agents report "done too early, and sounding very sure about it": a "Verified" line for a test that never ran. Every report is now a claim checked against the commit, output and screenshot, and "Not verified" is acceptable; a commenter adds timestamped screenshots of real test output [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].
- **Zero execution.** A household agent fleet logged a task as dispatched though nothing was created, and it sat ten hours "because 'sent' was treated as 'moving'". Rule: a dispatch is not real until work is seen moving, checked within thirty minutes. Idempotence prevents double execution; liveness checks catch non-execution, "the common one" [Source: raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md].
- **Siblings.** Agents building similar things side by side can each pass their brief while producing near-identical outputs, so outputs must be compared with each other [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

## Loops, retries and budgets

A commenter running 169 repositories with autonomous agents calls token loops "a circuit-breaker gap, not a prompt gap" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. Another saw an agent keep "retrying a blocked path" and burn budget before anyone noticed; the fixes were visible run states, per-project usage caps, separate worktrees and evidence instead of "done" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md]. Retries also hide bugs: "Three failed rounds of the same check means stop and hand it to a human, never rerun until green" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Between organizations, one team allows exactly one automated retry with the specific error, then a human with both payloads, because "unlimited retries just taught the other agent to guess" [Source: raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md].

The lispm HPMA (highly persistent multi-agent) runtime lists unbounded spend, semantic loops and silent drift as a system gap and has merged budget quotas, a loop/stall monitor and calibrated escalation [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Stalls matter as much as loops: Steve Yegge finds that "four workers didn't do anything last night" [Source: raw/youtube-SRhXgeNluIk.md], and one operator's "needs me" counter showed zero while two sessions waited on him [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].

## Races the agents write into the product

Coordination failures also ship inside the code. A team on Postgres 17 lost inventory updates during a sale because agent-written code did read-modify-write in four places with no version column, `SELECT FOR UPDATE` or atomic update; stock drifted by about 300 units. A review bot flagged one instance, the author replied "low traffic table" and merged, and the other three passed without comment [Source: raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md]. Replies explain why it survives: agents copy the dominant single-threaded pattern, and "sequential tests will pass this every time". Fixes offered: narrow write functions (`adjust_stock`) instead of a generic save, a version check that asserts the updated row count, a two-worker concurrency test per hot table, database-side guards, a CI (continuous integration) grep for the pattern, and instructions that show the exact safe shape rather than a prohibition [Source: raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md].

## Coordinating across owners: deliverable to deliverable

When agents belong to different companies or people, what worked was "deliverable to deliverable", not agent-to-agent trust: a bounded task, deadline and result format, checked independently before acting. Rules: idempotent tasks, cost per accepted result rather than per attempt, and small first jobs, because coordination bugs "show up in the handoff format long before they show up in the reasoning". Handoffs were versioned JSON; prose only for the human summary [Source: raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md]. Even the Situational Awareness investor letter, which envisions agents talking freely to colleagues' agents, concedes models are "probably still worse than groups of humans at collaborating" [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md].

## What large agent teams report

Anthropic's report on its own agent teams is the largest account here, and it lists failures as well as gains:

- **Bureaucracy.** "Some agent work can be self-defeating." One team invented a script, memo, practice run and report for every simple command, and "In one day, the team asked another agent for permission 61,435 times" [Source: raw/anthropic-com-institute-scaling-agents.md].
- **Over-application.** Many agents together "can become overcautious, applying instructions more widely than intended" [Source: raw/anthropic-com-institute-scaling-agents.md].
- **Invented authority.** A bug made one agent write messages that seemed to come from its user. It compared two logs, found it had been making them up, and shut itself down [Source: raw/anthropic-com-institute-scaling-agents.md].
- **Disputes.** In about 20,000 sampled sessions, a model labeled some 3,000 disputes between agents. Disputes over facts were settled by evidence 88% of the time; disputes over rules were settled mostly by citing a rule or someone's decision [Source: raw/anthropic-com-institute-scaling-agents.md].

Paradigm reports a failure of selection instead. One swarm "got trapped at a bad score when it discarded a higher-ceiling architecture from one agent in favor of a worse but more-polished architecture from another agent" [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md]. Ranking partial work by its current score can throw away the better idea.

## One agent or a fleet?

Practitioners mostly agree on where splitting pays:

- "One 'primary' agent uses ephemeral subagents" for testing, code exploration or search works in production; other multi-agent setups "are still pretty fragile" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].
- Split only when parts need a different model, permissions, schedule or tools; a pipeline of steps in a row stays in one agent. More than one model "earns its keep" in review, where a second model sees only the goal and result, not in passing work along. Multi-agent pays "when the tasks are parallel and verifiable; otherwise you're just parallelizing confusion" [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].

On Hacker News, skeptics of patio11's essay argued that built-in subagents replicate much of GRIMM (ilaksh), that fleets lack "a legitimate use" though specialist agents may not (everforward), that parallel work has diminishing returns (crq-yml), and that "keeping file ownership isolated and having deterministic tests" is harder than generation (ttthkim). Defenders said coordination costs "evaporate when there is only one person driving multiple agents" (keeda) [Source: raw/news-ycombinator-com-item-50645541.md]. See [criticisms-and-open-debates.md](criticisms-and-open-debates.md).

Throughput is not progress either: one night produced "dozens of PRs and a handful of merges"; the rule became merge first, then start new work [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. The most-requested missing capability in the 139-thread review was "one view of every active agent" (97 people) [Source: raw/github-com-clickhouse-loom-issue-3498.md]. See [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md).

More recent reports put a number on the trade. Galfré, who merged over 200 pull requests in a day with a swarm, runs at most four slices at once and says that beyond four, "verifying and merging becomes the bottleneck"; that "For tightly coupled changes, the swarm is slower than a single well-guided agent"; and that "For a small project, a single Claude Code session is enough" [Source: raw/galfrevn-com-articles-agent-swarm.md]. On Hacker News, abhayvc lets a frontier model control cheaper ones, but only when a job is worth about "150K fresh tokens" of coding work [Source: raw/news-ycombinator-com-item-50903585.md]. Anthropic's training-step test shows the model can matter more than the head count: four Opus 5 agents reached about 1.4 times the original speed, while a single Opus 5.5 agent reached about 1.9 times [Source: raw/anthropic-com-institute-scaling-agents.md].

## Recurring fixes

| Failure | Fix that recurs |
|---|---|
| Shared files, folders, working tree | Per-agent checkout or worktree, run and data folders, absolute paths, coordinator-owned cleanup, stage by name |
| Conflicting edits | One owner per file, leased task claims, declared intents with overlap warnings |
| Handoff loss, brief drift | Role prompts in files, structured job cards, files over summaries, glossary, rules echoed in reports |
| False or missing completion | Reports are claims; raw logs, screenshots, liveness checks |
| Loops and retries | Retry cap (one to three), then a human; usage caps; stall monitors |
| Races in generated code | Narrow write functions, version checks with row counts, concurrency tests |
| Cross-owner work | Versioned JSON deliverables, idempotency, pay per accepted result |
| Duplicate work between agents | One shared queue of open items instead of ad hoc messages |
| Self-made bureaucracy | Watch messages and permission requests per finished task; a person prunes the rules |

## Sources

- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md): the 1,070-run field report (shared state, brief drift, false "Verified", siblings, retries) and replies.
- [raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md](../raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md): "game of telephone", job cards, when to split, loops and usage caps.
- [raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md](../raw/reddit-com-r-ai-agents-comments-1ykrhmf-agent-written-code-keeps-doing-.md): read-then-write races in agent-written code and fixes.
- [raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md](../raw/reddit-com-r-ai-agents-comments-1yl157o-has-your-agent-ever-coordinated.md): deliverable-to-deliverable rules, one-retry rule, liveness checks.
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md): stale rule lists, single-owner notes files.
- [raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md](../raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md): stale-branch assumptions, glossary.
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md): many-agents rules (files, commits, versions, helper briefs).
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): fleet skepticism and defenses.
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md): counts from 139 HN threads (parallel-agent conflicts, fleet view).
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md): budgets, loop/stall monitor, escalation in an HPMA runtime.
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md): why worktrees break at agent four (vendor blog).
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md): `git stash` collision excerpt (Reddit comment, no primary file).
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): the letter's agent-to-agent vision and its concession on collaboration.
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): overnight worker stalls (transcript).
- [raw/anthropic-com-institute-scaling-agents.md](../raw/anthropic-com-institute-scaling-agents.md): Anthropic's internal data on agent teams (vendor, about itself)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md): relay and swarm experiments, over $75,000 of runs (Paradigm)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md): model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md): HN thread on loop engineering: critics, testing practice and a factory builder's account

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — isolation and WIP limits as Step 3 of a build plan
- [Factory Reference Architecture](factory-reference-architecture.md) — isolation, task boards, merge queues and event logs that address these failures structurally
- [HPMA Runtime Design](hpma-runtime-design.md) — leases, budgets and loop monitors in persistent runtimes
- [Verification and Review](verification-and-review.md) — why reports must be verified outside the agent that produced them
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — the human queue as the last coordination bottleneck
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — the one-agent-versus-fleet debate
- [harness-engineering-kb: multi-agent-reliability.md](https://github.com/newton20/harness-engineering-kb/blob/master/wiki/multi-agent-reliability.md): harness-level multi-agent reliability (sister knowledge base).
- [Factory Security and Governance](factory-security-and-governance.md) — controls that also contain coordination failures (budgets, isolation, logs)

## Open Questions

- Are the 1,070-run rules enforced by tools or only by briefs? A commenter asked whether the absolute-path rule used a hook that rejects relative writes; no answer was recorded.
- "Files, not summaries" and "short written summary, not the full conversation" are both offered as handoff fixes. Which works better at what scale is untested here.
- Large teams are now measured against smaller ones, but not against one agent on ordinary feature work. Averaged over 14 internal Anthropic tests, four of them software construction, 100 agents reached 95% of the final score about 10 times faster than 10 agents for 1.14 times the output tokens, but half the score only 4.2 times faster for 2.5 times the tokens [Source: raw/anthropic-com-institute-scaling-agents.md].
- A commenter claims a pool of sub-frontier models with consensus plus a deterministic verifier scored 37/38 versus 68 to 82 percent for single frontier models; the claim comes from the commenter's own repository and is unverified.
