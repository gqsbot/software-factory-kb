---
title: "I coordinated ~1,070 agent runs on a project that reached 22k GitHub stars. Here's what broke at that scale and what actually fixed it"
source: https://www.reddit.com/r/AI_Agents/comments/1yfypbk/i_coordinated_1070_agent_runs_on_a_project_that/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/AI_Agents
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/case-studies-and-implementations.md
  - wiki/criticisms-and-open-debates.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/factory-reference-architecture.md
  - wiki/factory-security-and-governance.md
  - wiki/getting-started-playbook.md
  - wiki/hpma-highly-persistent-multi-agent-models.md
  - wiki/hpma-runtime-design.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/outer-loop-improving-the-factory.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Skip to main content
I coordinated ~1,070 agent runs on a project that reached 22k GitHub stars. Here's what broke at that scale and what actually fixed it : r/AI_Agents
Sign Up
Log In
Expand user menu
Go to AI_Agents
r/AI_Agents
•
8d ago
u/Nefzaoui
I coordinated ~1,070 agent runs on a project that reached 22k GitHub stars. Here's what broke at that scale and what actually fixed it
Discussion

For six weeks I had one coordinating agent session handing work to subagents (builders, bug fixers, reviewers, VM testers, screenshot takers) on my open source app, which ended up at 22k stars. No framework, just a lot of process that I had to learn the hard way. What broke, roughly in the order it hurt:

Shared state, first and worst. Two agents used the same temp file name and one PR went out with the other's description. Another agent's cleanup deleted "everything new since I started", which happened to include a third agent's live folder. What fixed it: every agent gets its own checkout, its own run folder and data folder, every write and delete is an absolute path to something it made itself, and leftovers are the coordinator's problem, not the agents'.

Briefs drifting. One reviewer got told to read the checklist from main, the next one didn't. A safety rule I'd written in my notes never reached the next agent. What fixed it: one prompt per role, kept in files, filled in for each job, with the safety rules repeated word for word every single time.

Agents saying done too early, and sounding very sure about it. A "Verified" line for a test that never ran. An empty report that would've been really easy to fill in with a guess. Now every report is treated as a claim, I check the commit, the output and the screenshot myself before merging, and "Not verified" is an ok answer.

Throughput isn't progress. One night gave me dozens of PRs and a handful of merges, the review queue became the bottleneck. Merge first, then start new work.

Siblings. When several agents make similar things side by side, each one can pass its own brief while two come out nearly identical. You have to compare them with each other too.

Retries hiding real bugs. Three failed rounds of the same check means stop and hand it to a human, never rerun until green.

I wrote all of it up as free role prompts (24 roles, each with the traps it hit) and a short list of shared principles. Link's in the first comment per the sub rules. Really curious what's broken for others running agents at this kind of scale.

Read more
Share
Sort by:
Comments Section
ProbablyDoesntLikeU
•
8d ago

22k or 22 stars?

Reply
Share
Nefzaoui
•
8d ago

22k, here is it
https://github.com/anefzaoui/misterdownloadmanager

Reply
Share
Nefzaoui
•
8d ago

Here it is, free under CC BY 4.0: https://github.com/anefzaoui/ai-rulebook

Reply
Share
false79
•
8d ago

What is the actual 22k star git hub repo your 18 star repo is claiming to have helped?

Reply
Share
Nefzaoui
•
8d ago

here is it https://github.com/anefzaoui/misterdownloadmanager

1 more reply
ProbablyDoesntLikeU
•
8d ago

Lol we got it up to 22 so atleast two of the numbers are right. Still missing some zeros

1 more reply
ProbablyDoesntLikeU
•
7d ago

Very cool, and I do something very similar. The biggest thing I've noticed is that your rules seem to be enforced by a trust system, rather than tools. Does that end up being infalliable, do you have alarms for when the rules fail?

And I'm very curious what harness you use?

AutoModerator
•
8d ago

Thank you for your submission, for any questions regarding AI, please check out our wiki at https://www.reddit.com/r/ai_agents/wiki (this is currently in test and we are actively adding to the wiki)

I am a bot, and this action was performed automatically. Please contact the moderators of this subreddit if you have any questions or concerns.

Reasonable_Help7944
•
8d ago

had a subagent report 'verified' after missing the entire test step, now I check the raw output log before accepting any 'done' claim.

Asly97
•
7d ago
 Top 1% Commenter

Checking the raw log before accepting a done claim, I learned that one the same way. A subagent told me the tests passed and they had never even run.

