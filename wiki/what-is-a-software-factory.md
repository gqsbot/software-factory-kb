---
title: "What Is a Software Factory?"
type: wiki
tags: [software-factory, definitions, maturity-models, dark-factory, inner-outer-loop, agent-factory]
sources:
  - raw/addyosmani-com-blog-software-factories.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/youtube-7_kbBlaCQ9k.md
  - raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md
  - raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md
  - raw/qodo-ai-blog-software-factory-checklist.md
  - raw/firecrawl-dev-blog-ai-software-factory.md
  - raw/docs-warp-dev-platform-software-factory.md
  - raw/news-ycombinator-com-item-50548660.md
  - raw/news-ycombinator-com-item-50859956.md
  - raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md
  - raw/simonwillison-net-2026-jan-28-the-five-levels.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md
  - raw/newsletter-posthog-com-p-software-factories.md
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md
  - raw/poteto-2130046873268334977.md
  - raw/pauldix-com-elements-of-a-software-factory.md
  - raw/pauldix-2132961835397664934.md
  - raw/varunshenoy_-2133673232460845221.md
  - raw/donnfelker-2134319178139984258.md
  - raw/ContextWindow_-2134476488334348766.md
source_count: 28
status: draft
last_compiled: 2026-12-22
---

# What Is a Software Factory?

"Software factory" has no agreed definition. Across the sources it names some mix of four things: a queue of work items, coding agents running in isolated environments, automated checks that gate their output, and humans placed at chosen decision points, often with production signals and run data fed back in. The disagreements are about scope (one automation versus the whole delivery lifecycle), purpose (throughput versus governance and improvement), and how much human reading of code survives (light, dim or dark). Several practitioners argue that the word itself oversells what is mostly ordinary automation on top of a well-prepared codebase.

## Where the term comes from

Addy Osmani traces the phrase to Bob Bemer's 1968 paper "The economics of program production" and a half-century dream of making software a repeatable, instrumented process, a dream that "has generally... fallen flat" until coding agents arrived [Source: raw/addyosmani-com-blog-software-factories.md]. Qodo (a code review vendor) adds that the term was later used for Japanese software factory programs and US Department of Defense DevSecOps teams [Source: raw/qodo-ai-blog-software-factory-checklist.md]. By late 2026 it was a conference staple: a recap counted "factory" in 16 of 33 main-stage talks at AI Engineer Code Summit [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], and JetBrains CEO Kirill Skrygan says "every third tent" at Web Summit was about software factories [Source: raw/youtube-hk0wDHSJ8nA.md].

## Competing definitions

| Framing | Who | Core claim |
|---|---|---|
| Loop engineering at scale | Addy Osmani; Firecrawl (vendor blog) | Loop, then harness, then factory: "an org chart made of loops" |
| Governance and improvement platform | Florian Buetow (Xebia), podcast | One platform for visibility, control and measured improvement |
| "Just automations" | Karri Saarinen (Linear CEO), podcast | Triggers that automate specific kinds of work, plus a codebase ready for agents |
| Whole lifecycle with autonomy | Factory.ai; Paul Iusztin; Qodo (vendor blog) | Every stage of the software development lifecycle (SDLC), with gates and human decision points |
| Product category | Warp, Mastra (vendor docs and launch) | Configurable workers, stages and boards you install or buy |
| Automation and tooling for a business | Paul Dix | Building blocks with verification at the foundation, mostly custom to each company |
| Ambiguous or empty label | Lauren Tan; Hacker News critics | Too broad to mean anything; the product matters, not the factory |

**Loop engineering at scale.** Osmani builds the term from three layers: a loop (one agent repeating gather-act-check), a harness (the sandbox, tools, memory and gates around a loop) and a factory: "A factory isn't a smarter agent; it's many harnessed loops feeding one review gate, with a human owning the outer loop" [Source: raw/addyosmani-com-blog-software-factories.md]. Firecrawl repeats the framing and defines the factory as "the system around a coding agent rather than the agent itself": intake, isolation, tools, verification and a merge gate, with the agent as "the cheapest piece" [Source: raw/firecrawl-dev-blog-ai-software-factory.md].

