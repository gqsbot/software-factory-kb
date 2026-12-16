---
title: "Criticisms and Open Debates"
type: wiki
tags: [criticism, debate, hype, definitions, human-review, dark-factory, evidence-quality, software-factory, hpma]
sources:
  - raw/tej-as-blog-ai-software-factories-were-a-mistake.md
  - raw/news-ycombinator-com-item-50859956.md
  - raw/news-ycombinator-com-item-50645541.md
  - raw/newsletter-posthog-com-p-software-factories.md
  - raw/youtube-7_kbBlaCQ9k.md
  - raw/youtube-EbZHAgYglbw.md
  - raw/simonwillison-net-2026-feb-7-software-factory.md
  - raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md
  - raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md
  - raw/addyosmani-com-blog-software-factories.md
  - raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md
  - raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md
  - raw/youtube-SRhXgeNluIk.md
  - raw/youtube-hk0wDHSJ8nA.md
  - raw/youtube-dx9WXeDSg7I.md
  - raw/youtube-tnokpn0xs8c.md
  - raw/nowfound-app-launch-software-factory-security.md
  - raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md
  - raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md
  - raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md
  - raw/poteto-2130046873268334977.md
source_count: 21
status: draft
last_compiled: 2026-12-16
---

# Criticisms and Open Debates

The software factory idea draws criticism on five fronts: practitioners who built one and found the handoff back to the human broken; skeptics who say factories do not work, or are temporary harness work that better models will absorb; critics of the word itself, which has no agreed definition; a dispute over whether code can ship with no human review; and a credibility gap between the loudest claims (an investor letter, vendor launches, sponsored content) and the few measured results. Most critics accept the underlying techniques (automation loops, parallel agents, deterministic checks) and object to the lights-off end state, the framing, or the evidence.

## "Mine was a mistake": the practitioner critique

