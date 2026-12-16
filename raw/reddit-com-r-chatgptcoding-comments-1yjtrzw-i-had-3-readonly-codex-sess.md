---
title: "I had 3 read-only Codex sessions audit our agent-written tests: 34% of 5,087 test cases assert at least one implementation detail"
source: https://www.reddit.com/r/ChatGPTCoding/comments/1yjtrzw/i_had_3_readonly_codex_sessions_audit_our/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/ChatGPTCoding
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/case-studies-and-implementations.md
  - wiki/getting-started-playbook.md
  - wiki/outer-loop-improving-the-factory.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Skip to main content
I had 3 read-only Codex sessions audit our agent-written tests: 34% of 5,087 test cases assert at least one implementation detail : r/ChatGPTCoding
Sign Up
Log In
Expand user menu
Go to ChatGPTCoding
r/ChatGPTCoding
•
3d ago
u/xqianliu
I had 3 read-only Codex sessions audit our agent-written tests: 34% of 5,087 test cases assert at least one implementation detail
Discussion

I build Orbi, an open-source engine where one agent turns a GitHub issue into code and tests, a second agent reviews the change, and it merges once review and CI pass. Our hosted product is mostly built that way: by git blame, about 87% of its `it(...)` lines were last touched by the agent that writes the code. In November I wanted to know how many of those tests would go red on a harmless refactor.

How I ran it:

Wrote a rubric with six kinds of implementation assertion: reads source text, asserts internal call arguments or counts, asserts SQL text, asserts internal shape (object keys, constants, class names, whole HTML strings), snapshots of internal structure, and intermediate return values of internal helpers.

Started three Codex sessions in read-only mode, one per test suite. Read-only so a session couldn't edit a test to make it fit a category.

Each session reported a file:line → category entry for every flagged test, and a script checked each entry against a real test line and produced the totals. I don't trust counts an agent reads off by eye; in an earlier task one counted a 20-row table as 21.

I read five flagged tests myself (four clear, one arguable). A separate agent, given only the rubric, classified a random 60 from the whole suite, blind. It marked 3 as unsure and agreed on 46 of the other 57, and 10 of the 11 disagreements called a test implementation where the audit said behavior, so our number is probably low.

Results, per test case:

Main suite (Cloudflare Workers unit and integration tests): 26% of 3,999

Browser tests: 73% of 639

Host scripts (provisioning, deploy, timers): 51% of 449

Total: 1,739 of 5,087, 34%, have at least one implementation assertion. 244 of those browser tests do check visible behavior; they're flagged only because they find the page's script by searching its text. Leave them out and it's 1,495 of the 5,087, or 29%.

One example: a test for a "refresh suggestions" button asserted that the HTML contained `location.reload()` and `const repository = "acme/demo";`. Rename a local variable and it fails. Break the button while keeping those strings and it passes.

The causes looked like our setup more than the model:

My own tickets. One acceptance criterion said "there is only one render function", and the agent wrote a permanent test that scans the source for a second one. Criteria now describe what a user would notice: "for the same input, the first render and the live update show the same heading".

AGENTS.md only said not to unit-test UI structure or styling, so everything else was allowed. It now lists the forbidden forms by name and says "even if the ticket asks for them". The agent followed a concrete list far more literally than a principle.

One-time "this refactor changed nothing" checks became permanent tests. One stored SHA-256 hashes of 18 rendered pages, and 35 commits touched that fixture in the nine days before we removed it. That proof goes in the PR description now.

The audit took about half an hour of wall time. If agents write most of your tests, the part I'd copy is splitting the suites across read-only Codex sessions and letting a script do the counting.

Repo: https://github.com/orbi-build/orbi

Read more
Share
google
•
Ad
Stay in the flow. Have your agent build, test, and preview Compose layouts.
Install
developer.android.com
Collapse video player
Sort by:
Comments Section
ChemicalExcellent463
•
3d ago

letting a script do the counting is the split i use too: the model judges, code handles what the input already decides. how are you deciding which of the 1,739 tests need changing?

Reply
Share
xqianliu
•
2d ago