Where does that rule live for you now? Is it written down somewhere the next run actually reads, or is it just you remembering to check? Mine lived in my head for weeks, which worked fine until I switched tools and the new one knew none of it.

moosic
•
7d ago

How do you do this automatically? Part of the pr process?

Asly97
•
6d ago
 Top 1% Commenter

Checking the raw log before accepting a done claim is exactly the tax I keep hearing about at that scale.

When a subagent fails like that in your setup, does its run restart from zero or can it pick up partway? And who ends up paying for the re run, in tokens and in your time watching it?

Wide_Plant_1705
•
8d ago

the 'verified' line issue reminded me of when my agent claimed a test passed but the log showed it never ran, I started requiring a timestamped screenshot of the actual test output, and that caught every fake pass.

QuanTradin
•
8d ago
 Top 1% Commenter

the absolute-path rule, did you enforce it with a hook that rejects relative writes, or was it only in the brief?

nickfox7878
•
7d ago

briefs drifting is the one we hit hardest too. what helped was making the coordinator write the brief as a file the subagent gets pointed to, instead of retyping it into each prompt. same file every time, so a rule can't quietly drop out between runs.

we also have the subagent start its report by listing which rules it followed, so a missing one shows up before review instead of after

Asly97
•
6d ago
 Top 1% Commenter

Writing the brief once as a file instead of retyping it into every prompt is the move I wish I had made earlier. Retyping is where my rules quietly changed wording between runs and the subagent followed the new wording literally.

One thing I never solved: when a decision changes mid project, who updates the brief file? Does the coordinator write the change back itself, or is that still you editing it by hand between runs? Mine only stayed true while I remembered to maintain it, which was not often.

prompt_me_daddy
•
7d ago

did you use the 1000 agents to get you fake github stars?

Resident-Log-4754
•
6d ago

1,070 runs is the scale where coordination stops being a prompt problem and becomes a verification problem. Shared-file collisions, dropped instructions, and retries that mask bugs are all the same failure: nobody checked the result outside the model that produced it.

What changed the result for us was separating the roles and putting the check outside the models. In our setup, the Auditor is never the same model or step as the Solver, and a deterministic verifier checks the answer by machine. With consensus plus that verifier, a coordinated pool of sub-frontier open-weight models got 37/38 on objectively verifiable tasks, vs 68 to 82 percent for single frontier models on their own. The raw data and scripts are in the repo under reports/experiments/AILIN-COLLECTIVE-FRONTIER-BENCHMARK-2026-07.md, so you can rerun it.

It does not win on open-ended creative writing or code refactoring. A single strong model still wins there, so we route those to single by design.

Which failure mode dominated your 1,070 runs, collisions, dropped instructions, or unverified completion claims? We are looking for people who run agents at this scale to help with a local harness example, and a coordination failure taxonomy is exactly what we need to test.

Repo: https://github.com/ailinone/collective-intelligence

luluboy85
•
6d ago

put the run on the commit at that volume. a trailer on every commit with the run id, the role and the version of the brief it was working from, plus who merged it. claude code adds a co-authored-by line by default, but that only says an agent was involved, not which of 1,070 runs it was. when a bad change turns up a month later, that’s a git log search instead of digging through session folders.

goneserhhh
•
3d ago

Hola