**Governance and improvement.** Buetow calls loop engineering at scale "another low resolution version" of the idea. For him a factory has two purposes: governance (visibility into which skills and tools engineers' agents use and how well they work) and control over improving the factory (finding the skills and policies that cause loops or wasted tool calls, then fixing one skill for everyone). "A software factory is built on the premise of being able to measure everything"; the rest is platform engineering plus evaluations for probabilistic agents [Source: raw/youtube-tnokpn0xs8c.md]. In a December reply on X, Buetow says factories "solve a platform problem" and not an AI problem, so a well-run workflow inside a command-line tool is not automatically a factory [Source: raw/donnfelker-2134319178139984258.md].

**Just automations.** Saarinen says "it's easier to think that software factories are just automations": pick a trigger and a kind of work (bug fixing, a maintenance loop, removing unused feature flags while notifying the owner) and automate that. He adds that much of a factory is "just your codebase": the right tests and environment, which many companies lack. Because the factory metaphor implies volume, he doubts whole-feature building can be automated, since each feature is built once [Source: raw/youtube-EbZHAgYglbw.md]. A Hacker News commenter reduces it further: "nothing but triggers and remote agents" [Source: raw/news-ycombinator-com-item-50859956.md].

**Whole lifecycle.** At the other end, Factory.ai's Tereza Tížková calls it "the whole loop, the whole lifecycle of developing software with autonomy," and Iusztin maps it onto eight lifecycle stages, from triage to incident response, over a shared context layer [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. Qodo defines it as "a delivery system in which AI agents plan, build, review and release software inside boundaries, checks and evidence that people define," and separates it from an "agentic SDLC" where agents sit at every stage but humans still carry work between stages: "The people are the pipeline" [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Another commenter calls a factory "the entire control apparatus around the production, maintenance and operation of software" [Source: raw/news-ycombinator-com-item-50859956.md].

**Product definitions.** Warp describes "open, flexible infrastructure for building your own software factory": configured agents called workers, a foreman that coordinates them, and blueprints that define stages and where people decide [Source: raw/docs-warp-dev-platform-software-factory.md]. Mastra's founders say "For us Factory is a configurable agentic kanban board that's @-taggable in Slack" [Source: raw/news-ycombinator-com-item-50548660.md].

**Building blocks.** Paul Dix defines a factory as "the automation and tooling that enables a business to create, operate, and improve software that they care about", and shifts attention from workflows to components such as databases, sandboxes, verification tools and audit controls [Source: raw/pauldix-com-elements-of-a-software-factory.md] [Source: raw/pauldix-2132961835397664934.md]. By this reading, Claude Code and Codex "could be considered software factories in isolation" [Source: raw/pauldix-com-elements-of-a-software-factory.md]. In Dix's opinion, "Better verification is the unlock to having a software factory that ships 100x vs. something that gives marginal improvement" [Source: raw/pauldix-com-elements-of-a-software-factory.md].

**Ambiguous label.** In an X post on 2026-12-07 Lauren Tan called the term "so semantically diffused to become a meaningless weasel word" and hoped it "dies off soon"; the best "factories", she wrote, "are the ones you build and design yourself with your own code" [Source: raw/poteto-2130046873268334977.md]. On a stream four days later she said "I didn't call it a weasel word" and that "in hindsight that was a bit too harsh of a term", but that it is "so broad that you can really contort it to mean anything," creating an air of mystery about whether you must buy one. It "makes it sound fancier than it really is"; a factory is automation, and automating a low-trust loop only yields a thousand bad pull requests (PRs) to review. "The software factory is a byproduct for improving the thing that you're creating" [Source: raw/youtube-7_kbBlaCQ9k.md]. A summary of her talk says she prefers the image of a Michelin kitchen, where a person stays responsible for what reaches the table [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md]. Hacker News critics call it "the current flavor of the month" and "harness work" [Source: raw/news-ycombinator-com-item-50859956.md]; under the Mastra launch one wrote "We used to call this software development" [Source: raw/news-ycombinator-com-item-50548660.md].

> CONTRADICTION: Lauren Tan's X post (2026-12-07) calls "software factory" "a meaningless weasel word" [Source: raw/poteto-2130046873268334977.md]; on the 2026-12-11 stream she says "I didn't call it a weasel word" [Source: raw/youtube-7_kbBlaCQ9k.md]. The post is the written record; the stream reads as a walk-back of the phrase, not of the view that the term is too vague.

### What the definitions share and where they split

Read together, most definitions share a core: an intake queue, agents in isolated workspaces, automated checks, at least one human gate, and production signals that create new work [Source: raw/addyosmani-com-blog-software-factories.md] [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md] [Source: raw/newsletter-posthog-com-p-software-factories.md] [Source: raw/firecrawl-dev-blog-ai-software-factory.md]. They split on four axes:

- **Scope:** one automation per kind of work (Saarinen) versus the whole lifecycle (Tížková, Iusztin, Qodo).
- **Purpose:** volume of merged work (Mastra), governance and measured improvement (Buetow), or shipping with confidence (Sonar, below).
- **Location:** central cloud agents versus local agents.
- **Build or buy:** a product category versus a practice you assemble.

> CONTRADICTION: Buetow argues factories belong in the cloud ("You could probably run an agent locally, but why would you do that?") so agents can be respawned and observed centrally [Source: raw/youtube-tnokpn0xs8c.md], and Lauren Tan says she now runs "zero local agents" [Source: raw/youtube-7_kbBlaCQ9k.md]. Iusztin, who runs his own factory solo, uses only local agents in git worktrees and has "never felt the need for 24/7 remote agents" [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md].

On build versus buy, Iusztin's rule is "The smallest builds, the middle buys, and the largest builds again," with the buy line crossed once engineers you don't personally supervise run agents [Source: raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md]. Steve Yegge says the mechanical layer (merge queue, CI/CD, reviews, loops) is something where "Claude can build it for you in an afternoon. I don't think you should buy it" [Source: raw/youtube-SRhXgeNluIk.md]. Skrygan counters that the boxes and arrows are easy to vibe-code, but identity, user management, billing, cost and memory are not [Source: raw/youtube-hk0wDHSJ8nA.md]. Dix lands in between: "It's not yet clear to me that there's a generalizable software factory to be shipped out to many different customers", because verification needs "a mountain of custom code", so what could be sold is a "software factory starter kit" [Source: raw/pauldix-com-elements-of-a-software-factory.md].

### Factory versus harness

Birgitta Böckeler uses "harness" for "the tooling and practices we can use to keep AI agents in check" and says a good harness aims not to eliminate human input but "to direct it to where our input is most important" [Source: raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md]. In Osmani's stack the factory sits one level above the harness [Source: raw/addyosmani-com-blog-software-factories.md]. Harness-level design lives in the sibling knowledge base, `../../harness_engineering/`.

## Light, dim and dark factories

The most used axis is how much of the line runs without human eyes on the code.

| Mode | Humans do | Advocate or describer |
|---|---|---|
| Light (lit) | Read output before it ships; judgment moved upstream to design | Osmani |
| Dim | Set bounds and stop triggers at key stages; deterministic checks halt the line | Sonar (sponsored content) |
| Dark (lights-off) | Write and review no code; design the system that proves it works | StrongDM; Dan Shapiro level 5 |

Osmani defines a dark factory as one where "code ships that no human has read, verified only by other machines," borrowing the image from FANUC's lights-out plants. Dark factories pile up comprehension debt "with the tests green the whole way"; a lit factory moves judgment upstream so reviewers read a 200-line plan rather than 2,000 lines of code. The switch is per loop, not per factory: a loop earns the dark only if its check is cheap, frequent and hard to fake [Source: raw/addyosmani-com-blog-software-factories.md].

The "dim" factory comes from Sonar's sponsored piece in MIT Technology Review: people are involved "at the key stages, where they can make a difference, and quality is engineered into everything else." It prescribes explicit line-stop triggers, deterministic checks kept out of the agent's reach, agentic review by a different model, and an audit trail. Its adoption figures (5% of developers and engineering managers use agentic software factories, 34% expect their teams to adopt them within a year) come without a cited survey, in content paid for by the vendor of the SonarQube platform [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md].

StrongDM's team is the reference dark factory: "Code must not be written by humans" and "Code must not be reviewed by humans," with correctness shown by scenario tests held outside the codebase and run against clones of third-party services [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. PostHog's Jina Yoon treats the field as a two-axis spectrum (share of code written by agents, closeness of human reading) and lists what lights-off requires: high adoption, validation to mergeability where "writing unit tests or reasoning about their own code is not enough," and guardrails that assume failure. PostHog itself sits mid-way, with agents writing about 70% of PRs and humans skimming at least 80% of those [Source: raw/newsletter-posthog-com-p-software-factories.md].

> CONTRADICTION: StrongDM runs production security software with no human code review [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Dex Horthy, as summarized by PostHog, argues no amount of harness engineering makes lights-off factories viable because models are rewarded for passing tests, not for maintainability [Source: raw/newsletter-posthog-com-p-software-factories.md], and Osmani reports Horthy's roughly four-month fully automated factory ended in painstaking manual debugging [Source: raw/addyosmani-com-blog-software-factories.md]. Yoon's own position is that with production context for agents, "turning off the lights might not be so crazy after all" [Source: raw/newsletter-posthog-com-p-software-factories.md].

## Maturity ladders

| Ladder | Rungs | Source |
|---|---|---|
| Dan Shapiro's five levels (zero-indexed, so six) | Spicy autocomplete; coding intern; junior developer; developer as full-time reviewer; engineering team (you manage, agents work); dark software factory, "a black box that turns specs into software" | [Source: raw/simonwillison-net-2026-jan-28-the-five-levels.md] |
| Buetow's evolution | Pair programming with agents; agent teams and subagents; a manager thread running subagents; the still-unrealized dream of specs in, software out | [Source: raw/youtube-tnokpn0xs8c.md] |
| Kumar's levels | Level 2 one agent and one conversation; level 3 a few agents in parallel; level 4 a factory | [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md] |
| Snowflake's journey | Inner loop; outer loop (release); restructuring product work; restructuring the org | [Source: raw/youtube-dx9WXeDSg7I.md] |
| Situational Awareness letter | Chatbot; agent as "virtual intern"; HPMA "virtual department" | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |

Qodo's caution applies to all of them: "Teams say 'factory' at level 2 and stop asking the level 3 and 4 questions" [Source: raw/qodo-ai-blog-software-factory-checklist.md]. Buetow and Saarinen both reject the top rung as a near-term goal: specs-in, software-out is a "black box" Buetow does not expect, because humans stay in specification, and those specs then become the yardstick for verifying output [Source: raw/youtube-tnokpn0xs8c.md] [Source: raw/youtube-EbZHAgYglbw.md]. The HPMA rung is covered in [HPMA](hpma-highly-persistent-multi-agent-models.md).

## Inner loop and outer loop: one phrase, six meanings

Sources use the same pair of words for different boundaries, so check which one a source means:

- **Warp:** "The inner loop ships software. The outer loop improves the factory that ships it." This line is quoted in a research dump's web-search notes and does not appear on the fetched Warp overview page [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]. It is the meaning this knowledge base uses.
- **Osmani:** the inner loop is agent execution (investigate, fix, test, report); the outer loop is the human job of deciding, verifying, approving and carrying "the consequences of being wrong," with evidence as the boundary [Source: raw/addyosmani-com-blog-software-factories.md].
- **Snowflake (Vivek Raghunathan):** inner loop is code from a developer's workspace to main; outer loop is release velocity after main [Source: raw/youtube-dx9WXeDSg7I.md].
- **Spotify, via Firecrawl:** inner loop is deterministic verifiers; outer loop is CI and PR checks [Source: raw/firecrawl-dev-blog-ai-software-factory.md].
- **Lauren Tan:** inner loop is the agent writing and verifying code; the outer loop is connectors and events that start cloud agents, which only helps once the repository is trustworthy [Source: raw/youtube-7_kbBlaCQ9k.md] [Source: raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md].
- **Recurva (research paper):** neither loop ships software. The inner loop edits an agent's prompts, tool guidance and scripts, and the outer loop improves that inner loop [Source: raw/ContextWindow_-2134476488334348766.md].

Buetow describes the Warp meaning without the label, as the factory's second purpose [Source: raw/youtube-tnokpn0xs8c.md]. See [The Outer Loop](outer-loop-improving-the-factory.md).

## "Agent factory": two meanings

- **A factory run by agents.** Kumar defines an AI software factory as "a team of AI agents that works through a queue of tickets by itself while a person decides what goes into the queue," with agent roles such as product manager and engineer [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. Yegge started Gas Town because he "wanted Claude to run Claude" [Source: raw/youtube-SRhXgeNluIk.md].
- **A factory that produces agents.** A Reddit poster describes building an "AI Employee Factory," and a Show HN pitched a coding agent that configures voice agents (both only in the research dump) [Source: raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md]. Mastra's founders say users of their framework build "ai sres, gtm agents, all kind of internal slack agents," and treat their own Factory as an application on top of those primitives [Source: raw/news-ycombinator-com-item-50548660.md].

- **The clearest example of the second meaning** is Long Lake, a company that buys and runs services businesses. Its post "Building the Agent Factory at Long Lake" describes Nexus, a platform for producing agents from reusable parts for each business it owns [Source: raw/varunshenoy_-2133673232460845221.md]. It says the platform is in production across all its businesses and gives no measured results.

Evidence for the second meaning is still thin in this corpus. Say which one you mean.

## Sources

- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md): loop, harness, factory; light and dark; per-loop switch; Osmani's inner and outer loop; Bemer history
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md): Buetow's governance and improvement definition; cloud argument; skepticism of specs-in, software-out
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md): Saarinen's "just automations" and codebase-as-factory view
- [raw/youtube-7_kbBlaCQ9k.md](../raw/youtube-7_kbBlaCQ9k.md): Lauren Tan on the term's ambiguity, automating bad loops, inner and outer loop
- [raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md](../raw/redreamality-com-blog-lauren-tan-poteto-trust-before-parallel.md): summary of Tan's talk; Michelin kitchen; outer loop as connectors
- [raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md](../raw/stackoverflow-blog-2026-11-20-dispatches-from-o-reilly-inside-a-software-factor.md): eight-stage factory; Tížková and Factory.ai framing; build versus buy; local worktrees
- [raw/qodo-ai-blog-software-factory-checklist.md](../raw/qodo-ai-blog-software-factory-checklist.md): vendor definition; factory versus agentic SDLC; level-2 warning; term history
- [raw/firecrawl-dev-blog-ai-software-factory.md](../raw/firecrawl-dev-blog-ai-software-factory.md): vendor definition; five gated stages; Spotify's loop terms
- [raw/docs-warp-dev-platform-software-factory.md](../raw/docs-warp-dev-platform-software-factory.md): Warp's product definition (workers, foreman, blueprints)
- [raw/news-ycombinator-com-item-50548660.md](../raw/news-ycombinator-com-item-50548660.md): Mastra's kanban definition; "not a real architecture" critique; agents built on Mastra
- [raw/news-ycombinator-com-item-50859956.md](../raw/news-ycombinator-com-item-50859956.md): Hacker News definitions and dismissals
- [raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md](../raw/martinfowler-com-articles-exploring-gen-ai-harness-engineering-memo-html.md): harness definition and where human input belongs
- [raw/simonwillison-net-2026-jan-28-the-five-levels.md](../raw/simonwillison-net-2026-jan-28-the-five-levels.md): Dan Shapiro's five levels
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md): StrongDM's dark factory rules
- [raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md](../raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md): sponsored "dim factory" argument and adoption figures
- [raw/newsletter-posthog-com-p-software-factories.md](../raw/newsletter-posthog-com-p-software-factories.md): two-axis spectrum; lights-off requirements; Horthy summary
- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md): agents-as-team definition; levels; conference count
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): Snowflake's four steps and inner and outer loop usage
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): Yegge's origin story and build-it-yourself view
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md): JetBrains CEO on vibe-coded factories and the hard platform parts
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): virtual intern to virtual department ladder
- [raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md](../raw/last30days-ai-software-factory-and-agent-factory-2026-12-15.md): Warp inner and outer loop quote; "AI Employee Factory" and voice-agent items
- [raw/poteto-2130046873268334977.md](../raw/poteto-2130046873268334977.md): Lauren Tan's post calling the term a weasel word, and her seven layers (X post)
- [raw/pauldix-com-elements-of-a-software-factory.md](../raw/pauldix-com-elements-of-a-software-factory.md): twelve building blocks of a factory (essay by a database founder)
- [raw/pauldix-2132961835397664934.md](../raw/pauldix-2132961835397664934.md): X post introducing the building-blocks essay
- [raw/varunshenoy_-2133673232460845221.md](../raw/varunshenoy_-2133673232460845221.md): Long Lake's Nexus platform for producing agents (company post)
- [raw/donnfelker-2134319178139984258.md](../raw/donnfelker-2134319178139984258.md) — Buetow's reply calling factories a platform problem (X thread)
- [raw/ContextWindow_-2134476488334348766.md](../raw/ContextWindow_-2134476488334348766.md) — Recurva's use of inner and outer loop (X post on a paper)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — turns these definitions into an ordered build plan
- [Factory Reference Architecture](factory-reference-architecture.md) — the components most definitions share, in detail
- [The Outer Loop: Improving the Factory](outer-loop-improving-the-factory.md) — the loop this knowledge base means by "outer loop"
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the persistent, swarm-scale rung above the factory
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — what the light, dim and dark settings mean for reviewers
- [Case Studies and Implementations](case-studies-and-implementations.md) — how named factories instantiate these definitions
- [Criticisms and Open Debates](criticisms-and-open-debates.md) — the dismissals of the term and of dark factories in full
- [Agent Readiness: Preparing the Codebase](agent-readiness-preparing-the-codebase.md) — the codebase work behind the view that a factory is mostly your codebase

## Open Questions

- Is there any definition that both Saarinen ("just automations") and Tížková ("the whole lifecycle") would accept, or is the term naming two different things?
- The 5% / 34% adoption figures appear only in Sonar's sponsored piece, without a named survey. Find the underlying survey before reusing them.
- The Warp inner/outer loop quote comes from a research dump's web-search notes, not the fetched Warp page. Verify it on a Warp page before treating it as Warp's wording.
- Does dark-factory evidence exist beyond StrongDM's small team, and how did its scenario approach hold up after 2026?
- Is "agent factory" in the second sense (a system that produces agents) a real category? Long Lake now uses the term for a production platform, but it is one company describing itself.
