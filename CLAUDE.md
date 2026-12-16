# Software Factory & HPMA Knowledge Base

Karpathy-style LLM knowledge base on **AI software factories, agent factories and HPMA (highly persistent multi-agent models)**: the principles, architecture, methodologies and practitioner experience of running coding agents as a production line, and of long-lived swarms of agents coordinated by manager agents.

Seeded on 2026-12-15 from two last30days research runs (window 2026-11-15 to 2026-12-15) plus the primary sources they surfaced.

## Structure

```
raw/              # Fetched source documents (markdown with frontmatter)
raw/images/       # Downloaded media (post images, diagrams)
wiki/             # Compiled wiki articles (synthesized from raw sources)
outputs/          # Generated reports, analyses, query answers
scripts/          # ingest.js, compile.js, query.js (from kb-skills)
```

## Frontmatter Schema

Every file in `raw/` and `wiki/` must have YAML frontmatter:

```yaml
---
title: "Human-readable title"
source: https://original-url
author: Author Name       # optional
date: 2026-11-25          # publication date
fetched: 2026-12-15       # when we fetched it
type: tweet|article|paper|github|github-issue|forum-thread|video-transcript|research-report|wiki
status: raw|compiled|reviewed
source_method: x_api_v2_text|pdftotext|gh_api|last30days_transcript|last30days_engine|...  # optional, which fetcher produced the file
tags: [software-factory, hpma, verification]  # optional
---
```

Wiki articles use the schema in the kb-compile skill (`sources`, `source_count`, `status: draft|reviewed|needs_update`, `last_compiled`).

## Commands

- `npm run ingest -- <url|file>` — Fetch URLs into raw/ (`node scripts/ingest.js`)
- `node scripts/compile.js delta|index|health|status|group` — Compilation helpers
- `npm run query` — Query output naming
- Skills: `/kb-ingest`, `/kb-compile`, `/kb-query`, `/kb-lint`, `/kb-explore`, `/kb-status`

## Source Types

The ingest script handles:
- **x.com URLs** → X API v2 first (source of record, with replies unless `--no-replies`), then ScrapeCreators, then xAI Grok (`xai_grok_fallback`, unverified; treat as not ingested until checked).
- **news.ycombinator.com/item?id=N** → Hacker News Algolia API, saved as `raw/news-ycombinator-com-item-N.md` with the whole comment tree and a permalink on every comment (`type: forum-thread`, `source_method: hn_algolia_api`). The four HN files ingested on 2026-12-15 were made by a one-off script before ingest.js supported HN; same file names, slightly different layout.
- **dev.to articles** → the HTML page is often blocked (403); use the dev.to API (`https://dev.to/api/articles/<user>/<slug>`, field `body_markdown`), `source_method: devto_api`.
- **github.com issue and PR URLs** (`/issues/N`, `/pull/N`) → GitHub API: body, state, labels and every conversation comment, saved as `raw/github-com-<owner>-<repo>-issue-N.md` or `-pr-N.md` (`source_method: github_api`). The unauthenticated API allows 60 requests an hour; run with `GITHUB_TOKEN=$(gh auth token)` when that runs out. The three issues ingested on 2026-12-15 were fetched by hand (`source_method: gh_api`); same file names.
- **Other github.com URLs** → the repo's README.md.
- **PDF URLs** → `pdftotext` (reading-order mode).
- **Other web URLs** → HTML fetch and tag strip; falls back to agent-browser, then Grok.
- **YouTube talks/podcasts** → not fetched by the script. Transcript excerpts come from last30days runs (`source_method: last30days_transcript`, auto-generated, may contain transcription errors, usually capped at ~5,000 words).
- **last30days research dumps** → copied into `raw/` as `type: research-report`. These are evidence indexes, not primary sources: cite the primary source when one exists in `raw/`.

## Key Files

- `raw_source_list.txt` — Master list of source URLs
- `ingest_manifest.json` — Fetch status per URL
- `log.md` — Append-only operation log
- `.env` — Local API keys (`SCRAPECREATORS_API_KEY`, `XAI_API_KEY`) and `KB_ENV_FILE`, which points at a shared X credentials file outside the repo (only `X_*` vars are loaded from it). `.env` is gitignored; never commit keys, local paths or personal details, because this repo is public.

## Wiki Conventions

- Every wiki file starts with YAML frontmatter (see Frontmatter Schema)
- After frontmatter, a one-paragraph summary
- Every factual claim cites its source: [Source: filename.md]
- When new info contradicts existing content, flag explicitly:
  > CONTRADICTION: [old claim] vs [new claim] from [source]
- Use ## Related section for bidirectional links between wiki pages
- New articles start with status: draft. Mark reviewed after human verification.
- Separate what a source *measured or shipped* from what it *forecasts or sells*. Many sources here are vendor posts, sponsored content or a fund's investor letter; say so when it matters.
- The Situational Awareness letter (`raw/gwern-net-...`) carries a confidentiality notice, but it is publicly hosted on gwern.net and turns up in ordinary web searches. On 2026-12-16 the owner decided to keep its full text in this public repo. Wiki articles still paraphrase it and quote short phrases rather than long passages.
- Numbers from the Situational Awareness letter are the fund's own estimates unless a filing or first-party source confirms them.

## Glossary (house terms)

- **Software factory** — an automated, repeatable pipeline in which coding agents take work items (issues, specs, alerts) to verified, merged changes, with humans setting intent and bounds. Definitions vary widely; see `wiki/what-is-a-software-factory.md`.
- **Light / dim / dark factory** — how much of the line runs without humans: humans review everything / humans set bounds and checks can halt the line / no human writes or reviews code.
- **Agent factory** — used two ways: a factory *run by* agents, or a system that *produces* agents (an "AI employee factory"). Say which.
- **HPMA** — "highly persistent multi-agent" models (Aschenbrenner, Situational Awareness LP Letter 5, Nov 2026): hundreds or thousands of agents working for days or weeks, coordinated by always-on manager ("Chief of Staff") agents.
- **Inner loop / outer loop** — house sense: the loop that ships software vs. the loop that improves the factory that ships it (Warp's framing, known here only via the research dump). Sources use "outer loop" in at least three other ways (release velocity at Snowflake, tools and events around the agent for Lauren Tan, everything after the developer's workspace); say which sense you mean.

## Focus Areas

1. **Definitions and maturity models** — what a software factory is (and is not), light/dim/dark levels, HPMA as the persistent, swarm-scale form.
2. **Architecture** — planners and foremen, work queues and WIP limits, isolation (worktrees, sandboxes), durable state (event logs, task boards), merge queues, the outer improvement loop.
3. **Verification and human attention** — independent verification, layered review, approval gates, review as the bottleneck, trust before parallelism.
4. **Coordination, safety and governance** — multi-agent failure modes, shared state, least privilege, prompt injection, budgets, loop detection, rogue swarms.
5. **Practitioner experience and economics** — case studies (GRIMM, Gas Town, Snowflake, StrongDM, Mastra, cos-kit), costs, org change, entropy and model churn, and the critics.

## Related knowledge bases

- [harness-engineering-kb](https://github.com/newton20/harness-engineering-kb) (a sibling folder, `../harness_engineering/`, in the maintainer's checkout) — agent harness design (long-running agents, multi-agent reliability, auto mode). Link to it rather than duplicating harness-level material.
