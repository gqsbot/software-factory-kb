---
title: "Agent written code keeps doing read then write with no locking"
source: https://www.reddit.com/r/AI_Agents/comments/1ykrhmf/agent_written_code_keeps_doing_read_then_write/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/AI_Agents
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Skip to main content
Agent written code keeps doing read then write with no locking : r/AI_Agents
Sign Up
Log In
Expand user menu
Go to AI_Agents
r/AI_Agents
•
2d ago
u/stfufeedmenuggets
Agent written code keeps doing read then write with no locking
Discussion

We're on Postgres 17 with about 60 tables, and most new backend code is written by agents now. Last month we lost updates on our inventory table and spent 2 days figuring out why.

The pattern was the same in 4 places: read the row, change a field in application code, write the whole row back. No version column, no SELECT FOR UPDATE, no atomic UPDATE with an increment. Under normal traffic it's fine. During a sale with two workers processing orders for the same product, the second write wiped out the first, and stock counts drifted by about 300 units.

coderabbit flagged one of the 4 on its PR as a possible race condition, and the author replied "low traffic table" and merged. The other 3 went through without a comment from anyone.

What we're doing now:

- a version column on every table that gets concurrent writes, checked in the UPDATE
- preferring single atomic UPDATE statements for counters
- a short section in the agent instructions about this exact pattern

How common is optimistic locking in your production apps? And if you have agents writing data access code, how do you stop them defaulting to last write wins?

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
tberg
•
2d ago

I hit this same thing building multi-agent systems — agents default to read-modify-write because that's what most single-thread code examples look like, and they have no reason to assume concurrent readers exist. For queue-claim logic specifically (two agents racing to grab the same job), I forced atomic UPDATE WHERE status = 'unclaimed' patterns directly into the agent instructions because the alternative is exactly your 300-unit drift scenario. The 'low traffic table' merge approval is the actual failure mode here — that reasoning belongs to whoever schedules the next sale, not the reviewer looking at the PR. Version columns fix the symptom; the question is whether you audit the other 56 tables now or wait for the next incident to find them.

Reply
Share
AutoModerator
•
2d ago

Thank you for your submission, for any questions regarding AI, please check out our wiki at https://www.reddit.com/r/ai_agents/wiki (this is currently in test and we are actively adding to the wiki)

I am a bot, and this action was performed automatically. Please contact the moderators of this subreddit if you have any questions or concerns.

sparetokens_ai
•
2d ago

Optimistic locking is less common than it should be, mostly because ORMs make read, modify, save the default shape. A few things that help stop agents defaulting to last write wins:

Make the unsafe shape hard to write. If the data layer exposes a generic save(row) that writes every column, agents will use it. Expose narrow functions instead, like adjust_stock(product_id, delta) doing UPDATE products SET stock = stock + $1 WHERE id = $2 AND stock + $1 >= 0, and the agent reaches for the function that already exists.

Fail loudly on a version mismatch. A version column only helps if the code checks the UPDATE's row count. Zero rows changed should raise and retry, not continue silently. A small test helper or lint rule that asserts this catches the version check that was added but never read.

Test the race, not the code. One concurrency test per hot table: two workers, same row, a barrier so both read before either writes, then assert the final value. Agents can write these if you ask, and a red test is much harder to wave through than a review comment.

For human review, "low traffic table" isn't the right question. The question is whether two writers can ever touch the same row, which a sale, a retry or a batch job makes likely.

Instructions in the agent prompt help a little, but I'd expect structure (narrow write functions plus a failing race test) to do more, since agents copy whatever patterns already exist in the codebase.

DMAE1133
•
2d ago

Sequential tests will pass this every time. That is why it survives review.

I grep agent diffs for read then write on the same row. If there is no atomic update or version check, it goes back.

Disclosure, I build AdaptOrch. Do you catch these in review, or did one bite you in prod first?

thevevek
•
1d ago

