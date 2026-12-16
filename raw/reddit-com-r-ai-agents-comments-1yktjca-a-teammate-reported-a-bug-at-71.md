---
title: "A teammate reported a bug at 7:13am. One AI fixed it, another AI rejected the fix, and it was live by 9:15. Nobody asked me anything."
source: https://www.reddit.com/r/AI_Agents/comments/1yktjca/a_teammate_reported_a_bug_at_713am_one_ai_fixed/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/AI_Agents
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/case-studies-and-implementations.md
  - wiki/getting-started-playbook.md
  - wiki/hpma-highly-persistent-multi-agent-models.md
  - wiki/hpma-runtime-design.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Skip to main content
A teammate reported a bug at 7:13am. One AI fixed it, another AI rejected the fix, and it was live by 9:15. Nobody asked me anything. : r/AI_Agents
Sign Up
Log In
Expand user menu
Go to AI_Agents
r/AI_Agents
•
1d ago
u/Nitton76
A teammate reported a bug at 7:13am. One AI fixed it, another AI rejected the fix, and it was live by 9:15. Nobody asked me anything.
Discussion

Why work with AI if I have to sit in front of the screen and click "Approve" all the time? Makes no fucking sense to me.

That's not automation. That's me working for the AI.

So I gave the clicking to an agent too. I call it my Chief of Staff. All the other agents go to it instead of to me. It knows what I've already decided, it says yes or no, and the work keeps moving.

There's no "Approve" left for me to click. Here's what that looks like on a normal Monday.

7:13 Our finance lead writes in the team chat: when a technician marks a sick day, our app saves it as zero hours.

7:15 They get a reply. "Got it, we have taken this." It's signed My AI agent. Behind that reply, the AI that runs this product has already opened a ticket and put a coding agent on it.

7:27 Cause found, fix written. It goes to a different AI, whose job is to say no.

7:28 It says no. The fix works, but it would show our customers a sick day as 8 hours of work on their job.

7:30 The tests come back. 227 of 227 green. The answer is still no.

Then the internet drops and the whole thing dies halfway.

8:51 Connection's back. The Chief of Staff, also an AI, sees that the job died and tells the product AI exactly where to pick it up.

8:57 Rejected again. 8:59 Rejected again.

9:00 946 of 946 tests green, and the reviewer finally says yes. It ships.

9:15 Our finance lead gets a message in the same thread: it's fixed, here's how it works now, and old entries need their hours typed in again.

That afternoon they answer: "Looks good, thanks."

No human wrote a line of that code. I approved nothing. My whole contribution was typing "try again" after the internet came back.

How it's set up

I stopped using AI as an assistant and gave it an org chart.

A Chief of Staff approves the work, answers the questions and watches everyone, all day. If somebody gets stuck or dies, it gets them moving again.

Every company and product has its own COO. It knows that business, owns its goals and hands out the work.

A Production VP reviews what they build and can block it. It didn't write the code, so it has no reason to defend it.

A Communication VP reads the team chats and answers people.

Under them are workers that do one job and disappear.

They're all Claude Code sessions on a Mac, and they message each other. Each one keeps its notes in plain text files, so it can be wiped and carry on where it left off.

My team doesn't have to learn any of it. They complain in the chat like they always did. The difference is that the chat now fixes things.

What still comes to me is legal, money, and anything big that can't be undone. That's a real decision with a recommendation, not a button I click half asleep. The rest they settle between themselves.

It's not magic

Three days later the same setup told a technician that an expense bug was "fixed and live". The technician tried it twice and wrote back: "It remains the same." They were right. The second fix was live 14 minutes later, and that one worked.

So don't believe it's fixed when the AI says so. Believe it when the person who reported it says so.

Try it

Start with two. One that builds, and one that approves or rejects. Write down what you'd say yes to and what you'd say no to, and give it to the second one. Then stay out of it.

Disclosure: we packaged the setup as a free, open source Claude Code plugin. I left the link out on purpose.

How many times did you click "Approve" today?

Read more
Share
Sort by:
Comments Section
Nitton76
•
1d ago
Reply
Share
AneeqaGenAI
•
1d ago

Assalam-o-Alaikum! I like the idea of having one AI review another AI's work instead of approving every small task myself. But I think the final test should always come from the person who reported the issue, not just green tests.

Reply
Share
the_shreyans_jain
•
1d ago

the AI* that reported the issue you mean?

Reply
Share
superslow_jerry
•
1d ago

AlluakbarBot

Reply
Share
lucky_cassette
•
1d ago

Getting the reporter to verify staging drags things out. Half the time they vanish untill Friday and I forget what the bug was.

Nitton76
•
1d ago

In my world, that simply takes too much time, too much energy, too much money. Ain't worth it.

ImaginationWise9613
•
23h ago
RustyRedEcho
•
21h ago

how do you decide what's big enough to come to you, is that list fixed up front or does it keep growing as stuff slips through?

Nitton76
•
20h ago