People also ask about section
People also ask about
Must-have multi-agent tools for developers
Best practices for agent engineering
Useful skills for AI agents
Project ideas and resources on GitHub
AI agent frameworks for production use
More posts you may like
Related posts
What is Android.Riskware.TestKey.rA and AdLibrary:Generisk?
r/antivirus
•
3y ago
What is Android.Riskware.TestKey.rA and AdLibrary:Generisk?
27 upvotes · 21 comments
anthropic-ai
•
Ad
The kind of partnership that makes you feel like you’ve leveled up. Try Claude Code and start building your next project.
claude.com
Download
WE GOT RDNA1 SUPPORT. https://github.com/cgz12345/larp-nomesh-patch/releases
r/FitGirlRepack
•
6d ago
WE GOT RDNA1 SUPPORT. https://github.com/cgz12345/larp-nomesh-patch/releases
4 upvotes · 15 comments
CGBJ, the leading GTA 6 PC modding group, had its GitHub taken down by Rockstar just minutes after going public.
r/pcmasterrace
•
20d ago
CGBJ, the leading GTA 6 PC modding group, had its GitHub taken down by Rockstar just minutes after going public.
12K upvotes · 1.9K comments
Flappy Bird game reverse engineered for Android 64-bit
r/Android
•
1y ago
Flappy Bird game reverse engineered for Android 64-bit
319 upvotes · 73 comments
500 AI Agents Projects: The most comprehensive collection of AI agent projects, use cases, and working implementations (40k stars)
r/BestGitHubRepos
•
25d ago
500 AI Agents Projects: The most comprehensive collection of AI agent projects, use cases, and working implementations (40k stars)
761 upvotes · 8 comments
Most AI agent "skills" on GitHub are unvetted garbage. I built a marketplace to fix that.
r/AI_Agents
•
8mo ago
Most AI agent "skills" on GitHub are unvetted garbage. I built a marketplace to fix that.
13 comments
Be honest, how many of the ai agents you built are still running today?
r/AI_Agents
•
9d ago
Be honest, how many of the ai agents you built are still running today?
8 upvotes · 37 comments
what is github?
r/github
•
2y ago
what is github?
18 comments
Is GitHub source code hosted on GitHub?
r/github
•
7y ago
Is GitHub source code hosted on GitHub?
115 upvotes · 33 comments
Chapter 2 more vodka build gameplay (rtx4050)
r/FitGirlRepack
•
6d ago
Chapter 2 more vodka build gameplay (rtx4050)
6 upvotes · 10 comments
ELI5: What is Github?
r/explainlikeimfive
•
8y ago
ELI5: What is Github?
1 upvote · 13 comments
O que é o github?
r/brdev
•
5mo ago
O que é o github?
4 upvotes · 12 comments
I built the most comprehensive AI agents list on GitHub — 260+ tools, 20+ categories, completely open-source
r/SideProject
•
9mo ago
I built the most comprehensive AI agents list on GitHub — 260+ tools, 20+ categories, completely open-source
10 upvotes · 9 comments
Anyone who can't reach Evilnat's GitHub can still download his CFW here.
r/ps3piracy
•
9mo ago
Anyone who can't reach Evilnat's GitHub can still download his CFW here.
28 upvotes · 24 comments
10 Hands-On AI Agent Projects to Build in 2026 (From Beginner to Multi-Agent Systems)
r/learnAIAgents
•
22d ago
10 Hands-On AI Agent Projects to Build in 2026 (From Beginner to Multi-Agent Systems)
153 upvotes · 9 comments
I've run my small business on AI agents 24/7 for 5 months. Here's my full technical setup
r/AgentsOfAI
•
1mo ago
I've run my small business on AI agents 24/7 for 5 months. Here's my full technical setup
19 upvotes · 6 comments
Open-source launch: we just put our full AI agent production stack on GitHub. Here is the problem we were trying to solve.
r/AI_India
•
8mo ago
Open-source launch: we just put our full AI agent production stack on GitHub. Here is the problem we were trying to solve.
69 upvotes · 23 comments
What is GitHub?
r/AskProgrammers
•
1y ago
What is GitHub?
26 comments
Can anyone tell me what are the official CNF or LarpCity githubs?
r/FitGirlRepack
•
7d ago
Can anyone tell me what are the official CNF or LarpCity githubs?
1 upvote · 3 comments
ELI5: GitHub - What is it and how does it work?
r/explainlikeimfive
•
12y ago
ELI5: GitHub - What is it and how does it work?
1 upvote · 7 comments
GitHub Sponsors took a $1,000 fee on a $1,000 donation
r/programming
•
6d ago
GitHub Sponsors took a $1,000 fee on a $1,000 donation
2.7K upvotes · 204 comments
A brief intro to git - for absolute beginners
r/learnprogramming
•
8y ago
A brief intro to git - for absolute beginners
1.4K upvotes · 67 comments
Mario 64 in Mixed Reality Github Repo
r/virtualreality
•
1mo ago
Mario 64 in Mixed Reality Github Repo
387 upvotes · 36 comments
I stopped ranking AI agent tools by total GitHub stars and started tracking star velocity instead. This week's #1 is a Codex "model routing" skill that's only 1 day old.
r/AI_Agents
•
5mo ago
I stopped ranking AI agent tools by total GitHub stars and started tracking star velocity instead. This week's #1 is a Codex "model routing" skill that's only 1 day old.
27 upvotes · 25 comments
Quick check on AI Agents, WHAT DO YOU THINK IS THE BEST?
r/AI_Agents
•
13d ago
Quick check on AI Agents, WHAT DO YOU THINK IS THE BEST?
8 upvotes · 22 comments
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