Not one by one. The breakdown by kind did most of the work: a few repeated patterns cover most of the flagged tests. For example, 244 browser tests only matched because they locate the page's script by searching its text, and that's a single helper to fix. So the cleanup became seven tickets, one per pattern, starting with that one and the hash snapshot test. They merged within two days of the new AGENTS.md rule landing. Individual tests that don't fit a pattern get fixed when they next go red on a change that didn't alter anything a user sees.

Reply
Share
ChemicalExcellent463
•
2d ago

244 flagged tests turning into one helper fix makes that total a lot less scary. Have you caught the agent repeating any of those patterns since the AGENTS.md rule landed?

DMAE1133
•
2d ago

34% is the number I wish more people would measure. Everyone argues about whether agent written tests are trustworthy in the abstract, and you went and counted.

Implementation detail assertions are worse than useless, they are actively misleading in two directions. They pass when behavior is broken, because the detail survived while the behavior died. And they fail when behavior is correct but the detail changed, which trains the agent to preserve internal structure instead of fixing the actual problem. The suite ends up defending the implementation against improvement.

The AGENTS.md angle is worth chasing. If your instructions say things like "add tests for new code" or "maintain coverage", the agent optimizes for the measurable proxy, and the cheapest test to write is one that mirrors the code it just wrote. Coverage goes up, confidence goes up, verification stays flat.

The criterion I use instead: a test earns its place only if I can name the user visible behavior that breaks when it goes red, and only if it was observed failing against the pre fix code at least once. A test that has never been red is a hypothesis about the code, written by the same mind that wrote the code.

Did the audit distinguish tests written alongside the implementation from tests written later, by a different session? My guess is the 34% concentrates heavily in the same session ones.

xqianliu
•
2d ago

Not cleanly. Nearly every test here was written in the same run as the code it covers, so there's no real "later, different session" group to compare. The closest cut I have is git blame on the main suite: lines last touched by the delivery agent (writing to a ticket) were implementation 27.5% of the time, lines last touched under my own account 12.7%. That's not your comparison, though. My account is mostly agent sessions too, and the tickets differ. It does point the same way as your guess: the worst ones were written by an agent closing a ticket, where the cheapest test that goes red before the change and green after just pins the diff.

Agree on "never been red". That's close to the question we classified by: would it go red if nothing a user sees changed.

DMAE1133
•
2d ago

Forty breaking on a refactor with behaviour unchanged. That is the audit result right there, no bucket needed.

What did you do with them? I keep going back and forth between deleting detail asserts outright and rewriting the few that were guarding a real contract by accident.

karol207
•
2d ago

I'd manually check a random sample from both flagged and unflagged tests before deciding whether 34% is low. The second agent's disagreements suggest where to look, but don't establish how often either agent is right.

xqianliu
•
2d ago

Fair. The human check was thin: I read 5 flagged tests (4 clear, 1 arguable) and no unflagged ones. The blind agent sample of 60 was random across the whole suite, so it did cover unflagged tests. But agreement between two models isn't ground truth, and the fact that 10 of 11 disagreements went the stricter way only tells you which direction the disagreement runs. A hand-checked random sample from both buckets is the right next step before trusting 34% as a rate rather than a rough size.