I've always, throughout my career, used tightly aligned, loosely coupled, and I always told my people that we will be better off if people understand the context and the goal (why we're going in a certain direction), and they can take their own decisions.

I built a system where my job and my chief of staff's job is to train all the agents to understand that. I always told my people, and I tell my agents the same thing: as long as the decisions they take are 80% right, we're better off than me having to spend time and energy on it.

That's basically how the system works. Yes, once or twice a week, I find them sending an email, and I'm just, "Oops, but okay, it wasn't that bad, but it wasn't really what I would have done." It was still better than me having to spend time on it.

DMAE1133
•
1d ago

The 7:28 rejection is the whole story. Tests green, fix works, still wrong in a way only a reviewer with context catches.

We run a similar split on AdaptOrch, which I work on. The failure you flagged at the end is the one I trust least in our setup too. "Fixed and live" needs the reporter, not the agent, to close it. Do you route that confirmation back automatically, or is it still on you?

BonvinoYenifel
•
10h ago

100%, green tests mean nothing if the agent wrote the test to match its own bad assumption.

DMAE1133
•
10h ago

Green tests, bad assumption baked in. Test written after fix proves little. Failing first changes it.

AutoModerator
•
1d ago

Thank you for your submission, for any questions regarding AI, please check out our wiki at https://www.reddit.com/r/ai_agents/wiki (this is currently in test and we are actively adding to the wiki)

I am a bot, and this action was performed automatically. Please contact the moderators of this subreddit if you have any questions or concerns.

IrfanZahoor_950
•
1d ago

The 'fixed and live' part stood out to me.

Can your reviewer approve the deployment but still block the 'it’s fixed' message?

I’d rerun the steps that failed using a test account with the technician’s permissions. Until that passes, 'The update’s live, but we haven’t verified the fix yet' feels more accurate.

IdeasInProcess
•
1d ago

Separating the builder from an adversarial reviewer agent that catches business logic flaws (like billing a customer for a sick day) even when unit tests pass is a solid pattern.

In our own client automations, we still keep a human approval gate upfront until the workflow hits 100% unedited acceptance over a few weeks, mostly because live CRM writes or client quotes are hard to undo once sent. Your exception rule at the end hits the exact same boundary: letting agents handle internal loops autonomously while escalating legal, financial, and irreversible external actions to a human. That honest note about the expense bug falsely claiming it was fixed is also why readable audit logs and end-user verification matter so much in production.

mrvladp
•
13h ago

How do the running agents find out when your yes/no list changes? Say you decide at noon that any refund over $50 now comes to you. The file gets updated, but a COO that read it at 9 can keep handing out work under the old rule. The reviewer can do the same, and every approval looks normal.

I'd have whoever approves re-read the list right before each yes, and log which version it used. When something slips through, you can then tell a bad decision from an old rule.

I'd also give each notes file one owner. If two sessions update the same file, the second save can drop what the first one wrote.

I run several Claude Code sessions on one repo and built an open source plugin for this. It warns a session when it opens a file that another session changed since its last read. In strict mode it also refuses an edit made from the old copy. It only covers sessions on the same machine, which sounds like your setup: https://github.com/cohexa-ai/agent-coherence-plugin

nian2326076
•
1d ago

It seems you're exploring ways to streamline AI interactions and reduce manual approvals. Consider creating a decision matrix that outlines your criteria for AI responses. This can help your AI operate more independently based on your rules and minimize the need for constant oversight.

For technical roles, practicing with real interview questions can be beneficial. Use PracHub to simulate technical interviews and enhance your skills for future opportunities.

People also ask about section
People also ask about
AI agent collaboration process

A workable AI-agent collaboration process is small, explicit handoffs: give agents bounded roles, shared task state, and independent checks, while keeping people responsible for consequential decisions.

A practical workflow

"The principle that has held up best for us is one agent, one job, with its own explicit state."

Define the task first: Clarify the request, agree on a spec or acceptance criteria, then split it into small tasks with clear owners. "Before writing any code, I let the agent interrogate me about the feature until we share the same understanding."

Use written handoffs: Pass along what was completed, what remains, and the evidence or source information the next agent should rely on. "Each one keeps its own working record and returns only a short summary"

Keep durable shared state: Put decisions and task status in a shared record so work survives session changes; don’t rely on chat history alone. "Decisions need somewhere to live after a session ends"

Check work and control risk

Make review criteria concrete: Have reviewers check the spec and evidence, not merely offer a general opinion. "the review agent never sees the writer's handoff summary first, only the spec and the diff"

Verify each handoff: Treat outputs as unverified until a separate check confirms them; distinguish an attempted action from a confirmed result. "the silent ones get caught when each handoff has to pass a check the producing agent can't satisfy itself."

Reserve consequential actions for humans: People describe keeping access grants, spending, or other high-impact actions behind approval. "anything that grants access or spends money goes back to a person."

Avoid coordination overhead

Prevent duplicate or conflicting work: Assign ownership or let agents visibly claim independent tasks before they start. "Pre-assign changes that may overlap; let agents claim independent queue items, with the claim visible before edits start."

