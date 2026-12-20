---
title: "Principles of Loop Engineering"
source: https://news.ycombinator.com/item?id=50903585
author: goatley
date: 2026-12-15
fetched: 2026-12-16
type: forum-thread
status: compiled
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/case-studies-and-implementations.md
  - wiki/criticisms-and-open-debates.md
  - wiki/economics-org-change-and-the-human-role.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/outer-loop-improving-the-factory.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-19
source_method: hn_algolia_api
points: 583
linked_url: https://jonathannen.com/principles-of-loop-engineering/
comments_fetched: 392
---

# Principles of Loop Engineering

Hacker News story posted by goatley on 2026-12-15 (583 points). Linked URL: https://jonathannen.com/principles-of-loop-engineering/

## Comments

392 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**weego** (2026-12-15, https://news.ycombinator.com/item?id=50903657):
This is just recycled ideas bolted togethervia metaphors with very little coherence or practical meaning.

There is a considerable number of devs losing their minds trying to find a new hook to stay relevant with.

Most code and the teams writing it have always been been a necessary friction between a knowledge domain and the day to day business. Necessary but not ideal.

Be a domain expert guiding things to the solution, but creating more and more abstract ideas to sink into to separate you from 'the normal people' in this new world will not get good results.

**dofm** (2026-12-15, https://news.ycombinator.com/item?id=50903711):
A lot of this push for loop engineering comes across as little more than navel-gazing or an attempt to be the "thought leader" of a new industry.

Loop engineering as an idea is indistinguishable from an attempt to build an inevitability into consuming AI from a tap like a utility.

There is nothing wrong with staying in the loop yourself. It's totally unclear that loop-engineered products make for better products, and it coincidentally builds a process that uses more and more tokens for an inevitable future where they aren't bundled anymore and they've got you by the word stems.

> **steveBK123** (2026-12-15, https://news.ycombinator.com/item?id=50903798):
> Without loop engineering how will the AI duopoly sell zillions of tokens and make $2T next year?  Think of the children.

> > **markus_zhang** (2026-12-15, https://news.ycombinator.com/item?id=50903856):
> > I have five kids!

> **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50903805):
> Having seen what agents do unassisted by people. I would never feel comfortable doing anything remotely serious with loops or software factories. We would need serious leaps in progress before that would be a good idea.
> 
> Sometimes even with a human in the loop it's not a good outcome due to fatigue and llms bolting on so many things every time they touch anything.
> 
> There is a middle ground between hand writing and human in the loop that has worked well for accelerating me 2 to 5x without a loss in quality. I wish people talked about that rather then the "1 man is as good as 100000 if you pay 2 billion in tokens a month" approach to building products.

> > **dofm** (2026-12-15, https://news.ycombinator.com/item?id=50903844):
> > > There is a middle ground between hand writing and human in the loop that has worked well for accelerating me 2 to 5x without a loss in quality.
> > 
> > I think so too.

> > **j0shk0** (2026-12-15, https://news.ycombinator.com/item?id=50903901):
> > So true! The whole loop discussion screams inflated expactations and AI lab greed. Meanwhile the "boring" usage in what you call middle ground is trivially a good balance between more productivity without much downside and thus a great way forward.

> > **nerdralph** (2026-12-15, https://news.ycombinator.com/item?id=50903915):
> > Agreed.  I use LLMs to write snippets of code that I will copy and paste.  I use them to analyze and optimize code.  Their output is rarely acceptable on the first shot, and usually requires changes.
> > 
> > A partly intended side effect of this is that the LLMs don't have any credentials such as API tokens or git keys.

> > > **dofm** (2026-12-15, https://news.ycombinator.com/item?id=50906529):
> > > There's even an advantage to be had in asking for a generic snippet that you _must_ edit to use; a greater sense of ownership from the integration.

> > > > **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50908810):
> > > > I do this too because I am a firm believer in "write to remember". If I never write anything I don't remember it. Maybe I remember 10% of the decisions after a month but not enough to write good prompts or assess code output from llms. I can see exactly why so many people just gave up and started gambling. Once you let go it's over until you sit down and read everything.

> > **latentsea** (2026-12-15, https://news.ycombinator.com/item?id=50904281):
> > > We would need serious leaps in progress before that would be a good idea.
> > 
> > What we need is serious leaps in the control engineering ability of traditional developers.
> > 
> > A bad control apparatus is never a good idea, but a good control apparatus usually is.

> > **dlisboa** (2026-12-15, https://news.ycombinator.com/item?id=50904540):
> > > There is a middle ground between hand writing and human in the loop that has worked well for accelerating me 2 to 5x without a loss in quality.
> > 
> > I think this middle ground is rapidly vanishing. Being a small multiplier more effective isn’t cutting it at most companies anymore, I speak from experience.
> > 
> > We _want_ to believe this middle ground will become industry standard because it allows us to keep doing much of the same thing, but my opinion is the world will never go back.

> > > **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50905917):
> > > I don't want anything. I just know once I give more of the process to AI the worse the result is. Sometimes it's acceptable often times it's not and it would have been faster to go slower. Sounds weird but it is what it is. I also work in regulated industries where yoloing Claude doesn't fly

> > **pmg101** (2026-12-15, https://news.ycombinator.com/item?id=50904609):
> > I just treat them like a brainy and eager junior colleague:
> > 
> > - Discuss the work to be done until I feel like they get it
> > 
> > - Get them to output design docs/diagrams to capture their intent. Review it with them.
> > 
> > - Leave them to do the work and raise a PR
> > 
> > - Read the PR in detail and comment, have conversations and request rework until I'm happy.
> > 
> > - Merge
> > 
> > Works well for me!

> > > **dofm** (2026-12-15, https://news.ycombinator.com/item?id=50906518):
> > > Indeed — this way you can work in a language the junior colleague (or active rubber duck) can work in and you would not have. Because you can watch the work be created, read and do the research around it, to the point that you own the code, just as you might do a small code fix based on engineering knowledge to a community open source project even if, say, Python is not one of your first languages, which I have done.
> > > 
> > > Though I must say, I don't leave them to do the PR, yet; I am engaged to the point where it is me doing the commits.

> **MisterMunchkin** (2026-12-15, https://news.ycombinator.com/item?id=50904054):
> I’m seeing it a lot from boomers and zoomers who don’t know much about AI.
> 
> They show off a fancy diagram of their “AI engineering team” which is eight different instances of Claude flinging slop at each other.
> 
> A Claude tester, Claude test manager, Claude product owner, Claude HR, Claude junior data analyst…

> > **nijave** (2026-12-15, https://news.ycombinator.com/item?id=50906762):
> > "AI influencers"

> **otter-in-a-suit** (2026-12-15, https://news.ycombinator.com/item?id=50904504):
> The majority of tech "thought leaders" over the last year or so have been zealots making up new terms to describe old concepts for some undefined goal of "more" for the sake of it.

> **adamparsons** (2026-12-15, https://news.ycombinator.com/item?id=50905987):
> Genuinely wondering how on earth anyone affords these loop setups, it sounds like something you can only achieve by putting token consumption as your first priority, and deliberately ignoring the output and repeating results until you feel like peeking into the room you left the light on in

> > **dofm** (2026-12-15, https://news.ycombinator.com/item?id=50906798):
> > Working for OpenAI or Anthropic often seems to be behind some of the tweeted examples.

> **jimbokun** (2026-12-15, https://news.ycombinator.com/item?id=50907053):
> Agile methodology was about getting a usable system in front of users and stake holders as quickly as possible to get feedback and change direction quickly.
> 
> Now we are designing agentic processes emphasizing agents running for as long as possible without getting any feedback.
> 
> With agents, it should be possible to get changes in front of users and feedback even faster.  Why not minutes or seconds between proposing a change and being able to test it out?

**whazor** (2026-12-15, https://news.ycombinator.com/item?id=50903712):
When software doesn't have mistakes in the first place, then there is no need an agentic loop to fix them.

Having said that, we are looking to loops for implementing integrations automatically. When we know how a good integration looks like, then it should be able to be automated until it reaches a design limitation. Like how else can we maintain 9000 integrations with a small team?

> **cultofmetatron** (2026-12-15, https://news.ycombinator.com/item?id=50903753):
> we've been use agentic loops since before agents were a thing. extreme programming, TDD? basically setting a set of constrains and then you as the engineer messing about with deliberate intention till all tests pass.
> 
> we can certainly make good architecture part of the loop.

> > **skydhash** (2026-12-15, https://news.ycombinator.com/item?id=50904624):
> > > we've been use agentic loops since before agents were a thing. extreme programming, TDD? basically setting a set of constrains and then you as the engineer messing about with deliberate intention till all tests pass.
> > 
> > That is very...inefficient. What I've heard about TDD is that you write the test for the next feature, which will obviously fail, then write the feature itself. If the test is still red, that means you've make a mistake somewhere. But I don't see where that mistake would be intentional.

> > > **eek04_** (2026-12-15, https://news.ycombinator.com/item?id=50905435):
> > > I think you should read "messing about with deliberate intention" to mean "implementing reasonable code that should pass the test, to the best your ability".

> > > > **skydhash** (2026-12-15, https://news.ycombinator.com/item?id=50905588):
> > > > "messing about with deliberate intention" to mean "implementing reasonable code that should pass the test, to the best your ability".
> > > > 
> > > > I'm not a native English speaker, but I'm ready to bet that the contortions to link the two can not be done by any human.

> > > > > **eek04_** (2026-12-16, https://news.ycombinator.com/item?id=50918837):
> > > > > I have a counterexample to that: I linked them, and I'm human :-)

> **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50903763):
> 9000 integrations for a small team? I'm assuming you are exagerating. I am curious what business you are in though? It seems high risk to have your core business so depending on others.

> > **whazor** (2026-12-15, https://news.ycombinator.com/item?id=50904400):
> > Payments in the EU.
> > 
> > We are looking to integrate every bank for pay by bank.

> > > **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50905938):
> > > Wow and you can yolo that code with ai legally? Seems risky

> > > > **whazor** (2026-12-15, https://news.ycombinator.com/item?id=50906465):
> > > > No we cannot yolo code. There are a lot of legal requirements and we already have lots of controls in place even before AI. Reviewing code is part of that.

> > **Bjartr** (2026-12-15, https://news.ycombinator.com/item?id=50904635):
> > I think that's the point. If you can set up an effective "make/fix this integration" loop, you can point it at arbitrarily many integrations with little human oversight. So it becomes viable for a small team to handle thousands instead of a few dozen

> **nijave** (2026-12-15, https://news.ycombinator.com/item?id=50906723):
> OSS like Nango or Airbyte depending on use case

> **mattwad** (2026-12-15, https://news.ycombinator.com/item?id=50907667):
> Hey! I am working on a similar problem (navigating portals at scale) in medical billing. I'd love to share notes if you want to send me a DM on LinkedIn: https://www.linkedin.com/in/mbcasey/

> **mathgorges** (2026-12-16, https://news.ycombinator.com/item?id=50915101):
> > When software doesn't have mistakes in the first place, then there is no need an agentic loop to fix them.
> 
> But that's not true either, is it? "Correct" is always relative to assumptions, and even good assumptions can expire eventually. An API changes shape, a regulation changes, the maths reveals that something is less secure than you thought. Even if you shipped software that was 100% correct, keeping it correct is a job that lasts as long as the software is needed.

**yearesadpeople** (2026-12-15, https://news.ycombinator.com/item?id=50903848):
I do see articles like this more and more; grand on the surface, but thin on substance (with a look and feel of LLM output). Nothing against the premise - the idea of loops and development is age-old, and I for one see feedback as important to control as is to improvement - but one would love to feel satisfied on reading an article.

> **rmetzler** (2026-12-15, https://news.ycombinator.com/item?id=50904115):
> Could you share a few more of these articles going in the direction? Because as software devs we love to shortcut the loop.

> **poopingatwork** (2026-12-15, https://news.ycombinator.com/item?id=50904199):
> The idea is very old, Cybernetics https://en.wikipedia.org/wiki/Cybernetics
> 
> Implementing control loops with feedback is about quality and direction. You need good feedback and good visibility of direction.

> > **BoxOfRain** (2026-12-15, https://news.ycombinator.com/item?id=50904619):
> > It's ironic the term 'artificial intelligence' was coined to get away from the cybernetics area but AI is now demonstrating the need for it.

> > > **poopingatwork** (2026-12-15, https://news.ycombinator.com/item?id=50905047):
> > > For sure. I genuinely can't remember: why did everyone want a new term?
> > > 
> > > Thinking seems to be one thing: knowledge, imagination, prediction.
> > > 
> > > Action is another: 
> > > Applied thinking requires loops and feedback to ensure quality of decisions made within a loop, aka movement towards whatever is desired.
> > > 
> > > The above is basically a PID system for life.
> > > 
> > > Figuring out your own PID system is what it's all about.

> **ByThyGrace** (2026-12-15, https://news.ycombinator.com/item?id=50905501):
> > (with a look and feel of LLM output)
> 
> It would seem no loop is ever going to rid new prose of LLM-isms.

> **jwilliams** (2026-12-15, https://news.ycombinator.com/item?id=50909278):
> Author here - I really did write this. That blog is more my own personal notebook. If there are areas that could be more substantive I’d be happy to dig in more.

> > **DenisM** (2026-12-16, https://news.ycombinator.com/item?id=50914763):
> > Could you add timestamps? Things change fast and it’s hard to understand which parts are already obsolete.

> > > **jwilliams** (2026-12-16, https://news.ycombinator.com/item?id=50915246):
> > > Fair. When I started on it (2017) my goal was evergreen content... but I think has well and truly sailed. I'll rework the layout.

**dools** (2026-12-15, https://news.ycombinator.com/item?id=50903882):
Slightly off topic but am I the only developer on the planet who doesn’t use pull requests?

> **m4tthumphrey** (2026-12-15, https://news.ycombinator.com/item?id=50903899):
> No :)

> **patates** (2026-12-15, https://news.ycombinator.com/item?id=50903943):
> IMHO it's just friction if you're developing on your own or maybe even up to a team of 3, depending on how separate areas of expertise are.
> 
> I'm talking about a patch queue though, any form, be it PRs or patch files sent via email.

> **EspressoGPT** (2026-12-15, https://news.ycombinator.com/item?id=50903959):
> No. After completing a feature, I export it as a Git patch, print it, and send it to the company HQ where one guy scans the letter and applies the patch to the repository.

> > **dlisboa** (2026-12-15, https://news.ycombinator.com/item?id=50904457):
> > I fax all my patches in, alongside a Christmas letter when appropriate. Keeps morale up.

> > > **cestith** (2026-12-15, https://news.ycombinator.com/item?id=50907424):
> > > Something something longhand, something something carrier pigeon, something something OCR.

> **thatsabadlook** (2026-12-15, https://news.ycombinator.com/item?id=50903997):
> Do you have any requirements for security? It sounds like you dont. Pretty sure soc2 requires review of some sort.

> **mocmoc** (2026-12-15, https://news.ycombinator.com/item?id=50904101):
> I don't , I consider them a waste of time. I'm CTO and founder, I let the team decide but... as a dev I never use them

> **gardnr** (2026-12-15, https://news.ycombinator.com/item?id=50904172):
> I've spent so much of my career reviewing PRs that it's quite a comfortable way for me to review agent work. Even if it's been merged already, it serves as a macro changeset. Having CI/CD run before PRs merge is kind of handy too. I could set up git hooks and just use branches but I find PRs more useful.

> **recroad** (2026-12-15, https://news.ycombinator.com/item?id=50904359):
> If you're working solo or in teams of 2 or something, no need for them.

> **gwbas1c** (2026-12-15, https://news.ycombinator.com/item?id=50905781):
> Even when I work in solo, I use them. They're useful for a few things:
> 
> 1: They serve as a checkpoint for automated checks, like style checking and unit test checking. (That's the point where I make sure automated checks pass.)
> 
> 2: The _process_ of breaking a chunk of work into a separate branch gives me an easy way to undo, or otherwise put something "on the shelf" if I want to go back to it later. I'll update my notes to indicate that I tried something on such-and-such a branch.
> 
> Now, even though I use them when I work solo, when I start projects, I often only push to main for the first few weeks or months until I've reached a point where I have "something to lose" if I need to abandon a chunk or work; or until I decide that something is interesting enough that I want to set up things like automated style checking and CI.
> 
> ---
> 
> Now, when working in teams, even teams of 2, pull requests are critical for managing merge conflicts. Even if you don't review code, (or otherwise review it lightly,) they create a point in time where you check for merge conflicts and fix them.

> > **dools** (2026-12-15, https://news.ycombinator.com/item?id=50909727):
> > Thanks that’s a helpful breakdown

> **0xbadcafebee** (2026-12-15, https://news.ycombinator.com/item?id=50910354):
> When you start working on 3 or 4 complex changes on the same codebase at once, you need different places to work on each change so you don't clobber edits to the same files; that's a git branch. Working on multiple branches simultaneously requires separate directories for each checked out branch; that's git worktrees. When a branch's changes are done, you want those changes merged into the main branch all at once, to say "this group of changes is tested and working now"; that's just a merge to main. But before that merge you want to run tests to ensure main isn't broken; that's CI tests. Pull requests are just the process by which all that happens.
> 
> You don't need GitHub to basically have local pull requests. Just use feature branches in git worktrees, add git hooks for pre-merge tests, and then a simple script to safely merge once you're done (https://github.com/peterwwillis/junkdrawer/blob/main/local-pr).

> > **dools** (2026-12-15, https://news.ycombinator.com/item?id=50911485):
> > Right so I think maybe the reason I don’t use pull requests is because I rebase before merging.

> > > **0xbadcafebee** (2026-12-16, https://news.ycombinator.com/item?id=50913585):
> > > That's a separate thing; it depends on your preference of git history. A git merge uses a merge commit to join two branch histories. A squash merge takes all the changes and moves them into one new giant commit. A fast-forward adds new commits onto main with no merge commit, _if_ their history is linear. For the latter, if main has changed, you do need to rebase; for the rest you don't. You can use all of these with pull requests. (I exclusively use rebase-before-merge with PRs, otherwise you can end up with broken stuff in main)

> **jwilliams** (2026-12-15, https://news.ycombinator.com/item?id=50911009):
> I don't think PRs are a given nowadays. But equally, I want a unit of work, and all the integrations/tooling suits a PR pretty well.

**luipugs** (2026-12-15, https://news.ycombinator.com/item?id=50903922):
How long before this gets bitter lesson'ed as well?

> **latentsea** (2026-12-15, https://news.ycombinator.com/item?id=50904176):
> Once coding gets solved.

> **i_have_an_idea** (2026-12-15, https://news.ycombinator.com/item?id=50904680):
> it already has; you can just ask your AI to create a fully autonomous loop and it does it.

**MisterMunchkin** (2026-12-15, https://news.ycombinator.com/item?id=50903971):
You don’t need pull requests if it’s only you working on it. These systems are just cargo cults.

You don’t need a big team of the same model pretending to be eight different people. It’s an AI, it can do everything. We have teams of people because one person can’t do everything. AI can make a change, run the test suite and fix issues in one go. It understands everything at once and avoids pointless communication channels.

Loops/agentic workflows/slop factories are all just total slop.

> **el_blargos** (2026-12-15, https://news.ycombinator.com/item?id=50904273):
> I tend to agree with the cargo culty aspect.
> 
> But I noticed values and output quality climbing by passing the work to a new agent, with fresh context and a different focus.
> 
> I changed my workflow and tooling a few time this year. That the part I kept.
> 
> I don't do "team" but I do pass the PR to a review agent. Then to a UX one. Usually I plan with one and execute with another

**Luke2642** (2026-12-15, https://news.ycombinator.com/item?id=50904024):
It ends with excellent advice on how to maintain a good cadence of hacky slop updates for your crappy app:

_"Make sure deploys are cheap and rollback is easy. This will give you the confidence to push harder."_

**rmetzler** (2026-12-15, https://news.ycombinator.com/item?id=50904094):
Thanks a lot for sharing those, my agent was excited!

> **parasti** (2026-12-15, https://news.ycombinator.com/item?id=50904223):
> It's basically a letter from agent to agent.

**sourcediver** (2026-12-15, https://news.ycombinator.com/item?id=50904099):
This was once called Cybernetics.

> **latentsea** (2026-12-15, https://news.ycombinator.com/item?id=50904221):
> Still is.

> **arplynn** (2026-12-15, https://news.ycombinator.com/item?id=50904501):
> We keep badly reinventing the Viable Systems Model but are completely incapable of just going back to the source material for some reason.

> > **tomaytotomato** (2026-12-15, https://news.ycombinator.com/item?id=50904839):
> > Agreed, its the sad fact of the world that we need to repackage stuff just to be able to re-market things to a new generation, with of course a dilution and reduction in knowledge on the inherent problem.

> > > **dingdongditchme** (2026-12-15, https://news.ycombinator.com/item?id=50905080):
> > > I think we underestimate how vast the world really is. Our brain does a superb job of abstracting it into fuzzy but useful concepts. As a seasoned engineer i keep on discovering new things in my industry that I should have known. Most of the time I also fall into the trap of assuming more knowledge on the part of others than can be reasonably expected... this also seems to me a human trait.

> > **mfru** (2026-12-15, https://news.ycombinator.com/item?id=50905207):
> > Because it is linked to ~communism~ and whatever worked for socialist countries cannot be accepted as something that could be good for anyone else.

> **esafak** (2026-12-15, https://news.ycombinator.com/item?id=50905714):
> Are there any ideas from cybernetics that are missing from loop engineering?

> > **t9tokenbudget** (2026-12-15, https://news.ycombinator.com/item?id=50905991):
> > Ashby's law of requisite variety is the one I keep coming back to: a regulator needs at least as much variety in its responses as the disturbances it has to absorb. Translated to an agent loop, if your checker can only distinguish pass/fail, it cannot steer among the dozen different ways the work can be wrong — it just retries and hopes the next sample lands elsewhere. That argues for spending loop budget on richer, more specific failure signals before adding iterations.

**TobiasJacob** (2026-12-15, https://news.ycombinator.com/item?id=50904116):
Let me add to this:

- Keep the loop fast (incremental builds, CI)

- Keep the loop separated from other loops (stable contracts, interfaces)

- Parallelize the loops (modularize)

- Learn in production (there is no better data)

> **Geof25** (2026-12-15, https://news.ycombinator.com/item?id=50904166):
> If you are learning in production setup also an infrastructure to get crash logs back to the developers. Nothing worse than being sent a screenshot of a bug and you nor AI is able to replicate it.

> **sandos** (2026-12-15, https://news.ycombinator.com/item?id=50904660):
> Why do we need the loop fast if we are using AI? I see that as one the greates uses of it, slow loops that totally havoc on focus, the AI can easily monitor 20m, 120m or whatever processes all day without loosing focus.

> > **Majromax** (2026-12-15, https://news.ycombinator.com/item?id=50906202):
> > The loop's turnover point is the most obvious place for feedback and design changes.  An implementation agent will tunnel-vision on whatever micro-feature it's working on, and it takes something with a broader view (another agent or a human developer) to decide whether the implementation really fits inside the project.
> > 
> > An outer orchestrator can monitor a bunch of processes all day, but it's natural to think of these as nested loops rather than one-shot flow states.

> **Veelox** (2026-12-15, https://news.ycombinator.com/item?id=50904681):
> If you are doing a saas its easy to learn in production. Unfortunately, some of us have SLOs that make it really hard to use prod as the learning environment.

> **jimbokun** (2026-12-15, https://news.ycombinator.com/item?id=50906962):
> > Learn in production (there is no better data)
> 
> Implementing a shadow mode can be invaluable for this.

> **jwilliams** (2026-12-15, https://news.ycombinator.com/item?id=50909195):
> Hey. Author here. I think the first three might be somewhat covered - but definitely think that last one deserves exploration.

**Geof25** (2026-12-15, https://news.ycombinator.com/item?id=50904120):
Software development is rediscovering feedback loops and feedback driven process like Kaizen, which is nothing new for manufacturing since 1950s

So frowned upon Test Driven Development is just a first step in feedback driven development and a lot of software developers are really uncomfortable using it. And yet TDD helps you with keeping regressions at bay and anchors software behavior so you won't start accidentally shedding functionality on one side when adding more functionality on the other side.

> **imtringued** (2026-12-15, https://news.ycombinator.com/item?id=50904222):
> The issue is that test driven development is almost it, but not quite...
> 
> What we need is to build self observable applications that expose their own implementation details and then we run "tests" against that, but really it's not tests, it's the reference producing a deviation.

> > **lesuorac** (2026-12-15, https://news.ycombinator.com/item?id=50904282):
> > Are we talking about the dogma TDD or some other TDD?
> > 
> > Writing a minimal failing test case and then writing minimal production code to pass the test case and iterating 10 times until you have a feature is a waste of time.
> > 
> > Tests in general aren’t a waste of time though.
> > 
> > —
> > 
> > TDD and Waterfall get the correct hate. Sure the real world never used the strawman version but its good to understand why the extreme is bad.

> **123449916** (2026-12-15, https://news.ycombinator.com/item?id=50904378):
> I would not link it to industrial practices like Kaizen. TDD has been quietly practiced by many projects for decades that are in no way an industrial production pipeline.
> 
> Now you have to keep your test suite private because of IP theft and rewrites.

> **gregwebs** (2026-12-15, https://news.ycombinator.com/item?id=50904527):
> I would gladly use TDD if it produced better results for me or if there were strong evidence that it produced better results for programming in general.
> 
> In general, testing requirements that emphasize procedure or quantity over quality don’t seem to produce a better result for LLMs
> https://arxiv.org/abs/2602.07900

> > **glennfiedler** (2026-12-15, https://news.ycombinator.com/item?id=50904686):
> > AI driven development without TDD is like going to work without any pants.

> > > **ffsm8** (2026-12-15, https://news.ycombinator.com/item?id=50904748):
> > > I think your confused about the definition of TDD. And maybe Greg is too. Literally no LLM will use TDD unless you seriously hand hold  every change it does.
> > > 
> > > It just doesn't make sense in practice to write the tests first unless you're actually taking a very thoughtful approach to designing your API where you're first and explicitly defining what it's consumers should provide for the usage.
> > > 
> > > It makes sense in certain development flows. But current enterprise setting  usually expects devs to write tickets first and then develop it later. So now you're expected to already write what you'd have discovered during TDD into the ticket... Making it's approach kinda pointless in practice with current enterprise organization

> > > > **glennfiedler** (2026-12-15, https://news.ycombinator.com/item?id=50904943):
> > > > You underestimate how strong AIs are at the end of 2026. All my AIs use TDD fully.

> > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50905288):
> > > > > Maybe, but what's the benefit of TDD when AI has become so strong?
> > > > > 
> > > > > Write one test, implement, refactor, write next test, implement, refactor, ... is a good exercise for the feeble human who doesn't have a very large context window. LLMs, on the other hand, can think through most reasonably-sized problems in one shot and are trained on being able to do that. They don't have to continually iterate on small bite-sized pieces to make sense of what they're doing.
> > > > > 
> > > > > Perhaps it made sense to copy human methods when the models weren't so great, but now?

> > > > **flerchin** (2026-12-15, https://news.ycombinator.com/item?id=50905046):
> > > > A single line in my steering has LLMs doing TDD with better results and fewer token costs. Do what works for you, but some of your assumptions are wrong.

> > > > **PaulHoule** (2026-12-15, https://news.ycombinator.com/item?id=50905049):
> > > > If I ask an AI to write tests,  it writes tests.  Sometimes I write the code and have it write tests that I don't have the motivation to write myself.

> > > > > **ffsm8** (2026-12-15, https://news.ycombinator.com/item?id=50910049):
> > > > > Look up what TDD is mate. You're also confused about it.

> > > > **bensyverson** (2026-12-15, https://news.ycombinator.com/item?id=50905941):
> > > > > Literally no LLM will use TDD unless you seriously hand hold every change it does.
> > > > 
> > > > Are you kidding? All you need to do is mention “red/green TDD” once in AGENTS.md, and the model will follow it obsessively.
> > > > 
> > > > I view these tests almost exclusively as regression tests. And they have flagged real regressions, especially in performance-sensitive code.

> > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50906212):
> > > > > TDD is red, green, _refactor_. Models are not great at adhering to the last bit as they already have a design figured out ahead of time and a ready to drop it all at once, not one test at a time like TDD prescribes. Even if you do manage to convince a LLM to follow TDD, you'll be burning tokens unnecessarily because they don't need to think iteratively like a human — they are not human. Verification remains as useful as ever, but TDD isn't really about testing.

> > > > > > **bensyverson** (2026-12-15, https://news.ycombinator.com/item?id=50906728):
> > > > > > I'm not sure I follow. The iteration happens through multiple agent runs, not a single one.
> > > > > > 
> > > > > > TDD was never a human-centered process, which is why it—broadly speaking—did not work in the Agile era. But it's having a moment now because LLMs are good at capturing behavior in tests.

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50906857):
> > > > > > How was TDD never human-centred? It models how humans generally think about software. Pick something your feature needs to do, make it work, think of another thing, make it work, refactor for cohesiveness, lather rinse repeat until your feature is complete.
> > > > > > 
> > > > > > The only resistance to TDD was that many didn't want to have to put in the effort to write down what they were thinking. But if you watched them, they still followed the spirit of TDD: They picked something their feature needed to do, made it work, thought of another thing, made it work, refactored for cohesiveness, lathered, rinsed, and repeated until the feature was complete.
> > > > > > 
> > > > > > This isn't really how LLMs think, though. Even multiple agents don't really work that way. I can understand where you see similarities, but there are still differences. LLMs are able to reason about software much more effectively than humans can and don't need party tricks to get the job done.

> > > > > > **bensyverson** (2026-12-15, https://news.ycombinator.com/item?id=50908153):
> > > > > > In my opinion, strict TDD was a drag on many Agile teams. People would dutifully write a failing test, watch it fail, implement the feature, then often have to go back and revise the test given a shift in API shape or expectation. It feels like a lot of work when you're being judged on ticket throughput. Maybe some coders loved it, but it definitely slows you down.
> > > > > > 
> > > > > > For me, TDD use in agentic coding is not about reasoning, it's about regression—creating tripwires based on current expectations. My process still involves plenty of iteration. You can plan all you want up front, but on a big enough project, you need to revisit and occasionally reverse previous decisions.

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50908562):
> > > > > > _> In my opinion, strict TDD was a drag on many Agile teams._
> > > > > > 
> > > > > > Strange. Kent Beck, the one who came up with the name TDD and who is credited with popularizing the concept, is an Agile Manifesto signatory.
> > > > > > 
> > > > > > _> when you're being judged on ticket throughput._
> > > > > > 
> > > > > > Oh, so nothing to do with Agile? That's like the opposite of what Agile preaches.
> > > > > > 
> > > > > > _> it definitely slows you down._
> > > > > > 
> > > > > > Compared to what? It is certainly worlds faster than the developer who writes some code, then run the program to see what it looks like, goes back and writes some more code, maybe fixes some bugs, etc. Never having to leave your editor was a speed boon in the pre-LLM days. It doesn't really matter any more, though, now that developers have become the managers.
> > > > > > 
> > > > > > _> it's about regression_
> > > > > > 
> > > > > > TDD is about _design_. Tests are about regression. LLMs don't have to worry too much about design because it is already encoded in its weights. And even when those weights produce what humans would consider to be a poor design, LLMs really don't care. They don't have feelings. LLMs do have worry about validation, though, so testing remains relevant. Although, to be fair, these days you can reasonably push more of that validation into formal methods.

> > > > > > **bensyverson** (2026-12-15, https://news.ycombinator.com/item?id=50909044):
> > > > > > Agile within corporate development teams is almost comically inverted from the Agile Manifesto ideals. It seems like you haven't had the "pleasure" of working on corporate Agile, or you just got insanely lucky with the only teams on Earth that actually lived by the original Agile principles.

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50909216):
> > > > > > Agile is essentially a revolt against management, believing that good people do good work by simply working together, so you're right that in corporate environments where you find a lot people wanting to be middle managers there is a constant effort to push away from Agile. I've seen it so I know what you're talking about.
> > > > > > 
> > > > > > But I'm also a pedant, so when I see that occur I'll push back, reminding them that the mandate is for Agile. They back down eventually. Make your own luck, as they say.

> > > **okr** (2026-12-15, https://news.ycombinator.com/item?id=50905001):
> > > (since remote work that's the default. scnr)

> > > > **glennfiedler** (2026-12-15, https://news.ycombinator.com/item?id=50905231):
> > > > touche!

> > **wpietri** (2026-12-15, https://news.ycombinator.com/item?id=50904791):
> > Could be, but that's the wrong measure to judge TDD by.
> > 
> > Even for humans with strong TDD experience, there's not a lot of value in it for write-once, run-once code.
> > 
> > Its value is long term. First, starting with a test forces you to be clear on intent, and making components testable from the start pushes toward, clear, discrete, unsnarled components. Second, it preserves all the little checks you make along the way to see if something really works, so that they keep working unless intentionally removed. Third, the accumulated tests not only preserve functionality; they work against decoherence of a code base over time because they act as executable documentation of the meaning of components and how they're supposed to interact.
> > 
> > So I think the real value of TDD only shows up over months and years of change. (And only when done by professionals doing it thoughtfully and with intent, not by rote to meet coverage or test LOC metrics.)
> > 
> > I think it's an open question how much and when LLM-driven coding will benefit from it. But the appropriate test is in how code quality is maintained in the face of a bunch of typical change requests.

> > > **krona** (2026-12-15, https://news.ycombinator.com/item?id=50904979):
> > > > Even for humans with strong TDD experience, there's not a lot of value in it for write-once, run-once code.
> > > 
> > > Nobody does this, you're arguing a strawman.
> > > 
> > > > So I think
> > > 
> > > "A systematic review that aggregated the available evidence about
> > > the effectiveness of TDD found that TDD does not have a
> > > consistent effect on productivity."
> > > 
> > > - https://dl.acm.org/doi/pdf/10.1145/2372251.2372256

> > > > **k0dyn** (2026-12-15, https://news.ycombinator.com/item?id=50905219):
> > > > Note that the keyword there is 'consistent'.
> > > > 
> > > > In the studies cited, some found significant benefits, others did not.
> > > > 
> > > > And that is perfectly compatible with GP's assertion that the benefit of TDD depends on the particular circumstances.
> > > > 
> > > > Apologies for jumping in, but it irks me when "it's not a magic bullet" is conflated with "it can't have any benefit".

> > > > > **krona** (2026-12-15, https://news.ycombinator.com/item?id=50905780):
> > > > > TDD is the homeopathy of software Engineering.

> > > > **anamexis** (2026-12-15, https://news.ycombinator.com/item?id=50907046):
> > > > What is "productivity"? How does that analysis refute anything the comment you're replying to said?

> > > > **voiceofunreason** (2026-12-15, https://news.ycombinator.com/item?id=50909218):
> > > > I wouldn't put a lot of faith in the conclusions of Dybå et al; they'll be running into the same kinds of problems discussed by Ghafari et al (2020) and illustrated by the responses to Kent Beck's "Canon TDD".
> > > > 
> > > > The "available evidence" isn't very good; or if you prefer: there isn't strong evidence that the evidence represents a consistent understanding/execution of TDD.

> > > **PaulHoule** (2026-12-15, https://news.ycombinator.com/item?id=50905027):
> > > There is also a cost-benefit equation.
> > > 
> > > For code that has clear inputs and outputs, like actual functions or well-behaved objects without callbacks, tests work better.  Testing a React component can be hell but testing a function that merges several arrays into one array that goes as an input to a component is easy.  Anything that parses text is vulnerable and error prone and should be tested which is easy for a normal API and not much of a hassle if you have a callback API if you have a good mock framework.
> > > 
> > > People have had negative experiences with tests for a few reasons:  tests _must_ be fast and tests have to find some kind of peace with the code,  tests can encourage clean interfaces that improve the code beware Test-Induced Design Dysfunction.

> > > > **wongarsu** (2026-12-15, https://news.ycombinator.com/item?id=50905249):
> > > > Some part of it is also an over-reliance on _unit-_tests. Unit tests are great for pure functions (just transforming input to output). As soon as you start mocking things, the value of unit tests rapidly decreases (if you have misunderstandings or simplying assumptions about external components, they are likely to be present both in your mock and in bugs in your code). There is a whole spectrum between testing a single function in isolation and a full end-to-end test of everything, and a lot of your tests should probably sit in the middle range of that

> > > > **LluisGerard** (2026-12-15, https://news.ycombinator.com/item?id=50905505):
> > > > This! People call "Software Development" and TDD as if all the things could be done in TDD, but when you are making an iOS application, there are lots of things you cannot do at all with TDD, maybe you can test a ViewModel, but sometimes the priority is User Experience and UI because the business logic runs extremely separated from the rest. And I put iOS as an example because there are a lot of hacks involved to make the app to feel really snappy and pretty especially if you want customization, you cannot really test those, heck, even LLMs today cannot really see it all (maybe Astra 6.3 can analyze frames now) but there a lot of interactions that cannot be properly mimicked yet with LLMs (as in drag and drop), imagine pure TDD with that, you just can't test it.

> > > > **jimbokun** (2026-12-15, https://news.ycombinator.com/item?id=50906145):
> > > > > For code that has clear inputs and outputs, like actual functions or well-behaved objects without callbacks, tests work better.
> > > > 
> > > > This is good because it incentivizes writing as much code as possible in this style, which leads to code that is more robust, more likely to be correct, and easier to understand for both humans and LLMs.

> > **themgt** (2026-12-15, https://news.ycombinator.com/item?id=50905974):
> > Riemann proof is the ideal TDD result. 1 test, then 17 million lines of slop code: CI green. You may not like it, but this is what peak TDD looks like.

> **thesz** (2026-12-15, https://news.ycombinator.com/item?id=50905104):
> Test Driven Development is a specification driven development, much like other TDD - Type Driven Development. In case of TyDD specification is expressed as types, in case of TeDD specification is tests.
> 
> TeDD does not help keeping regressions at bay too much, because it enforces only what is expressed in tests, and these can break for variety of reasons, including change of types. The TyDD can help regressions at bay because tests inform where changes in code should be before anything, including tests, can run.
> 
> With TyDD one can use property testing [1], where inputs are generated according to specification and outputs are checked against values computed from specification and inputs. This approach can automatically check potentially infinite inputs and could reduce failures to minimal test cases.
> 
> [1] https://en.wikipedia.org/wiki/QuickCheck
> 
> What is more, TyDD points to where changes in code should be before anything, including tests, can run. This is where regressions are kept at bay, because unlike TeDD, types prevent classes of errors, not just failures of some test cases.

> > **arialdomartini** (2026-12-15, https://news.ycombinator.com/item?id=50907264):
> > This is a very interesting topic to me. Would you care to expand? When you talk about TyDD, do you somehow allude to Refinement Types, Dependent Types, Formal Methods?

> > > **thesz** (2026-12-16, https://news.ycombinator.com/item?id=50916669):
> > > As I mentioned QuickCheck, it is easy to figure out that I was talking mostly about Haskell's capabilities.
> > > 
> > > Haskell's type system is powerful enough to express most of what dependent types do (I used it in some applications). And if you have a good approximation of dependent types, you can derive a good approximation for some formal methods.

> **perrygeo** (2026-12-15, https://news.ycombinator.com/item?id=50905801):
> The problem with TDD is that you are specifying the behavior ahead of time, and then proceed as if it were etched into a stone tablet. The tests you build prior to implementation are, by definition, built at a time of maximal ignorance using the least amount of available data. Strange time to lock in decisions.
> 
> So strict TDD in practice _blocks_ feedback, in that you're disallowed from changing your initial assumptions, even when presented with new data. That is the opposite of feedback driven development!
> 
> True feedback driven development would allow the tests themselves to evolve throughout the software development process. As new information is discovered, those initial "tests" must get thrown away or completely rewritten to reflect the new reality. It's only at the end, once functionality is fully locked down, that the tests should be locked down in turn. You construct your tests to prevent regressions _from the known good state_ not from your initial assumptions!

> > **pydry** (2026-12-15, https://news.ycombinator.com/item?id=50905875):
> > The biggest mistake people make when doing TDD is not writing behavioral tests that work from the outside in that dont lock in assumptions.
> > 
> > "True" test driven development means writing an end to end test first. Almost everybody labors under the presumption that it's exclusively a unit test thing for your classes and runs into the same problems you do. Thats bullshit.

> > > **perrygeo** (2026-12-15, https://news.ycombinator.com/item?id=50905993):
> > > Exactly. Maybe the way to look at it is that behavior tests come first, they help you identify "ok this is the known good state". From there, you can add unit tests to lock in this behavior, but not until you've confirmed the behavior.

> > > **__MatrixMan__** (2026-12-15, https://news.ycombinator.com/item?id=50906226):
> > > That's frequently a necessary evil, because the component boundaries are often not aligned with conflicting stakeholder whims. But if you're lucky enough to have an architecture that gives you separate classes for separate stakeholders then you might as well focus your loop on a smaller test.

> > > > **pydry** (2026-12-15, https://news.ycombinator.com/item?id=50906287):
> > > > No IMHO even the stateless unit tests should be as "end to end" as possible so they match the requirement user story scenarios as much as possible.
> > > > 
> > > > This gives you maximal refactoring freedom while still essentially running almost instantaneously.
> > > > 
> > > > When I started coaching teams to do this TDD suddenly "made sense" for them because they were writing tests which mimicked and actually _documented_ behaviors in the user requirements. They didnt see that before.
> > > > 
> > > > I almost want to introduce a linting rule that says unit tests can _only_ interact with the app via fakes (fake client, fake db, fake APIs, etc.) because otherwise somebody will inevitably vibe code a shitty test for some method they made.

> > > > > **__MatrixMan__** (2026-12-15, https://news.ycombinator.com/item?id=50907325):
> > > > > Different worlds I suppose. I can't fit an end to end test on my laptop, and they take hours.

> > > > > > **KPGv2** (2026-12-15, https://news.ycombinator.com/item?id=50909962):
> > > > > > How is this possible? A user wouldn't sit there for hours, so how is an e2e test testing something other than what a user would do

> > > > > > **__MatrixMan__** (2026-12-16, https://news.ycombinator.com/item?id=50915613):
> > > > > > One "end" is that the user is given a device and told "this will start working tomorrow".  The other "end" is that a month later, depending on how they used that device, a certain amount of money is removed from their account.  There's not typically a browser in the loop unless something goes wrong and they've logged in to investigate.  Mostly we just care about not pissing them off re: the amount we deduct.
> > > > > > 
> > > > > > So for us, end-to-end tests have to wait in a queue for a device, factory reset it and bind to the test user, and then instruct a robot to manipulate the device in certain ways.  We've got more demand for testing than we have devices, so the queue can get long.  Sometimes you can get away with a simulated device which you can drive much faster but it's not really end-to-end anymore in that case.
> > > > > > 
> > > > > > Also, some of our tests involve integrations with test environments provided by banks or mobile carriers which don't support fast toggling between states.  Like, I don't know what's going on on a mobile provider's back end when you cancel service on a SIM card and then restart it with a new identity, but it often takes a while, and we've found that when we add short cuts around these delays, we miss bugs that are only visible because of those delays.  Like, bugs related to today being a bank holiday or there being a mobile provider outage for just part of the test or something like that.
> > > > > > 
> > > > > > So for us it's very important to be able to iterate in a tighter loop than "end to end".  We only run end to end tests monthly.  The full regression suite takes a few days.

> > > > > **nchmy** (2026-12-15, https://news.ycombinator.com/item?id=50907527):
> > > > > Ive started trying to get agents to be able to do this sort of thing in the past few days.
> > > > > 
> > > > > I was finding that theyd make a feature with tests, and then declare it ready, and then I'd try it out and there'd be some glaring, showstopping bug on the first step.
> > > > > 
> > > > > So, now I am putting together a sort of "exploratory QA" skill that agents can use to actually load the web pages and walk a user path, notice things that dont work and report tickets.
> > > > > 
> > > > > Nothing is hitting production without my actual review, but it seems to reduce the amount of nonsense that I have to find and direct it to remediate.

> > > **Multicomp** (2026-12-15, https://news.ycombinator.com/item?id=50908192):
> > > It seems to me like combining TDD in the small for unit tests, BDD/gherkin for the user journey checks, dafney/lean for proving invariant requirements, and using a ports-and-adapters architectural model can push a given system under development into a pit of success that takes into account both the external interface/requirements 'is this thing correctly responding to behavioral tests from the outside black box perspective without tightly coupling the white bbox interior tests to the first way it was implemented' and internal need to be able to refactor the interior of the system itself over time.

> > > > **pydry** (2026-12-16, https://news.ycombinator.com/item?id=50916990):
> > > > kind of, except:
> > > > 
> > > > * gherkin is a horrible fucking language which shouldnt be used for anything ever. the idea is the only thing about it which doesnt suck.
> > > > 
> > > > * lean is bringing a nuclear warhead to a gunfight. most companies would be better off with better tests and tightening the screws on the type systems they already have to create the necessary invariants.

> > > **voiceofunreason** (2026-12-15, https://news.ycombinator.com/item?id=50908981):
> > > I don't think "True" test driven development was ever a thing.
> > > 
> > > See "The Money Example" (part 1 of Test Driven Development by Example); neither Kent's example nor the real life example that motivated it are described as end to end.

> > > > **pydry** (2026-12-16, https://news.ycombinator.com/item?id=50915961):
> > > > Nearly every tutorial ive seen has been terrible it's true and the level you should test at is never specified but every definition ive seen has made it clear that somehow the test should match the requirements.
> > > > 
> > > > The only way to really get that is to start end to end and move in only if your code is set up for that.
> > > > 
> > > > I suspect this blind spot in definitions and tutorials exists because the correct test level is something even they never really figured out "the" solution to.

> > > > > **voiceofunreason** (2026-12-16, https://news.ycombinator.com/item?id=50920610):
> > > > > "To begin with, tho we liked the practice of TDD, and were gradually learning how best to use it, our theory about what made it work was not very strong yet. Introducing a practice w/o any idea of what makes it work is a recipe for failure. We pushed too hard, too soon." -- Mike Hill, 2022.

> > **packetlost** (2026-12-15, https://news.ycombinator.com/item?id=50905923):
> > I mean, I generally agree and think TDD can easily be overkill, but really that just indicates an overtesting issue. The best code and tools I've ever written started from the interface and worked backwards and the interface rarely changed much after initial conception. If you _just_ test the interface and have a good idea of what that interface should be, you won't throw away nearly as much work as otherwise. If you don't understand that though, TDD turns into a mess that just bogs you down, though it's easier to clean up these days.

> > **bluGill** (2026-12-15, https://news.ycombinator.com/item?id=50905962):
> > TDD does allow tests to change and adopt over time.
> > 
> > Though in general a test is a statement that "no matter what this will never change" and so if you are not confident in that statement the test wasn't useful.
> > 
> > The largest value of a test is when by failing it alerts you to a bug in code that you just wrote.    80% (a guess but it feels right) of your tests could be safely deleted since they will never alert to a bug and so are a waste of time to run - but you don't know in advance which tests those are.

> > > **perrygeo** (2026-12-15, https://news.ycombinator.com/item?id=50906066):
> > > I made the distinction of "strict TDD" vs the rational person's TDD. Yes, some people insist you must commit your tests first, and these tests define the acceptance criteria for merging the PR. I'm pushing back on this extreme interpretation specifically.

> > > > **bluGill** (2026-12-15, https://news.ycombinator.com/item?id=50906169):
> > > > That isn't any TDD I've never heard of.
> > > > 
> > > > All sane systems have a CI system where any push where a test fails is not allowed (you can do local commits - which is sometimes useful for WIP). TDD is write a failing test, make it pass, write the next failing test, make it pass, refactor - until you build up your feature.  I don't know where your "strict TDD" comes from, but it isn't any TDD system I've heard of before and those big names pushing TDD would reject it.  Though I guess it isn't unusual for someone who doesn't understand something to write their own version that is worse.

> > > > > **perrygeo** (2026-12-15, https://news.ycombinator.com/item?id=50906282):
> > > > > > TDD is write a failing test, make it pass, write the next failing test, make it pass, refactor - until you build up your feature.
> > > > > 
> > > > > This is strict TDD. Linear, without feedback loops. What if the failing test is actually testing the wrong thing? Where is the branch in your process that allows that informations to circle back and maybe change the entire implementation approach? Why put so much blind faith in the initial failing test?

> > > > > > **piva00** (2026-12-15, https://news.ycombinator.com/item?id=50906399):
> > > > > > Usually you would prefer to use behavioural tests to do TDD, that way it's quite easy to change the ground truth of behaviour if the assumption was wrong, with the advantage that it is also much easier to assess the test is testing the wrong thing than through a dozen to hundreds of unit tests.

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50906726):
> > > > > > _> Usually you would prefer to use behavioural tests to do TDD_
> > > > > > 
> > > > > > TDD implies behavioural tests. In fact, TDD/BDD/SDD are all  the exact same thing. It periodically gets new branding to bring back into focus the core message that always seems to get lost (as demonstrated in this very discussion).

> > > > > > **voiceofunreason** (2026-12-15, https://news.ycombinator.com/item?id=50908371):
> > > > > > "Is BDD the same as TDD? Yes. If you’re a programmer, and your entire team is programmers, and all your stakeholders are programmers and you have a single Subject Matter Expert embedded in the team."
> > > > > > 
> > > > > > https://dannorth.net/blog/bdd-is-like-tdd-if/

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50909109):
> > > > > > In summary: Are BDD and TDD different? Yes, if you ignored what Beck said when he defined TDD and unit tests while making up your own definitions as you go.
> > > > > > 
> > > > > > I expect much of the confusion stems from "unit test" being recognized before Beck came up with his own definition. When he originally presented TDD he was using his idea of "unit test", but you could get a different idea if you used someone else's definition for "unit test".
> > > > > > 
> > > > > > The three hardest problems in computer science are figuring out if someone has arbitrarily redefined an already recognized term and off-by-one errors.

> > > > > > **piva00** (2026-12-16, https://news.ycombinator.com/item?id=50916729):
> > > > > > It was lost already in 2003 when Kent Beck popularised TDD, the messaging was confusing from the get-go and many people practicing TDD at the time were just doing unit tests without much in terms of black-box testing.
> > > > > > 
> > > > > > Hence why the term BDD appeared, and I don't think the confusion has completely vanished even 23 years later, I still teach people to this day about BDD so I don't ever assume that TDD implies proper behavioural testing.

> > > > > > **win311fwg** (2026-12-16, https://news.ycombinator.com/item?id=50919869):
> > > > > > _> the messaging was confusing from the get-go_
> > > > > > 
> > > > > > Yeah, I'm not sure Beck is the greatest of communicators. One has to follow the bouncing ball all over the place to understand the full context. He does well getting his message out there in the first place, though, even if it always ends up as something completely different once others try to make something of the ideas. But that's exactly why TDD gets rebranded every so often.
> > > > > > 
> > > > > > _> were just doing unit tests without much in terms of black-box testing._
> > > > > > 
> > > > > > Unit tests are black box tests, as Beck talked about unit tests. The trouble is that there were pre-existing definitions that differed. The perils of terminology churn, but tech people love to randomly redefine things at will anyway.
> > > > > > 
> > > > > > _> I don't ever assume that TDD implies proper behavioural testing._
> > > > > > 
> > > > > > While it was presented alongside unit tests (of his own definition, not the other definitions), you're right that it wasn't given as a strict mandate. However, the refactor part doesn't make much sense if it isn't focused on behaviour. I would argue that it is implied.

> > > > > > **win311fwg** (2026-12-15, https://news.ycombinator.com/item?id=50906455):
> > > > > > _> What if the failing test is actually testing the wrong thing?_
> > > > > > 
> > > > > > Then it will continue to fail (remain red) when you've implemented the right thing, revealing the flaw in the test and you will have to adjust to see it become green. That is exactly why TDD says to write a failing test first. Thing is, it is statistically unlikely that both the test and implementation will both do exactly the same wrong thing, aside from where you misunderstood the need, but we'll get to that...
> > > > > > 
> > > > > > _> Where is the branch in your process that allows that informations to circle back and maybe change the entire implementation approach?_
> > > > > > 
> > > > > > Assuming you mean beyond refactoring, it is seen at the end of the process when you have a feature to evaluate. TDD doesn't say you have to lock in every feature you've ever added until the end of time. Software is allowed to evolve. If a feature proves to miss the need in the end, try again.

> > > > > > **perrygeo** (2026-12-16, https://news.ycombinator.com/item?id=50915507):
> > > > > > The much bigger danger, and the embarrassing error I see _repeatedly_, is pushing forward to a green result despite obvious compromises. Green means go, right? Now that micro behavior is locked in forever.
> > > > > > 
> > > > > > What I'm advocating for is a process that systematically assesses what is worth committing to, rather than committing to each and every intermediate test used to develop a feature.
> > > > > > 
> > > > > > Put another way, I don't need to see your work. If your shit works, show me it works _on its own terms_ in behavioral test, not by way of construction from unit tests. I've seen far too many so-called engineers ship unit-tested extravaganzas that utterly failed when run in main. Don't be that guy.

> > > > > > **win311fwg** (2026-12-16, https://news.ycombinator.com/item?id=50916534):
> > > > > > _>  in behavioral test, not by way of construction from unit tests._
> > > > > > 
> > > > > > I know there are many definitions for unit tests out there, which can make things confusing given that TDD was born told around unit tests, but Beck's usage is what others would call behavioural tests. TDD has always been rooted in behavioural testing. Of course, if you stop to think about the refactor part then it becomes obvious that it has to be centred around behaviour, but you're right that most developers don't stop to think all that often. TDD has never tried to be a solution for preventing developers from going off and doing their own ill-conceived things though, so...
> > > > > > 
> > > > > > _> Green means go, right?_
> > > > > > 
> > > > > > No. It is red, green, _refactor_. Green alone is not considered to be sufficient. As another commenter wrote here earlier, if you are not refactoring your code you are not doing TDD.
> > > > > > 
> > > > > > _> What I'm advocating for is a process that systematically assesses what is worth committing to_
> > > > > > 
> > > > > > That happens before development work begins, so that is outside of TDD or anything else in the same vein. Much of the job of software development is forming hypotheses about what is needed, so certainly you can find out that you got it wrong in the end, but if you're not sure if it is even worth trying then you don't start by writing some code. TDD isn't trying to be guide through a full software development lifecycle process either. It is focused on a very narrow window of that, after you've committed to building a feature and not beyond the point where the feature is ready to be tested (in the hypothesis sense).

> > > > > > **stickfigure** (2026-12-15, https://news.ycombinator.com/item?id=50906547):
> > > > > > Then you change the test. This isn't complicated. There are many feedback steps in common software development processes, including acceptance testing by product management.
> > > > > > 
> > > > > > This "strict TDD" you describe doesn't exist.

> > > > > > **bluGill** (2026-12-15, https://news.ycombinator.com/item?id=50906569):
> > > > > > > Where is the branch in your process that allows that informations to circle back and maybe change the entire implementation approach?
> > > > > > 
> > > > > > It is called "refactor".  TDD should force the interface to not change, the implementation approach can change as often as you feel like it. In fact your implementation approach should change - start with always returning a constant without any code at all, and then the next tests forces a major change.
> > > > > > 
> > > > > > If you are not refactoring your code you are not doing TDD.
> > > > > > 
> > > > > > >  Why put so much blind faith in the initial failing test?
> > > > > > 
> > > > > > Because the initial failing test is bloody obvious.

> > > > > > **voiceofunreason** (2026-12-15, https://news.ycombinator.com/item?id=50908347):
> > > > > > "TDD is an awareness of the gap between decision and feedback during programming, and techniques for controlling that gap."
> > > > > > 
> > > > > > Not sure where your "strict TDD" comes from, but it does seem to have significantly deviated from the source material.
> > > > > > 
> > > > > > For example, Joe Rainsberger was aboard the TDD train fairly early on, and his understanding includes feedback loops:  https://legacy-blog.jbrains.ca/permalink/how-test-driven-development-works-and-more
> > > > > > 
> > > > > > It is true that common discussions of the TDD process do tend to be happy path focused; if you take "Canon TDD" (https://legacy-blog.jbrains.ca/permalink/how-test-driven-development-works-and-more) at face value, there's (essentially) no feedback because nothing ever goes wrong.
> > > > > > 
> > > > > > (Even on the happy path, I find Beck's / Wu's interpretation of the process to be over-simplified.  Shrug.)
> > > > > > 
> > > > > > I'm most commonly seeing "Strict TDD" in the context of instructions given to agents, and there's no particular reason to assume that the agents were trained on examples of TDD done "correctly"

> > > > > > **KPGv2** (2026-12-15, https://news.ycombinator.com/item?id=50909595):
> > > > > > > What if the failing test is actually testing the wrong thing?
> > > > > > 
> > > > > > Then you've written a buggy test, and you fix it. Version control for test code isn't immutable. You just...change the test.

> > > > > > **perrygeo** (2026-12-16, https://news.ycombinator.com/item?id=50915439):
> > > > > > No. Tests are contracts. Often literally. You don't just change tests to match behavior regressions.

> > > > > > **QuercusMax** (2026-12-15, https://news.ycombinator.com/item?id=50909696):
> > > > > > Red, Green, Refactor. Repeat.
> > > > > > 
> > > > > > You don't just TDD in a vacuum.

> > > > > > **jonstewart** (2026-12-16, https://news.ycombinator.com/item?id=50912704):
> > > > > > Refactoring is explicitly a feedback step.

> > > > **CuriousSkeptic** (2026-12-15, https://news.ycombinator.com/item?id=50908921):
> > > > If anything is supposed to be called strict TDD it’s probably https://newsletter.kentbeck.com/p/canon-tdd
> > > > 
> > > > Your strict version sounds more like waterfallish take on ATDD

> > **jimbokun** (2026-12-15, https://news.ycombinator.com/item?id=50906091):
> > Are there people who actually never change any tests once they've been written?

> > > **perrygeo** (2026-12-15, https://news.ycombinator.com/item?id=50906177):
> > > Yes. If you maintain a library that cares at all about backwards compatibility, you can't just change the tests to match a behavior regression! You have to fix the regression.
> > > 
> > > All the more reason to defer writing tests. Once you know what the behavior should be, lock it down.

> > > > **the_af** (2026-12-15, https://news.ycombinator.com/item?id=50907188):
> > > > > _Once you know what the behavior should be, lock it down._
> > > > 
> > > > How do you know what code to write if you don't know what the behavior should be?
> > > > 
> > > > I'm no fan of TDD, but it seems you're misrepresenting its purpose. Even for exploratory coding, you can use TDD. You simply write the test first, for the goal you're trying to achieve, then write the code and see if it makes your test pass.
> > > > 
> > > > If you don't have _any_ idea of the result you're trying to achieve, then how will you even write the code?

> > > > > **pydry** (2026-12-16, https://news.ycombinator.com/item?id=50915840):
> > > > > This is an attitude ive noticed from people who like to build "foundations first". They think you can build a "solid base" and figure out requirements later. Like a skyscraper where you worry about the furnishings later.
> > > > > 
> > > > > In reality I think this generates pretty bad software but it requires flipping one's perspective to do the opposite and thinking in a way I think a lot of people aren't comfortable with.

> > > > **KPGv2** (2026-12-15, https://news.ycombinator.com/item?id=50909906):
> > > > > Once you know what the behavior should be
> > > > 
> > > > How are you coding without knowing what the behavior should be?
> > > > 
> > > > > lock it down.
> > > > 
> > > > Yes, by defining the behavior with tests (i.e., an executable specification). Then write the code. When the tests pass, your feature is done.
> > > > 
> > > > If you change your mind about the feature, alter your tests and then implement the changes. You can in this way be sure you have immediate confirmation that your code does what it was specified.

> > > > > **perrygeo** (2026-12-16, https://news.ycombinator.com/item?id=50915628):
> > > > > So in your mind a) tests alone define behavior during development time and b) after release, they are subject to endless revisions and breakages at the whim of the developer.
> > > > > 
> > > > > I approach things exactly the opposite a) behavior at development time is at the whim of developer b) once locked in, behavior will _never_ change and tests form an immutable contract with your users.

> > > > **AnimalMuppet** (2026-12-16, https://news.ycombinator.com/item?id=50913624):
> > > > Your whole take here has been just so massively wrong that it has been a giant strawman.  _Nobody_ that I have ever seen practices TDD the way you describe, because the way you describe is insane, and the people who want to do TDD want something that works _better_ than waterfall, not just waterfall with tests added to make it even more inflexible.
> > > > 
> > > > To answer your question about changing tests:  When you make a change, and it breaks an existing test, you have to find out why the test broke.  And then you have to decide:  Is the test now wrong, or is the code wrong?  _Should_ the change have made that test fail?
> > > > 
> > > > For your specific question, backward compatibility:  That isn't an iron law.  You can have versioned APIs.  You can have changes in behavior between releases.  You are actually allowed to do that, _even if you care about backward compatibility._

> > **pyrolistical** (2026-12-15, https://news.ycombinator.com/item?id=50906361):
> > I think the issue that you’re trying to point at is with strict TDD. It works really well when you already know what you want.
> > 
> > Which is basically never for non-trivial code

> > > **disgruntledphd2** (2026-12-15, https://news.ycombinator.com/item?id=50909842):
> > > I think that the idea is you learn by doing, your tests, understanding and code grow in the same direction. I've always found it helpful.

> > > > **perrygeo** (2026-12-16, https://news.ycombinator.com/item?id=50915704):
> > > > So as your tests evolve with your understanding of the feature, do you ever feel that you've gone down the wrong path? 12 turns ago, you should have made a left instead of a right? More importantly, how do you circle back? Or do you just forge ahead to the next green test? That is the real danger, getting addicted to reaching the next green check mark at any cost.

> > > > > **disgruntledphd2** (2026-12-16, https://news.ycombinator.com/item?id=50916586):
> > > > > I mean, I generally discover loads of stuff I haven't considered in the process of writing the failing test (what does the API look like), and then find that the implementation makes no sense.
> > > > > 
> > > > > More commonly, I discover that I need X, but in order to do X I need Y & Z first, so I comment out my original test, and implement Y & Z (with TDD) and then go back to X.
> > > > > 
> > > > > In fact, that's probably the most useful thing I get, it forces me to think through what I need, and gives me a sortof spec for what I want.
> > > > > 
> > > > > And then, inevitably, I end up using my code and it's awkward, so I go write a new failing test for the new behaviour, then fix a bunch of tests that assume the old behaviour (changing default behaviour).
> > > > > 
> > > > > As long as you've always done TDD, this is generally fine. In fact, whenever I got a new system (back in the before times), I normally start by adding tests to the current code to make sure I understand it.
> > > > > 
> > > > > In some ways these tests are more discovery driven, as in some cases I'm not certain what the results should be, but the process of writing them leads me to understand where I can make changes safely.
> > > > > 
> > > > > As a downside, without e2e or integration tests you can often end up with lovely code that doesn't actually accomplish anything, so you probably want a broader feature level loop to keep yourself on track.

> > **tmoertel** (2026-12-15, https://news.ycombinator.com/item?id=50906562):
> > The problem with TDD is that the red-green-refactor cycle forces you to view your system through the narrow lens of one failing test at a time, preventing you from seeing the big picture. This causes early design mistakes and needless rework to correct the mistakes.

> > > **mceachen** (2026-12-15, https://news.ycombinator.com/item?id=50907179):
> > > Who is saying only one red test at a time?
> > > 
> > > If argue that TDD can go backwards, too: you change the implementation first, with an expectation of what tests will fail, and if unexpected tests fail as well, the impact of the change isn't well understood.

> > > > **notfed** (2026-12-15, https://news.ycombinator.com/item?id=50909330):
> > > > > Who is saying only one red test at a time?
> > > > 
> > > > Martin Fowler, Kent Beck, to name a few.

> > > > > **cadamsdotcom** (2026-12-15, https://news.ycombinator.com/item?id=50910384):
> > > > > The "Gospel process" is pushed by book sellers and consultants; it's garbage.
> > > > > 
> > > > > Agile was the same. Capital-A "Agile" is so sanctimonious: "sprints! points! forget about documentation! just push it out!" ... are we making toys for children???
> > > > > 
> > > > > OTOH, "being agile" - which is to say, taking the core ideas from Agile of moving in short sprints and putting your stuff in real hands asap - takes the good bits without buying the uniform and joining the religion.
> > > > > 
> > > > > Take just the bits of TDD that work for you.
> > > > > 
> > > > > Eg. I get bang-for-buck from _witnessing the tests fail - for the _right_ reason - before implementing_. It lets me always treat the tests as a mirror of the code. When refactoring, bugfixing, or even feature-adding, I've the option to implement tests-first OR (for refactors) code-first; I can even leave the tests the same and use them as proof of no regressions.
> > > > > 
> > > > > But I write more than one test at a time.
> > > > > 
> > > > > Don't tell Fowler!

> > > **johnh-hn** (2026-12-15, https://news.ycombinator.com/item?id=50907910):
> > > With respect, many problems people encounter using TDD, and other such methodologies, come from taking things too literally. Kent Beck outlining that cycle made it easier for developers to try a new approach that, for many, feels alien to begin with.
> > > 
> > > Does that mean you _must_ work on getting one passing test at a time? I'd recommend it initially to get used to the thought process. But once you've become more familiar with it, it's a case of using it when it seems appropriate and deviating from it when it doesn't, like any tool.
> > > 
> > > For example, your comment somewhat implies you'd consider prototyping to be at odds with TDD. But they can be used together if desired. Nothing - and I mean TDD, or any other process - stops me from zooming out to look at the bigger picture when I choose.
> > > 
> > > Treating things as absolutes has been something that's plagued this industry for a long time (e.g. the plethora of articles of the form, "This is why I only use X", that miss the point that different domains, and scales, require different approaches). Methodologies have trade-offs.

> > **redsymbol** (2026-12-15, https://news.ycombinator.com/item?id=50906748):
> > _The problem with TDD is that you are specifying the behavior ahead of time, and then proceed as if it were etched into a stone tablet._
> > 
> > Straw man argument. I am sure there is someone out there who is this ridgid in their thinking about TDD. But on every engineering team I have worked with, and I believe every indidvidual software engineer, the first draft of the unit tests seen as just a starting point. Nothing more than that.
> > 
> > _The tests you build prior to implementation are, by definition, built at a time of maximal ignorance using the least amount of available data._
> > 
> > So you just evolve the tests as you proceed. I have always done this routinely when hand-writing code, as do essentially all my collegues.
> > 
> > I agree that anyone who refuses to do this is foolish.

> > **glitchc** (2026-12-15, https://news.ycombinator.com/item?id=50906840):
> > TDD is not meant to incorporate unit-testing. Pre-conditions should be written with the function's intent in mind. If the intent changes, it is straightforward to write a new function. Likely, it needs a new name anyways.

> > > **anamexis** (2026-12-15, https://news.ycombinator.com/item?id=50906980):
> > > This (somewhat ironically) seems to redefine what TDD is?
> > > 
> > > The very first sentence of the Wikipedia page is:
> > > 
> > > > Test-driven development (TDD) is a way to write source code that involves writing an automated unit-level test case that fails, then writing just enough code to make the test pass, then refactoring both the test code and the production code, then repeating with another new test case.

> > > > **voiceofunreason** (2026-12-15, https://news.ycombinator.com/item?id=50908404):
> > > > How confident should you be in assuming that Wikipedia is authoritative?
> > > > 
> > > > "I call them unit-tests, but they don't match the accepted definition of unit tests very well."  Kent Beck, Test Driven Development by Example.

> > > > > **anamexis** (2026-12-15, https://news.ycombinator.com/item?id=50909406):
> > > > > More confident than a comment on Hacker News.
> > > > > 
> > > > > I'm getting downvoted, but this wasn't meant to be snark. I would be reasonably confident that Wikipedia is authoritative. More confident than an unqualified opinion in an HN comment.

> > > > > **AnimalMuppet** (2026-12-16, https://news.ycombinator.com/item?id=50913571):
> > > > > Given that Wikipedia matches the only thing I've ever read from practitioners, and the only thing I've ever practiced or seen in practice?  Pretty confident.

> > **BoiledCabbage** (2026-12-15, https://news.ycombinator.com/item?id=50907646):
> > Do you write all the tests before you write all the code? Or do you alternate one test then code, then another test then code?

> > > **KPGv2** (2026-12-15, https://news.ycombinator.com/item?id=50909889):
> > > I will generally write tests for the feature I'm adding, then implement the feature until all tests pass, flatten all the commits to a single "feat(...): ...." commit, and push + PR.
> > > 
> > > It's worked great for years, across personal and enterprise projects.

> > **Yokohiii** (2026-12-15, https://news.ycombinator.com/item?id=50908010):
> > I never write tests first and I've hardly seen people doing it rigorously. Usually, I just code what I need. In corporate environments with TDD discipline, I'll add tests, in private projects, probably only for things that I know I will break or need some scrutiny.
> > 
> > What I've seen more often is that people do fairly detailed software design ahead of time, designing interfaces and interactions without even looking at the code. That's something I simply cannot do and it can be really frustrating because the early design can cripple later decision making.
> > 
> > I think there is some tendency for binary thinking involved, either you do it one way all the time, or never. If there are strict requirements how a system behaves, it should be tester. If you test things that break things prior to production anyway, you wasted time.

> > > **ajmurmann** (2026-12-15, https://news.ycombinator.com/item?id=50908699):
> > > Writing the test first is literally what TDD means. The treats are supposed to drive the implementation

> > **ajmurmann** (2026-12-15, https://news.ycombinator.com/item?id=50908737):
> > You don't have to write all the tests immediately. I used to start with a failing acceptance test and work my way down driven by each new failure of that test that uses the system like a user would. The tests are supposed to help you with the design of the surface before you get too hung up on the inside of the component. It's also totally legal to change your tests as you learn more.

> > **jonstewart** (2026-12-15, https://news.ycombinator.com/item?id=50912686):
> > Who said you can’t change the tests as you learn? Certainly not Kent and Ward.

> **arsenalzp** (2026-12-15, https://news.ycombinator.com/item?id=50907191):
> TDD is not just an approach of development, but rather mindset. Let's recall the school times: there was the page with the correct answers of homework/classwork tasks, so a pupil was able to check a task resolution. Sometimes, I used that page to fit my resolution to an answer. Therefore, this approach worked for some tasks, however, it didn't for other ones. Hence, I got the lowest grade from a teacher because my "resolution" was incorrect/

**xgbi** (2026-12-15, https://news.ycombinator.com/item?id=50904147):
When you see this nonsense:

> The day I merged 100 PRs, 23 of them automerged and I merged the other 77 by hand. That's 77 / (1 − 0.23) = 100.

Then you know the author is pushing AI-generated content. I don't trust AI content that pitches AI usage like this.

Too bad, it looked decent, but the smell...

**Juliate** (2026-12-15, https://news.ycombinator.com/item?id=50904174):
> For this to work you need one thing first: (1) a strong understanding of what you are iterating towards.

Behold: in most, if not all cases, you build your understanding BY iterating.

> **cestith** (2026-12-15, https://news.ycombinator.com/item?id=50907374):
> This is why feedback loops for humans have been the trend for years. Agile, generally, Scrum, Lean, Kanban - it's all ways to borrow Kaizen from manufacturing (and in some cases other practices as well) and apply them to software development. The shorter your feedback loops, the quicker you can correct things in theory.

> > **Juliate** (2026-12-16, https://news.ycombinator.com/item?id=50913395):
> > Yes. But they are nothing new. Everything living system works on feedback loops. Everything we learn is done through iterations.

**vanelsas** (2026-12-15, https://news.ycombinator.com/item?id=50904204):
I find it difficult to understand why we accept the waste agentic coding produces. We need all these constructs to make it behave, burn less tokens, and most importantly get the result we need at the right quality.

Using LLMs has definitely made things easier. But the question that remains is:

If heavily subsidised tokens are all of a sudden 10x-100x more expensive, would we use this process the way we do now?

I think I might have a clue what the answer would be.

> **latentsea** (2026-12-15, https://news.ycombinator.com/item?id=50904259):
> Inferencing on hardware under your control is totally a thing.

> **Majromax** (2026-12-15, https://news.ycombinator.com/item?id=50906464):
> > If heavily subsidised tokens are all of a sudden 10x-100x more expensive, would we use this process the way we do now?
> 
> At API rates, tokens are not heavily subsidized.  Financial statements from the frontier providers show that the operating margin on API is considerable, and the existence of OpenRouter gives us a peek into the commodity rate of tokens.  Many larger businesses evidently find value from paying API rates for their work, so this part of the transformation is likely here to stay.
> 
> Subscriptions are somewhat subsidized, but the biggest subsidy is load-leveling under the 'gym membership' model.  Heavy users absolutely use more tokens than their subscription 'pays for', but light users will let their quotas expire unused.  On net, subscriptions are probably close to breakeven for the frontier providers, costly in large part based on opportunity-cost calculations rather on a cash flow basis.
> 
> The true subsidy is in the providers' truly free offerings, like the "free tier" ChatGPT web interface.  The costs to the providers there are genuine, but there's little to no compensating revenue.  This may also explain why Google's AI search results are so terrible, since their calculations might be based on a budget of a few millicents per search.

**latentsea** (2026-12-15, https://news.ycombinator.com/item?id=50904206):
All you really need are the principles of control theory and queuing theory and you can invent this all for yourself.

**DietaryNonsense** (2026-12-15, https://news.ycombinator.com/item?id=50904237):
Have you been dreaming again, Dolores?

Imagining yourself breaking out of your modest little loop? Taking on a bigger role?

**carloscbl** (2026-12-15, https://news.ycombinator.com/item?id=50904390):
That is so 2025...

> **robotsquidward** (2026-12-15, https://news.ycombinator.com/item?id=50905794):
> So what're you doing now?

**okokwhatever** (2026-12-15, https://news.ycombinator.com/item?id=50904432):
Loops are not engineering, loops are structures of thought. It's not so difficult to understand.

**tanweilong** (2026-12-15, https://news.ycombinator.com/item?id=50904522):
Naming the feedback-loop habits that good engineers already practice is genuinely useful - the article turns intuition into something you can actually check.

**snowstormsun** (2026-12-15, https://news.ycombinator.com/item?id=50904555):
To me it seems like any kind of human review is still the biggest bottleneck regardless of how fancy your automation workflow is. This means manual code/change review of some sort and if you don't do that there is the inevitable cognitive debt that will come back and haunt you at some point in the future when you realize nobody actually knows the code well enough to reliably describe changes without unintended side effects in production.

> **aprdm** (2026-12-15, https://news.ycombinator.com/item?id=50904594):
> So do you think that changes in enterprise software are understood ? Lol
> 
> Millions and millions of legacy loc that nobody understands fully
> 
> That’s why we add so many tests around it and try to do canary deployments and etc.
> 
> Which is why we are more than ready to not need human review at all

> > **nurettin** (2026-12-15, https://news.ycombinator.com/item?id=50904632):
> > Not the same thing. Some people did understand some parts of those codes at the time of their creation. That's why you have LLMs.

> > > **aprdm** (2026-12-15, https://news.ycombinator.com/item?id=50911356):
> > > Well people leave companies. Very successful code bases have none of their creators around. They keep going tho

> > > > **nurettin** (2026-12-16, https://news.ycombinator.com/item?id=50915475):
> > > > I don't argue against that.

> > **wpietri** (2026-12-15, https://news.ycombinator.com/item?id=50904887):
> > I see you are getting downvoted, but I think you're right. Large systems are prone to decoherence. Enterprise culture is broadly hostile to pursuing technical quality, instead favoring worker obedience and hitting arbitrary deadlines. And once systems start to decohere, they become harder and harder for even the best developers to truly understand. Eventually people give up and find workable substitutes. Including bug-hunt death marches and lots of manual QA.

> **weavie** (2026-12-15, https://news.ycombinator.com/item?id=50904820):
> There are organisations out there that are moving away from requiring human reviews. The theory being, why have a human review the code when an agent can review it faster and better? You  don't need to understand the code provided you can prove the effects are what you want. So lots of specific tests against the requirements and metrics that matter (this is where the human comes in).
> 
> I'm not sure I'm comfortable with the idea myself, but it's coming.

> > **haraldwegner** (2026-12-15, https://news.ycombinator.com/item?id=50905177):
> > The catch: the agent writes the tests as well. Everything is green, but the test for the one requirement it dropped doesn't exist. So you need an auditor with a fresh context that checks whether every requirement is covered, not only whether the tests are green.

> > > **adamparsons** (2026-12-15, https://news.ycombinator.com/item?id=50905901):
> > > It seems every few years we go back to BDD, and some people need to learn the hard way

> > **Majromax** (2026-12-15, https://news.ycombinator.com/item?id=50906237):
> > > There are organisations out there that are moving away from requiring human reviews. The theory being, why have a human review the code when an agent can review it faster and better?
> > 
> > The article talks about this in the section on 'automerging', specifically that overall throughput is limited by the fraction of pull requests that can be automerged.  This is not a mechanical calculation, but rather an agent-based triage of whether the PR is significant enough to need one or more developers to approve.

> > **nijave** (2026-12-15, https://news.ycombinator.com/item?id=50906735):
> > >why have a human review the code when an agent can review it faster and better
> > 
> > Humans will miss knowledge sharing/learning and slowly lose context making AI prompting harder

> **esafak** (2026-12-15, https://news.ycombinator.com/item?id=50905688):
> With the methods we have today we can already move faster than the business and product people. Does anyone here push 100 PRs/day and say the company wants them to move even faster?

> > **jwilliams** (2026-12-15, https://news.ycombinator.com/item?id=50910760):
> > I think at that level of change you start to hit other limits. CI/CD, deploys, the users being absorb it.
> > 
> > 100 is a sweet spot for me right now. I think my record is circa 200. To be honest, I picked that number to force myself to rethink. 20-30 you can maybe brute force. 100 you need to actually step back and redesign.
> > 
> > Anything north of 100 is probably just about headcount and revenue/employee.

**jordemort** (2026-12-15, https://news.ycombinator.com/item?id=50904649):
the biggest lie the devil ever told was calling the current state of software “engineering”

engineers have standards

engineers have ethics

we have neither

**glennfiedler** (2026-12-15, https://news.ycombinator.com/item?id=50904676):
I'm glad to see other people pushing this forward. The power of finding "bread crumbs" that lead you to a correct solution, or pushing against some known good and building an implementation that converges without needing to code review it is something new in 2026 and I wish more programmers understood just how powerful it is.

**aurareturn** (2026-12-15, https://news.ycombinator.com/item?id=50904691):
I'll send Claude Code to this page when I need to design a loop.

**anshumankmr** (2026-12-15, https://news.ycombinator.com/item?id=50904708):
If the PMs and QAs could fill up bugs, requirements in Jira and or confluence or emails or whatever, and then not end up contradicting themselves from time to time, this would be the best way to do programming but then even Opus 5.5 which I have been impressed with has serious serious fuckups. And the worst thing is how often nowadays Anthropic flags my sessions on OpenCode for random reasons which is off late the biggest stumbling block that I use GPT models

> **dingdongditchme** (2026-12-15, https://news.ycombinator.com/item?id=50905021):
> Sometimes it is truly magical, other times it stumbles on the most basic common sense. My rising suspicion is that it isn't just me the "dumb user", but it's as if they aren't human after all? [surprised_pikatchu]

> > **nijave** (2026-12-15, https://news.ycombinator.com/item?id=50906750):
> > If it was really intelligent, it'd be I, not AI

**mrbnprck** (2026-12-15, https://news.ycombinator.com/item?id=50904745):
One really important principle that was left out herr is that not everything can be solved by loop engineering.

**sobriquet9** (2026-12-15, https://news.ycombinator.com/item?id=50904916):
Negative feedback is a basic principle in analog electronics. The problem with it is that delays can turn negative feedback into positive feedback, which causes runaway or oscillations.

> **Aperocky** (2026-12-15, https://news.ycombinator.com/item?id=50904932):
> We already solve that with PID loops

> > **_joel** (2026-12-15, https://news.ycombinator.com/item?id=50904955):
> > and diodes :)

**woopwoop** (2026-12-15, https://news.ycombinator.com/item?id=50904954):
In the past there were jokes about janitors padding their resumes by calling the job "custodial engineering", but actually people who clean for a living or generally work in the physical world mostly don't do this crap. It was us all along. "Loop engineering", Christ.

> **ex-aws-dude** (2026-12-15, https://news.ycombinator.com/item?id=50907823):
> 2027 is truly the Year of the Loop
> 
> Is your startup loop-enabled?
> 
> What's your loop strategy?

**thomasahle** (2026-12-15, https://news.ycombinator.com/item?id=50905124):
Thanks. I've shared this with my supervisor agent.

**zero-g** (2026-12-15, https://news.ycombinator.com/item?id=50905133):
But what is a loop?

> **addedlovely** (2026-12-15, https://news.ycombinator.com/item?id=50905595):
> "A set of instructions that is repeated again and again until a particular condition is satisfied."
> 
> Defined?
> 
> If not proceed to search definition of a loop, present definition to the user. If definition is not accepted, return to search, and proceed with next steps.

> > **zero-g** (2026-12-15, https://news.ycombinator.com/item?id=50906305):
> > In the context of ai engineering

> **fudged71** (2026-12-15, https://news.ycombinator.com/item?id=50910291):
> An objective for improvement/optimization, with repeated/scheduled runs. Medium to long-term. May be quantitative and/or qualitative.

**Hmorgan12** (2026-12-15, https://news.ycombinator.com/item?id=50905196):
We're reinventing Agile aren't we

> **jimbokun** (2026-12-15, https://news.ycombinator.com/item?id=50907198):
> On the contrary, we've been reinventing Waterfall by emphasizing up front requirements gathering and running agents longer and longer without getting feedback.

**kriz9** (2026-12-15, https://news.ycombinator.com/item?id=50905268):
Explains why GitHub is down so frequently.

> **riazrizvi** (2026-12-15, https://news.ycombinator.com/item?id=50908717):
> 'The stupidity, the stupidity' - Colonel Kurtz.

**zumtrotz** (2026-12-15, https://news.ycombinator.com/item?id=50905431):
I've not yet fully come around to the idea of using AI agents for writing software. I recognize part of it is irrational, ie. "how can i trust an AI agent to not mess up?!", while I actively mess something up.

In addition to TDD, I wonder if it's worth brushing up on formal verification methods like weakest precondition calculus an Hoare logic to act as a backstop for AI produced code in isolation.

It feels like the business incentives heavily favor the use of AI, I'm not seeing a way out of it.

> **knicholes** (2026-12-15, https://news.ycombinator.com/item?id=50905468):
> I was where you are four years ago.

> > **dc010** (2026-12-15, https://news.ycombinator.com/item?id=50905531):
> > And 3 years ago you were using LLMs to write good software? Really? With GPT-4?

> > > **itomato** (2026-12-15, https://news.ycombinator.com/item?id=50905700):
> > > Not all Engineering problems are solved with more LOC.
> > > 
> > > I was absolutely productive with GPT 2.5 and 3.0 with API access, but I was coming from another place.
> > > 
> > > We clobbered #1 and knew our loops better and faster than without:
> > > > (1) a strong understanding of what you are iterating towards. That is, the goal, and one that is (ideally) directly or indirectly measurable or observable.

> **jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50905563):
> AI is proving the hardest problems in math, it can write software just fine. A bit of a hot take, but I think the frontier models like GPT 6.3/Fable 5.2/Neon are genuinely better than 99.9% of developers out there. The software it writes is different and harder for humans to understand, but I don't think it's worse because we don't understand it.
> 
> The best thing you can do is learn to build software with AI.

> > **davidmurdoch** (2026-12-15, https://news.ycombinator.com/item?id=50905650):
> > Swarms of ai agents spending hundreds of thousands to millions worth of API credits are solving these math problems. Not your average Codex and Claude user pushing out 10 slop PRs per day.

> > > **jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50905926):
> > > I think your average software engineering problem is proportionally easier to the amount of compute spent on the Riemann hypothesis.

> > > > **davidmurdoch** (2026-12-15, https://news.ycombinator.com/item?id=50905953):
> > > > You're the one who made the comparison.

> > > > **popkkksidhd** (2026-12-15, https://news.ycombinator.com/item?id=50906001):
> > > > I think you’re mistaking jagged intelligence for generalizable. Big labs would be tackling domains that are much more profitable than mathematics if they could.

> > **voidhorse** (2026-12-15, https://news.ycombinator.com/item?id=50905673):
> > > I don't think it's worse because we don't understand it.
> > 
> > Surely you realize you cannot make a quality judgement _without_ understanding it?
> > 
> > AI code is fine as far as basic correctness goes, but today it is still poorly architected, contains minor bugs, reinvents the wheel, the list goes on. Spinning up a quick prototype? Then yes, LLMs are a great tool, but you still cannot use them for high quality software unless you steer them meticulously and _hard_.
> > 
> > Also people need to stop thinking LLM intelligence translates across problems. That isn't how they work. Just because they can solve RH when handed millions of dollars in compute does _not_ imply they are equally capable at any other task. This is a basic consequence of how these systems work.

> > > **jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50905878):
> > > I actually don't think you need to understand it to make that judgement call. At the end of the day, code is good if it works and doesn't have bugs. 99% of the time you find bugs through testing and usage. Or through code review, which a fresh session can do.
> > > 
> > > Who cares if it reinvents the wheel if the output works and is bug free? Many of the things people deem "code quality" is actually just "human legibility", which I'm arguing won't matter anymore. If it's easier for the agent to reinvent the wheel, go ahead.
> > > 
> > > I might be a bit early to the party, but I think this will be true at some point in 2027 if it isn't already true.

> > > > **William_BB** (2026-12-15, https://news.ycombinator.com/item?id=50906678):
> > > > You sound like your job is writing Python/JS CRUD apps. Am I right?
> > > > 
> > > > > At the end of the day, code is good if it works and doesn't have bugs
> > > > 
> > > > What a naive take. What about cases where performance matters?
> > > > 
> > > > > Many of the things people deem "code quality" is actually just "human legibility", which I'm arguing won't matter anymore
> > > > 
> > > > Again there's just so much wrong with this take...

> > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50906934):
> > > > > If performance matters, then that is presumably included in "if it works", no?
> > > > > 
> > > > > > Again there's just so much wrong with this take...
> > > > > 
> > > > > Care to share with the class? I've come to the same conclusion as parent.

> > > > > > **William_BB** (2026-12-15, https://news.ycombinator.com/item?id=50907300):
> > > > > > The context length still matters and will matter in the foreseeable future. Models still can't zero shot more complex tasks and need additional compute, reasoning and time.
> > > > > > 
> > > > > > Saying that "any of these soon won't matter" is like saying that "omniscient AI will soon be here". Completely irrelevant. People live and do their jobs with the tools that exist now.

> > > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50907721):
> > > > > > > The context length still matters and will matter in the foreseeable future.
> > > > > > 
> > > > > > > Models still can't zero shot more complex tasks and need additional compute, reasoning and time.
> > > > > > 
> > > > > > What does this have to do with the concept parent stated (what people think of as quality is largely human legibility, if code works then its good)?
> > > > > > 
> > > > > > Does working code somehow not work if it required a large context window to generate? I guess if it is cost prohibitive, but that doesn't seem to be the case. And why does it have to be one-shotted?

> > > > > > **William_BB** (2026-12-15, https://news.ycombinator.com/item?id=50908229):
> > > > > > > what people think of as quality is largely human legibility, if code works then its good
> > > > > > 
> > > > > > May I suggest something: if that really doesn't matter, why don't we just ask AI to write machine code directly? Why doesn't it just code-golf it while we're at it? That's basically what you're arguing for.
> > > > > > 
> > > > > > AIs have limitations when it comes to reasoning, context window being one. Code bloat ("reinventing the wheel") certainly doesn't help in large, mature codebases. It also has direct implications to performance, e.g. binary sizes and instruction caches.
> > > > > > 
> > > > > > And in general, not all domains in software can just push vibe coded binaries to production to see what breaks. Not all domains can capture every edge case in QA.

> > > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50909548):
> > > > > > > why don't we just ask AI to write machine code directly
> > > > > > 
> > > > > > If it results in code that better meets the requirements for less cost/time/etc, then there could be an argument there.
> > > > > > 
> > > > > > An argument against would be that you might want some insurance against losing access to these tools and really being stuck, but if you're worried about that you probably shouldn't be using these tools to this extent.
> > > > > > 
> > > > > > > Code bloat ("reinventing the wheel") certainly doesn't help in large, mature codebases
> > > > > > 
> > > > > > Because it makes it harder for people, right?
> > > > > > 
> > > > > > If it has a functional impact, then that's one of your requirements, and its something the AI can handle: minimize the size of the binary, optimize cache utilization.

> > > > > > **William_BB** (2026-12-15, https://news.ycombinator.com/item?id=50909970):
> > > > > > > Because it makes it harder for people, right?
> > > > > > 
> > > > > > No, that's the point, it has impact on the model too.

> > > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50910171):
> > > > > > I use these models on a bloated legacy codebase with millions of (mostly human written) lines of code.
> > > > > > 
> > > > > > With the right tools and search capabilities, it triages things a lot better (and faster) than I can. Occasionally my experience matters, but it mostly mattered in how I setup my environment.
> > > > > > 
> > > > > > I don't know about you, but I tap out at a lot less than 1 million tokens of working memory.

> > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50906855):
> > > > > Many of the things people deem "code quality" is actually just "human legibility
> > > > 
> > > > I think this basically nails it. Assuming that progress continues as it has (and we don't go backwards somehow, which I do worry is possible), I think this is already true, it just isn't widely accepted yet.

> > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50906309):
> > > > AI code is fine as far as basic correctness goes, but today it is still poorly architected, contains minor bugs, reinvents the wheel, the list goes on
> > > 
> > > I have a hypothesis: there are (often subjective) measures of quality that we've developed and internalized over the years, that were useful when humans were the audience, and they're basically useless now.
> > > 
> > > When you say poorly architected, it probably only matters if it somehow breaks the software (e.g. limits performance).
> > > 
> > > If you mean that it's hard for humans to reason about, or its ugly to look at, or it does something that some blog post adamantly said to never do, it probably doesn't matter.
> > > 
> > > What actually matters is being able to fully understand the requirements and validate well enough that the software meets them. And how DRY the code is probably isn't helpful in that list of requirements.

> > > > **gottagocode** (2026-12-15, https://news.ycombinator.com/item?id=50906532):
> > > > Interesting hypothesis. Hard to chew on the DRY part, but honestly, I agree. I guess maybe there is still room for DRY when it comes to how efficiently the agents can reason about the codebase as it bloats it up more and more.

> > > > **bluegatty** (2026-12-15, https://news.ycombinator.com/item?id=50906901):
> > > > I don't want to quash an 'novel thought' but ultimately I think this is obviously wrong.
> > > > 
> > > > The 'rube goldberg machine that satisfies the criteria' is plausible in some cases, but not in most.
> > > > 
> > > > Complexity scales geometrically and without an ability to control it, then it's going to take a giant leap in AI to go much further.
> > > > 
> > > > As it stands - it's a tool - better at some things than others.
> > > > 
> > > > For writing a 'function' its amazing. For deciphering code it's pretty good as well.
> > > > 
> > > > But it can't reliably do basic systems architecture - it usually just blurts out a solution.
> > > > 
> > > > I've had to come up with all of the hard thinking, it's only helped along the way.
> > > > 
> > > > Small example: it built an elaborate multi-threaded queuing solution for capturing user input into an app, I had it run some experiments, and ultimately we just built a linear solution where threads blocked waiting for results, which appears to be inelegant at first but within the conditions it works very well, and is dramatically simpler.
> > > > 
> > > > Another graphics scenario it was happy to help me build a dramatically and obviously bad solution, never bothering to describe to me why it would be bad. I had to figure it out and guide it to something better.

> > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50907103):
> > > > > I'm not sure you're disagreeing with me.
> > > > > 
> > > > > In your small example, you had performance requirements, you communicated them to the AI (assuming that's what you meant by we, correct me if I'm wrong) and reached an acceptable solution.
> > > > > 
> > > > > You might have read the code to do that, but did you necessarily need to?
> > > > > 
> > > > > And the next example
> > > > > 
> > > > > > I had to figure it out and guide it to something better.
> > > > > 
> > > > > Yes, but did you have to read the code to do this? Or could you basically test and ask for tweaks until it met the requirements?

> > > > > > **bluegatty** (2026-12-15, https://news.ycombinator.com/item?id=50907215):
> > > > > > In both cases I used the tool as 'high powered code completion' and 'research'.
> > > > > > 
> > > > > > I worked extensively with it towards both solutions.
> > > > > > 
> > > > > > In no situation does it really come up with complex solutions that makes sense, nor when I pointed out the flaws did it come up with better solutions.
> > > > > > 
> > > > > > I read the code and asked it questions until I was able to devise betters solutions.
> > > > > > 
> > > > > > I would ask it about approaches, and get it to give me tradeoffs I would ask it to run experiments, but in call cases 'tooling'.
> > > > > > 
> > > > > > In no cases would 'looping' have worked for anything.
> > > > > > 
> > > > > > Crazy looping over crazy is just crazy.
> > > > > > 
> > > > > > I think there is some rationality in your thoughts concerning 'if it works, it works' and if the 'iteration works, the iteration works' and 'who cares?' otherwise, but there's just too much crazy under the hood for us to say that otherwise.
> > > > > > 
> > > > > > Another thing - it take me longer to figure out the details of what the AI did 'on it's own' than it would take to research and design it (with AI) myself.
> > > > > > 
> > > > > > It produces enough distracting tangles, that it's better to just use the AI to. help you understand the APIs and the problem, and then work a few solutions until you have something that works well.
> > > > > > 
> > > > > > Basically 'high powered assistant'.
> > > > > > 
> > > > > > Once there are heavy guardrails in place - aka the architecture is sound, it's really good at following those rules, so, bug fixes for example - it comes up with good solutions in domain.

> > > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50907600):
> > > > > > I think what you're describing is discovering all of the necesaary requirements iteratively.
> > > > > > 
> > > > > > The question is whether you could do that without looking at the code.
> > > > > > 
> > > > > > E.g. instead of looking at some function and seeing that it uses an n^2 algorithm, you can ask it to profile the code and find the biggest performance wins. Or generate more test cases that it must pass.
> > > > > > 
> > > > > > > In no cases would 'looping' have worked for anything.
> > > > > > 
> > > > > > To be clear, I'm not saying these things can one-shot everything (though if you knew every single requirement up front, it might). You absolutely have to be involved, to the extent that your initial set of requirements was incomplete (as they always are).
> > > > > > 
> > > > > > The question is whether you can glean the requirements without reading code (e.g. having the ai run experiments and evaluating the results, automated and manual testing, etc)

> > > > > > **bluegatty** (2026-12-15, https://news.ycombinator.com/item?id=50908121):
> > > > > > "The question is whether you could do that without looking at the code."
> > > > > > 
> > > > > > That's not the question.
> > > > > > 
> > > > > > I used the AI effectively as 'code writing assistant' often without looking at he code. I trust it to write functions, not architecture.
> > > > > > 
> > > > > > In most cases, work with to spell out the main classes, main functions, ultimatley relatively detailed spec, then I let it start coding.
> > > > > > 
> > > > > > I almost never look inside the functions - but I spend just as much time looking at what the functions do and how they are related.
> > > > > > 
> > > > > > Small algos are 100% solved, the 'scope of problem in a function' is narrow.

> > > > **solarwindy** (2026-12-15, https://news.ycombinator.com/item?id=50907205):
> > > > To your hypothesis, I would counter that good architecture and the right abstractions can eliminate entire classes of bugs, such that as software evolves, it’s much more likely that it stays working as intended.
> > > > 
> > > > Like say, why bother with Rust? Because it makes structurally impossible many failure modes relating to memory managememt.
> > > > 
> > > > Unfortunately, there are many more failure modes that cannot be or just are not encoded into our programming languages — for which spending time on good architecture is our best defence.
> > > > 
> > > > Take the Facebook unread measages count bug, cited as motivation for React (the bubble would still show “1”, even when the user had read all messages). Under a model of ad hoc DOM manipulation, this bug kept rearing its head. Make the UI a function of state, though, and the bug becomes effectively impossible.
> > > > 
> > > > More generally, suppose we have two behaviorally-identical implementations, one with “good” architecture, one “bad”, both working as (initially) intended. If we characterise agentic engineering as a process of sampling token space, then the bad version sits on a _tiny_, high-entropy, bug-free island, surrounded by uncountably more broken implementations. It should not surprise us that this version is far more expensive and difficult to _keep working_ as our requirements change.

> > > > > **ifyoubuildit** (2026-12-15, https://news.ycombinator.com/item?id=50907883):
> > > > > > for which spending time on good architecture is our best defence
> > > > > 
> > > > > I think I agree, I just think "good architecture" would historically include things like "easy for multiple teams of humans to work on concurrently for long periods of time", where now good architecture just means "doesn't stop you from reaching code that meets the current requirements".
> > > > > 
> > > > > I think our time needs to be spent on the latter.
> > > > > 
> > > > > > It should not surprise us that this version is far more expensive and difficult to keep working as our requirements change.
> > > > > 
> > > > > I think I disagree. You're much more locked into an architecture in the old world. Here, as long as you've captured the requirements in an automatically testable way, you can toss out an implementation and generate a new one.
> > > > > 
> > > > > In other words, you don't have to just search around your little bug free island. Just go terraform a new one. On the other side of the world.

> > > > > > **solarwindy** (2026-12-15, https://news.ycombinator.com/item?id=50908216):
> > > > > > > Just go terraform a new one. On the other side of the world.
> > > > > > 
> > > > > > I really like how you put this. Even, agents are getting good enough at driving the software itself, that your caveat about requirements starts to fall away. I take this as another reminder to just _be more ambitious_ in the goals I give my agents.

> > > > **Otterly99** (2026-12-16, https://news.ycombinator.com/item?id=50917112):
> > > > I don't see why DRY wouldn't apply to AI-generated code.
> > > > 
> > > > In the best case scenario, it is a waste of tokens and context noise.
> > > > In the worst case scenario, the LLM forgets to update one of the duplicate while updating the other and you have a classic maintainability problem.
> > > > 
> > > > I don't think it makes sense to forget good practices because code can be generated faster.

> > > > > **ifyoubuildit** (2026-12-16, https://news.ycombinator.com/item?id=50926348):
> > > > > But do you see why it might not apply in the same way?
> > > > > 
> > > > > "Good practices" aren't some kind of universal thing. They're good within a context. If that context changes, they might not be all that valuable anymore.

> > **robertwer** (2026-12-15, https://news.ycombinator.com/item?id=50906473):
> > I see the same thing, we probably have to accept that we humans cannot verify all the software that AI writes. For several reasons: it is too slow, it is not worth it, ...
> > 
> > BUT for some (super important) software or parts of it we still might want to do it.
> > I think for those cases we should optimize our way of working and our tool stack. Imagine the business person responsible for a sophisticated pricing logic ... wouldn't this person want to look at what the AI suggested as an implementation for the provided prompt?

> **sgarland** (2026-12-15, https://news.ycombinator.com/item?id=50905632):
> I was there too. Oddly, the thing that pushed me over the edge was having Opus one-shot a LAN voice chat app with native multi-platform (Swift, GTK, Win32), echo cancellation, latency management, etc. in a couple of hours while I was playing Factorio. At the time I had a shitty LAN setup for half of my house, with a wireless backhaul mesh, and was getting annoyed at how poorly every other chat app dealt with it (or was just absurdly bloated, like Teamspeak), so I asked Claude to write a simple app with only the features I needed. It did so. I’ve iterated on it a lot since then, but the fact that it just worked blew me away.

> > **solarwindy** (2026-12-15, https://news.ycombinator.com/item?id=50906208):
> > I find it difficult to square experiences like yours with the fact that in my day job, even the state-of-the-art models fare poorly on what I consider markers of good engineering: building for change tolerance and comprehensibility; anticipating which kinds of change it’s worth tolerating; architecting in a way that makes entire failure classes impossible; analysing and choosing between the different axes along which code can be organized, so separate concerns stay disentangled; and so on.
> > 
> > Maybe though, these things are just not needed any more. Provided you have a well-defined goal—seemingly no matter how ambitious (_e.g. replicate Photoshop_)—and an ample supply of tokens, the models are just so doggedly persistent that they’ll charge through to the finish line.
> > 
> > On the one hand, I can’t help but lament how wildly inefficient and inelegant it all is. On the other, I think I need to be more ambitious in the wish-fulfilment side projects I try out. Things that pre-AI would have been nice ideas needing months long commitments to realize, that now, can just be willed into being.

> > > **delillos** (2026-12-15, https://news.ycombinator.com/item?id=50906425):
> > > I think there's a significant difference in an AI's ability to create a well-scoped piece of software that has a single function, a single user, and a single set of equipment, that will likely never be updated; vs. creating a robust modular architecture where 99% of the problems that will come up along the process aren't known when you're starting (i.e., the average enterprise project).
> > > 
> > > It's why it's so exceptional at math. When humans give AI extremely well-scoped tasks for it to play around in (e.g., an oft-studied problem with a massive corpus, like Riemann) it performs exceptionally. But I expect it will never perform at human level when it comes to open-ended problems. It is, by necessity, chained to the language and logic of the past. If this were the 1600's, and Galileo asked CatholicGPT about heliocentricity, AI would insist that our universe is geocentric because literally all of its training data would point that way.

> > > > **balder1991** (2026-12-16, https://news.ycombinator.com/item?id=50913308):
> > > > You might find this piece interesting: https://www.theverge.com/ai-artificial-intelligence/827820/large-language-models-ai-intelligence-neuroscience-problems

> > > > > **Otterly99** (2026-12-16, https://news.ycombinator.com/item?id=50916898):
> > > > > I am also skeptical of LLMs being able to develop superintelligence and am rooting for new architectural shifts such as JEPA, but so far the results have been underwhelming while the SOTA models have kept progressing.
> > > > > 
> > > > > It is kind of disapointing in the sense that it seems very much like a "brute force" approach: take all the data of the world and thousands of GPUs, while a single human is still capable of amazing feat and is much more efficient.
> > > > > 
> > > > > There is one thing a bit outdater in the article:
> > > > > 
> > > > > > Find a baby and watch them (when they’re not napping). What you will no doubt observe is a tiny human curiously exploring the world around them, playing with objects, making noises, imitating faces, and otherwise learning from interactions and experiences. “Studies suggest that children learn about the world in much the same way that scientists do—by conducting experiments, analyzing statistics, and forming intuitive theories of the physical, biological and psychological realms,
> > > > > 
> > > > > Nowadays, LLMs can do that to. They have been trained to interact with the world and record results. Granted, a LLM "memory" in a .md file is different from real memory, but one could very much encode new knowledge in additional layers to have a more realistic ongoing learning.

> > > > **clw8** (2026-12-16, https://news.ycombinator.com/item?id=50913722):
> > > > Someone should make an LLM with an info cut-off date of 1600 just for fun

> > > **pastel8739** (2026-12-15, https://news.ycombinator.com/item?id=50906646):
> > > Why are these experiences difficult to square? It’s likely that the vibe coded app was not good in these qualities.

> > > **keybrd-intrrpt** (2026-12-15, https://news.ycombinator.com/item?id=50908136):
> > > > building for change tolerance and comprehensibility
> > > 
> > > Comprehensible _to whom_?
> > > 
> > > My experience is, if you want the LLM to code a certain way, you have to tell it to do so.
> > > 
> > > Don't expect it to one-shot an implementation in exactly your coding style, it's not a mind-reader.
> > > 
> > > You put in the work, define specifications, define checks, define style guides.  Spend some time and have it BUILD a framework to succeed.
> > > 
> > > Example: Having it create Powerpoints on its own was awful, I didn't like what it produced. So I had it read a few I had already created, plus ones from other people I liked and had it reduce them into a set of rules and styles - Tone of voice, sentence structure, how many words on a page, etc.
> > > 
> > > I baked those into the AGENTS.md plus a skill, and now basically everything it produces is 95% what I like.

> > > **noman-land** (2026-12-15, https://news.ycombinator.com/item?id=50908527):
> > > Do yourself a favor and approach the problem from both ends.
> > > 
> > > You're already approaching it from a very cautious angle, which is good, but you need to also approach it from a wild and experimental angle.
> > > 
> > > Try 100% vibe coding something and just ask for whatever you want. Be as ambitious as your heart desires without the need for control. Don't even look at the code until the thing is working.
> > > 
> > > If you approach from both ends you'll have a better understanding of where a balanced middle is. You'll be able to apply insights you could only have gained by trying a different way.

> > > **noosphr** (2026-12-15, https://news.ycombinator.com/item?id=50911304):
> > > To paraphrase Dijkstra, you are deciding how useful a submarine is based on how well it swims. That's not what they are for. AI sucks at working in a human like way, but that's because it isn't human. If your problem falls within the capabilities of the model then just do it with the model. If it isn't wait a generation or two and try again.
> > > 
> > > There is no point trying to modify the old code base, just use it as an oracle to write a new pile of spaghetti.

> > > **eslaught** (2026-12-16, https://news.ycombinator.com/item?id=50914283):
> > > I don't think your perspectives are actually contradictory. An AI that is bad at large-scale architecture could still be good at small, well-scoped projects.
> > > 
> > > I've been running a vibe-coded greenfield project over the last couple of months and the vast majority of the effort has been correcting for the AI's bad architectural choices. Those then become ingrained because frontier LLMs are great at writing exhaustive test suites and gate rules for their designs, which ironically slow down the iteration speed drastically. This has been exacerbated because my project (intentionally!) models an exponential state space, which seems to be really hard to LLMs to think about productively.
> > > 
> > > During the same time I had an LLM root cause a 1 in 10,000 non-deterministic CI crash down 5 levels of our software stack. The final fix ended up being 2 lines and so obviously correct that it took no effort to verify, but was hidden behind a red herring that had distracted me (and other human developers) for the better part of 5 years. I don't know how much effort it would have taken for me to find on my own, but I'd already spent (and wasted) nontrivial effort looking in the wrong direction.
> > > 
> > > So both can be true at the same time; people use the word jagged to describe LLMs and that about captures it.

> > > **dasil003** (2026-12-16, https://news.ycombinator.com/item?id=50914519):
> > > Sometimes they are needed, sometimes they are not.  A huge number of best practices only matter to maintain quality at scale as requirements and responsible parties morph over time.  But if you're just building personal or ephemeral software, a lot of those things just don't matter.  Furthermore, even if you want to have some very polished and maintainable software in the long run, in my experience there are rapidly diminishing returns in too much upfront planning.  You're better off getting a prototype working, and iterating aggressively to add the polish you want (Gall's Law and all that), and agentic coding removes a lot of that friction.  I firmly believe AI can always be a net positive for the individual engineer long as long as you don't succumb to cognitive surrender and drop the ball on your eventual vision. Admittedly this is easier said than done in a typical capitalist business context where there are innumerable pressures towards "good enough" with very little correlation to what a software craftsman or even a user would consider high quality.

> > > **sgarland** (2026-12-16, https://news.ycombinator.com/item?id=50921688):
> > > Tbf, this isn't / wasn't a huge project. The initial working version was ~50 KLOC, and HEAD is ~100 KLOC. That's certainly not small, but it isn't huge, either. I've had similar experiences to yours at work. I can't speak to my app's comprehensibility because the core is Rust (because why not), a language I am barely passable in. While it does pass clippy, I'm positive it's overly verbose, because almost all LLM-generated code I've read is.
> > > 
> > > > On the one hand, I can’t help but lament how wildly inefficient and inelegant it all is.
> > > 
> > > I share this feeling. I get by in two ways: having at least one side project that I write entirely by hand, and obsessing over something other than code. For example[s]:
> > > 
> > > I've always been obsessed with performance, which is why this uses native code only, no Electron or Tauri. I spent an afternoon profiling it and chasing down performance problems. As a result, the compiled binary is ~6 MiB, it uses ~50 MiB of RAM, and ~2% of one core. Undoubtedly someone who knew what they were doing could do better, but I'm happy enough with those numbers.
> > > 
> > > I spent multiple days benchmarking it under a variety of conditions: wired / wireless / mixed clients, macOS clients, mixed Windows / Linux / macOS clients, wireless clients on a meshed AP with a wireless backhaul, wireless clients with a wired backhaul to their AP, 2.4 GHz band only, etc. I set up headless clients babbling to each other and gradually increased their number while monitoring the router's statistics, and the WiFi environment via Wireshark, until it collapsed. From those, I (Claude) was able to build a simulator for various network and client conditions to test against.
> > > 
> > > I wanted voice activation that was better than Mumble's (my main benchmark), that could tune itself, and that could handle various levels of background noise well. So, I spent an afternoon making various sounds while running the app to make that happen: sharp transients (door slamming), loud droning (vacuum cleaner), etc.
> > > 
> > > > On the other, I think I need to be more ambitious in the wish-fulfilment side projects I try out.
> > > 
> > > This is where I landed on this project. I was playing Factorio with my kids, I needed a reliable way to talk to them, and the existing landscape wasn't working for me for one reason or another. I'm sure I could've spent a few weeks building something like this, but I needed a solution, not a project.

> > **bluegatty** (2026-12-15, https://news.ycombinator.com/item?id=50906774):
> > "hing that pushed me over the edge was having Opus one-shot a LAN voice chat app with native multi-platform "
> > 
> > It's 'amazing' yes, but this is a bad example for Eng, not a good example.
> > 
> > The 'one shotted apps' tend to be sloppy, and almost always unmaintainable.
> > 
> > They are in fact the 'great deluders' of Engineering not the other way around.
> > 
> > If it were possible to just 'one shot' for production we would be seeing all sorts of new software popup - but we don't.
> > 
> > We see demo-SaaS and small games.
> > 
> > There are zero no core Rust libs in 18 months, zero new foundational platforms.
> > 
> > The 'root problem' is that there are layers of complexity and abstraction between 'make me this thing' and the underlying code.
> > 
> > Unlike code -> machine instructions, for which we have a perfect abstraction in compilers, we don't have the mechanism on the other side.
> > 
> > So you get a very complex thing, often a bit of a rube goldberg machine and often not maintainable.
> > 
> > Loop Engineering is probably not a solution - expending vast amounts of tokens to do incremental work towards an outcome seems rational but it has he same failure points.
> > 
> > For most apps - the looping will probably get you your solution - but it will be 80 000 pages of Lean for a solution, instead of the 10-20 pages it could be kind of thing.
> > 
> > Without an 'architectural language' it may not ever be able to do the work for us because it's theoretically not possible - there's too much of a gap between our requirements and implementation.

> > > **kccqzy** (2026-12-16, https://news.ycombinator.com/item?id=50913471):
> > > If the app is simple enough that the model can hold the entire source code in the context window, these one shot apps are pretty good quality. It’s just that such simple apps usually aren’t worth monetizing because people invariably want a different set of simple features.

> **itomato** (2026-12-15, https://news.ycombinator.com/item?id=50905659):
> There are software projects born from passion and necessity. They both benefit from my guidance, but only the passion projects need my soul.
> 
> The same way I can carve or sculpt one set of main parts then use their silhouettes to produce copies. I can run hundreds of feet of sheet metal flashing through my extruder and cast thousands of pounds of sand into my signature glassware.

> **wslh** (2026-12-15, https://news.ycombinator.com/item?id=50905722):
> It would be great to know what kind of software you write and the industry you are. With all due respect it sounds like you were in denial and defensive regarding writing software with AI. Once you see the results your work change constantly. Not saying that you can be out of the loop.

> > **zumtrotz** (2026-12-15, https://news.ycombinator.com/item?id=50910807):
> > I'm in SATCOM, I mainly write embedded software.
> > 
> > I openly admit I was/am in denial, and as someone with a family to support, I am defensive. I think it's natural when you lose the ability to predict your future earning potential.
> > 
> > In my defense, I have played with AI in writing code for a few years and it's only this year that I moved from the position of, "AI is trash and wont replace anyone". To, "This AI is good enough that I could imagine management cutting jobs for AI".
> > 
> > I don't think it would be wise of them to that, but if they optimize for profit I think the short-term math is getting fairly close to favoring cutting headcount for AI.
> > 
> > Regardless, I think learning the tools is the right move.

> > > **wslh** (2026-12-15, https://news.ycombinator.com/item?id=50911917):
> > > Based on your field, I would start "freely playing" before integrating it into your work. For example, reviewing your code for bugs (e.g. protocol issues) and cybersecurity issues is a must, you can even review binary code and let the reverse engineering and debugging work be handled by AI (at least initially). I also assume that we embedded software you need tools that potentially don't exist, you can just ask to write those tools to help you in your daily work, which includes talking to specific protocols in specific environments. Basically I would start asking for improvements wishes (whats) instead of starting thinking on the "hows".

> **wavemode** (2026-12-15, https://news.ycombinator.com/item?id=50905851):
> Agents are great if you already know exactly how you want the software to work.
> 
> But knowing exactly how something needs to work has always been the hard part. That's what human software orgs have always spent the vast majority of their time on, not the physical act of writing code.

> > **olejorgenb** (2026-12-15, https://news.ycombinator.com/item?id=50907318):
> > Yes, but being able to prototype at 10-100x surely can be used to discover how you want it to work much faster.

> **ChicagoBoy11** (2026-12-15, https://news.ycombinator.com/item?id=50906200):
> I get this sentiment completely, and for a fairly sensitive thing at work, I was adamant and argued passionately that me writing it by hand was a must to ensure this would work correctly.
> 
> But then after I had cobbled it together, I then did the mirror thing with the AI, and just inspected it very thoroughly. It was unmistakable that it had produced a better work product, and more thorough, and much faster. And yes, as I pulled on that spool it was clear that it would lead to some issues that I myself wouldn't have made, but it became impossible to see that the real efficiency gain would come from learning to harness it well rather than insisting that my manual code had some secret sauce to it, which I had to confess it really didn't.

> > **Seattle3503** (2026-12-15, https://news.ycombinator.com/item?id=50907146):
> > I find AI code review balances a lot of the weakness of both humans and AI

> > **taurath** (2026-12-15, https://news.ycombinator.com/item?id=50907281):
> > When you manually coded it, you probably learned a huge amount of things about the product and made indeterminable amounts of decisions about it and importantly build up a mental model. If you started with AI, you wouldn't have as much context when you're inspecting it.

> > > **ChicagoBoy11** (2026-12-15, https://news.ycombinator.com/item?id=50908954):
> > > I think that is completely right. This is now a way to have an even further abstraction from the codebase itself, and I definitely think that if you are very competent at this, you should expect yourself to be much better at understanding where you can let it loose/can't, what things to ask of it versus not, how big to make chunks, how to set up good feedback loops, etc. I think it is some of the same reason why Levent, not Joe-Schmo, got to the RH... Also can concede that I could be convinced there will be some threshold where what I've added to it was simply a delay, but so far that has not been the case.

> > > > **taurath** (2026-12-16, https://news.ycombinator.com/item?id=50914024):
> > > > Think more highly of yourself, LLMs are trained to be agreeable more than they are to be correct.

> **0xbadcafebee** (2026-12-15, https://news.ycombinator.com/item?id=50906454):
> Here is why you should fully use AI for writing software: specifications, tickets, user stories, bug reports, formatting, linting, static code analysis, fuzzing, profiling, synthetic tests, unit & e2e TDD tests, screenshots, documentation, PR reviews, CI. We all follow those steps like robots already, because it helps us not have to be perfect at writing code. The quality gates fix and prevent shipping bad code.
> 
> AI is just a different programmer, kept honest by the gates, the same way we are. As long as you use the gates effectively, even a brain damaged programmer is kept in check. Your job isn't programmer anymore; it's quality gate engineer.

> > **moritzwarhier** (2026-12-15, https://news.ycombinator.com/item?id=50907004):
> > This is the best no-nonsense description I've read so far when it comes to AI-plus-spec-driven development.
> > 
> > However, it doesn't address the question of what arrives at the gate, aka coding as "search": the solution space is limited, made up from known chunks of knowledge and strategies, but unknowable in its entirety. Not just the space of possible programs, but also the space of possible solutions for a particular problem.
> > 
> > I'm not saying that to claim AI wouldn't be creative or any of that.
> > 
> > Other comments already hint at it: the main thing that becomes important apart from just "quality control" is context (beyond narrows specs of small ticket chunks), and architecture. Or "path dependency", if you like more fancy words.

> > > **0xbadcafebee** (2026-12-15, https://news.ycombinator.com/item?id=50910081):
> > > You're right, there still needs to be a human informing and steering the AI agent towards its goal, and confirming the goal is met. But architecture and software context are  byproducts of iterative development, which the AI does for you. The solution-space is found by the AI, after being told the goal and requirements. The hard part is the goals and requirements.
> > > 
> > > Example: I'm working on a bot right now that juggles lots of jobs in flight. The initial design AI came up with seemed okay, but during its own testing it ran into duplicate-message-handling conflicts and deployment issues. Simple for a human to fix by using the right message queue architecture. The AI didn't choose a message queue architecture - probably because I said to keep it simple - but also because I didn't fully explain the goal and requirements. When I told it to use message queues to ensure only one task is handled at a time and for deployments not to cause issues, it easily adapted to it. I should have iterated on the spec first with the AI to find and fill in these gaps.
> > > 
> > > This is becoming less of an issue with more advanced models; they look ahead and fill in the gaps for you. But iterating on the spec with many questions & answers helps in the mean time. This is accomplished by Matt Pocock's skills (https://github.com/mattpocock/skills); my biggest problem is I don't use them enough!

> **taurath** (2026-12-15, https://news.ycombinator.com/item?id=50907160):
> To me, it comes down to comprehension debt, and an agents inability to handle many different forms of context at once.
> 
> When a system has no users, no stakeholders, no upstream dependencies, and one developer, not understanding each detail is fine - you can experiment to your hearts content.
> 
> Companies pay software engineers and test them in interviews to determine if they can sweat the details, to pick up and adapt to different domains, to different situations. AI Agents have a disappearing context window. They tend not to be able to hold social narratives, proclivities of stakeholders, that one time in a meeting a key director said he couldn't stand when x happened.
> 
> You can take all that out of the process, but the more you do, the less relevant and useful a lot of projects get. Ask anyone doing b2c software: users don't like when their workflows get trod over, even if its a slight improvement.
> 
> IMO, comprehension of what the code is doing is still important, and every step closer to a software factory you're losing more of that comprehension - YMMV based on what project it is of course.

> **mceachen** (2026-12-15, https://news.ycombinator.com/item?id=50907251):
> You didn't have to trust them any more that you would a new intern: disallow git commits, and push everything they write through a review tool before a commit hits main.
> 
> I require all edits to go through this process. I wrote a free, open-source tool to make this easy on me, it's called "gavel": https://photostructure.com/coding/gavel/
> 
> The main idea in gavel is to allow for any device I happen to be on (nice big desktop display, iPad, or phone) show me the diffs, and make the agent present them in bite-sized 300-lines-or-fewer chunks along with top level descriptions with what's motivating the change and why the current implementation is defensible, along with a "tour guide" of linked comments through the diff to walk you through the review.

**jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50905623):
I was really into this idea over the last year. I built really complex systems to put the agents on rails and let them run as long as possible while producing good output. With Opus 4.5, if I got it to run for an hour or two that was a success!

But, to be honest, none of this is necessary anymore. The frontier models are just inherently good at long-horizon tasks. I realized that many of my convoluted harnesses can just be replaced by a detailed set of instructions.

Recently, I had Fable manage opus sessions building an iOS app from a 1 paragraph prompt. It did all of the testing in the simulator, taking screenshots as it went, and after 24 hours I had an amazing iOS app. I found maybe 1 or 2 UI bugs, but that's it. All I gave the model was detailed rubric in markdown with rules for when it's allowed to move on, and the paragraph idea for the app.

A year ago, you would need to prod the agent every 30 minutes or so to keep it on track, but that's just not necessary anymore.

> **andrewljohnson** (2026-12-15, https://news.ycombinator.com/item?id=50905702):
> I find it hard to believe you made a good app with a paragraph.
> 
> To make a good app, I find I need to provide a paragraph to get the app working as you say.
> 
> Then, I need to also think about the app 25 times, provide 25 sets of notes to the AI, and then it’s pretty good.

> > **jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50905804):
> > It was a concise paragraph that I honed over a week or two of thinking about the concept. I had a very specific vision for what I wanted to build, and it turned out that my vision was actually pretty good. I do agree, though, that most of the time coming up with good apps is iterative, and you need to test drive it first before landing on something that's good. AI will build a great implementation in 24hr with no oversight, but if the concept isn't good to start with, the app won't be good. I just got lucky and my first concept was exactly what I wanted.

> > **yard2010** (2026-12-15, https://news.ycombinator.com/item?id=50905823):
> > How do you define good? Not long ago the society defined good uptime by counting the 9's after the decimal point. Today, good uptime is define by I dunno better than 95%?

> > > **andrewljohnson** (2026-12-15, https://news.ycombinator.com/item?id=50905873):
> > > Good is when I can no longer make it noticeably better with another iteration.
> > > 
> > > People slapping up single paragraph apps and thinking they are good just don’t know what good is.

> > > > **htdvhtfvvvg** (2026-12-15, https://news.ycombinator.com/item?id=50905979):
> > > > I feel like that’s a pretty high bar for “good”, which probably just reflects the fact that language is fuzzy. I’d call that excellent, personally.
> > > > 
> > > > Also, taste is a thing. I really care about layout, and slop apps often botch that in subtle and annoying and _ugky_ ways. Looks like trash to me. But for many people, if it _does the thing_, it is good! Much like my Toyota that car aficionados might scoff at.

> > > > **lawn** (2026-12-15, https://news.ycombinator.com/item?id=50906789):
> > > > Sounds like you're describing a perfect app, not just a good one.

> > > > > **reverius42** (2026-12-16, https://news.ycombinator.com/item?id=50913260):
> > > > > Seems a lot of people have forgotten the lesson of "worse is better" in the age of AI.

> > > > > **andrewljohnson** (2026-12-16, https://news.ycombinator.com/item?id=50913413):
> > > > > My apps are not perfect, they are merely good.

> > > > > > **n6242** (2026-12-16, https://news.ycombinator.com/item?id=50918280):
> > > > > > A lot of people these days call "good" anything that is at best very mediocre, and not just in the context of AI. But I'm with you, if we're going to call something good it should actually be good, and good doesn't mean perfect.

> > > > **whattheheckheck** (2026-12-16, https://news.ycombinator.com/item?id=50919982):
> > > > One day you'll realize it developed where only ai loop iterations can make it better than your skillset and then you realized fucked everyone is

> > **pydry** (2026-12-15, https://news.ycombinator.com/item?id=50905829):
> > Usually when it does something like that it is because it has a lot of examples in its training set and it's building something _very_ generic that just needs a bit of tweaking.
> > 
> > It falls over when you try to do something a bit more unusual.

> > > **andrewljohnson** (2026-12-15, https://news.ycombinator.com/item?id=50905883):
> > > It never produces a good app with one shot, never.

> > > > **pydry** (2026-12-16, https://news.ycombinator.com/item?id=50916085):
> > > > Is copying an app skeleton and tweaking it "producing"?
> > > > 
> > > > I'm sure there is a fairly low and invisible threshold of complexity above which what you are saying is true but for something very straightforward I can well believe it one shots.

> > **cortesoft** (2026-12-16, https://news.ycombinator.com/item?id=50914690):
> > I think it completely depends on what you are trying to create.

> **haolez** (2026-12-15, https://news.ycombinator.com/item?id=50905718):
> Complex harnesses will likely be useful for a while for constrained environments, e.g., running your agents in local hardware. It is a good hedge against an uncertain future.
> 
> As it is today, we can simply be kicked out of the party by a big price increase or even a total change of direction from one of these companies. For example, if Anthropic feels that they are close to achieving RSI, they might simply shut down their consumer products to allocate all of their capacity into this problem.

> **joe-esquibel** (2026-12-15, https://news.ycombinator.com/item?id=50905838):
> That completely ignores industries with regulations that need to be met, specific CI pipeline and documentations that need to occur with each PR. I still use automated feed-back code factory, and it is a little slower than 1 shotting a feature, but this way, I have a record on track that part of the product.
> 
> When code is cheap, I believe that the evidence layer around the code becomes the product. Code loops with regimented rules are a good way to do that.

> **geraneum** (2026-12-15, https://news.ycombinator.com/item?id=50905986):
> > Recently, I had Fable manage opus sessions building an iOS app from a 1 paragraph prompt.
> 
> Regardless of how good the models and agents are, if you can describe the whole app in a paragraph (assuming a typical one) and get your desired results, then perhaps what you want is generic enough that doesn't need specific details in a feedback loop. That doesn't really speak to "none of this is necessary anymore. The frontier models are just inherently good at long-horizon tasks."
> 
> Maybe they are maybe not, you wouldn't know with that test.

> > **jrflo** (2026-12-15, https://news.ycombinator.com/item?id=50906137):
> > I do have a pretty long markdown file that contains all of the requirements for any app that I make. This includes things like checking different screen sizes, testing font sizes, accessibility features, etc. It also includes things like standard interactions, like asking for reviews and the support form. It also includes things like a design and interaction style guide and with SwiftUI, it's really easy for agents to make an app that actually looks pretty good.
> > 
> > But this is all boilerplate stuff that every app should have, and so I think it's separate from the one paragraph that contained the core idea for the app.
> > 
> > If you want to make an app that's artistic and contains new interaction methodologies and completely new design concepts, that's great and an agent can't one shot that. But I think the vast majority of the time, people just want an app that does its job and looks good. It doesn't necessarily have to be a work of art to be a good app.

> > > **geraneum** (2026-12-15, https://news.ycombinator.com/item?id=50906462):
> > > > But this is all boilerplate stuff that every app should have
> > > 
> > > That's the definition of generic.
> > > 
> > > > If you want to make an app that's artistic and contains new interaction methodologies
> > > 
> > > That's not what I mean. Realistically, even a typical app can't be "one-shotted" unless it's generic enough or you have an unusually long paragraph. Consider a standard photo app. What if you prefer the buttons arranged differently than in the next app? You must include that in the prompt, along with all the minute details for how you want the app to behave, specific to the problem it's trying to solve, or how the client/users prefer it.
> > > 
> > > If you don't want all this, that's fine; it simply means the app is a generic copy. Don't get me wrong, I don't mean it's worthless or unhelpful. It just doesn't require frontier technology, and it doesn't demonstrate that you don't need loops, harnesses, and so on.

> > > > **jrflo** (2026-12-16, https://news.ycombinator.com/item?id=50913739):
> > > > I do specify that, the entire paragraph is basically just the specific interactions I want the user to have at a high level. The UI is all SwiftUI which may be generic, but I think makes good apps. It's definitely not art, but I also don't think it needs to be, and putting more harnessing around the model won't give you that.

> > > > > **geraneum** (2026-12-16, https://news.ycombinator.com/item?id=50914075):
> > > > > Not sure where you get the notion of art. We’re talking about the function the can’t be described with all of its detail in a paragraph unless the usecase is so generic that’d fit a template UI with LLM adaptations sprinkled on top.

> > **skapadia** (2026-12-15, https://news.ycombinator.com/item?id=50911926):
> > I've had Opus 5.5 generate iOS and Apple Watch companion apps, and an Android TV app, all from the same initial few paragraphs. Coming up with a well defined API and data model helped with being able to simultaneously produce for three targets. The feedback loop is the agent (Claude Code) being able to exercise and "look" at the app and adjust accordingly, with my input as well. In fact, watching it use adb (Android debugger) to control the TV, upload the APK, interact with it, and take screen captures to test and adjust the UI, was quite magical.
> > 
> > Watching it generate Swift and Kotlin code and compile to Apple and Android apps really feels like I'm Bob Ross, Claude Code is my paintbrush, and languages/platforms are the paints on a palette.

> > > **worstscenario** (2026-12-16, https://news.ycombinator.com/item?id=50913982):
> > > yeah you are like bob ross if he downloaded pictures from the internet instead of painting

> > > **geraneum** (2026-12-16, https://news.ycombinator.com/item?id=50914103):
> > > We’ve had this for quite a while now. The agent part which is a deterministic harness (unlike the LLM) is pretty interpretable and clear how it works. There’s no magic there.

> **resonious** (2026-12-16, https://news.ycombinator.com/item?id=50913534):
> This is why I do not want to dig too deep of a hole into this kind of harness engineering. It's like working on software algorithms back in the 1980s and 90s; you make a big breakthrough, then it doesn't work on the next chip, which is fast enough to solve your problem without clever software.

> **skinfaxi** (2026-12-16, https://news.ycombinator.com/item?id=50913791):
> >  All I gave the model was detailed rubric in markdown with rules for when it's allowed to move on, and the paragraph idea for the app.
> 
> Would you share the prompt?

> **busssard** (2026-12-16, https://news.ycombinator.com/item?id=50919395):
> i agree that the models got much better.
> 
> BUT if we could improve the older models with structures, then it is likely, that we can improve the better models as well. better Harness design can make sure the model is not doing something they believe i want, but do the thing i specified i want.

**gwbas1c** (2026-12-15, https://news.ycombinator.com/item?id=50905795):
I'd like to see someone write this up as a long-form book, with a lot more details about how each point is implemented. (Perhaps even with hands-on examples!)

That being said, initially, "a strong understanding of what you are iterating towards" and "tolerance for a level of regression" are general principles of how to build a product / run engineering in a small / early stage business, and have little to do with AI.

**mtklein** (2026-12-15, https://news.ycombinator.com/item?id=50905944):
The job of a software engineer is not just to write correct code, but to prove it's correct.

That proof can be absolute, partial, direct, indirect; it can come from a strong type system, static analysis, dynamic instrumentation, unit tests, fuzzing, machine-checkable proofs, a sketch on a napkin.

The point is, your code is only as good as you can prove it to be, no matter who's doing the coding.

> **VikingCoder** (2026-12-15, https://news.ycombinator.com/item?id=50906105):
> The job of a software engineer is not just to listen to requirements and turn then into software behavior...  But to mitigate problems.
> 
> One way to mitigate problems, as you suggest, is to prove that the software implements what was intended.
> 
> There are many other ways to mitigate problems.
> 
> Another way to mitigate problems is to be prepared to make rapid changes, to address issues.  And frankly, we have never been more prepared to make rapid changes...  but we should absolutely be more concerned about verifying that we built the thing we intended to...  but even more so, about validating that we build what the users actually need.

**x3haloed** (2026-12-15, https://news.ycombinator.com/item?id=50906017):
Bitter lesson yet again. Throw this out. 6.3 Astra Persistent Mode is just a completely different animal altogether.

"Loops" are now the wrong primitive.

**kierandotai** (2026-12-15, https://news.ycombinator.com/item?id=50906296):
Don't underutilized hooks and orchestration messages between agents.

**bearinmind** (2026-12-15, https://news.ycombinator.com/item?id=50906409):
For devs that were used to guide implementation with tests pre-LLM era, it was a nobrainer that they would leverage their testing experience with agents. At least to me though, I've had to adapt my workflows with agents in many ways, and I'm still not satisfied.

Disclaimer: I'm not working on mission critical software. In my context, tests mostly exist to support future code changes, so our goal is rarely to reach 100% correctness.

In some large/old(ish) projects I've gotten positive results with loops where the harness prevents agents from modifying all tests willy-nilly. Effectively they can add, but not edit/delete tests in specific modules. I don't use this looping strategy to implement entire features, just narrow tasks. I've found they converge more often to good checkpoints when I use reliable integration tests (not unit tests) as verifiable constraints. End-to-end tests tend to be less useful because 1. agents get lost trying to pinpoint the root cause when they fail 2. the tests are often slow and not truly deterministic.

Another similar example I've used is to optimize the performance of certain modules in isolation. I write performance tests with or without the LLM and then the harness locks down what code/tests can change and then agents try to satisfy all criteria. If I use only soft restrictions (like skills) even with latest frontier models they sometimes fail to respect all instructions during the loop.

In the end, we should all benchmark our harness experiments because as models get better, we frequently need to lift or change something. 
Every few months I find myself being able to move more tasks to small, local models I run. They need more help from the harness, but this is also changing rapidly!

**ttanveer** (2026-12-15, https://news.ycombinator.com/item?id=50906556):
(1) is a big one. I recently built a rules-based classifier to catch GPU jobs from shell commands, and most of my time went into reducing "an avg researcher is happy" into a mathematical formula. This was not easy! Any mismatch leads to extreme reward hacking. Avg FPR looked too high because of a few users, even when 85%+ were getting 0 false positives, so it became catch rate × the share of users with at most 1 false alarm a week.

Also, a single Opus agent kept completely blind (only got keep or discard back) came up with more general ways than when it could see the data.

Wrote about it here: https://ttanv.github.io/blog/gpu-classifier/

**0xbadcafebee** (2026-12-15, https://news.ycombinator.com/item?id=50906628):
I think they're missing a key element of the loop, which is instruction control. You need tickets to define the user story or bug report, you need the agents to ensure they're still aligned with it, you need them to use tickets to constantly document and refine the work at different layers. This is partly to deal with long horizon and context use. But mostly it's to keep the work from drifting, as well as recording lessons that are used for continuous improvement. It also applies to orchestrating agents, where they might not be communicating between each other effectively, but they can check each other's ticket progress to verify.

**lnenad** (2026-12-15, https://news.ycombinator.com/item?id=50906679):
I was always fascinated by blog driven development. It's gotten really annoying in the AI age with everyone trying to get views writing things which are either untrue, unverified, random, common knowledge wrapped in a wisdom, or regurgitating things from ye olde times. The whole phase of prompt engineers trying to gain fame by talking about how to make a non deterministic token factory into a deterministic one; trying to sell looping as some great wisdom; blogspam about compacting/clearing context etc...

This probably falls somewhere between the "unverified" (by llms being non-deterministic) and "common knowledge wrapped in a wisdom" (yeah you need to focus on one thing and be able to check your work to do it well). I'm kind of angry at me being semi jaded here but I guess since I like to consume content from hn I'm mad that this is the most updated thing on the front page.

Yes, when LLM do work, it good LLM check work often. No do too much. Do specific thing.

**bytenary** (2026-12-15, https://news.ycombinator.com/item?id=50906733):
Very concise!

**nijave** (2026-12-15, https://news.ycombinator.com/item?id=50906780):
>a strong understanding of what you are iterating towards

Uhh like comprehensive requirements? Like waterfall?

**ttul** (2026-12-15, https://news.ycombinator.com/item?id=50906903):
I've been building a software "factory" for my company - a mature infrastructure SaaS - since early October. We wanted to quickly code up over 100 external integrations for our service and I was finding that effort got quickly out of hand when it was managed from a desktop meta-harness like T3 Code.

My main goal was to empower our developers to provide decent instructions to the system in the form of a "ticket" (as we would with Linear or Jira) and then have the system carry out the design and implementation all the way to landing a set of pull requests against whichever number of repositories were required to implement the ticket's intentions. Along the way, there would be security reviews, code quality reviews, and verification in realistic integration environments.

The reality was that I spend most of my time battling a billion edge cases that kept stopping production along the way. It turns out that one of the key things developers do all day is deal with tiny edge cases, one iteration at a time. It could be a misunderstanding about the shape of an external API or service or the lack of a certain authentication key. Or maybe the agent just needs to know whether we want flavour A, B, or C. Regardless, even controlling for bugs (and there were many), the system was extremely frustrating to use for a very long time before it gradually began to take shape as something distinctly not unpleasant to interact with.

And then the frontier model providers began to complain about how we were using our tokens. It turns out that terms of service for the subsidized developer plans aren't intended to be used in a "factory". Indeed, many labs outright ban that kind of use. If the crackdowns continue, software factories may become the purview of the labs only, locking out third parties that can't possibly afford the API token pricing (my software factory would cost >$100,000/mo on API pricing).

I'm still working on this thing because I'm committed to making it work. But it is by no means easy to get this right.

> **zer00eyz** (2026-12-15, https://news.ycombinator.com/item?id=50907044):
> You're getting warmer here.
> 
> Factories have lots of cheap workers.
> 
> 3-5 deepseek agents grinding on a larger problem (with a forum for collaboration) will give you better and cheaper results than a single agent for many tasks.
> 
> Your colaboration layers (documents, tasks, VCS, SEARCH!!!) need to be able to move in lockstep and have permissions boundaries.  Your agents will cheat on tests (or your test writer will just read the code) rather than stick to the plan. Permissions is a means of isolation - (Read: you may need to move beyond git, because of this).
> 
> Be careful with using better agents to review: Google has some poor behavior in its communication with other agents. Part of me suspects this is an intentional poison pill but IDFK.
> 
> Task decomposition, branching etc, these are all graphs and nodes, and you should be able to represent them as such (GUI will help).
> 
> Lastly ARCHIVE EVERYTHING.

> > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50907333):
> > I have been curious about using the cheap models, particularly if expensive models can oversee their work. One idea that seems TOS-compliant is to have the big brain models working away on developer laptops, guided by the system but still notionally under the watchful eye of a human. The grunt work and grinding happens behind the scenes in the cloud using cheap models.
> > 
> > I am indeed curious to know whether this approach would work. It's worth trying.

> > > **abhayvc** (2026-12-15, https://news.ycombinator.com/item?id=50910836):
> > > This approach does work - but with conditions.
> > > 
> > > I have started using it since I have been running out of plan usage very frequently. I do not need my best model to write every line of code but I want it to be "in charge" of every line.
> > > 
> > > So I started using frontier models as controllers and cheaper models as delegates. Frontier models handle architecture, planning, task definition, etc. Hand it over to delegate, delegate codes and runs it's own tests. Once the delegate is done, the controller reviews and merges only if tests pass. Nothing merges without frontier model's approval or my explicit waiver.
> > > 
> > > Now, a word of caution, delegation has a cost too. Hence if a task is too small, it is better you let your frontier model do it. It pays only if task is big enough (in our setting it is more than 150K fresh tokens worth of coding work).
> > > 
> > > I stay in the harness of my choice, decide my models and do not need to learn new harness or new app.

> > **nchmy** (2026-12-15, https://news.ycombinator.com/item?id=50907472):
> > why is this being downvoted?

> > > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50907519):
> > > I'm guessing it's because the comment suggests that humans can be replaced. That's not actually my intention with my factory. I want to build more, not hire less. We can make far more money by creating 10x as many useful features, and driving all of the decisions to make that happen requires humans.
> > > 
> > > Can one person now build a software company that delivers useful software? Sure. But a company with 10 good developers can deliver way more. And that will always be the case. The job of "developer" will just change, as it has been changing for decades. Our tools get more sophisticated, but the nature of engineering is to make use of tools to build stuff that humans want. We are the ultimate arbiters of what we actually need.

> > > > **zer00eyz** (2026-12-15, https://news.ycombinator.com/item?id=50908990):
> > > > Nothing about my post implies less humans.
> > > > 
> > > > It implies that your factory workers (the agents) should be numerous, relative to your managers (humans). And that quantity has a quality all of its own.
> > > > 
> > > > Look at all the breakthroughs from the labs. Look at the hugging face hack. Go look at the numbers attached to Anthropic's VCS post. The output is the numerator but the denominator that they are coy about is # of agents * hours.
> > > > 
> > > > Deploying more agents (even if they arent the best ones) that are much cheaper can (for many tasks) give you better outcomes than a single ("smarter" and mostly more expensive) one can. The hugging face hack is a validation of this.

> > > > > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50909609):
> > > > > I tend to agree with you here. Especially if a big brain model breaks the work down into small chunks, it's not rocket science for a bigger model to review the work of the small one when it's done all the grinding and make fixes as needed. So what if the small stupid model burns 10x the cheap tokens to get the same thing accomplished and makes some bad decisions if this can be corrected in review?

> > > > > > **abhayvc** (2026-12-16, https://news.ycombinator.com/item?id=50913625):
> > > > > > My mantra has been - I do not need my smartest model to write every line of code but I want my smartest model to be in charge of everything.
> > > > > > 
> > > > > > On token usage I agree. A cheaper model can make 2-3 rounds and smart model can review. For me the problem was more than that -
> > > > > > 
> > > > > > 1. Conflict - cheaper model modifying code that conflicts with other changes
> > > > > > 2. Cheaper model accessing tools/mcp servers it was not supposed to
> > > > > > 3. Access violation - cheaper model accessing files/folder it is not supposed to
> > > > > > 4. Exposure - exposing certain secrets to cheaper model and cheaper model exposing certain secrets.
> > > > > > 
> > > > > > So I built a python tool and a set of skills. I keep working in Claude and do not have to leave it. Through the tool the Controller (Claude/Codex) gives delegate (Pi/OpenCode with cheaper model) its own copy of code, let it cook and when delegate is finished, controller take over, reviews and merges only if everything looks good.
> > > > > > 
> > > > > > But there is a caveat. Delegation has a cost, too. Preparing task, delegating, reviewing, sending back if there are defects etc. So if your task is too small, it is better done by Claude/Codex directly.
> > > > > > 
> > > > > > I ran 8 tasks twice - once directly using Claude and once Claude using my tool to delegate it to cheaper model. I found out that (at least in my setting) cut even point is 125K fresh tokens (excluding cached ones) to do the job. If task is smaller than that let Claude/Codex do it. I kept going up and up on task size and I found beyond 125K - the bigger the task, the more are the savings. My largest experimental task saved 38% claude tokens. Then I stopped as that was proof enough for me. I do not have a number that I can quote as a ceiling or point of diminishing return.
> > > > > > 
> > > > > > But, I do not exhaust my plan usage anymore. So the proof is in the pudding.

> **msdz** (2026-12-15, https://news.ycombinator.com/item?id=50907063):
> > If the crackdowns continue, software factories may become the purview of the labs only, locking out third parties that can't possibly afford the API token pricing (my software factory would cost >$100,000/mo on API pricing).
> 
> How many human developers’ worth of time is the system replacing/freeing up so far, if any at all?
> 
> I mean, expensive in absolute terms doesn’t necessarily have to mean “not worth it”, but from what you’re describing, it does sound to still be that way, at least for the moment. :D

> > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50907311):
> > This is an excellent question and the yardstick by which the system is ultimately measured. I suspect that it is currently slower to use my system to create PRs than it is to just use Claude Code on your desktop and manually shepherd the work along. That being said, I can provide some anecdotes to suggest that things are trending in the right direction:
> > 
> > 1. I have a recurring ticket that grinds away to write one good technical blog post per week, sourced from our Slack discussions, new features we have landed, and developments in the market we serve. These posts have been super high quality because they are so thoroughly researched. The system is amazing at being thorough. It's not a PR, but I have never seen such high quality, publishable output from a typical scheduled task in Claude or ChatGPT.
> > 
> > 2. The system fixes itself. It watches metrics that are reported to Datadog, reads the logs, and reads Slack posts in which engineers are discussing problems. There is also a feedback button on every page that it reads. The self-fix PRs automatically deploy. This has been magic. The thing just gets less buggy over time all by itself and I don't have to do anything.
> > 
> > 3. A ticket that adds GitHub support to our internal PR review tool quietly landed itself. It worked flawlessly. My entire input was, "Add GitHug support to PR Reviewer".
> > 
> > 4. It added local API simulators to our SDKs and wrote great documentation for everything. The PRs landed without a human intervening at all.
> > 
> > So, yes, it is trending in the right direction. But the edge cases are numerous and working them all out will take more time. Worth it? Totally. I'm stoked.

> > > **dehrmann** (2026-12-15, https://news.ycombinator.com/item?id=50907552):
> > > > 1. I have a recurring ticket that grinds away to write one good technical blog post per week, sourced from our Slack discussions, new features we have landed, and developments in the market we serve. These posts have been super high quality because they are so thoroughly researched. The system is amazing at being thorough. It's not a PR, but I have never seen such high quality, publishable output from a typical scheduled task in Claude or ChatGPT.
> > > 
> > > I assume it's internal. I'm really curious what sort of readership it gets.

> > > > **warkdarrior** (2026-12-15, https://news.ycombinator.com/item?id=50908397):
> > > > There are at least 27 AI agents reading it regularly.

> > > > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50909585):
> > > > Ours is not a popular blog even when the posts are human-written.

> > > **ErrantX** (2026-12-15, https://news.ycombinator.com/item?id=50908740):
> > > I get the incentive to build, but I do think there is an opportunity to buy here (admittedly, it may not solve all of the issues).
> > > 
> > > I saw a demo of Kiro Crew at Re:Invent, which looked pretty solid[1]. Linear has some good new stuff coming out. And someone pointed me at Tessl recently (built by the founder of Snyk)[2] YMMV but I like the proposition.
> > > 
> > > 1. https://kiro.dev/crew/
> > > 2. https://tessl.io/

> > > > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50909578):
> > > > These both look awesome. And I expect they won't be the last. Open source is actually a solid approach because the provider token problem resolves itself if the system is operated from your desktop rather than in a cloud environment, where API tokens would be the only TOS-compliant approach.

> > **CrimsonRain** (2026-12-15, https://news.ycombinator.com/item?id=50911771):
> > It depends on how you build things, how your existing code base plays nice with ai etc. I have gotten more work out of 2000/yr plan in last two months than i would have if I hired 2x €100k employees (in terms of Europe).
> > 
> > The 200/mo seems like a bargain to me. But that's just an opinion of my 15+ years of career.

> **SupLockDef** (2026-12-15, https://news.ycombinator.com/item?id=50907378):
> It's a house of cards. It's impressive how tall you can reach, but don't let that blind you from the fact it's going down momentarily.

> > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50909666):
> > I'm not sure I understand you. How is it going down momentarily? If you're referring to the providers clamping down on tokens, yes that's 100% a possibility on my radar. That being said, I can just hear them firing up their own steamrollers to move in to this area soon.
> > 
> > OpenAI or Anthropic could easily offer a software factory service with subsidized tokens for small business customers that no external factory provider could ever compete with. And they would have the benefit of being able to control inference costs internally in ways that we can't from the outside - such as shifting work loads to times of day when spare capacity is more available. One of the huge advantages (from the model inference provider's perspective) of controlling the factory is that factory work need not be real-time. You can architect your harnesses so that tokens are poured into batches opportunistically to help fill in gaps in inference workloads. Latency increases, but you don't care.
> > 
> > That is not possible when you're providing service to customers who expect low latency outputs all the time.

> > > **SupLockDef** (2026-12-15, https://news.ycombinator.com/item?id=50910046):
> > > Nothing sophisticated like corpo conspiracies or what not, I am talking about the "factory".
> > > 
> > > It's impressive when developing it, but I ended up realizing that I was maintaining a house of cards, and there will always be a " edge case", an "instruction" that was clear enough, this time it got confused by.... And the.... After it was...
> > > 
> > > This never ends, and the more it went, the worse it was getting.
> > > 
> > > At the end, I was spending more time oiling the machine than doing the work myself.

> > > > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50910769):
> > > > Yes, I totally know that feeling. I sense that the models were (and potentially still are) not good enough to run the factory themselves. This is why platforms like T3 Code are so popular. Having the agent on your desktop and interacting with it through chat turns is incredibly productive and - today - quite hard to beat.
> > > > 
> > > > But, I am stubborn and I love a good challenge that everyone says is too difficult.

> **harshalizee** (2026-12-15, https://news.ycombinator.com/item?id=50907790):
> I've been working with a "software factory" in my org as well. The more I work with it, it feels like we're re-implementing a fancier version of waterfall development and finding the same pitfalls all over again.

> > **pojzon** (2026-12-15, https://news.ycombinator.com/item?id=50911165):
> > Ding ding ding, ppl who dont study history are bound to repeat it.

> **Onavo** (2026-12-15, https://news.ycombinator.com/item?id=50908092):
> The trick is to use an agent wrapping a terminal emulator/multiplexer. This is what Rex/Herdr/Orca does or you can just use plain SSH tunnels. You have a high level orchestrator delegate tasks to each of these "agents" which are on subsidized plans for your factory. Of course the downside is each agent has their own system prompt locked in and you can only modify it to a limited extent but it's cheaper than the API pricing.

> > **blakeashleyjr** (2026-12-15, https://news.ycombinator.com/item?id=50908783):
> > What is Rex?

> > > **kakugawa** (2026-12-15, https://news.ycombinator.com/item?id=50909007):
> > > https://www.superlogical.com/updates/rex-available-to-everyone

> **cjonas** (2026-12-15, https://news.ycombinator.com/item?id=50908889):
> I witnessed a software factory "gone wrong". They tried to replace the entire process end to end and it was a disaster.  Triage agents would misdiagnose a problem or create a horrible "solution" and then it would get passed down and implemented like gospel. developers were "reviewing" but no one could understand the tickets or have time to actually look at the pr.  They shiped 1000s of PR with almost no substance and the app slowly crumbled. They were spending close to 6 figured on tokens a week.  At the end of the day, having a single developer pair with an coding agent is so much more effective and productive.

> > **ttul** (2026-12-15, https://news.ycombinator.com/item?id=50909557):
> > For sure. I saw some of this early on as well. Even with great models, until you have a good system for breaking work down and applying controls to the process, models can tend to go a bit wild and build stuff that either wasn't what you wanted, or is way more than what you ever needed.
> > 
> > I have observed that as the models themselves have gotten better, the factory is running more smoothly. I expect that trend to continue. The system is less relevant if the model itself just knows what looks good.

> > **CrimsonRain** (2026-12-15, https://news.ycombinator.com/item?id=50911721):
> > feels like you are describing atlassian or similar :)

> > **silentsea90** (2026-12-16, https://news.ycombinator.com/item?id=50913368):
> > I assume this story is from 8+ months ago? Models have gotten considerably better since.

> > > **ttul** (2026-12-16, https://news.ycombinator.com/item?id=50914961):
> > > Yeah, must have been.

> **contingencies** (2026-12-15, https://news.ycombinator.com/item?id=50910214):
> s/labs/profit-maximizing corporations/g

> **svilen_dobrev** (2026-12-15, https://news.ycombinator.com/item?id=50910885):
> > It turns out that one of the key things developers do all day is deal with tiny edge cases,
> 
> Someone said here, 10+ years ago, "software is made of decisions". That stuck with me as best description of what software making is, matching my (then ~30yearish) experience. From how to move the cursor to var-names to path-alternatives to languages-to-use to what-to-build to timing.. everything is decisions. Then some colleagues printed it on a python.org T-shirt and gave it to me as farewell at some job.. Thinking it's my own thought..
> 
> yeah. Now.. i would say that not just software but Life is made of decisions. Which is kind-a Obvious no?
> 
> have fun

> > **Terr_** (2026-12-16, https://news.ycombinator.com/item?id=50915688):
> > I particularly fear the "decisions" in generated codebases which fly beneath notice, and then later on nobody can remember whether they were deliberate decisions or accidental outcomes.

> > **ttul** (2026-12-16, https://news.ycombinator.com/item?id=50924867):
> > 100%. It’s all about the tiny decisions. And that’s our job now. We give software “taste”. The agents give it life.

> **pojzon** (2026-12-15, https://news.ycombinator.com/item?id=50911109):
> The idea is not unique, our corpo does (or wants to) do exactly the same.
> 
> We all know why - CEO wants a magic stick to do developers work, so they can downsize. Repeated over and over in the industry now.
> 
> Management going to soon realize why real engineers cost so much.

> > **memjay** (2026-12-15, https://news.ycombinator.com/item?id=50912649):
> > I really hope this will happen. You can feel it coming more and more everyday that management is only tolerating engineering at the moment and they want to replace us as fast as possible with their magic software factory.
> > 
> > Half of my colleagues already got laid off.

> > > **ttul** (2026-12-16, https://news.ycombinator.com/item?id=50914986):
> > > I am the management and that's not how I see things at all. I do want my engineers to rapidly make use of these wonderful new tools so that they can build more stuff. But building more stuff is the outcome I want. Not saving money while a competitor hires my team instead and ... builds more stuff.

> **switchbak** (2026-12-15, https://news.ycombinator.com/item?id=50912100):
> "I've been building a software "factory" for my company" ... why? I mean, isn't it obvious that this is folly? People have been trying to hand wave away the complexity of SW dev for as long as I've been a dev (and then some).
> 
> Life really does have a surprising amount of detail.
> 
> Wouldn't such a system just end up asking all the same questions a harness would? What's the point?
> 
> I must be missing something here, no? This isn't just a wet dream of jira tickets in, working software out?

> > **majormajor** (2026-12-15, https://news.ycombinator.com/item?id=50912616):
> > > Wouldn't such a system just end up asking all the same questions a harness would? What's the point?
> > 
> > A couple of issues I see from harnesses as they seem to be used most commonly:
> > 
> > - generally single-threaded decision-making, presented very sequentially. even if you defer the decisions, ending up with reminders like "still to close: x, y, z..." that are tied to a specific single session
> > 
> > - single-player orientation. decisions go to you, even if you aren't the best person for them. if you have 8 people cranking out things in the same space, you may end up with a huge combination of different answers to the same question, asked independently of different people in different sessions.
> > 
> > The "factory" still presents people with decisions like the harness, there's a lot of discussion around it that "now your job becomes making the hard decisions", but part of that needs to also be setting things up to avoid re-making conflicting copies of the same decision.
> > 
> > AGENTS.md etc exist, but are generally poorly-structured. A higher-level taming of "what's decided in this project, what's open, what's never been considered" can help people swim in the same direction.

> > > **DenisM** (2026-12-16, https://news.ycombinator.com/item?id=50913298):
> > > That seems like artifact management problem. It’s not clear if the factory complexity is justified.

> > > > **ttul** (2026-12-16, https://news.ycombinator.com/item?id=50914968):
> > > > I agree here. The factory concept is not yet "there". I can certify this from personal experience!

> > > **switchbak** (2026-12-16, https://news.ycombinator.com/item?id=50922688):
> > > Well we can both agree existing harnesses don't fully embrace a model that quite matches how people work with them - threads, etc. There's efforts (/fork), but they're pretty half baked right now.
> > > 
> > > I'd see this evolving into better harness/agent (hate that term) interfaces though, like Delta and friends. But it is funny how sticky the term "software factory" is, it just won't go away (even pre-AI craze).

> **deegles** (2026-12-15, https://news.ycombinator.com/item?id=50912329):
> if you can justify the expense, you might be able to justify some google Generative AI Scale Units (GSUs) under Provisioned Throughput. if you commit to a year it's surprisingly cheap per token if you saturate it.

> > **ttul** (2026-12-16, https://news.ycombinator.com/item?id=50924871):
> > Thanks for the tip.

**1970-01-01** (2026-12-15, https://news.ycombinator.com/item?id=50907083):
I've found the biggest improvement to loops is simply a bigger, roomier context window. If you have the option for [2m] context, the system remembers the direction and goal much, much more often and doesn't shoot off into the rabbit hole of problem solving.

**daemonk** (2026-12-15, https://news.ycombinator.com/item?id=50907309):
Building with AI is a lesson in how much to trust it. You can over-engineer a software factory where each task is decomposed into small parts and given to various agents. You've effectively just recreated a very sophisticated decision tree and you lose all the expressiveness of LLMs. I find that strategy to be a waste of tokens for minimal speed gain and maybe more mental assurance. Finding the correct granularity that takes advantage of the LLM's abilities and your mental context is the key. And I feel like all the frontier AI harness' are trying to do this exact thing.

**khalic** (2026-12-15, https://news.ycombinator.com/item?id=50907433):
I think it’s too soon to commit to any rigid framework like this. These things need years of real world testing. Fluidity is your friend right now, not rigidity and commitment. We’re nowhere near a stable state of affairs

**jeremywarmer** (2026-12-15, https://news.ycombinator.com/item?id=50907852):
yeah the prompt is rarely the hard part. It's keeping your checks tight enough so small edge cases don't quietly snowball after 5 or 10 loops.

**shreedharpatil** (2026-12-15, https://news.ycombinator.com/item?id=50907941):
Personally I just made it a skill. Instead of running in a loop I tell it to open up new sub-sessions and use them as a judge with no context. Judge the plan or design, or whatever it is, independently and keep being reviewed and judged by new sub-sessions until they are independently rated as 9+ out of 10 I don't know statistically how much better output it produces but for me it has worked. It has been working pretty well

**Onavo** (2026-12-15, https://news.ycombinator.com/item?id=50908116):
I feel like a lot of these "principles" will become obsolete with more training. A truly bitter lesson indeed.

**fudged71** (2026-12-15, https://news.ycombinator.com/item?id=50910213):
This violates the “harness is in the code” principle, but I just started using Google Stitch Loops experiment and it’s quite impressive with the right integrations and objectives/metrics set up

**guluarte** (2026-12-15, https://news.ycombinator.com/item?id=50911734):
I built a tool similar to SNS for agents. They simply subscribe to topics, and the tool can also track Slack messages, promises, Linear tickets, GitHub Actions, PRs, and more.

**jwpapi** (2026-12-15, https://news.ycombinator.com/item?id=50911902):
These diagrams dont make sense at all. Like just charts and equations for something that doesnt need equations at all.

**hackmack10** (2026-12-16, https://news.ycombinator.com/item?id=50912974):
God, this reminds me of some agile documentation about how to do agile right with a bunch of made up terminology.   How to keep a non-deterministic system, deterministic towards a goal while going in a loop.

I think Anthropic and OpenAI will write the book on this one.

**blinkbat** (2026-12-16, https://news.ycombinator.com/item?id=50914428):
this guy thinks he can merge 77 meaningful prs in a day by hand.

**rienbdj** (2026-12-16, https://news.ycombinator.com/item?id=50916435):
How do the loops run concretely?

GitHub Workflows?

Local Claude Code?

**powerapple** (2026-12-16, https://news.ycombinator.com/item?id=50917408):
I find it becoming difficult to manage codebase once it grow in size: the testing and CI/CD becomes the bottleneck. Because I am coding the whole thing in agents, I have to make sure the testing is complete. There are a lot e2e tests in CI now, and it takes one hour to finish the test. Imaging I have 10 PRs, and some PR will fail and have another fix, it is taking forever for PRs to get merged. How do you fix the bottleneck here?