More posts you may like
Related posts
New Codex Update. I don’t understand the new “ChatGPT Work” vs. “Codex” update. What actually changes technically?
r/codex
•
5mo ago
New Codex Update. I don’t understand the new “ChatGPT Work” vs. “Codex” update. What actually changes technically?
56 upvotes · 76 comments
chipotle
•
Ad
Petition to make pictures tasteable. Chipotle’s Smoked Brisket is BACK. Consider this your sign to switch up your order. Get it while you can.
chipotle.app.link
Order Now
Don't Review Agent Code. Interrogate It.
r/codex
•
2mo ago
Don't Review Agent Code. Interrogate It.
540 upvotes · 57 comments
Have cybersecurity scan requests via Codex gotten ridiculously throttled recently?
r/codex
•
1mo ago
Have cybersecurity scan requests via Codex gotten ridiculously throttled recently?
9 upvotes · 10 comments
Codex is bad
r/AI_Agents
•
2mo ago
Codex is bad
21 upvotes · 25 comments
Daybreak Approved, But ChatGPT and Codex Still Blocking Authorized Security Research
r/ChatGPT
•
2mo ago
Daybreak Approved, But ChatGPT and Codex Still Blocking Authorized Security Research
5 upvotes · 22 comments
An update to Codex usage
r/ChatGPT
•
21d ago
An update to Codex usage
32 upvotes · 12 comments
Four days with Codex and I genuinely can't believe how bad this experience has been
r/ChatGPTCoding
•
1mo ago
Four days with Codex and I genuinely can't believe how bad this experience has been
33 upvotes · 36 comments
Codex Usage and Operation Discussion - last updated December 7
r/codex
•
9d ago
Codex Usage and Operation Discussion - last updated December 7
13 upvotes · 79 comments
What's codex-auto-review? It burned almost all my weekly quota
r/codex
•
4mo ago
What's codex-auto-review? It burned almost all my weekly quota
14 upvotes · 25 comments
How are non-coders actually using Codex / computer-use agents in daily work?
r/ChatGPTPro
•
7mo ago
How are non-coders actually using Codex / computer-use agents in daily work?
50 upvotes · 56 comments
ChatGPT Work vs Codex
r/OpenAI
•
2mo ago
ChatGPT Work vs Codex
7 upvotes · 25 comments
Codex write access denied issue
r/codex
•
1mo ago
Codex write access denied issue
6 upvotes · 12 comments
Codex may be eating up your quota with senseless polling
r/codex
•
3mo ago
Codex may be eating up your quota with senseless polling
22 upvotes · 25 comments
How do you clean up all the tests and documentation Codex writes over time?
r/codex
•
2mo ago
How do you clean up all the tests and documentation Codex writes over time?
52 upvotes · 33 comments
PSA: ChatGPT App has read access to all your documents, even those outside your workspace.
r/codex
•
3mo ago
PSA: ChatGPT App has read access to all your documents, even those outside your workspace.
5 upvotes · 11 comments
uh... Codex just figured out how to get my attention
r/ChatGPTCoding
•
14d ago
uh... Codex just figured out how to get my attention
37 upvotes · 15 comments
Codex Usage and Operation Discussion - updated every 7 days
r/codex
•
4mo ago
Codex Usage and Operation Discussion - updated every 7 days
26 upvotes · 70 comments
Codex Usage and Operation Discussion - updated every 7 days
r/codex
•
4mo ago
Codex Usage and Operation Discussion - updated every 7 days
30 upvotes · 144 comments
Codex Analytics - neat to see your usage!
r/codex
•
7mo ago
Codex Analytics - neat to see your usage!
7 upvotes · 5 comments
Codex Usage and Operation Discussion - last updated November 30
r/codex
•
16d ago
Codex Usage and Operation Discussion - last updated November 30
14 upvotes · 41 comments
Codex Usage and Operation Discussion - last updated November 2
r/codex
•
1mo ago
Codex Usage and Operation Discussion - last updated November 2
19 upvotes · 89 comments
I measured whether Codex as a second reviewer actually adds anything to Claude Code's code review (ReviewBench, 25 real PRs). It doesn't. The reverse direction doubles recall
r/ClaudeAI
•
15d ago
I measured whether Codex as a second reviewer actually adds anything to Claude Code's code review (ReviewBench, 25 real PRs). It doesn't. The reverse direction doubles recall
24 upvotes · 30 comments
OpenAI is removing one of Codex’s biggest competitive advantages. Why not protect a minimum Chat allowance?
r/codex
•
14d ago
OpenAI is removing one of Codex’s biggest competitive advantages. Why not protect a minimum Chat allowance?
20 upvotes · 33 comments
Codex Usage and Operation Discussion - last updated November 23
r/codex
•
23d ago
Codex Usage and Operation Discussion - last updated November 23
5 upvotes · 58 comments
More time reviewing than creating?
r/codex
•
1mo ago
More time reviewing than creating?
54 upvotes · 63 comments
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