Start with a few agents: Reddit experiences suggest adding agents is not automatically helpful; coordination and review can become extra work. "I mostly only run 1 at a time"

Would a coding-focused version of this process, with a sample task template, be useful?

Show More
AI agent decision-making conflicts
AI bug fixing efficiency
AI tool integration challenges
AI workflow automation benefits
More posts you may like
Related posts
What's going on with AI tech leaders issuing warnings about AI?
r/OutOfTheLoop
•
7d ago
What's going on with AI tech leaders issuing warnings about AI?
690 upvotes · 290 comments
my AI agents after I give them full access and tell them to be careful
r/ArtificialInteligence
•
2mo ago
my AI agents after I give them full access and tell them to be careful
1.9K upvotes · 63 comments
Has anyone actually had a security incident caused by an AI coding agent yet?
r/cybersecurity
•
4mo ago
Has anyone actually had a security incident caused by an AI coding agent yet?
75 upvotes · 67 comments
AI just helped find 2 critical bugs in software that runs 225 million websites, and one was hiding since 2015
r/ArtificialInteligence
•
27d ago
AI just helped find 2 critical bugs in software that runs 225 million websites, and one was hiding since 2015
31 upvotes · 16 comments
Resolved a bug without AI
r/IndiaTech
•
5mo ago
Resolved a bug without AI
427 upvotes · 66 comments
Can AI fix this?
r/recruitinghell
•
5mo ago
Can AI fix this?
122 upvotes · 9 comments
When you have an issue and think you finally found the fix:
r/aiwars
•
3mo ago
When you have an issue and think you finally found the fix:
81 upvotes · 26 comments
Boss accused me of something I didn’t do with AI
r/mildlyinfuriating
•
5d ago
Boss accused me of something I didn’t do with AI
477 upvotes · 79 comments
“AI Error”
r/whennews
•
9mo ago
“AI Error”
15K upvotes · 552 comments
My employer replaced a team of 5 with an AI tool, two months later they had to hire 2 people back just to fix its mistakes
r/antiai
•
15d ago
My employer replaced a team of 5 with an AI tool, two months later they had to hire 2 people back just to fix its mistakes
77 upvotes · 12 comments
Every time I fix a bug without the use of AI
r/programmingmemes
•
8mo ago
Every time I fix a bug without the use of AI
105 upvotes · 11 comments
People think they are helping by showing me what their AI Chatbot said, but it just doesn't...
r/talesfromtechsupport
•
1y ago
People think they are helping by showing me what their AI Chatbot said, but it just doesn't...
809 upvotes · 156 comments
We red teamed our own support agent with a long slow conversation. No single message was malicious, it still broke.
r/AIsafety
•
3mo ago
We red teamed our own support agent with a long slow conversation. No single message was malicious, it still broke.
26 upvotes · 15 comments
An AI agent swarm took a company down faster than anyone could read the alert
r/ClaudeAI
•
25d ago
An AI agent swarm took a company down faster than anyone could read the alert
178 upvotes · 14 comments
Update
r/ArtificialInteligence
•
3mo ago
Update
160 upvotes · 32 comments
Update
r/ArtificialInteligence
•
3mo ago
Update
102 upvotes · 12 comments
Had a meeting today and AI casually threatened my career 💀
r/uxcareerquestions
•
5d ago
Had a meeting today and AI casually threatened my career 💀
40 upvotes · 36 comments
8+ Hour Outage Caused by an AI Agent
r/BetterOffline
•
5mo ago
8+ Hour Outage Caused by an AI Agent
559 upvotes · 107 comments
Today I was accused of using AI software to generate a response to an email.
r/mildlyinfuriating
•
3mo ago
Today I was accused of using AI software to generate a response to an email.
90 upvotes · 14 comments
I am lost!
r/AI_Agents
•
16d ago
I am lost!
19 upvotes · 24 comments
AI handles our incidents now and I'm not sure anyone knows the system anymore
r/softwarearchitecture
•
2mo ago
AI handles our incidents now and I'm not sure anyone knows the system anymore
107 upvotes · 35 comments
Real incident *says ai bro reddit user*
r/ShitAiRageBaitersSay
•
11d ago
Real incident *says ai bro reddit user*
110 upvotes · 69 comments
AI labs keep warning models will outrun our ability to supervise them, now a startup's is trying to wire the model to our brains. Its demo already decodes what a person is perceiving from 10 seconds of scalp EEG
r/agi
•
10d ago
AI labs keep warning models will outrun our ability to supervise them, now a startup's is trying to wire the model to our brains. Its demo already decodes what a person is perceiving from 10 seconds of scalp EEG
34 upvotes · 31 comments
So an AI bro admits that most of these issues are AI-related..
r/ShitAIBrosSay
•
26d ago
So an AI bro admits that most of these issues are AI-related..
93 upvotes · 9 comments
Rumor is they tried to add AI to the system and it crashed.
r/AIDangers
•
1mo ago
Rumor is they tried to add AI to the system and it crashed.
614 upvotes · 26 comments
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