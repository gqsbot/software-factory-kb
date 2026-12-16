---
title: "What actually kept an AI-assisted 4-app monorepo maintainable past 1,430 merged PRs (Codex + Claude Code + Antigravity)"
source: https://www.reddit.com/r/ChatGPTCoding/comments/1ydo4qs/what_actually_kept_an_aiassisted_4app_monorepo/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/ChatGPTCoding
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/outer-loop-improving-the-factory.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Dec 5, 2026) the repo is at 1,435 merged PRs (2,430 commits on main), archives ~376M stop and vehicle rows across 807 daily Parquet files on Cloudflare R2, and runs for roughly US$10/mo with no PostgreSQL database.

Most AI coding threads talk about day-one speed. The hard part is month three, when agents start drifting on naming, silently masking missing data as zero, or breaking a boundary you fixed two weeks ago. Here are the six workflow habits that actually held up, plus a few traps that still bite.

Full repo (MIT, runs locally with bun run dev and no local DB or API keys): https://github.com/yesid-dev/transit

1. Keep AGENTS.md tiny and move plans out of the repo

My root AGENTS.md is ~5.7 KB. It only holds local commands, hard boundaries, and how to recover scope. Roadmaps, slices, architecture records, and session handoffs live in Notion and get fetched on demand over MCP. When I tried keeping months of markdown specs inside git, agents burned context reading stale docs and contradicted older decisions.

2. Put a GLOSSARY.md at the repo root

Agents love inventing synonyms. Without a glossary, one session calls a non-reporting bus "ghost", another calls it "stale", and another treats it as "on time". Locking exact terms in GLOSSARY.md (Live age, Estimated position, Silent trip, Record) cut down prompt repetition across models and kept English and French UI copy aligned.

3. Turn "don't do that" rules into automated tests, not longer prompts

Every time a model slipped on an invariant twice, I deleted the reminder from prompts and wrote a test or schema check instead. Examples:

Keeping transport status tokens separate from general UI signal colors (apps/web/src/lib/styles/statusTokenOwnership.test.ts).