The "low traffic table" merge is the part I'd focus on. A version column fixes this table, but a review rule is what stops the next one. A few things that help: make "what happens with two concurrent writers?" a required question on any PR that touches shared rows, and treat a bot flag on it as blocking, not advisory. Add a cheap concurrency test for hot paths that fires two updates at once and asserts nothing is lost. And push the guard into the database where you can, like `UPDATE ... SET stock = stock - $1 WHERE stock >= $1`, so a careless code path can't drift the count even if it gets merged. Agents tend to copy whatever pattern dominates the codebase, so fixing the existing four spots also changes what they learn from.

PLBjt
•
1d ago

Agents copy the shape they see most, and read, modify, save is what 90% of tutorial code looks like, so I'd expect it to keep happening. The cheapest catch I've seen is a test that fires two concurrent transactions at the same row and asserts the final count, since sequential tests will never show this. For counters I'd lean on a single UPDATE with an arithmetic expression and only reach for version columns when you really need to edit several fields together. The tradeoff with version checks is that you now need retry logic on conflict, and agents tend to forget that part and just surface the error. Also worth running a query against pg_stat_statements for UPDATEs that set a column to a bound parameter on hot tables, that finds the other offenders you haven't hit yet.

Forsaken_Steak_3992
•
1d ago

version column only works if every writer plays along. BEFORE UPDATE trigger rejecting anything but old+1 catches backfill scripts and lazy ORM saves too

KyrelleBuckley
•
1d ago

One database-side option that hasn't come up yet is the isolation level. Under the default READ COMMITTED, the second UPDATE simply overwrites the first. Under REPEATABLE READ, if another transaction committed a change to that row after yours took its snapshot, Postgres rejects your UPDATE with "could not serialize access due to concurrent update" (SQLSTATE 40001) instead of letting it win quietly. You can turn it on just for the role the order workers connect as, for example ALTER ROLE order_worker SET default_transaction_isolation = 'repeatable read', and leave the rest of the app alone.

Two catches. It only helps when the read and the write sit in the same transaction. A lot of ORM code reads in one autocommit statement and saves in another, and then no isolation level can see the conflict, so that's the first thing to check in those 4 spots. And the code has to retry on 40001, which is the same retry a version check needs, so it's a good place for one shared helper the agents call instead of each writing their own.

Also worth checking whether the save writes every column or only the ones that changed. A whole-row write can clobber fields another worker touched, not just the counter. Some ORMs send only changed columns by default and some don't (Django's save() without update_fields writes all of them).

TicketLegal9253
•
1d ago

The 300-unit drift is the detail that sells it — that's not a theoretical race, that's inventory someone has to reconcile by hand.

What I'd add to your three fixes: make the agent instructions include the exact replacement shape, not just a warning. Agents follow patterns better than prohibitions. "Never read-modify-write" gets ignored; showing the atomic form — UPDATE ... SET stock = stock - $1 WHERE id = $2 AND stock >= $1, then check rowcount = 1 — gives them something to copy. Same for the version check: the WHERE version = $expected and the rowcount check have to appear together, because agents love writing the first half and skipping the second.

And I'd put a grep in CI for the pattern, not just review. If 3 of 4 went through with no comment, human review isn't the control that's going to catch the 5th.

QuanTradin
•
1d ago
 Top 1% Commenter

do the agents handle the zero-rows-updated case once the version check is in, or do they write the check and carry on as if it saved?

