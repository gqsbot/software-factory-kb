---
title: "Orca CEO Jinjing Liang shows how her team uses Orca (livestream, notes)"
source: https://www.youtube.com/watch?v=cNn7L4-tmKs
author: Jinjing Liang (Stably AI, Orca); hosts Yuzheng Sun, Yage and Qu Kai (Superlinear Academy)
date: 2026-12-18
fetched: 2026-12-23
type: article
status: compiled
source_method: notes_from_written_recap
language: zh (notes in English)
recording_page: https://www.superlinear.academy/c/recording/orca-jinjing-live-20261218
note: "Notes in our own words from the host's written recap, which was sent to community members. This is not a transcript: YouTube refused every caption request, so nothing here was checked against the recording. Times are the recap's own chapter marks. Quotes are short translations from Chinese. Conflict of interest: host Yuzheng Sun says they invested in Orca."
compiled_to:
  - wiki/ai-code-review-bot-and-slop.md
  - wiki/case-studies-and-implementations.md
  - wiki/criticisms-and-open-debates.md
  - wiki/economics-org-change-and-the-human-role.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/factory-reference-architecture.md
  - wiki/getting-started-playbook.md
  - wiki/hpma-runtime-design.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/persistent-bot-workspaces-orca.md
compiled_date: 2026-12-22
---

# Orca CEO Jinjing Liang shows how her team uses Orca (livestream, notes)

A livestream of 2 hours 15 minutes in Chinese on 2026-12-18. Jinjing Liang, CEO of Orca, shared her screen and answered questions from three hosts. Everything below is Liang's account of her own product and team unless it says otherwise. The public X posts [by Sun](https://x.com/sunyuzheng/status/2134418570889351257) and [by cyiao](https://x.com/cyiao11/status/2134271103052698104) carry the screenshots.

## From 400 agents to about 100 (00:12:37)

- In September she ran about 400 agents at once. She used the LLM Council pattern, which she credits to Andrej Karpathy: three to five models each do the same task without seeing each other's work, score each other blind, and a chairman picks the best.
- Her own estimate: the best single model got one step right about 80% of the time, and the council about 90%.
- The cost: each feature needed checks in five places (for example Windows and Linux compatibility), each done by three to five models, so 15 to 25 agents per feature. 400 agents was about 16 features.
- In December she runs about 100. She says models got stronger: one GPT-6.3 Astra run now matches many council rounds on most tasks, and review that took five rounds takes one or two.
- Her current flow: design with the smartest model (several models only for very hard designs), one model writes the code, one model reviews for a few rounds, then Fable, Astra, Neon and an Opus review together before merge.
- She agreed with the host's summary that parallel models are used mostly for design and review, and that code is written mostly one agent after another.
- Her whiteboard has a line from 100 back up to 400. She says the team is training bots so that bots can manage more agents, a goal for January.

## A day with five people and several bots (00:48:39)

- The team grew from four to five people. A few bots and Liang manage the 100 agents together: a bot supervises the workers, and she looks at the last step.
- **Team Triage** runs before the 10:00 stand-up. It collects user feedback from X (through Grok), GitHub issues and Slack, and ranks it. On the day of the stream it listed 6 P0 items. Below those, she says, are several hundred P1 and several hundred P2 items a day.
- The AI drafts the P0 list and Liang argues with it. At first it ranked badly: it put a little-used old feature above urgent compatibility work. The whole team kept correcting it until it understood the business.
- **Release manager** checks every hour's merged code: it runs tests, does a detailed code review against one team-wide standard, and checks desktop against mobile and compatibility with Claude Code and Codex. Problems go to Linear.
- Each person has a bot watching Linear. Liang's is called Jeff Dean. If the problem is in code she merged, that bot starts the fix on its own, before the version reaches users.
- Chasing people is also a bot's job. She asks a bot to set a timer and ping a person, itself or her in an hour.
- At 1:08 a.m. she asked the release bot in Slack to have an Astra worker fix a P0, have Fable review it, loop until ready, then merge it and request that it go into that night's version.
- Large structural changes still need a person deeply involved (00:56:18).

## Two ways to lower the cost of deciding (01:02:41)

Yage, a host, summed up the design and Liang agreed: lower the cost of communication and decisions between people and bots. One way is scheduled patrols, so that people no longer have to remember whom to chase. The other is bots talking to bots: the release bot goes straight to the bot that owns the code, without a person passing the message on. People do the final approval.

Liang compared it to managing a team: if you cannot trust the AI with something, find the reason, fix it, then trust it.

## How a bot differs from ten open chats (00:26:38)

1. A bot is there for the long term. It has a mission (Orca calls it a soul) and a memory. About every fifteen minutes Jeff Dean looks for work on GitHub and Slack and asks her whether to do it.
2. A bot is shared by the team. It sits in a Slack channel, anyone can give it work, a colleague can continue what she started, and colleagues can change its mission and memory.

Every item is recorded in Orca's own activity center, so nothing is lost (00:30:46). Since then the team uses Linear much less and Slack more.

## What reaches the human (01:16:36)

- Finished items are marked "Needs you" and collected in one place. During the stream her Jeff Dean bot showed 134 items waiting for her.
- She does not trust an AI that offers only one option. Every proposal must show several, say which it chose and why. She calls this the one thing she will not compromise on, for people too.
- The UX bot must show an HTML mock-up before any code, with three or four options side by side, the current state included.
- Bots bring before-and-after comparisons across themes and languages. In one review she marked each of 31 interface proposals adopt, skip or redo.
- She had never opened the UX bot's soul file before the stream. She tells the bot things in chat, and it writes them down in its nightly "dream".

## Why Orca does not do verification (01:35:34)

- Yage pressed three times: the bottleneck is verification, so why build something so mechanical?
- Liang: the parent company, Stably AI, spent one to two years on AI testing, tuning prompts and even models, and then the next model did it better. She thinks making AI better at a task is the model companies' job, so Orca picked small mechanical problems.
- She added that every team's process differs, so Orca offers the orchestration building block and teams build their own verification on it (01:49:48).
- Asked how Orca could help with verification, Yage said they had no good suggestion yet.

## Limits the speakers named

- Sun (01:48:42): most people cannot use 100 agents because they do not have 100 things to do. A productivity tool cannot create demand.
- Liang: Orca is too hard to learn (01:53:00).
- Bots launched about a month before the stream, and the team is still moving from worktrees to bots. She says they learned the approach from the team at SpaceX.

## Machines, accounts and cost

- She did not say how many subscriptions she has. At API prices the usage would be at least tens of thousands of dollars a month (01:24:30).
- Orca switches accounts when one runs out. Before that feature her bots stopped every hour or two.
- When one machine is not enough she links several and has a bot watch each one's memory and CPU and give work to the least busy.
- AI adds too many tests even when told not to, so one bot only deletes tests. They also moved to a faster linter, Oxlint, to reduce load on the machines (01:27:17).
