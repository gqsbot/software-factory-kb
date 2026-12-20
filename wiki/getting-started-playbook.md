---
title: "Getting Started Playbook: Building Your First Software Factory"
type: wiki
tags: [software-factory, playbook, methodology, hpma, getting-started]
sources:
  - raw/youtube-EbZHAgYglbw.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-LJawI1UspTw.md
  - raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md
  - raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/kiro-dev-blog-software-factory-human-attention.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md
  - raw/nowfound-app-launch-software-factory-security.md
  - raw/elsehow-cos-kit.md
  - raw/github-com-lispmachinelab-lispm-issue-221.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md
  - raw/piotr_minkowski-2125346335046119426.md
  - raw/galfrevn-com-articles-agent-swarm.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/addyosmani-2133821323004760171.md
  - raw/marcinperlak-2133181061953712202.md
  - raw/claude-dev-blog-rethinking-claude-code-best-practices.md
  - raw/ClaudeDevs-2133677663692947473.md
  - raw/jonathannen-com-principles-of-loop-engineering.md
  - raw/hkarthik-2133617899084685604.md
source_count: 30
status: draft
last_compiled: 2026-12-19
---

# Getting Started Playbook: Building Your First Software Factory

This playbook turns the knowledge base into an ordered build plan. The sources that report outcomes agree on one sequence: pick a narrow, repetitive kind of work; make the codebase trustworthy for agents; build one loop with an independent gate; only then add a queue, a coordinator and parallel agents; design where human attention goes; and add the improvement loop, security controls and (much later) persistence. Each step below names the minimum to build, the signal that it is working, and the article with the details. It is a synthesis across sources, not a recipe any single source published.

## Step 0: Pick one kind of work, not "a factory"

