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
  - raw/ContextWindow_-2134476488334348766.md
  - raw/HowToPrompt__-2135020908515307987.md
  - raw/zachlloydtweets-2133970569779638723.md
  - raw/pauliusztin_-2133497938533884308.md
  - raw/paradigm-xyz-writing-swarm-scaling-laws.md
  - raw/github-com-cursor-plugins-pstack-review-skills.md
  - raw/omarsar0-2135383615899128261.md
  - raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md
  - raw/claude-dev-blog-solving-code-review-at-anthropic.md
  - raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md
  - raw/claude-dev-blog-the-work-after-you-open-a-pr.md
source_count: 41
status: draft
last_compiled: 2026-12-24
---

# The Outer Loop: Improving the Factory

The inner loop ships software; the outer loop improves the factory that ships it (Warp's phrasing, as recorded in the research dump [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]). Across sources the outer loop has the same parts: trace and measure every run, use agents to find where runs loop, stall or waste tool calls, route those findings to a human, and land the fix in the strongest shared layer available (code structure, lint, tests, then skills and rules) so it applies to every future run. Florian Buetow puts it as the second of a factory's two purposes, next to governance: "control over improving the factory" [Source: raw/youtube-tnokpn0xs8c.md]. He also argues it is the part current factory products build least [Source: raw/youtube-tnokpn0xs8c.md].

## Five meanings of "outer loop"

The term is overloaded, and sources mean different things by it.

- **Improving the factory.** Warp's docs separate an inner loop that ships from an outer loop that improves the factory [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]; the fetched Warp page lists Scorers, Benchmarks and Self-improvement under "Evaluate and improve factory work" [Source: raw/docs-warp-dev-platform-software-factory.md]. This is the house meaning in this knowledge base.
- **Event-driven work from connected tools.** Lauren Tan calls Grok Bot good at "the outer loop": plugging into Slack, Datadog, Sentry and similar tools, gathering information and kicking off cloud agents through routines [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md].
- **Release velocity.** Snowflake's Vivek Raghunathan defines the inner loop as code from a developer's workspace to main, and the outer loop as how fast code in main gets released [Source: raw/youtube-dx9WXeDSg7I.md].

Iusztin's "self-improving" stage is a fourth variant: monitoring and incident response feed production signals back into triage as new work [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. That improves the product, not the factory. The Recurva research paper is a fifth: its inner loop already improves the harness (the prompts, tools and scripts around a model), and its outer loop improves that improver [Source: raw/ContextWindow_-2134476488334348766.md]. That is one level above the house meaning. When reading a source, check which loop it means.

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

pstack's `correct` skill is a ready-made version of this step. It reads recent commits, reverts and review comments, groups the mistakes, and acts on any class that "has happened twice". The fix goes to architecture first, then types or lint, then a test, and to documentation last, because "Nothing fails when an agent skips them." An exception needs a reason, an expiry date and a person's approval, and a rule is dropped once its mistake can no longer happen [Source: raw/github-com-cursor-plugins-pstack-review-skills.md].

The Claude Code team turns misses into rules in two ways [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md]. The first starts from human review comments and reverts. A pattern must appear in at least two pull requests and be visible in a diff, three agents try to disprove it, and a person approves the rule. The second starts from an incident. Three bug finders review the change that caused it, and if at least two find the bug, it counts as detectable. A miss on a small diff becomes a rule in `REVIEW.md`. The team also prunes on a schedule, because test suites, verification steps and instruction files "only grow if you let them" [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md].

Where a lesson goes depends on who reads it. In Claude Code, a convention for the code goes in `CLAUDE.md`, a rule about reviewing in `REVIEW.md`, the steps to start and exercise the app in a `verify` skill, and the care of open pull requests in a `steward` skill [Source: raw/claude-dev-blog-the-work-after-you-open-a-pr.md].

## Step 4: share the fix with everyone

Centralization is what makes one fix count many times. Buetow: you gain "the ability to tweak one skill" and improve the workflow for everybody, with central control over skills, agent prompts, MCP access and agent identities [Source: raw/youtube-tnokpn0xs8c.md]. Kiro turns one person's successful experiment into a factory skill "so everyone gets it" [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Warp declares workers, skills and MCP servers in definition files, and changes hosted on GitHub "go through pull request review like any other code"; teams start from the shared `warp/core@^1` component and tune it with parameters or overlays [Source: raw/docs-warp-dev-platform-software-factory.md]. Firecrawl recommends installing pinned skill versions fleet-wide so agents do not carry drifting local copies [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. At Grimm, a factory-wide policy change can be one English sentence to the manager, such as telling quick-fix agents to batch small PRs every few hours [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md].

Anthropic has no central team that picks skills. A new skill goes into a sandbox folder, its author tells people about it, and once it has users the author opens a pull request to move it into the company marketplace. A hook logs each use, which shows skills that are popular or that fire less often than expected [Source: raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md]. That counts use, not benefit.

Böckeler expects shared "harness templates" of guides and sensors, but predicts the same forking and synchronization problems service templates have [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]. Loom's HN survey found 100 people asking to "learn from repeated mistakes, and keep bad lessons out", which implies a review queue for lessons, not automatic adoption [Source: raw/github-com-clickhouse-loom-issue-3498.md]. Warp's self-improvement feature likewise proposes "changes for review" rather than applying them [Source: raw/docs-warp-dev-platform-software-factory.md].

## Step 5: test changes before trusting them

A factory that logs everything can rerun old work under a new workflow. Buetow: "you can rerun everything in a software factory with a different workflow at any time", run two workflows in parallel on the same task, and let "opinionated ideas die quickly" [Source: raw/youtube-tnokpn0xs8c.md]. Warp Benchmarks "compare configurations on the same tasks" [Source: raw/docs-warp-dev-platform-software-factory.md]; the Beyond Coding host describes splitting factory workloads "similar to how I would do an A, B test" [Source: raw/youtube-hk0wDHSJ8nA.md]. Kiro gives the factory an internal edge build where it is allowed to make mistakes, so the team can see where it goes wrong before loosening review on main [Source: raw/kiro-dev-blog-software-factory-human-attention.md]. Canvas plans offline fixtures with negative controls for "evaluator failure, spec drift, stale evidence, budget exhaustion and repeated failure" [Source: raw/github-com-svg153-canvas-software-factory-issue-470.md].

The same discipline applies to the factory's own instructions. Budi's audit prompt ends in "a blinded context ablation": pre-register a prune rule, export clean snapshots that differ only in the instruction text (full, pruned, minimal), "Run 3 fresh isolated replicates per condition", grade with automated checks plus "a separate-family blinded judge", delete whatever fails the rule, and "turn recurring failure modes into tests or lints, never new prose" [Source: raw/budivoogt-2131128360344473939.md].

Rules can be tested by removing them. When a new model ships, Xudong turns harness rules off one at a time and reruns the same tasks: "If results don't get worse, the rule goes" [Source: raw/hexudong08-2133446344727462307.md]. Larger tests exist too: Anthropic tuned and tested its approval classifiers on past changes, with a set held out, before letting them approve anything [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md], and Uber reruns 1,075 past tasks to compare models, now in under 2 hours per model instead of about 3 days [Source: raw/UberEng-2133247173173408237.md]. Anthropic's review agent runs daily against past incidents, and a change to it is kept only if the score went up [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md]. The cases used for tuning are kept apart from a fixed test set, and tuning stops where the next gain "would be overfitting to the eval rather than actually catching bugs" [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md]. Small tests can mislead. Iusztin ran each setup three times, and Xudong labels a comparison of prompt packs "3 tasks, one run each" and says to read the direction, not the decimals [Source: raw/hexudong08-2132838435173843139.md].

## When an optimizer runs the loop

In most of the loops above, a person decides which fix to keep. Two research papers automate more of the work. An optimizer proposes edits to the harness, and candidate versions are scored on benchmark tasks. Recurva also tests a rule for which edits to keep. The material here does not show that a model makes every such decision in both studies. When the improving process is itself improved, researchers call this recursive self-improvement (RSI). Both results come from benchmarks, not production. This knowledge base holds each paper's first page and an X post about it, not the full papers [Source: raw/ContextWindow_-2134476488334348766.md; image 2134476488334348766_0.png] [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg].

### Recurva: gains appeared where a checker existed

Recurva comes from a group that includes HKUST(GZ), Ant International, the University of Cambridge and UCLA. It is a framework for building and checking self-improvement methods. The results below come from one method built on it, called Harness². The inner loop edits prompts, tool guidance and scripts for each task. The outer loop edits that inner loop and scores each candidate by running it. The model's weights stay frozen. Feedback that the method can see is kept apart from a sealed evaluation that it cannot see [Source: raw/ContextWindow_-2134476488334348766.md; image 2134476488334348766_0.png].

| Benchmark | Feedback during the run | Reported result with DeepSeek-V4.1-Flash |
|---|---|---|
| CyberGym, 1,507 tasks: reproduce a software vulnerability | A crash check in a sandbox | Success rate rose from 28.47% to 42.87% |
| Harvey LAB: legal tasks scored against a rubric | No objective check | Up 1.04 points, within noise |

[Source: raw/ContextWindow_-2134476488334348766.md]

The post explains the flat second result by the missing checker. The paper's abstract names two conditions on Harvey LAB, where "objective online feedback is absent and baseline headroom is scarce", and does not separate their effects [Source: raw/ContextWindow_-2134476488334348766.md; image 2134476488334348766_0.png]. A reply puts the starting score near 90%, which leaves little room to improve [Source: raw/ContextWindow_-2134476488334348766.md]. The abstract also reports a failure that any factory can repeat: edits from the inner loop "overfit visible feedback without generalizing to held-out tasks". They improved the score the loop could see, not the hidden one. This came from an A/B test of a "held-out retention rule", a rule for which edits to keep. The same test found that the rule's "filtering threshold falls within measurement noise", so its cut-off could not be told apart from random variation [Source: raw/ContextWindow_-2134476488334348766.md; image 2134476488334348766_0.png].

### Self-Improvement Memory: pass on the history, not only the harness

A paper dated 13 November 2026 asks what happens when a tuned harness moves to a new model. The X post credits Google DeepMind. The title page lists ten authors: most are at Google Cloud AI, two are at Google DeepMind, and two are linked to Pennsylvania State University. The paper's Self-Improvement Memory (SIM) is a log for the optimizer. It groups edits by the problem they addressed and records the reason, the predicted result and the observed result [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg]. Edits that made things worse stay in the log [Source: raw/HowToPrompt__-2135020908515307987.md].

| Harness used by Gemini on workspace tasks | Score | Source |
|---|---|---|
| Basic starting harness, never optimized | 73.89 | [Source: raw/HowToPrompt__-2135020908515307987.md] |
| Harness evolved for Claude Opus, moved as it was | 68.41 | [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg] |
| The same harness after more optimization, without SIM | 73.42 | [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg] |
| The same harness after more optimization, with SIM | 84.75 | [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg] |

The jump to 84.75 is a small test. A reply from Knowra Papers, citing the paper's Table 6, says it moved from Opus 5.5 to Gemini 3.8 Flash on 383 tasks, with one run per condition and a Gemini model as judge [Source: raw/HowToPrompt__-2135020908515307987.md]. The better-replicated result is smaller, and it tests something else. Across ten independent starting runs in coding, SIM raised the final score by 2.36 points on average over continuing with the harness alone (p = 0.003) [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg]. Knowra Papers says SIM won nine of these ten paired coding runs [Source: raw/HowToPrompt__-2135020908515307987.md]. That test moved the harness to a newer version of a coding benchmark (Terminal-Bench 2.1 to 4), not to a new model, so it does not back up the 84.75 result, which rests on one run per condition. The abstract says SIM also scored higher in pairwise cross-model comparisons, but the first page gives no other scores or run counts for them [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg].
It is unclear whether the two conditions used the same amount of compute. The X post says they had the "Same compute budget". Knowra Papers' reply speaks of cost, not budget, and calls it "unmatched token/runtime cost" [Source: raw/HowToPrompt__-2135020908515307987.md]. The paper's own caption claims only "matched rounds and candidates" [Source: raw/HowToPrompt__-2135020908515307987.md; image 2135020908515307987_0.jpg].

**Compiler analysis.** SIM's lead over continuing without it is 11.33 points in the single-run test (84.75 minus 73.42) and 2.36 points in the ten-pair test. The first changed the model; the second changed the version of the coding benchmark. They cannot be averaged. The second is better replicated, but it does not show what happens when a team switches models.

The habit carries over without an optimizer: keep a record of the changes that failed, with the reason. One reply describes such a list, with 17 disproved rules from 278 logged runs [Source: raw/HowToPrompt__-2135020908515307987.md]. That is the commenter's own count.

Skills can also train the model itself. NVIDIA's Skill2Env turned 3,400 public agent skills into about 8,000 test environments, and 150 steps of reinforcement learning on them raised Qwen-3.8 27B by 9.0 points on Terminal-Bench 2.1 [Source: raw/omarsar0-2135383615899128261.md]. The pipeline takes its tests and rubrics from the source skill, so it depends on skills that say how to check the result.

### A vendor's forecast, and who guards the checks

Zach Lloyd predicts that "By the end of 2027, software factories will be self-improving" [Source: raw/zachlloydtweets-2133970569779638723.md]. Lloyd is the CEO of Warp [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md], which sells a factory platform. This is a forecast, and the post gives no results. In Lloyd's picture, every defect triggers an automatic retro, a look back at what went wrong, which finds and plugs the hole in testing. Every new model or harness is benchmarked, and work is rerouted to whichever gives the best value. Agents suggest changes to the factory and A/B test them, so engineers are no longer the only ones tuning it [Source: raw/zachlloydtweets-2133970569779638723.md].

Lloyd names three prerequisites: the factory defined as code, so that it can be branched and tested; a record of all past agent runs; and "Online evals and benchmarks" [Source: raw/zachlloydtweets-2133970569779638723.md]. Warp's own documentation describes related features: factory definition files, metrics, Scorers, Benchmarks and proposed changes for review. The overview page held here does not say that every past run is recorded or that evaluations run online, so it does not show that Warp already supplies all three [Source: raw/docs-warp-dev-platform-software-factory.md].

The most common objection in the replies is that a factory able to edit itself can also lower its own bar. Others point to gaps in the records and the routing. All of these are commenters' opinions or their own experience [Source: raw/zachlloydtweets-2133970569779638723.md]:

- **Keep the evals out of reach.** Gjin expects the factory to improve "until it learns a looser test is the cheapest fix". Mary Fyll wants the evals kept "outside the factory's own edit rights". Lex Federer agrees: "a check done by the thing being checked is not a check".
- **Control who promotes a change.** The Armalo AI account would let agents propose and test freely, but says promotion "needs a held-out task set the proposing agent never saw". Dan Mercede kept a human approval gate on behavior changes in a system called Proctor.
- **Distrust the record.** Lucas Martins has seen a failed tool call logged as a real attempt. A retro that reads such a trace would "optimize the wrong thing".
- **Watch the rules pile up.** Without a clean log of what failed, LML_88 says, "every retro just stacks new rules on top of old ones until the instructions fight each other".
- **Check more than the score.** The account fuzzystripe notes that automatic routing can pick a higher-scoring model that breaks rules on where data may be stored or on license terms.

One reply disputes the first prerequisite. Bogdan Veliscu no longer thinks "that factories need to be defined as code", and says self-improving harnesses can come sooner. W. Thomas Payne writes "Mine already does this", without details [Source: raw/zachlloydtweets-2133970569779638723.md].

Two items elsewhere on this page bear on the main objection, but neither shows a factory loosening its own checks. In a benchmark study, Recurva's inner loop overfit the feedback it could see, while the final evaluation stayed sealed. That shows held-out tasks can expose overfitting. It does not show that a held-out gate works: the abstract says an A/B test of a "held-out retention rule" found that its "filtering threshold falls within measurement noise". It says nothing for or against self-edited checks [Source: raw/ContextWindow_-2134476488334348766.md; image 2134476488334348766_0.png]. Pyn's author, as a design rule, does not let a loop rewrite its own instructions, though a supervisor loop may [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. [Factory Security and Governance](factory-security-and-governance.md) covers how to put checks under required owner review.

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
| Review rounds until a change passes, tracked beside recall | Anthropic (vendor) [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md] |
| Human approvals per PR, human comments and time waiting for a person | Anthropic (vendor) [Source: raw/claude-dev-blog-solving-code-review-at-anthropic.md] |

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
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md) — instruction file plus firewall configuration gained more on dotnet/runtime than any model upgrade in the same period; pinned skills (vendor blog)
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
- [raw/ContextWindow_-2134476488334348766.md](../raw/ContextWindow_-2134476488334348766.md) — Recurva: nested improvement loops, with and without an online checker (X post and image of the paper's first page)
- [raw/HowToPrompt__-2135020908515307987.md](../raw/HowToPrompt__-2135020908515307987.md) — Self-Improvement Memory when a harness moves to a new model, with setup details in replies (X post and image of the paper's first page)
- [raw/zachlloydtweets-2133970569779638723.md](../raw/zachlloydtweets-2133970569779638723.md) — forecast of self-improving factories by the end of 2027, with replies on guarding the checks; the author runs Warp, which sells a factory platform, and some repliers promote their own tools (X post)
- [raw/paradigm-xyz-writing-swarm-scaling-laws.md](../raw/paradigm-xyz-writing-swarm-scaling-laws.md) — controlled runs in which a skill made no difference (Paradigm)
- [raw/pauliusztin_-2133497938533884308.md](../raw/pauliusztin_-2133497938533884308.md) — setup comparison in which skills, MCP servers and docs brought no measurable gain (X article)
- [raw/github-com-cursor-plugins-pstack-review-skills.md](../raw/github-com-cursor-plugins-pstack-review-skills.md) — pstack skills for review, evidence, corrections and landing (MIT)
- [raw/omarsar0-2135383615899128261.md](../raw/omarsar0-2135383615899128261.md) — X post on NVIDIA's Skill2Env paper
- [raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md](../raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md) — two ways to turn misses into rules, and how the reviewer is graded (vendor)
- [raw/claude-dev-blog-solving-code-review-at-anthropic.md](../raw/claude-dev-blog-solving-code-review-at-anthropic.md) — daily scoring of the review agent against past incidents (vendor)
- [raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md](../raw/claude-dev-blog-lessons-from-building-claude-code-how-we-use-skills.md) — how Anthropic shares and tracks internal skills (vendor)
- [raw/claude-dev-blog-the-work-after-you-open-a-pr.md](../raw/claude-dev-blog-the-work-after-you-open-a-pr.md) — which file holds which kind of lesson (vendor)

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
- [What Is a Software Factory?](what-is-a-software-factory.md) — the other meanings of "inner loop" and "outer loop"
- [Factory Security and Governance](factory-security-and-governance.md) — governance, the factory's other purpose
- [Building an AI Code Review Bot and Reducing AI Slop](ai-code-review-bot-and-slop.md) — where repeated findings come from

## Open Questions

- Recurva and SIM test automated harness edits on benchmarks, but no source reports a controlled before/after measurement of an outer-loop change (for example, a skill edit) in a working factory. The closest are three results without a control group. Firecrawl, a vendor, reports second-hand that agent success rose at Microsoft after an instruction file and firewall configuration were added, so the effect of the file alone is unknown [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. At Pyn, an agent that has not seen a pull request's description writes its own from the code change, and a judge grades how well the two agree. The share graded C or worse fell from 33% in September to 8% in November. Pull requests also got smaller in those months; with the mix of sizes held constant, the fall is from 28% to 10% [Source: raw/jonathannen-com-principles-of-loop-engineering.md]. Anthropic, a vendor describing its own process, reports that reverts per 1,000 merged changes fell from 4.9 in June to 1.6 in October, and credits its daily outer loop with keeping quality steady. It also changed its reviewer and approval rules in that period, and fix-forwards are not counted as reverts [Source: raw/claude-dev-blog-our-prs-doubled-every-45-days.md]. Two controlled tests outside a working factory found no measurable gain from adding skills, with a few exceptions in the second [Source: raw/paradigm-xyz-writing-swarm-scaling-laws.md] [Source: raw/pauliusztin_-2133497938533884308.md]; see [Agent Readiness](agent-readiness-preparing-the-codebase.md).
- How many runs are enough to judge a skill? Buetow raises the question but gives no threshold.
- Who reviews auto-proposed skill changes, and how are bad lessons removed? Kiro, Warp and AgentRail propose; none describes rejection or rollback rates. The Claude Code team has three agents argue against each proposed rule before a person approves it [Source: raw/claude-dev-blog-how-the-claude-code-team-thinks-about-verification.md], and gives no rates either. SIM keeps failed edits on record for the next optimizer, but the material here does not say how many there were [Source: raw/HowToPrompt__-2135020908515307987.md]. Replies to Zach Lloyd's forecast ask the same question and suggest a held-out task set or a human gate, again with no rates; no answer from Lloyd is recorded [Source: raw/zachlloydtweets-2133970569779638723.md].
- The Warp inner/outer loop quote comes from the research dump's search notes; the fetched Warp page does not contain it verbatim.
- Do deterministic checks also accumulate into over-fencing, or is that limited to prose rules?
