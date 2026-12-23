---
title: "With models later than Claude 5.5, structured outputs might never match schema"
source: https://news.ycombinator.com/item?id=51000342
author: nreece
date: 2026-12-22
fetched: 2026-12-22
type: forum-thread
status: compiled
source_method: hn_algolia_api
points: 61
linked_url: https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches
comments_fetched: 13
compiled_to:
  - wiki/ai-code-review-bot-and-slop.md
compiled_date: 2026-12-22
---

# With models later than Claude 5.5, structured outputs might never match schema

Hacker News story posted by nreece on 2026-12-22 (61 points). Linked URL: https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches

## Comments

13 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**sameaseverwas** (2026-12-22, https://news.ycombinator.com/item?id=51000798):
Why is this? Is structured output a safety risk? Is it too useful for distillation somehow?

> **greatgib** (2026-12-22, https://news.ycombinator.com/item?id=51001115):
> Some suggest that it might be because of the watermark. As it is impossible to do if your output is deterministic.
> 
> It's nice to see that thanks to Anthropic we can progress downward to obscurity!

> > **thenewnewguy** (2026-12-22, https://news.ycombinator.com/item?id=51001122):
> > Very unlikely - Claude has rolled out the watermark to pretty much all of their models: https://support.claude.com/en/articles/16266773-how-claude-marks-ai-generated-content

> > **stuaxo** (2026-12-22, https://news.ycombinator.com/item?id=51005644):
> > Yeah it has to be the watermark.

**bensyverson** (2026-12-22, https://news.ycombinator.com/item?id=51001131):
I do wish they would explain the "why" a little bit. It's a frustrating change for application developers.

**LambdaComplex** (2026-12-22, https://news.ycombinator.com/item?id=51001643):
> Detect the schema_enforcement_failed stop reason, recover from it, and test your handling.

Well the good news is that Claude clearly wrote this page, so maybe its contents is a hallucination and it isn't actually accurate.

**jdlshore** (2026-12-22, https://news.ycombinator.com/item?id=51002151):
God, this writing is terrible. Somebody tell Anthropic to stop sniffing their own glue.

I _think_ what it means is:

1) You asked for structured output

2) Claude tried to get your prompt to return results that matched your provided schema

3) It failed so many times that it gave up. Probably because your prompt and schema are incompatible.

I'm also guessing that this isn't a new problem, but that in Claude >5.5 there's now a dedicated error for it.

Jeeeezus that writing is bad.

> **_kulang** (2026-12-22, https://news.ycombinator.com/item?id=51004704):
> Clear writing is a sign of clear thinking

> > **nullc** (2026-12-22, https://news.ycombinator.com/item?id=51005894):
> > and cryptic jargon is a sign of a cult

> **icedchai** (2026-12-22, https://news.ycombinator.com/item?id=51007181):
> Yep. I found it basically unreadable.

**skeledrew** (2026-12-22, https://news.ycombinator.com/item?id=51005545):
Just in case a schema enforces something their guardrails refuse.

**mxey** (2026-12-22, https://news.ycombinator.com/item?id=51006735):
> The response has a 200 status code and stop_reason: "schema_enforcement_failed"

Whyyyy would it have a 200

**quik95** (2026-12-22, https://news.ycombinator.com/item?id=51009116):
> The response has a 200 status code and stop_reason: "schema_enforcement_failed"

Truly a beacon of intelligence