Strict boundary enforcement: apps/web only calls /v2/* on apps/data-proxy (a Cloudflare Worker) and never reads R2 directly.

Honest missing-data handling: when a feed drops or a bus stops reporting, unmeasured stops stay excluded or flagged (capture_gap / NULL delay), never defaulted to 0. Models really want to write COALESCE(delay, 0) unless tests yell at them.

4. Split roles across models instead of forcing one session to do everything

I run tasks in small, bounded packets (one concrete outcome, validation gate, and stop condition per PR) and split work across providers:

Claude Code for architecture planning, larger refactors, Svelte 5 reactivity, and keeping code clean across packages.

Codex for tight scoped implementation slices, backend Python/DuckDB work, debugging edge cases, and stubborn test fixes.

Antigravity (Gemini) for fast UI/frontend iteration, MapLibre exploration, and reviewing diffs with a fresh pair of eyes.

Having a different model review a PR than the one that wrote it caught subtle bugs (especially timezone/service-date rollovers and silent fallback behavior) way faster than asking the same session "are you sure?".

5. Keep the architecture boring enough to reason about one box at a time

The monorepo has four separate apps with explicit contracts between them:

apps/db (Python, DuckDB, uv): polls GTFS / GTFS-RT on an Oracle Cloud Always Free VM into raw R2 buckets and builds daily v13 Parquet editions + live snapshots.

apps/engine (Python, DuckDB, Uvicorn + Cloudflare Container fallback): read-only DuckDB query engine for arbitrary date-range Record queries.

apps/data-proxy (Cloudflare Workers, R2, KV): public /v2/* API with edge caching, Range-cached Parquet, and self-hosted Protomaps .pmtiles basemaps (zero tile API keys).

apps/web (SvelteKit, Svelte 5, Tailwind CSS 4, MapLibre GL, DuckDB-WASM): bilingual frontend deployed on Cloudflare Workers.

Using daily append-only Parquet on R2 instead of a mutable Postgres database didn't just hold hosting cost around ~US$10/mo. It made AI debugging much easier because every day's output is an immutable versioned file you can inspect directly in DuckDB instead of reproducing mutable DB state.

6. What still trips AI agents up

Silent fallbacks: models default to swallowing errors or returning empty arrays just to get green tests. "Unknown is not zero; missing, stale, and unsupported are separate states" became a permanent review check.

Worktree/branch assumptions: in parallel sessions, agents assume origin/main is current unless step one forces checking git status and the actual HEAD.

Oversized PRs: any packet spanning both the data pipeline and UI degrades fast. Keeping PRs small (hence 1,435 merged ones) kept every diff readable enough for me to understand and maintain myself.

Open-source code + queryable dataset

If you want to inspect the AGENTS.md, GLOSSARY.md, provider YAML configs, or test setup:

GitHub (MIT): https://github.com/yesid-dev/transit

Public read-only Frozen DuckLake catalog (~6.3 MB metadata, 376M rows across 8 tables: stop_events, trip_days, scheduled_stop_times, vehicle_positions, feed_polls, alerts, prediction_samples, segment_runs, DuckDB 1.3+):

INSTALL ducklake; LOAD ducklake;
ATTACH 'ducklake:https://data.yesid.dev/v2/open-data/catalog.ducklake' AS transit (READ_ONLY);
USE transit;
SHOW TABLES;

Live map (free, no ads or login): https://transit.yesid.dev/?ref=r_chatgptcoding

Curious how others here handle multi-month context drift once a repo grows past a few hundred PRs. Are you keeping specs in git, pulling them from Notion/Linear via MCP, or regenerating context files as you go?

Read more
Share
Roblox
•
Ad
Precise aim and fast reactions decide the winner in Roblox's intense FPS experiences.
Play Now
roblox.com
Collapse video player
Sort by:
Comments Section
torvalds75
•
10d ago

The point in #1 matches what I've seen most: the thing that drifts by month three isn't the code, it's the reasoning. An agent re-reads a spec that says "do X", never learns that X was tried and dropped two weeks ago, and happily reintroduces it.

What helped me was keeping one record per decision rather than one big plan doc: what was decided, what was rejected and why, and what's next. Small enough that an agent can load just the one it needs, and closing it is the signal that it's settled. Your "turn repeated slips into tests" rule is the same idea from the other side: once a decision is load-bearing, it should be enforced, not remembered.

One thing I'd ask: how do you keep the Notion side from going stale? When the handoff lives somewhere the agent only reads on demand, the risk is it skips the fetch and works from the AGENTS.md alone.

For what it's worth I went the other way and put those decision records on GitHub Issues next to the code, so the PR that closes a decision links to it and any new Codex or Claude Code session can rehydrate from the ticket. I build a tool around that, trailhead (MIT): https://github.com/ToRvaLDz/trailhead. Not saying it beats Notion, mostly that the issue tracker you already have can do this job too.

com-plec-city
•
10d ago

GLOSSARY.md seems like a great idea, never considered it, thanks.

MystikDragoon
•
9d ago

Creating a glossary is a practice I learned in my software engineering courses about 10 years ago. Glad to know it’s still useful today with AI.

RustOnTheEdge
•
10d ago

The OP and all four comments are clearly bots wtf am I still doing here jfc

mgkDante
•
10d ago

I'm not a bot 😭 hahaha i did write the post with AI but it's 100 me and my account

Lower-Investment2403
•
10d ago

for drift i stopped adding to the context file and started rebuilding it. each session gets a short brief pulled from git log, open issues and the last failing test, and older plans stay out of the prompt entirely. the thing that actually caught the drift was counting follow up commits on merged prs inside a week, once that passes about one in ten the brief is missing a boundary rather than the model being worse.

quiet_ops_builder
•
10d ago

i'd keep the stuff that rarely changes, like boundaries and naming rules, in the repo right next to the code so the agent can't miss it. the fast-moving plans are fine in notion over mcp, but only if the agent has to fetch them by name at the start of a task, otherwise it just guesses from whatever it already has. do you ever catch an agent skipping the handoff notes and winging it?

shetritr
•
10d ago

the missing-data-as-zero one is the scary one, nothing fails so no review catches it. did you end up with a type or a lint for it, or is it just a rule in AGENTS.md?

statichoodie
•
10d ago
Right-Performance-93
•
10d ago

a line in agents.md does not catch a delay that comes back as 0. i fail a test on a dropped feed when that field is 0 instead of empty. the glossary never runs.

iamjeevanvj
•
8d ago

The part I would be most curious about, with three different agents in one repo, is how you stop each tool from inventing its own structure. What has helped me is one short AGENTS.md (or a small rules file that each tool can see) with the layout, the test commands, and a clear "do not touch" list for generated or data folders.

Then I would keep session-specific decisions out of that file and put them in a short handoff note, so Codex and Claude Code are not rereading a novel of old context. The 1,400+ PR pace is impressive; a shared, boring rules file is usually what keeps that from turning into three slightly different codebases.

yellow-llama1
•
8d ago

Your boundary between apps/web and apps/data-proxy is a good example of an architectural decision that should be enforced in CI.

How are you currently detecting indirect violations of that boundary? Let's be honest, agents go rogue quite often (based on privately ran benchmarks). For example, an agent introducing a shared utility that eventually gives the frontend access to storage.

I'm building enola, an open-source architectural analysis tool. We made a strong opinion to keep everything as declared rules, upon violations we simply tell the agents to refactor and block the merge.

People also ask about section
People also ask about
Best practices for maintaining a monorepo
Open-source tools for live transit maps
Innovative ways to use ChatGPT in coding
Best AI tools for debugging code
Unique coding projects using AI assistance
More posts you may like
Related posts
Monorepo vs Polyrepo for AI-driven development
r/ExperiencedDevs
•
8mo ago
Monorepo vs Polyrepo for AI-driven development
27 comments
anthropic-ai
•
Ad
The kind of partnership that makes you feel like you’ve leveled up. Try Claude Code and start building your next project.
claude.com
Download
ChatGPT-4o Is Still Here!
r/SAVEGPTLEGACYMODELS
•
3mo ago
ChatGPT-4o Is Still Here!
33 upvotes · 28 comments
WAS EXCITED TO TRY CHAT GPT PLUS UNTIL...
r/AI_India
•
5d ago
WAS EXCITED TO TRY CHAT GPT PLUS UNTIL...
22 upvotes · 25 comments
Experience moving from multirepo to monorepo
r/ExperiencedDevs
•
2mo ago
Experience moving from multirepo to monorepo
222 upvotes · 253 comments
Monorepo, is it worth considering?
r/ExperiencedDevs
•
5y ago
Monorepo, is it worth considering?
206 upvotes · 164 comments
ChatGPT Plus: This So-Called Merger Is Nothing More Than a Disguised Downgrade
r/chatgptplus
•
8d ago
ChatGPT Plus: This So-Called Merger Is Nothing More Than a Disguised Downgrade
60 upvotes · 55 comments
Can I use multiple accounts in Antigravity?
r/google_antigravity
•
9mo ago
Can I use multiple accounts in Antigravity?
5 upvotes · 65 comments
The uncertainty around the ChatGPT/codex usage merge is driving me nuts
r/OpenAI
•
6d ago
The uncertainty around the ChatGPT/codex usage merge is driving me nuts
2 upvotes · 17 comments
If you run multiple AI agents on the same repo, how do you stop them stepping on each other?
r/ChatGPTCoding
•
4mo ago
If you run multiple AI agents on the same repo, how do you stop them stepping on each other?
12 upvotes · 49 comments
Pros of monorepo?
r/ExperiencedDevs
•
2y ago
Pros of monorepo?
102 upvotes · 141 comments
ChatGPT Pro renewal refund: request within minutes, automated refusals, no confirmed human review
r/OpenAI
•
2mo ago
ChatGPT Pro renewal refund: request within minutes, automated refusals, no confirmed human review
10 upvotes · 16 comments
Anthropic's monorepo hit 30,401 code merges in a single day (Sep 9), forcing them to build their own version control system to replace Git. Anthropic is cooking!
r/accelerate
•
2mo ago
Anthropic's monorepo hit 30,401 code merges in a single day (Sep 9), forcing them to build their own version control system to replace Git. Anthropic is cooking!
41 upvotes · 13 comments
Claude Code with monorepos
r/ClaudeAI
•
1y ago
Claude Code with monorepos
1 upvote · 3 comments
Is a monorepo better for agents? Why?
r/CLine
•
10mo ago
Is a monorepo better for agents? Why?
4 upvotes · 7 comments
For those running Claude Code on large monorepos , how are you structuring your CLAUDE.md without bloating context?
r/ClaudeAI
•
2mo ago
For those running Claude Code on large monorepos , how are you structuring your CLAUDE.md without bloating context?
19 upvotes · 19 comments
Built something with Codex? Here’s how to deploy and host it live
r/Hostinger
•
6mo ago
Built something with Codex? Here’s how to deploy and host it live
6 upvotes · 5 comments
Anthropic designs new in-house monorepo source control system "Scion", code review tool "Antique", designed for massive scale
r/programming
•
2mo ago
Anthropic designs new in-house monorepo source control system "Scion", code review tool "Antique", designed for massive scale
22 comments
Chat & work merged. Now I am finally pissed
r/ChatGPTPro
•
21d ago
Chat & work merged. Now I am finally pissed
22 upvotes · 19 comments
OpenAI adds parallel agents to GPT-6 Pro in ChatGPT
r/OpenAI
•
2mo ago
OpenAI adds parallel agents to GPT-6 Pro in ChatGPT
240 upvotes · 40 comments
Unlimited chat ?
r/ChatGPTPro
•
2mo ago
Unlimited chat ?
9 upvotes · 22 comments
Warning: downgrading ChatGPT Pro mid-week re-measures your existing usage against the smaller plan — I started my "new" plan at 0% for the whole week, and support says there's no appeal.
r/OpenAI
•
1mo ago
Warning: downgrading ChatGPT Pro mid-week re-measures your existing usage against the smaller plan — I started my "new" plan at 0% for the whole week, and support says there's no appeal.
20 upvotes · 41 comments
monorepo or not
r/reactjs
•
1y ago
monorepo or not
11 upvotes · 56 comments
Need suggestions for Claude.md setup in momorepo
r/ClaudeAI
•
1y ago
Need suggestions for Claude.md setup in momorepo
1 upvote · 14 comments
I built a zero-dependency, local-first dashboard for Antigravity to track prompt cache decay, real decode/E2E TPS, and API-equivalent cost
r/GeminiAI
•
23d ago
I built a zero-dependency, local-first dashboard for Antigravity to track prompt cache decay, real decode/E2E TPS, and API-equivalent cost
1 upvote
Using Claude Code in a Large Monorepo: Practical Questions About Structure, Discoverability & Workflow
r/ClaudeCode
•
1y ago
Using Claude Code in a Large Monorepo: Practical Questions About Structure, Discoverability & Workflow
14 upvotes · 12 comments
VIEW POST IN
Français
Português (Brasil)
See more
Public
Home
Popular
News
Explore
Best of Reddit
Best of Reddit in Portuguese
Best of Reddit in German
Reddit Rules
Privacy Policy
User Agreement
Your Privacy Choices
Accessibility
Reddit, Inc. © 2026. All rights reserved.

Join the most real place on the internet

 Sign in with Apple
Continue with Phone Number
Continue with Email

By continuing, you agree to our User Agreement and acknowledge that you understand the Privacy Policy.