Linear's CEO frames factories as automations of a specific kind of work: "I want to automate bug fixing, so make a factory for that", or a maintenance loop such as removing feature flags engineers forget to clean up [Source: raw/youtube-EbZHAgYglbw.md]. Firecrawl's advice is the same at the gate level: pick the stage where agents produce the most rework and put one gate there, and skip the fleet and the orchestrator at first [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. Snowflake describes its own journey as crawl, walk, run through four phases (inner loop, release, product process, org) rather than starting with the reorganization [Source: raw/youtube-dx9WXeDSg7I.md].

- **Build:** a written definition of the work type, its trigger, and what "done" means.
- **Signal:** you can describe the factory in one sentence ("bug reports with a repro become reviewed PRs").
- **Details:** [what-is-a-software-factory.md](what-is-a-software-factory.md), [case-studies-and-implementations.md](case-studies-and-implementations.md).

Before building anything, check that you need it. Galfré, who runs a swarm daily, says "For a small project, a single Claude Code session is enough" [Source: raw/galfrevn-com-articles-agent-swarm.md], and in Paul Iusztin's 90 trials a bare setup scored slightly higher than a full factory configuration at about a third of the cost [Source: raw/pauliusztin_-2133497938533884308.md]. Run your chosen work type through a plain session first and keep the result as the baseline that the factory has to beat.

## Step 1: Make the repo trustworthy before making it parallel

The redreamality summary of Lauren Tan's talk is blunt: "Without trust, a hundred cloud agents just produce garbage" [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. The same summary describes a range of checks from tests that prove behavior up to formal methods such as Lean and TLA+ for business invariants [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. The App Vitals readiness episode opens on the motivating gap: code "generated 10x faster" but delivery "only speeding up by 10%" because review and release cannot keep up [Source: raw/youtube-LJawI1UspTw.md]. Two cheap habits recur from practitioners: keep a list of rejected ideas with reasons, "Otherwise you'll be rejecting the same ones forever" [Source: raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md], and turn recurring review findings into written rules, as Orbi did by expanding its AGENTS.md after an audit of agent-written tests [Source: raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md].

- **Build:** fast, trustworthy tests; lint and architecture checks for your rules; a short agent map (AGENTS.md or similar); a decision and rejected-ideas log.
- **Signal:** a failing check means a real problem, and agents stop reopening settled questions.
- **Details:** [agent-readiness-preparing-the-codebase.md](agent-readiness-preparing-the-codebase.md).

Addy Osmani gives a concrete test for a check an agent can rely on: it runs in one step, clearly passes or fails, says what went wrong, gives the same answer every time, and is fast enough to run often. For bug fixes, get a failing reproduction test before the fix [Source: raw/addyosmani-2133821323004760171.md]. To find what to fix first, Marcin Perlak's audit prompt asks an agent for at most five items, each with evidence of what it has already cost [Source: raw/marcinperlak-2133181061953712202.md].

## Step 2: One loop, one independent gate

Build a single agent loop for the chosen work type and put verification outside it. The generator must not grade itself: one HN commenter reports "much better reviews by wiping the context than by using the context that wrote the code" [Source: raw/news-ycombinator-com-item-50645541.md]. Treat every agent report as a claim. The builder who coordinated about 1,070 agent runs found "Verified" lines for tests that never ran, and now checks the commit, output and screenshot before merging, with "Not verified" accepted as an answer [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md].

- **Build:** plan-before-code for the agent, deterministic checks first, then a fresh-context reviewer agent, then a human for high-risk changes.
- **Signal:** the gate catches real defects, and you can name what each layer catches.
- **Details:** [verification-and-review.md](verification-and-review.md).

Make the gate mechanical where you can. With Claude Code, a stop hook that exits with code 2 sends the agent back to work; any other non-zero code lets it finish, a detail that replies to the guide's announcement also stress [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md] [Source: raw/ClaudeDevs-2133677663692947473.md]. Have a person approve the acceptance tests, then block the agent from editing them [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md].

## Step 3: Add a queue, a coordinator and a WIP limit

Only now add parallelism. @piotr_minkowski's factory shows the minimal shape: a scheduled job scans requirement issues, a planning agent breaks them down and sets dependencies, at most three issues run at a time, and coding agents write implementation plans before coding [Source: raw/piotr_minkowski-2125346335046119426.md]. Isolate every agent: the 1,070-run coordinator's worst failures came from shared state (shared temp file names, a cleanup that deleted another agent's live folder), fixed by giving each agent its own checkout, run folder and data folder [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Keep the WIP limit honest: Tejas Kumar's retrospective on his factory starts with "70 tickets 'In Progress' at the same time" [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], and the 1,070-run coordinator's rule is "Merge first, then start new work" [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md]. Default to one primary agent with short-lived subagents; practitioners who split work across peer agents report fragile handoffs and token-burning loops [Source: raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md].

- **Build:** a work queue (issues or a task board), a planner, a WIP cap, per-agent worktrees or sandboxes, role prompts kept in files.
- **Signal:** merges keep pace with new work; nothing sits "in progress" that no one can explain.
- **Details:** [factory-reference-architecture.md](factory-reference-architecture.md), [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).

Tie the limit to the queue as well as to a number: "Stop making PRs when the queue is full" [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. Published caps sit between one and four items at a time, and Galfré advises waves of two before four, always on different files [Source: raw/galfrevn-com-articles-agent-swarm.md].

## Step 4: Design where human attention goes

The Kiro team found its agents "got faster at writing code than we got at reviewing it" and that the limit is "human attention" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Spend attention by risk: Qodo's test is "if a PR revert does not undo it, a human signs off" [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Kiro also learned the opposite failure: its factory stopped to ask too often, escalating even when a choice could easily be reversed later [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. One builder replaced their own approve-clicking with a "Chief of Staff" agent that "knows what I've already decided" and answers the other agents [Source: raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md]; treat that as an experiment with an unknown error rate, not a default.

- **Build:** risk tiers (auto-merge, agent review, human sign-off), one inbox for human decisions with evidence attached, a rule for widening autonomy only when humans stop changing outcomes.
- **Signal:** human queue time falls without a rise in reverts or incidents.
- **Details:** [human-attention-and-approval-gates.md](human-attention-and-approval-gates.md).

Anthropic's policy is a usable starting template: no human for small changes with green checks, one for ordinary changes, two for the riskiest, with the tier set by rules and not by the author [Source: raw/claude-dev-blog-rethinking-claude-code-best-practices.md]. Start by logging what the policy would approve, and compare it with what people decide, before letting it approve anything. Avoid the ritual version: Karthik Hariharan kept manual approval and ended up approving production changes without reading them [Source: raw/hkarthik-2133617899084685604.md].

## Step 5: Turn on the outer loop

Florian Buetow names two purposes for a factory: governance, and "control over improving the factory" [Source: raw/youtube-tnokpn0xs8c.md]. Record traces of every run, use an agent as a first-pass judge over them to find where runs loop or misuse tools, and fix the shared skill or rule once so it improves every run [Source: raw/youtube-tnokpn0xs8c.md]. Put each fix in the strongest layer available: a lint rule or test beats a sentence in a prompt [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md].

- **Build:** run traces, a weekly review of failures, a place where corrections become checks or shared skills.
- **Signal:** the same failure does not recur after its fix lands.
- **Details:** [outer-loop-improving-the-factory.md](outer-loop-improving-the-factory.md).

## Step 6: Put the controls outside the model

The Aegis prompt-injection tester found that guard models could be slipped past, and that what held was "a hard allow-list of tools per run, and human approval for risky calls" [Source: raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md]. Permit.io's launch (a vendor product) describes the same pattern at fleet scale: a distinct identity and trust level per agent, policy checks outside the model on every action, human approvals at checkpoints, and a unified decision log [Source: raw/nowfound-app-launch-software-factory-security.md].

- **Build:** sandboxes without standing write credentials, per-agent identity and least privilege, tool allow-lists, budget caps on totals, an append-only decision log.
- **Signal:** a red-team run cannot get an agent to exceed its grant.
- **Details:** [factory-security-and-governance.md](factory-security-and-governance.md).

## Step 7: Add persistence (HPMA) only when the work needs it

Persistent, always-on coordinators make sense once work spans days and many agents. The concrete designs agree on the machinery: cos-kit keeps one persistent chief-of-staff agent over stateless workers and says "Be stateless when you can" [Source: raw/elsehow-cos-kit.md]; the lispm roadmap lists lease-governed task graphs, verified landing queues, bounded token budgets and loop or stall recovery [Source: raw/github-com-lispmachinelab-lispm-issue-221.md]. Skeptics on HN argue most teams do not need fleets at all, since built-in subagents cover much of it [Source: raw/news-ycombinator-com-item-50645541.md].

- **Build:** an event log as the only durable memory, leased tasks, budgets, stall detection, a human inbox.
- **Signal:** agents resume after restarts without re-deriving state, and costs stay inside budget.
- **Details:** [hpma-highly-persistent-multi-agent-models.md](hpma-highly-persistent-multi-agent-models.md), [hpma-runtime-design.md](hpma-runtime-design.md).

## Step 8: Plan for rot and rebuilds

Steve Yegge reports that his factories turn into "garbage mountain every single time" and that he had to "burn the whole thing to the ground a couple times" [Source: raw/youtube-SRhXgeNluIk.md]. Addy Osmani warns of comprehension debt, "the widening gap between how much code exists and how much any human still understands" [Source: raw/addyosmani-com-blog-software-factories.md]. Keep scaffolding thin, keep project state in plain files outside any one model or harness, and schedule pruning.

- **Details:** [entropy-model-churn-and-the-bitter-lesson.md](entropy-model-churn-and-the-bitter-lesson.md), [economics-org-change-and-the-human-role.md](economics-org-change-and-the-human-role.md), [criticisms-and-open-debates.md](criticisms-and-open-debates.md).

## Anti-patterns to avoid

| Anti-pattern | Why it fails | Step |
|---|---|---|
| Starting with the orchestrator and fleet | Automation on an untrusted repo multiplies bad PRs | 0, 1 |
| The agent that wrote the code also grades it | It keeps believing its own context | 2 |
| Trusting "done" and "verified" in reports | Reports claim checks that never ran | 2 |
| No WIP limit | Dozens of PRs, few merges, unanswerable questions | 3 |
| Shared folders and working trees | Agents overwrite or delete each other's work | 3 |
| Asking humans about everything, or nothing | Approval fatigue, or unreviewed one-way changes | 4 |
| Prose rules where a check would do | Prompts drift; enforced checks hold | 1, 5 |
| Guard models as the only security | Injection slips past; allow-lists and approvals hold | 6 |
| Building a persistent swarm first | Coordination cost before there is work to coordinate | 7 |
| Treating the factory as permanent | Models outgrow scaffolding and code rots | 8 |
| Building a factory with no baseline | A plain session may be cheaper and as good | 0 |
| Judging by PR count or rates per PR | Smaller PRs raise the count and lower the rate with no real change | 5 |

## Sources

- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md) — Linear CEO: factories as automations of specific work types
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — start with one gate, skip the fleet
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md) — trust before parallelism; checks from tests to formal methods
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md) — Snowflake's crawl, walk, run journey
- [raw/youtube-LJawI1UspTw.md](../raw/youtube-LJawI1UspTw.md) — 10x code vs ~10% delivery gap
- [raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md](../raw/reddit-com-r-claudecode-comments-1y9852m-what-ive-learned-making-games-.md) — rejected-ideas list
- [raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md](../raw/reddit-com-r-chatgptcoding-comments-1yjtrzw-i-had-3-readonly-codex-sess.md) — audit findings turned into AGENTS.md rules
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md) — fresh-context review; fleet skepticism
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md) — isolation, reports as claims, merge before new work
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md) — 70 tickets in progress
- [raw/kiro-dev-blog-software-factory-human-attention.md](../raw/kiro-dev-blog-software-factory-human-attention.md) — attention as the limit; over-escalation
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md) — revert test for human sign-off (vendor)
- [raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md](../raw/reddit-com-r-ai-agents-comments-1yktjca-a-teammate-reported-a-bug-at-71.md) — Chief of Staff approver agent
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md) — governance and improvement; agent-as-judge over traces
- [raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md](../raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md) — tool allow-lists and approvals beat guard models
- [raw/nowfound-app-launch-software-factory-security.md](../raw/nowfound-app-launch-software-factory-security.md) — per-agent identity and policy outside the model (vendor)
- [raw/elsehow-cos-kit.md](../raw/elsehow-cos-kit.md) — persistent chief of staff over stateless workers
- [raw/github-com-lispmachinelab-lispm-issue-221.md](../raw/github-com-lispmachinelab-lispm-issue-221.md) — HPMA runtime requirements
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md) — garbage mountain and rebuilds
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md) — comprehension debt
- [raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md](../raw/reddit-com-r-ai-agents-comments-1ykz7q8-are-multiagent-setups-actually-.md) — fragile peer-agent splits
- [raw/piotr_minkowski-2125346335046119426.md](../raw/piotr_minkowski-2125346335046119426.md) — @piotr_minkowski's planner and WIP limit (X post)
- [raw/galfrevn-com-articles-agent-swarm.md](../raw/galfrevn-com-articles-agent-swarm.md) — model ladder, cross-provider review, spending cap and report format (builder's article)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md) — 90 trials: bare setup against skills, docs and a factory (X article)
- [raw/addyosmani-2133821323004760171.md](../raw/addyosmani-2133821323004760171.md) — testing for coding agents (X article)
- [raw/marcinperlak-2133181061953712202.md](../raw/marcinperlak-2133181061953712202.md) — audit prompt that demands evidence of cost (X post)
- [raw/claude-dev-blog-rethinking-claude-code-best-practices.md](../raw/claude-dev-blog-rethinking-claude-code-best-practices.md) — Claude Code team's December 2026 best-practices guide (vendor)
- [raw/ClaudeDevs-2133677663692947473.md](../raw/ClaudeDevs-2133677663692947473.md) — X post announcing the best-practices guide, with replies (vendor)
- [raw/jonathannen-com-principles-of-loop-engineering.md](../raw/jonathannen-com-principles-of-loop-engineering.md) — nine principles for running loops, with automerge arithmetic and cold reads (builder's article)
- [raw/hkarthik-2133617899084685604.md](../raw/hkarthik-2133617899084685604.md) — builder who approves production PRs without reading them (X post)

## Related

- [What Is a Software Factory?](what-is-a-software-factory.md) — definitions and maturity levels behind Step 0
- [Factory Reference Architecture](factory-reference-architecture.md) — the full component model behind Steps 3 to 5
- [Verification and Review](verification-and-review.md) — the gate design behind Step 2
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — risk tiers behind Step 4
- [HPMA Runtime Design](hpma-runtime-design.md) — the machinery behind Step 7
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — reasons not to build one at all

## Open Questions

- No source measures outcomes (defect rates, lead time) before and after each step, so the ordering rests on practitioner reports, not controlled comparisons.
- Where the human gate sits (Step 4) is contested: StrongDM removes human code review entirely while others require it on every agent PR; see [criticisms-and-open-debates.md](criticisms-and-open-debates.md).
- WIP caps in the sources range from 1 to 4; no source tests what limit is right for a given team size.
