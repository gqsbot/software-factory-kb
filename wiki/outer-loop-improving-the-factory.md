---
title: "The Outer Loop: Improving the Factory"
type: wiki
tags: [software-factory, outer-loop, observability, evals, agent-as-judge, skills, governance, metrics]
sources:
  - raw/youtube-tnokpn0xs8c.md
  - raw/docs-warp-dev-platform-software-factory.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/youtube-7_kbBlaCQ9k.md
  - raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md
  - raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/agentrail-co-software-factory.md
  - raw/github-com-svg153-canvas-software-factory-issue-470.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/github-com-clickhouse-loom-issue-3498.md
  - raw/drawsolve-com-blog-building-with-ai.md
  - raw/budivoogt-2131128360344473939.md
  - raw/claude-dev-blog-our-prs-doubled-every-45-days.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/news-ycombinator-com-item-50903585.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/hexudong08-2133446344727462307.md
  - raw/UberEng-2133247173173408237.md
  - raw/hexudong08-2132838435173843139.md
  - raw/jmwind-2133007274528379291.md
source_count: 30
status: draft
last_compiled: 2026-12-19
---

# The Outer Loop: Improving the Factory

The inner loop ships software; the outer loop improves the factory that ships it (Warp's phrasing, as recorded in the research dump [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]). Across sources the outer loop has the same parts: trace and measure every run, use agents to find where runs loop, stall or waste tool calls, route those findings to a human, and land the fix in the strongest shared layer available (code structure, lint, tests, then skills and rules) so it applies to every future run. Florian Buetow puts it as the second of a factory's two purposes, next to governance: "control over improving the factory" [Source: raw/youtube-tnokpn0xs8c.md]. He also argues it is the part current factory products build least [Source: raw/youtube-tnokpn0xs8c.md].

## Three meanings of "outer loop"

The term is overloaded, and sources mean different things by it.

- **Improving the factory.** Warp's docs separate an inner loop that ships from an outer loop that improves the factory [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]; the fetched Warp page lists Scorers, Benchmarks and Self-improvement under "Evaluate and improve factory work" [Source: raw/docs-warp-dev-platform-software-factory.md]. This is the house meaning in this knowledge base.
- **Event-driven work from connected tools.** Lauren Tan calls Grok Bot good at "the outer loop": plugging into Slack, Datadog, Sentry and similar tools, gathering information and kicking off cloud agents through routines [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md].
- **Release velocity.** Snowflake's Vivek Raghunathan defines the inner loop as code from a developer's workspace to main, and the outer loop as how fast code in main gets released [Source: raw/youtube-dx9WXeDSg7I.md].

Iusztin's "self-improving" stage is a fourth variant: monitoring and incident response feed production signals back into triage as new work [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. That improves the product, not the factory. When reading a source, check which loop it means.

## Why the factory needs its own loop

Buetow argues "a software factory is built on the premise of being able to measure everything", and that centralizing runs is what lets you see "which agents work really well", which skills and policies help, and which ones cause agents to loop or make tool calls "they don't need to make" [Source: raw/youtube-tnokpn0xs8c.md]. His complaint about current products is that most "are too light on the evaluations of improvement part" and look like Claude Code ported to the cloud [Source: raw/youtube-tnokpn0xs8c.md]. JetBrains CEO Kirill Skrygan describes the goal as a "live software factory": you gate, approve, reject and correct, and it keeps getting better [Source: raw/youtube-hk0wDHSJ8nA.md].

The payoff can exceed model upgrades. Microsoft's dotnet/runtime data, as reported by Firecrawl, shows adding a `.github/copilot-instructions.md` file and firewall configuration moved agent success from 41.7% to a sustained 71%, "a bigger gain than any model upgrade in the same period" [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Iusztin's diagnosis points the same way: "When the loop keeps failing, the root cause is almost always missing plumbing, not the agents" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. OpenAI's Codex team, quoted by Birgitta Böckeler, treats every struggle as a signal to find the missing tool, guardrail or document and feed it back into the repository [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md].

## Step 1: record everything

The loop needs data from every run. Buetow's minimum is an OpenTelemetry service and trace logging of all inputs and outputs, stored in one object store that also holds agent definitions, skills and policies [Source: raw/youtube-tnokpn0xs8c.md]. AgentRail's core loop ends with "the ledger records outcomes and cost" [Source: raw/agentrail-co-software-factory.md]. Loom attaches the checks a run made (name, command, result, requirement covered) to the run and to the PR it produced [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Warp tracks spend, efficiency, PR productivity, autonomy and adoption per factory [Source: raw/docs-warp-dev-platform-software-factory.md]. Iusztin's point that "total cost is tokens × price, not model tier" (a weak plan made Sonnet out-cost Opus through retries) only shows up if cost is logged per task [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

Yegge's experience shows the cost of skipping this: stalled workers overnight, agents that "went way too fast" past human gates, and "Observability is always really hard" [Source: raw/youtube-SRhXgeNluIk.md].

## Step 2: agents read the traces, humans decide

Reading thousands of traces is itself agent work. Buetow's example: an agent that misread unclear tool instructions loops several times before getting a call right; a second agent scanning traces flags it, a human decides whether it is worth fixing, and the fix may be "as simple as updating a file that tells the agent exactly how to use that tool". The principle is "using an AI agent to direct your human attention" [Source: raw/youtube-tnokpn0xs8c.md]. Warp's Scorers "classify runs against your criteria" [Source: raw/docs-warp-dev-platform-software-factory.md]; AgentRail ships a "ledger-driven self-improvement" workflow that mines run outcomes to propose factory and workflow changes [Source: raw/agentrail-co-software-factory.md]; Loom flags runs that go idle or fail the same check repeatedly [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Yegge keeps one agent whose job is to look for stalled work nobody else is watching, and once brought in an outside model session to analyze the whole factory [Source: raw/youtube-SRhXgeNluIk.md].

Audits need deterministic counting. Orbi's author had three read-only Codex sessions audit 5,087 agent-written tests against a six-category rubric; read-only so a session could not edit a test to fit, and a script, not the agents, did the counting, because "in an earlier task one counted a 20-row table as 21". A blind second agent agreed on 46 of 57 sampled tests [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md].

Sample size is a real limit. Buetow notes that a skill that works four times in five may have a 20% failure rate or may just be unlucky; asking an agent to retro your own sessions leaves you without "enough data really to make a good judgment", which is his argument for pooling runs from many users in a factory [Source: raw/youtube-tnokpn0xs8c.md].

Two newer accounts describe the loop in production. Anthropic's runs every day: look at outcomes, compare them with eval baselines, and update the approval classifiers when something slips [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. At Pyn, an agent watches session recordings, finds where users struggled and fixes the problem; the instructions then change too, to keep similar problems out of new code. The author's rule for who may do that is "The loop cannot rewrite its own instructions", although "a supervisor loop can rewrite subordinate instructions" [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. A less guarded version: ttul's factory reads its own metrics, logs and Slack, and "The self-fix PRs automatically deploy" [Source: raw/news-ycombinator-com-item-50903585.md].

## Step 3: put the fix in the strongest layer

The most repeated practice is turning corrections into checks the next run cannot skip. Lauren Tan ranks where a correction can live, strongest first: the codebase and architecture (make the bad pattern impossible), static analysis (lint, compilers, CI), rules and skills, style guides and human review, and verification skills; a correction that lives only in chat "is invisible to the next session" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. In the livestream she adds that rules, skills and human review are "the most expensive parts of an agent loop", so fixes should move upward [Source: raw/youtube-7_kbBlaCQ9k.md].

Practitioners report the same move independently:

- "Every time a model slipped on an invariant twice, I deleted the reminder from prompts and wrote a test or schema check instead" (1,430-PR monorepo) [Source: raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md].
- "Every repeated comment is a rule nobody wrote down"; Qodo's fourth checklist question asks which three review comments the team repeats weekly and why they are not rules yet (vendor blog) [Source: raw/qodo-ai-blog-software-factory-checklist.md].
- After its audit, Orbi's `AGENTS.md` names forbidden test forms explicitly, because "the agent followed a concrete list far more literally than a principle" [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md].
- The 1,070-run author published 24 role prompts "each with the traps it hit" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

Kiro automates the capture. Every correction is already on a board item or PR, and "each time the Learn step runs, it reads them all and proposes changes to the existing skills", so learning covers the whole team rather than what one person chose to write down [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. OpenAI's harness also runs periodic "garbage collection" agents that look for documentation drift and architectural violations [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md].

> CONTRADICTION: Lauren Tan wants the repository locked down until bad code is "almost impossible" to write [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. Buetow found that his guardrails became "a blocker" for frontier models and that loosening them worked better, while keeping hard guardrails for cheaper models [Source: raw/youtube-tnokpn0xs8c.md]. Yegge describes "over fencing": agents piled up so many self-protective rules that they found "no legal work left" despite 2,000 open beads [Source: raw/youtube-SRhXgeNluIk.md]. A likely reconciliation is that deterministic checks on code are cheap to keep while prose rules accumulate, but no source tests this.

A simple routine for small teams comes from Anthropic's guide: every few weeks, have an agent read the review comments and reverts on the last 50 merged pull requests, find problems that came up at least twice, and propose a test, a lint rule or, failing those, one line for the review instructions [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. Pyn adds the opposite duty: "A loop has to be able to subtract", so some loop must be able to delete code, and old hooks should go as readily as new ones arrive [Source: raw/jonathannen-com-principles-of-loop-engineering.md].

## Step 4: share the fix with everyone

Centralization is what makes one fix count many times. Buetow: you gain "the ability to tweak one skill" and improve the workflow for everybody, with central control over skills, agent prompts, MCP access and agent identities [Source: raw/youtube-tnokpn0xs8c.md]. Kiro turns one person's successful experiment into a factory skill "so everyone gets it" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Warp declares workers, skills and MCP servers in definition files, and changes hosted on GitHub "go through pull request review like any other code"; teams start from the shared `warp/core@^1` component and tune it with parameters or overlays [Source: raw/docs-warp-dev-platform-software-factory.md]. Firecrawl recommends installing pinned skill versions fleet-wide so agents do not carry drifting local copies [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. At Grimm, a factory-wide policy change can be one English sentence to the manager, such as telling quick-fix agents to batch small PRs every few hours [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md].

Böckeler expects shared "harness templates" of guides and sensors, but predicts the same forking and synchronization problems service templates have [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]. Loom's HN survey found 100 people asking to "learn from repeated mistakes, and keep bad lessons out", which implies a review queue for lessons, not automatic adoption [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Warp's self-improvement feature likewise proposes "changes for review" rather than applying them [Source: raw/docs-warp-dev-platform-software-factory.md].

## Step 5: test changes before trusting them

A factory that logs everything can rerun old work under a new workflow. Buetow: "you can rerun everything in a software factory with a different workflow at any time", run two workflows in parallel on the same task, and let "opinionated ideas die quickly" [Source: raw/youtube-tnokpn0xs8c.md]. Warp Benchmarks "compare configurations on the same tasks" [Source: raw/docs-warp-dev-platform-software-factory.md]; the Beyond Coding host describes splitting factory workloads "similar to how I would do an A, B test" [Source: raw/youtube-hk0wDHSJ8nA.md]. Kiro gives the factory an internal edge build where it is allowed to make mistakes, so the team can see where it goes wrong before loosening review on main [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Canvas plans offline fixtures with negative controls for "evaluator failure, spec drift, stale evidence, budget exhaustion and repeated failure" [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md].

The same discipline applies to the factory's own instructions. Budi's audit prompt ends in "a blinded context ablation": pre-register a prune rule, export clean snapshots that differ only in the instruction text (full, pruned, minimal), "Run 3 fresh isolated replicates per condition", grade with automated checks plus "a separate-family blinded judge", delete whatever fails the rule, and "turn recurring failure modes into tests or lints, never new prose" [Source: raw/budivoogt-2131128360344473939.md].

Rules can be tested by removing them. When a new model ships, Xudong turns harness rules off one at a time and reruns the same tasks: "If results don't get worse, the rule goes" [Source: raw/hexudong08-2133446344727462307.md]. Larger tests exist too: Anthropic tuned and tested its approval classifiers on past changes, with a set held out, before letting them approve anything [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md], and Uber reruns 1,075 past tasks to compare models, now in under 2 hours per model instead of about 3 days [Source: raw/UberEng-2133247173173408237.md]. Small tests can mislead. Iusztin ran each setup three times, and Xudong labels a comparison of prompt packs "3 tasks, one run each" and says to read the direction, not the decimals [Source: raw/hexudong08-2132838435173843139.md].

## What to measure

Sources converge on measuring human attention and stopped failures rather than output volume.

| Metric | Source |
|---|---|
| How often the factory needs a person, and whether for the right reason | Kiro [Source: raw/kiro-dev-blog-software-factory-human-attention.md] |
| Review rounds, human comments and override rate per change; zero rubber stamps on high blast-radius changes | Qodo (vendor) [Source: raw/qodo-ai-blog-software-factory-checklist.md] |
| "What it stops, not what it ships" | Qodo [Source: raw/qodo-ai-blog-software-factory-checklist.md] |
| Outcome-level goodput and supervisory effort rather than PR count | Canvas [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md] |
| Spend, efficiency, autonomy, adoption | Warp (vendor) [Source: raw/docs-warp-dev-platform-software-factory.md] |
| Cost per task and model mix ("can I use a cheaper model") | Buetow [Source: raw/youtube-tnokpn0xs8c.md] |
| Token "fuel efficiency" | Yegge [Source: raw/youtube-SRhXgeNluIk.md] |
| Merges, not PRs opened ("Throughput isn't progress") | 1,070-run coordinator [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md] |
| Reverts per 1,000 merged changes; share of past incidents the reviewer catches | Anthropic (vendor) [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md] |
| Agreement between the PR description and a blind reading of the diff | Pyn [Source: raw/jonathannen-com-principles-of-loop-engineering.md] |
| Incidents per 10,000 merged PRs | Shopify [Source: raw/jmwind-2133007274528379291.md] |

Snowflake's framing applies: "using tokens is not the goal" [Source: raw/youtube-dx9WXeDSg7I.md]. Patio11 warns adopters to "resist the temptation to root your local grader or Goodhart yourself" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md].

Rates per change need care. Under the Shopify chart, replies point out that splitting the same work into twice as many pull requests halves the rate with no change in safety, and one adds: "On-call doesn't feel incidents per PR. They feel incidents per week" [Source: raw/jmwind-2133007274528379291.md]. Anthropic's revert rate has the same denominator and leaves out fix-forwards [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Publish the absolute count and the typical change size next to the rate.

## Governance as a purpose

Buetow treats governance as co-equal with improvement: without a factory an organization has "absolutely no visibility" into which skills engineers install, which tools they use and how agents perform [Source: raw/youtube-tnokpn0xs8c.md]. The same records serve audit. Qodo's eighth question asks whether, for any merged change, the team can show what was required, what was checked, who approved and under which policy [Source: raw/qodo-ai-blog-software-factory-checklist.md]; AgentRail versions team policies and keeps an "earned-autonomy ledger" [Source: raw/agentrail-co-software-factory.md]. Governance mechanics are covered in [factory-security-and-governance.md](factory-security-and-governance.md).

## Limits

- **Model churn erases tuning.** Buetow notes a skill set found to work is superseded "three months later", and comparisons break because old runs are not rerun [Source: raw/youtube-tnokpn0xs8c.md]. DrawSolve's author cut an 89-step pipeline to 15 steps when new models made most of it obsolete [Source: raw/drawsolve-com-blog-building-with-ai.md]. See [entropy-model-churn-and-the-bitter-lesson.md](entropy-model-churn-and-the-bitter-lesson.md).
- **Accumulated rules rot.** Yegge's agents write every ruling into an append-only record "and nobody ever cleans it up"; he has to "aggressively slash" it, often with another model [Source: raw/youtube-SRhXgeNluIk.md].
- **Learning does not replace tacit knowledge.** Kiro says Learn turns corrections into skill changes, but most of what a good reviewer knows "still lives in people's minds" [Source: raw/kiro-dev-blog-software-factory-human-attention.md].

## Sources

- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — Buetow: governance and improvement as the two purposes, traces, agent-as-judge, tweak one skill for everyone, rerun workflows (transcript)
- [raw/docs-warp-dev-platform-software-factory.md](../raw/docs-warp-dev-platform-software-factory.md) — Metrics, Scorers, Benchmarks, Self-improvement, definition as code (vendor docs)
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md) — Warp's inner/outer loop line (WebSearch supplement)
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — Learn step, edge build, attention metric
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) — five-layer correction ranking, outer loop as connectors
- [raw/youtube-7_kbBlaCQ9k.md](../raw/youtube-7_kbBlaCQ9k.md) — rules and review as the most expensive parts of the loop (transcript)
- [raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md](../raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md) — guides and sensors, harness templates, garbage collection agents
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md) — repeated comments as rules, attention metrics (vendor blog)
- [raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md](../raw/reddit-com-r-chatgptcoding-comments-1ydo4qs-what-actually-kept-an-aiass.md) — slipped twice, write a test (forum post)
- [raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md](../raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md) — read-only audit, script counting, AGENTS.md concrete list (forum post)
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md) — Snowflake's release-velocity meaning of outer loop (transcript)
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md) — live, self-evolving factory; A/B testing workflows (transcript)
- [raw/agentrail-co-software-factory.md](../raw/agentrail-co-software-factory.md) — ledger, ledger-mining improvement workflow
- [raw/github-com-svg153-canvas-software-factory-issue-470.md](../raw/github-com-svg153-canvas-software-factory-issue-470.md) — goodput and supervisory effort, negative-control fixtures
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md) — missing plumbing, cost as tokens times price
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — observability pain, over-fencing, garbage dump of rulings (transcript)
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — instruction file beat model upgrades on dotnet/runtime; pinned skills (vendor blog)
- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md) — English policy changes in Grimm, Goodhart warning
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — role prompts with traps, throughput is not progress
- [raw/github-com-clickhouse-loom-issue-3498.md](../raw/github-com-clickhouse-loom-issue-3498.md) — check evidence per run, lesson review queue demand
- [raw/drawsolve-com-blog-building-with-ai.md](../raw/drawsolve-com-blog-building-with-ai.md) — scaffolding made obsolete by new models
- [raw/budivoogt-2131128360344473939.md](../raw/budivoogt-2131128360344473939.md) — blinded context ablation of instruction files (X post)
- [raw/claude-dev-blog-our-prs-doubled-every-45-days.md](../raw/claude-dev-blog-our-prs-doubled-every-45-days.md) — how Anthropic decides which PRs skip human review, with revert rates (vendor)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/news-ycombinator-com-item-50903585.md](../raw/news-ycombinator-com-item-50903585.md) — HN thread on loop engineering: critics, testing practice and a factory builder's account
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/hexudong08-2133446344727462307.md](../raw/hexudong08-2133446344727462307.md) — which harness rules to keep when models change (X post)
- [raw/UberEng-2133247173173408237.md](../raw/UberEng-2133247173173408237.md) — Uber's benchmark of 19 models on its own merged PRs (company engineering post)
- [raw/hexudong08-2132838435173843139.md](../raw/hexudong08-2132838435173843139.md) — small blind test of a prompt pack against a plain request (X post)
- [raw/jmwind-2133007274528379291.md](../raw/jmwind-2133007274528379291.md) — Shopify chart of PR velocity and incidents per 10k PRs (X post)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — when to turn on the outer loop (Step 5)
- [Factory Reference Architecture](factory-reference-architecture.md) — the observability and durable-state components the outer loop reads
- [Verification and Review](verification-and-review.md) — the inner-loop checks that corrections become
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — the codebase layer where the strongest fixes land
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — why tuned skills and rules decay
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — attention as the metric the loop optimizes
- [Economics, Org Change and the Human Role](economics-org-change-and-the-human-role.md) — cost and token transparency
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — small benchmarks that found harness additions did not help
- [Case Studies and Implementations](case-studies-and-implementations.md) — who runs these loops and at what scale

## Open Questions

- No source reports a controlled before/after measurement of an outer-loop change (for example, a skill edit) across many runs. The closest are the Microsoft instruction-file result, reported second-hand by a vendor, and Pyn's falling share of poorly described pull requests, which has no control group [Source: raw/jonathannen-com-principles-of-loop-engineering.md].
- How many runs are enough to judge a skill? Buetow raises the question but gives no threshold.
- Who reviews auto-proposed skill changes, and how are bad lessons removed? Kiro, Warp and AgentRail propose; none describes rejection or rollback rates.
- The Warp inner/outer loop quote comes from the research dump's search notes; the fetched Warp page does not contain it verbatim.
- Do deterministic checks also accumulate into over-fencing, or is that limited to prose rules?