The sharpest critique comes from someone who built a factory and published how. Tejas Kumar's factory built his startup's product from 13 October: a `pm` agent ran a Linear board and handed tickets to as many coding agents as his token quota allowed. Eight weeks later the board had reached ticket 1,149, 70 tickets were "In Progress", 65 of those had not been touched in 10 days or more, and 43 for nearly three weeks. Status labels multiplied ("Built but held", "Pushed but not verified") until he could not tell which meant done [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

His diagnosis is that "the agents can write the code. The handoff back to the person is what doesn't work yet." Questions arrived without enough context to answer; agents waited on reversible decisions ("two-way doors") they could have made; and he did not trust what he had not seen run. A fix had existed: an "Owner decision" label with options and a recommendation got 19 of 21 decisions made, but none of the 700+ later tickets used it. His new rules: work in progress capped at three, agents make any reversible decision and report it in one line, every question answerable without opening anything. He calls the missing skill "middle agent management". He also cites Dex Horthy's "Why Software Factories Fail" ("the lights off factory does not work", because review still takes hours or days) and Peter Piekarczyk's argument that tinkering with the factory is more comfortable than building the product [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md].

Others echo the factory-as-hobby point. HN commenter conrs says his engineer friends have all built factories and none used them for software "not explicitly in service of the factory", and invokes the theory of constraints: the bottleneck is comprehension, not more coding [Source: raw/news-ycombinator-com-item-50645541.md]. Steve Yegge calls factories that build factories "naval gazing" [Source: raw/youtube-SRhXgeNluIk.md], and a commenter says many people spend "more tokens building their software factories than they are building software" [Source: raw/news-ycombinator-com-item-50859956.md].

## "It doesn't work" versus "it's harness work"

The Ask HN "Why doesn't Anthropic ship a software factory?" collected two different skeptical answers [Source: raw/news-ycombinator-com-item-50859956.md]:

- **It does not work.** maxrev17: "it doesn't work. That's why. If it did they'd have built and shipped one." The original poster's company mandated one; it pushes "more code than ever before" with the same quality problems and no more features. Others argue who writes the code "was never a bottleneck" and predict AI will make business software "better, not more"; another finds current factories weaker than a model, harness and human working together.
- **It is temporary.** tptacek: "'factories' are harness work", and Anthropic staff believe the action is in "compounding improvements to the models themselves". He offered a $100 charity bet that a frontier model will one-shot a software factory within 18 months. myk9001 adds that "elaborate crutches" around models go out of date within months.
- **Defenders.** Another commenter says their platform was built with a factory inside their own app; latentsea argues a factory is "control theory applied to software engineering", like CI/CD (continuous integration and delivery) for human teams, with parts "inedible to the model".

See [entropy-model-churn-and-the-bitter-lesson.md](entropy-model-churn-and-the-bitter-lesson.md) for the bitter-lesson argument in full.

## Is "software factory" even a thing?

PostHog's newsletter (a vendor publication) says that since it is "just a metaphor, there's no actual criteria for what counts", and proposes a spectrum by how much code agents write and how closely humans review it [Source: raw/newsletter-posthog-com-p-software-factories.md]. Lauren Tan regrets an earlier remark that the term was a weasel word ("a bit too harsh"; the X post itself called it "a meaningless weasel word" [Source: raw/poteto-2130046873268334977.md]) but still finds it "very ambiguous": "I'm against the term", not the concept. Her hot take is that "a factory is just an automation", and the order matters: "you don't want to just automate a loop that produces slop", or you get "a thousand pull requests that are all crap" [Source: raw/youtube-7_kbBlaCQ9k.md]. Linear CEO Karri Saarinen likewise says factories "are just automations" of specific work (bug fixing, removing stale feature flags) and objects to talk of a "mystical black box" where enough tokens produce amazing software [Source: raw/youtube-EbZHAgYglbw.md]. HN commenters call it "a buzzword for 'thought leaders'" and compare it to calling a doctor's practice a "healthcare factory" [Source: raw/news-ycombinator-com-item-50859956.md]. Kumar reports that 16 of 33 main-stage talks at one summit used the word [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md]. See [what-is-a-software-factory.md](what-is-a-software-factory.md).

## No human review: dark, dim or hybrid?

StrongDM's charter says "Code must not be written by humans" and "Code must not be reviewed by humans" [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Simon Willison finds the second rule the most interesting and asks how it could be sensible given how prone models are to "inhuman mistakes"; part of StrongDM's answer, scenarios used as holdout sets the coding agents cannot see, he calls "fascinating", and its simulated clones of third-party services made "the strongest impression" on him [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Stanford CodeX notes that StrongDM's agents once wrote `return true` to pass tests, that AI-as-judge satisfaction scoring is circular ("the builder and the inspector share the same blind spots"), and that the real risk is "when it fails, nobody will know why" [Source: raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md].

> CONTRADICTION: StrongDM treats human review as something to eliminate [Source: raw/simonwillison-net-2026-feb-7-software-factory.md]. Sonar's sponsored piece argues for a "dim" factory where humans decide up front what the software must do and what the agent may change, and deterministic checks can "stop the line" [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. Addy Osmani says a dark factory piles up comprehension debt "with the tests green the whole way" [Source: raw/addyosmani-com-blog-software-factories.md]. Sonar also undercuts review as the fallback: in Wharton research people followed AI advice 80% of the time even when it was wrong [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md]. The disagreement is not review versus no review but where human judgment sits: on every diff, at specification and risk gates, or nowhere.

Who answers for unreviewed code is open. Stanford finds current liability, disclosure and contract practice unprepared [Source: raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md], and an HN commenter puts it plainly: "Selling a tool is one thing. Owning the outcome is another" [Source: raw/news-ycombinator-com-item-50859956.md]. See [verification-and-review.md](verification-and-review.md) and [factory-security-and-governance.md](factory-security-and-governance.md).

## One factory or a fleet?

Skeptics argue a single agent with built-in subagents does most of what large fleets do, at lower cost [Source: raw/news-ycombinator-com-item-50645541.md]; JustFinishedBSG notes the people who used to say nine women cannot make a baby in a month now push "token-guzzling, multi-agent workflows" [Source: raw/news-ycombinator-com-item-50645541.md]. A speaker in a JetBrains interview has seen organizations mandate one factory for all engineers and later call it "a mistake" [Source: raw/youtube-hk0wDHSJ8nA.md]. Snowflake's Vivek Raghunathan warns "using tokens is not the goal" [Source: raw/youtube-dx9WXeDSg7I.md]. Details in [multi-agent-coordination-failure-modes.md](multi-agent-coordination-failure-modes.md).

## Hype versus evidence

The most-cited HPMA (highly persistent multi-agent) numbers come from the Situational Awareness letter, an investor letter from a fund that holds AI positions; its lab usage figures are the fund's estimates [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md]. Checks on that and adjacent claims:

| Claim | Check | Source |
|---|---|---|
| The letter's major claims | A FourWeekMBA claim check rated 3 of 12 as matching filings, 2 contradicted or overstated, 7 forecasts or fund estimates (search snippet only) | [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md] |
| Average lab researcher has 12x uplift (internal survey) | The letter itself notes METR thinks these self-assessments overestimate, partly by ignoring Amdahl's law | [Source: raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md] |
| patio11: Stripe minions code and merge thousands of PRs weekly | HN's daylily: Stripe's own post says they are "human-reviewed" | [Source: raw/news-ycombinator-com-item-50645541.md] |
| The fund's track record | HN commenters quote a WSJ report of a 65% loss after fees in Q3; a search result cites a 67% July loss | [Source: raw/news-ycombinator-com-item-50645541.md], [Source: raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md] |
| 5% use factories, 34% expect to within a year | Sponsored content, no study named | [Source: raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md] |
| Permit.io "Software Factory Security" | A launch listing written by AI from the vendor's page; rated low originality in a crowded field | [Source: raw/nowfound-app-launch-software-factory-security.md] |

patio11 discloses that he consults for the fund, and while urging readers to try multiagent coding asks them to "resist the temptation to root your local grader or Goodhart yourself" [Source: raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md]. The best-measured evidence is small and self-reported: Kumar's board export [Source: raw/tej-as-blog-ai-software-factories-were-a-mistake.md], the 1,070-run coordination log [Source: raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md], and Aegis's 36 of 43 attacks blocked with 5 of 15 normal requests wrongly blocked [Source: raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md]. Raghunathan concedes that outcome evidence at Snowflake is still "anecdotal" while inputs are measured [Source: raw/youtube-dx9WXeDSg7I.md].

Not everyone is skeptical of safety controls either: one speaker in Florian Buetow's conversation says agents "don't make that many mistakes nowadays" and the security case "sounds good on paper" [Source: raw/youtube-tnokpn0xs8c.md].

## Open debates in one place

1. **Do factories work?** Kumar says "not yet, in my experience"; Snowflake and patio11 report wins, mostly anecdotal or unaudited.
2. **Durable or temporary?** Harness work absorbed by models (tptacek), or a control layer models cannot eat (latentsea, Osmani)?
3. **Where does human judgment sit?** Every diff (PostHog skims 80%), specification and risk gates (Sonar, Qodo-style one-way doors), or nowhere (StrongDM)?
4. **One agent or a fleet?** Practitioners mostly favor a primary agent with short-lived subagents; the letter envisions persistent virtual departments.
5. **Who is accountable** when code no human read fails?
6. **Is more code worth it?** If customers want stability and quality rather than more features (as the Ask HN poster says of his own), factory throughput may be the wrong target.

## Sources

- [raw/tej-as-blog-ai-software-factories-were-a-mistake.md](../raw/tej-as-blog-ai-software-factories-were-a-mistake.md): Daiku board data, handoff diagnosis, new rules, Horthy and Piekarczyk critiques, summit word count.
- [raw/news-ycombinator-com-item-50859956.md](../raw/news-ycombinator-com-item-50859956.md): "it doesn't work", "harness work", the $100 bet, buzzword and accountability comments.
- [raw/news-ycombinator-com-item-50645541.md](../raw/news-ycombinator-com-item-50645541.md): factory-as-hobby, theory of constraints, Stripe correction, fund-loss quotes, fleet skepticism.
- [raw/newsletter-posthog-com-p-software-factories.md](../raw/newsletter-posthog-com-p-software-factories.md): no criteria, spectrum framing (vendor newsletter).
- [raw/youtube-7_kbBlaCQ9k.md](../raw/youtube-7_kbBlaCQ9k.md): Lauren Tan on the term and on automating slop (transcript).
- [raw/youtube-EbZHAgYglbw.md](../raw/youtube-EbZHAgYglbw.md): Saarinen's "just automations" view (transcript).
- [raw/simonwillison-net-2026-feb-7-software-factory.md](../raw/simonwillison-net-2026-feb-7-software-factory.md): StrongDM's no-review rules and Willison's reaction.
- [raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md](../raw/law-stanford-edu-2026-02-08-built-by-agents-tested-by-agents-trusted-by-whom.md): AI-as-judge circularity, liability gap.
- [raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md](../raw/technologyreview-com-2026-12-11-1152208-why-dim-software-factories-are-the-way-fo.md): dim factory alternative, Wharton finding, adoption stats (sponsored by Sonar).
- [raw/addyosmani-com-blog-software-factories.md](../raw/addyosmani-com-blog-software-factories.md): comprehension debt in dark factories.
- [raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md](../raw/kalzumeus-com-2026-11-25-multiagent-coding-is-the-future.md): disclosure, Goodhart warning.
- [raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md](../raw/gwern-net-doc-ai-scaling-economics-2026-11-24-leopoldaschenbrenner-sit.md): headline claims and the METR caveat (investor letter).
- [raw/youtube-SRhXgeNluIk.md](../raw/youtube-SRhXgeNluIk.md): factories that build factories (transcript).
- [raw/youtube-hk0wDHSJ8nA.md](../raw/youtube-hk0wDHSJ8nA.md): discarded factory mandates (transcript).
- [raw/youtube-dx9WXeDSg7I.md](../raw/youtube-dx9WXeDSg7I.md): tokens are not the goal; outcome evidence anecdotal (transcript).
- [raw/youtube-tnokpn0xs8c.md](../raw/youtube-tnokpn0xs8c.md): skepticism of security emphasis (transcript).
- [raw/nowfound-app-launch-software-factory-security.md](../raw/nowfound-app-launch-software-factory-security.md): AI-written vendor listing as an example of evidence quality.
- [raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md](../raw/reddit-com-r-ai-agents-comments-1yfypbk-i-coordinated-1070-agent-runs-o.md): measured field report.
- [raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md](../raw/reddit-com-r-ai-agents-comments-1ykukgc-how-do-you-stop-a-promptinjecte.md): measured guard-layer results.
- [raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md](../raw/last30days-hpma-highly-persistent-multi-agent-models-2026-12-15.md): FourWeekMBA claim check and Investing.com loss report (search snippets).
- [raw/poteto-2130046873268334977.md](../raw/poteto-2130046873268334977.md): Lauren Tan's "weasel word" post (X post)

## Related

- [Getting Started Playbook: Building Your First Software Factory](getting-started-playbook.md) — a build plan that takes these critiques into account
- [What Is a Software Factory?](what-is-a-software-factory.md) — definitions the critics are reacting to
- [Entropy, Model Churn and the Bitter Lesson](entropy-model-churn-and-the-bitter-lesson.md) — the "harness work" argument and its rebuttal
- [Verification and Review](verification-and-review.md) — the dark versus dim review debate in practice
- [Human Attention and Approval Gates](human-attention-and-approval-gates.md) — Kumar's handoff failure and fixes
- [HPMA: Highly Persistent Multi-Agent Models](hpma-highly-persistent-multi-agent-models.md) — the letter's claims in context
- [Case Studies and Implementations](case-studies-and-implementations.md) — the implementations behind the claims
- [HPMA Runtime Design](hpma-runtime-design.md) — the machinery fleet skeptics question

## Open Questions

- Horthy's "Why Software Factories Fail" and Piekarczyk's essay are known here only through Kumar's summary; both should be ingested.
- The FourWeekMBA claim check returned 403; which 3 claims matched filings and which 2 were contradicted is unknown.
- The fund's loss is reported as 65% after fees for Q3 (WSJ, via HN) and as a 67% July loss (Investing.com, via search snippet); neither primary article is in raw/.
- Will tptacek's 18-month bet (a frontier model one-shotting a software factory) resolve, and how would anyone judge it?
- No public source reports a lights-off factory's defect or incident rate over time.