People also ask about section
People also ask about
Threaded execution patterns in AI agents
Concurrent data access issues in agents
Avoiding race conditions in agent code
Best practices for data synchronization
Design patterns for safe agent communication
More posts you may like
Related posts
Is it just me, or is using AI to 'detect' AI-written papers fundamentally broken?
r/AskComputerScience
•
14d ago
Is it just me, or is using AI to 'detect' AI-written papers fundamentally broken?
17 upvotes · 33 comments
anthropic-ai
•
Ad
The kind of partnership that makes you feel like you’ve leveled up. Try Claude Code and start building your next project.
claude.com
Download
How to make agent read-only?
r/PiCodingAgent
•
7mo ago
How to make agent read-only?
4 upvotes · 24 comments
How do you check your AI written code is correct?
r/AI_Agents
•
3mo ago
How do you check your AI written code is correct?
10 upvotes · 46 comments
are you guys actually reviewing all the code your AI agents write?
r/AI_Coders
•
2mo ago
are you guys actually reviewing all the code your AI agents write?
53 comments
What are your tips on detecting ai writing?
r/antiai
•
3mo ago
What are your tips on detecting ai writing?
11 upvotes · 19 comments
My old manuscripts keep getting flagged by AI detectors and it's messing with my head
r/KeepWriting
•
8d ago
My old manuscripts keep getting flagged by AI detectors and it's messing with my head
10 upvotes · 31 comments
When AI writes most of the code, how are we supposed to verify it?
r/ArtificialInteligence
•
3mo ago
When AI writes most of the code, how are we supposed to verify it?
12 upvotes · 52 comments
my guardrails for letting AI agents write most of my code without shipping slop
r/LLMDevs
•
5mo ago
my guardrails for letting AI agents write most of my code without shipping slop
11 upvotes · 24 comments
Most of my job is now reviewing AI-written code. What do you check that tests won’t catch?
r/developers
•
1mo ago
Most of my job is now reviewing AI-written code. What do you check that tests won’t catch?
4 upvotes · 31 comments
Anyone here who doesn't use Agentic AI and writes code manually?
r/AskProgramming
•
8mo ago
Anyone here who doesn't use Agentic AI and writes code manually?
137 upvotes · 311 comments
Does it bother you when you can detect AI in writing?
r/ClaudeCode
•
7d ago
Does it bother you when you can detect AI in writing?
9 upvotes · 66 comments
I wrote my assignment with 0 AI but is being flagged at 40% help!!
r/BypassAiDetect
•
5d ago
I wrote my assignment with 0 AI but is being flagged at 40% help!!
6 upvotes · 12 comments
What do you actually check when reviewing code your agent wrote?
r/AI_Agents
•
2mo ago
What do you actually check when reviewing code your agent wrote?
7 upvotes · 28 comments
[Discussion] I think an agent fed my manuscript to AI.
r/PubTips
•
1mo ago
[Discussion] I think an agent fed my manuscript to AI.
195 upvotes · 107 comments
I Will Never Use AI to Code (or write)
r/antiai
•
9mo ago
I Will Never Use AI to Code (or write)
45 upvotes · 17 comments
How can a writer prove their work is not AI?
r/antiai
•
4mo ago
How can a writer prove their work is not AI?
10 upvotes · 64 comments
If AI writes code for AI, does human readability still matter?
r/aiagents
•
1mo ago
If AI writes code for AI, does human readability still matter?
13 upvotes · 23 comments
geniunely what do i do if my writing keeps getting flagged as AI
r/IBO
•
10mo ago
geniunely what do i do if my writing keeps getting flagged as AI
16 upvotes · 24 comments
AI Detectors say my writing is AI. What do I do?
r/IBO
•
1y ago
AI Detectors say my writing is AI. What do I do?
13 upvotes · 17 comments
What's your experience with AI agent documentation writing / review?
r/technicalwriting
•
9mo ago
What's your experience with AI agent documentation writing / review?
21 comments
AI-Written Code Cannot Be Implicitly Trusted
r/BetterOffline
•
1mo ago
AI-Written Code Cannot Be Implicitly Trusted
369 upvotes · 94 comments
What is you approach of improving ai agent workflows?
r/opencode
•
10d ago
What is you approach of improving ai agent workflows?
5 upvotes · 16 comments
Your coding agents are probably cheating on your benchmark
r/AI_Agents
•
5mo ago
Your coding agents are probably cheating on your benchmark
32 upvotes · 13 comments
Stop giving your AI agent full access on day one. Here's the order I use now
r/AI_Agents
•
14d ago
Stop giving your AI agent full access on day one. Here's the order I use now
8 upvotes · 67 comments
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