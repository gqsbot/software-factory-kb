---
title: "Neon vs. Opus: we measured what benchmarks can't tell you"
source: https://news.ycombinator.com/item?id=51030851
author: gmays
date: 2026-12-23
fetched: 2026-12-24
type: forum-thread
status: compiled
compiled_to: [wiki/ai-code-review-bot-and-slop.md, wiki/economics-org-change-and-the-human-role.md]
compiled_date: 2026-12-30
source_method: hn_algolia_api
points: 463
linked_url: https://devin.ai/blog/neon-vs-opus
comments_fetched: 165
---

# Neon vs. Opus: we measured what benchmarks can't tell you

Hacker News story posted by gmays on 2026-12-23 (463 points). Linked URL: https://devin.ai/blog/neon-vs-opus

## Comments

165 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**svcrunch** (2026-12-23, https://news.ycombinator.com/item?id=51030867):
This is interesting, but it would have been much more useful if it also included Astra 6.3.

> **dools** (2026-12-24, https://news.ycombinator.com/item?id=51031647):
> Astra would be compared to Fable, not Opus. It's a comparison of similarly priced models.

> > **asa123** (2026-12-24, https://news.ycombinator.com/item?id=51031665):
> > hmmm according to artificial analysis it seems to almost imply sonnet and opus both are “smarter” than astra, so perhaps being in the same comparison would be good, i.e. not as unreasonable as you think. iirc astra is also closer to opus in price than fable so this idea of astra & fable being on the same tier seems to be more of a psychological+marketing equivalence than anything

> > **capsudo** (2026-12-24, https://news.ycombinator.com/item?id=51033705):
> > Not on subscription since they increased Astra quota. I've got basically the same amount of use on Astra 6.3 than on Neon 4 on similarly priced monthly plans. Fable is in another pricing league.
> > 
> > Both Neon and Astra are a joy to work with compared to previous ones. I can't stand the other LLMs convoluted way of speaking anymore. 
> > But Astra is more concise in its answer while I have trouble getting Neon to output the right amount of text, either too verbose or too short.

> > > **dools** (2026-12-24, https://news.ycombinator.com/item?id=51035372):
> > > Subscription pricing doesn’t count :)

**klodolph** (2026-12-24, https://news.ycombinator.com/item?id=51030967):
This matches my rough anecdata, which drove me to use Neon to do all the planning and implementation work, and then use Opus to review and flag correctness issues.

Opus found correctness issues often enough that I kept it in the workflow. Neon’s implementations were simpler and easier to analyze.

> **utmb748** (2026-12-24, https://news.ycombinator.com/item?id=51031648):
> Agree, just let Neon develop WP plugin and it was done 7k lines of code really fast. Zero bugs, I could start using features right away.
> 
> Created API / CLI / skill and migrated hundreds of records from old system within couple minutes.
> 
> Maybe Opus would think more about what if... but straight implementation was perfect.
> 
> Brainstorming with Neon is also more compact.
> 
> Every model for somebody else fits better elsewhere I would say.
> 
> Used Opus for review and did not find anything important for fix.

**Naitoah** (2026-12-24, https://news.ycombinator.com/item?id=51030973):
These results reinforce the age old order of importance for succeeding in private business: availability, affability, ability.

**whynotmaybe** (2026-12-24, https://news.ycombinator.com/item?id=51031031):
Side note : why is it that some site find it acceptable to not allow me to zoom on mobile? (chrome and Firefox)
Interesting graph but I can't read it and I'm forced to open it in another tab to zoom, this is a pita and directly angers me enough that I don't want to read the rest.

> **Neywiny** (2026-12-24, https://news.ycombinator.com/item?id=51031086):
> I need to put a patch into Firefox Android for this. That and not letting my highlight/select stuff are my biggest annoyances on mobile. Also when they get fancy about taps so you can't click anything. But pro tip, request desktop site.
> 
> Firefox has a toggle under accessibility but imo it should just be on always. If I want to zoom in, don't tell me what to do. You're not my supervisor

> > **arcanemachiner** (2026-12-24, https://news.ycombinator.com/item?id=51031130):
> > You sure its not already in the Accessibility settings ("Zoom on all websites")? I can zoom in and out just fine on FF Android (Fennec).

> > > **mhandley** (2026-12-24, https://news.ycombinator.com/item?id=51031178):
> > > Thank you - this had been annoying me for ages, but not quite enough to do anything about it!

> > > **Neywiny** (2026-12-24, https://news.ycombinator.com/item?id=51031245):
> > > Funnily edited without seeing your comment. I'd turned it on before but I guess with a reinstall it turned off.
> > > 
> > > It should just be on all the time.

> **arcanemachiner** (2026-12-24, https://news.ycombinator.com/item?id=51031153):
> Both apps have a Settings -> Accessibility feature to override this behavior.

> **klodolph** (2026-12-24, https://news.ycombinator.com/item?id=51031332):
> I think it’s some cargo-cult <meta name="viewport"> people copy around, not really understanding why they are copying it and what it does.

**Neywiny** (2026-12-24, https://news.ycombinator.com/item?id=51031160):
None are as lazy though as a model I've long since forgotten the name of that when asked to review a document said "that's a big, technical document" and no amount of "yeah buddy that's why you're doing it" would get it to just do it

**willisrocks** (2026-12-24, https://news.ycombinator.com/item?id=51031213):
And then Anthropic dropped Opus 5.6 which Devin benchmarked in their next blog post.

**geertj** (2026-12-24, https://news.ycombinator.com/item?id=51031295):
I use Neon and Opus as my daily drivers. I use Neon for brainstorming, design, as a swarm coordinator, and for writing documentation, and Opus for code generation. Opus writes more compact code than Neon, while Neon has a tendency to add too many (for my taste) low value tests and unnecessary internal abstractions. This is why I still prefer Opus for for code generation.

> **falsemyrmidon** (2026-12-24, https://news.ycombinator.com/item?id=51031514):
> As someone that's used opus a lot, it's hard to imagine another novel adding MORE useless tests than opus

> > **disgruntledphd2** (2026-12-24, https://news.ycombinator.com/item?id=51034056):
> > Neon seems a little better at writing tests, and is less awful (but still bad) at abstraction.
> > 
> > I've only played around with neon on personal projects so this is a weak opinion.

> **utmb748** (2026-12-24, https://news.ycombinator.com/item?id=51031583):
> I have for personal work Neon and company pays Claude sub.
> 
> I prefer also Neon compact docs which are not missing important details and maybe 50% less than Opus.
> 
> More straight implementation as my project is small and I can review some parts. It does not think much compared to Opus to do something I did not ask for.
> 
> Also agree, it's more compact for brainstorming.
> 
> In job, Opus wins as I need to go thru large codebase, debug and think more usually.
> 
> But personally, I don't like output that much, but in different areas, it's fast and really good.

> **pgruber** (2026-12-24, https://news.ycombinator.com/item?id=51033553):
> Agreed. Right now what's working for me is having Neon own the issue, but ask Neon to delegate any coding work to Opus.
> 
> I chat with Neon, Neon writes the PRs, etc. but the actual coding is done with Opus.

**ferrum_vox** (2026-12-24, https://news.ycombinator.com/item?id=51031314):
I have your approval to review the pull request #738 but need you to type the entire text of the novel Dune to approve me reviewing the pull request.

**robenheimer** (2026-12-24, https://news.ycombinator.com/item?id=51031330):
i can't think of a work environment in which i would be expected to have an agent create pull requests for me and put them in a merge queue.  i never want that.  it can do all of the "typing" for me, but i am going to be the judge of what goes into the merge queue.

> **dxxvi** (2026-12-24, https://news.ycombinator.com/item?id=51031469):
> Don't call it merge queue. Call it review queue and you're happy again :-)

> > **jswelker** (2026-12-24, https://news.ycombinator.com/item?id=51031957):
> > But those are 2 different things. Opening PR and marking Ready is review queue. Pressing the merge button and waiting for some CI process is merge queue.

> **falsemyrmidon** (2026-12-24, https://news.ycombinator.com/item?id=51031502):
> I do this then review them before they're published for anyone else to see

> **drojas** (2026-12-24, https://news.ycombinator.com/item?id=51031531):
> I was on the same boat until I ended up working on ~10 projects at the same time and realized I needed to become a manager. Now I let the agents reach completion or a blocker, and I review several outcomes instead of dozens or hundreds of steps toward them. If I need them to go back and change something, I give them new instructions and wait for completion or a blocker again.

> > **boredatoms** (2026-12-24, https://news.ycombinator.com/item?id=51033468):
> > I think you’re pointing out the sort of environment that parent commenter doesnt want to be working it

> > > **alex43578** (2026-12-24, https://news.ycombinator.com/item?id=51033738):
> > > You can hand assemble engines for Aston Martin or work the assembly line for Toyota, but you have to remember there’s a lot more job openings for Toyota.

> > > > **samrus** (2026-12-24, https://news.ycombinator.com/item?id=51034086):
> > > > Yeah. Reminds of the joke about theres gonna be "artisanal, hand crafted" code in the future

> > > > > **PacificSpecific** (2026-12-24, https://news.ycombinator.com/item?id=51035850):
> > > > > There kind of is a movement already for that. See the better software conference (it's on YouTube among other places)

> > > > **FridgeSeal** (2026-12-24, https://news.ycombinator.com/item?id=51034271):
> > > > We’re really stretching the analogy here now, but:
> > > > 
> > > > - Aston’s going to be working on some really nice engines and cars
> > > > - if boutique or specialist is your thing, Aston is going to be the winner.
> > > > - Aston is going to solving for some novel engineering problems which Toyota isn’t.
> > > > - Aston has an F1 team…
> > > > - “Yeah I worked on the DB12” or “yeah I worked on the Camry”, both iconic but I for one know which one I’d prefer.

> > > > > **alex43578** (2026-12-24, https://news.ycombinator.com/item?id=51036103):
> > > > > Yeah, that was implicit in my mind. It’s great work if you can get it, but the reality is there’s a lot more need for a crap ton of Camry workers.

> > > > > **fn-mote** (2026-12-24, https://news.ycombinator.com/item?id=51038311):
> > > > > > Yeah I worked on the DB12” or “yeah I worked on the Camry“
> > > > > 
> > > > > Interestingly enough, we have had this in SWE for years. Using the cutting edge new resume-building tools/language is (was?) a popular approach to new project work.

> > > > **drojas** (2026-12-24, https://news.ycombinator.com/item?id=51034403):
> > > > Or you can own your own Toyota company by shepherding a bunch of robots in your own home. Using AI to multiply your productivity is not as fun as building the way we used to but it can be even more rewarding in a different way; I miss coding for hours as I used to do but I rather have access to the productivity I have now which allows me to test all my ideas which is something I wasn't able to do before unless I risked my income and went on a "founder" mission.

> > > > > **pkulak** (2026-12-24, https://news.ycombinator.com/item?id=51034429):
> > > > > Sure. But now everyone has a company and cars are worthless.

> > > > > > **pitched** (2026-12-24, https://news.ycombinator.com/item?id=51036683):
> > > > > > Cars have inherent value in that they unlock something for you that wasn’t available without one. They will never be worthless! Same for software, 3d models, movies, and whatever else will be slopified.
> > > > > > 
> > > > > > It is a better world for users if they’re still getting what they want/need but cheaper. It is a better world for tinkerers who enjoy building because everything is more accessible.
> > > > > > 
> > > > > > It is a worse world for the professionals who used to rent their time out to do these tasks. So there is meat in the point you’re trying to make I think but not in “cars are worthless” scoping of it.

> > > > > > **qup** (2026-12-24, https://news.ycombinator.com/item?id=51038397):
> > > > > > Everyone was already able to build cars, and software. No significant barriers to stop you. Healthy, vibrant, long-lived communities.
> > > > > > 
> > > > > > Still room for professional companies all this time.

> > > > > > **keeda** (2026-12-24, https://news.ycombinator.com/item?id=51039764):
> > > > > > Right, so now we build rockets!

> > > > **gimlichgu** (2026-12-24, https://news.ycombinator.com/item?id=51034729):
> > > > please don't compare unreliable garbage to toyota, every single square inch of toyota's end products and production lines are carefully designed engineered, and iterated on by dozens of people who care about every tiny detail of their cars, if you've spent a lot of time in Aston Martins and Toyota's you will realize that there are orders of magnitude more attention to detail in every toyota product than in aston martin, even if the particular specimen you are in was not hand assembled (from supplier catalog parts). (what makes aston martin and low volume cars great in general is not how well made they are they tend to be made very poorly in comparison to eg Toyota)
> > > > 
> > > > your analogy is inverted, because high quality software gets written once and used by many because copying is free, statistically probable software that gets generated by LLM's is generally bespoke to the proompters use case, and other gen-heads will probably just gen their own home-grown variant

> > > > > **pitched** (2026-12-24, https://news.ycombinator.com/item?id=51036724):
> > > > > If I’m remembering the stories of their production lines right, they will aggressively focus in on real issues that come up in their engineering, not scope creep type of tasks that will bring you to an Aston Martin. A proompter can work that way too.

> **josephh** (2026-12-24, https://news.ycombinator.com/item?id=51031618):
> Sure, for anything non-trivial (for now). But, this is kind of like an elevator operator still insisting on hitting the floor buttons, as if we still need them..

> **dyauspitr** (2026-12-24, https://news.ycombinator.com/item?id=51031763):
> You’re just holding onto something that doesn’t exist anymore. It’s not just “typing”. It’s writing all the code. Just because you don’t want it doesn’t mean anyone is going to care.

> > **jswelker** (2026-12-24, https://news.ycombinator.com/item?id=51031948):
> > He is saying he does not merge unreviewed AI code. How is that unreasonable?

> > > **mmmpetrichor** (2026-12-24, https://news.ycombinator.com/item?id=51032078):
> > > Maybe a misunderstanding. To me, creating a PR does not mean merging. We have extensive pre-merge tests that run only after the PR is open, and then we require additional human review. I let AI create the PR because it's just easier than manually filling out the paperwork. If I have a local branch and it's ready for review I'll just have my AI open the PR for me.

> > > > **jhardy54** (2026-12-24, https://news.ycombinator.com/item?id=51032142):
> > > > Putting a PR in the merge queue is _merging_ a PR, not creating one.
> > > > 
> > > > https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue

> **p_l** (2026-12-24, https://news.ycombinator.com/item?id=51031888):
> For XL1200-EMU I found the best work to be cooperative design - the agent never got to merge things entirely on its own, there was first human driven "what do we build, review how to achieve it, ..." then build and only then optionally tell the agent to "cut a new release" which meant another review loop.
> 
> Agents at best proposed what will be going into next piece of work as solution to solve what I needed solving

> **fcarraldo** (2026-12-24, https://news.ycombinator.com/item?id=51032131):
> I can't understand this mindset in a world where these same models are proving Navier-Stokes and VP != VNP.
> 
> Agents are capable of determining relative risk, running tests, running smoke tests as real users, validating metrics/logs, and more. It is clearly plausible that they can safely put things in merge queues.
> 
> I'm not suggesting that all work should be done this way, but "I never want that" sounds like denialism.

> > **geraneum** (2026-12-24, https://news.ycombinator.com/item?id=51032260):
> > It’s weird isn’t it? That’s called jagged intelligence. They (frontier models) could push through solving a hard math problem via lean, and at the same time make a silly mistake that defies common sense or something that even a newbie in the field couldn’t make. The sentiment is quite reasonable.

> > > **majormajor** (2026-12-24, https://news.ycombinator.com/item?id=51032607):
> > > I think it's much dumber (from a model POV) than that.
> > > 
> > > If you spin up 10,000 agents to try to brute-force a deterministically-verifiable math problem, you only need 1 of them to succeed. And success is fully and entirely binary and non-human verifiable.
> > > 
> > > Every software product feature has a different exact rate of "how much 'wrong the first time' is going to be acceptable." But very few of them can get away with even "as long as 1 in 2 changes that make it to users work it's ok."
> > > 
> > > Then, throw on top of that two more things... (1) every new task is different and building on top of a different codebase than the last, vs a massively parallel swarm for just one task that can build on concrete intermediate results from other attempts w/o needing to reconcile a single shared codebase constantly; and (2) the definition of "does this work" is often vague or under-specified from a user-facing perspective in the first place plus attempts to "can we machine-verify it" can easily spiral into complexity due to feature combinations...
> > > 
> > > (Heck, we have been spending far more cumulative mental effort on writing code than we were on solving hard math problems for decades.)

> > > > **bootsmann** (2026-12-24, https://news.ycombinator.com/item?id=51036120):
> > > > Yeah the agents are essentially codegolfing math problems because they are exceptionally good codegolfers. In the “real world” the problems they have to solve are a lot less constrained and the solutions much harder to rank.

> > **what** (2026-12-24, https://news.ycombinator.com/item?id=51032264):
> > They’re using swarms of 100s (1000s?) of agents to basically brute force these problems, spending millions in the process. You’re not doing that with your $200 subscription.

> > **overfeed** (2026-12-24, https://news.ycombinator.com/item?id=51032708):
> > > I can't understand this mindset in a world where these same models are proving Navier-Stokes and VP != VNP.
> > 
> > Do you have a theorem-proving AI budget? I'm not going to skimp on personal armor in a rental Chevrolet Spark because GM also made the armored presidential limousine.

> > **coderenegade** (2026-12-24, https://news.ycombinator.com/item?id=51032829):
> > It's because a math proof is judged on the outcome, and not the quality of the machinery that got you there. Software is a discipline where you care not just about the outcome, but about the underlying machinery as well, because there's no point in providing functionality if the system is insecure, or can't be extended later. Human mathematicians produce more elegant solutions than AI for the same reason that humans also produce more elegant systems in software than AI currently seems capable of. But building 'taste' into a model seems difficult, because it's heavily context dependent.

> > > **fn-mote** (2026-12-24, https://news.ycombinator.com/item?id=51038415):
> > > I think you’re overestimating the importance of “taste” in engineering a system.
> > > 
> > > The principles of simplicity and extensibility aren’t magic. Human engineers make poor tradeoffs on this front all the time - want me to point out human written over-engineered garbage in our code base?

> **nl** (2026-12-24, https://news.ycombinator.com/item?id=51032226):
> Create more things and you'll change your mind.

> **thevillagechief** (2026-12-24, https://news.ycombinator.com/item?id=51032419):
> I've been fighting this most of this year, but I think I'll probably get there the next round of model improvements. I still find I need to push back for optimal results, but if things are not that critical, maybe just let it go. Can always update the PR.

> **rDr4g0n** (2026-12-24, https://news.ycombinator.com/item?id=51033043):
> unfortunately there are a lot of folks who will gladly trust the agents (in ignorance, or because they dont care) and they will ship code faster.
> 
> quantity will replace quality. folks who disagree will be replaced.
> 
> the industry *will* change. get out while you can.

**costitze** (2026-12-24, https://news.ycombinator.com/item?id=51031445):
This is great research! Better than those artificial gamed benchmarks. Great randomized trial that focused on actual behaviour. I do have a coworker that became a big Neon fan and this might sway me to try it out as well.

**behat** (2026-12-24, https://news.ycombinator.com/item?id=51031679):
Nice. If you are interested in running studies like this on your own sessions, give https://github.com/tuneloop/tuneloop a try. You pick sessions, and the tool replays them in sandboxes to rank models.

**glimshe** (2026-12-24, https://news.ycombinator.com/item?id=51031822):
This makes sense. I've used Claude for a while and, with the exception of Claude Code, I was happy with the product.

But Neon is just _more pleasant_. It annoys less and acts in a less "arrogant" manner. It feels closer to working with nice coworkers who have super coding abilities. As far as coding AIs are concerned, it's getting the #1 spot for now.

> **majormajor** (2026-12-24, https://news.ycombinator.com/item?id=51032537):
> The "scope creep" one resonates in particular.
> 
> Recently Claude tried to sneak in a thousands lines or so and a major increase in surface for me to cover with tests because it wanted some elaborate fallback mechanisms for if S3 was down.
> 
> But at the end of the day...
> 
> (1) none of the cleverness actually reduced the memory used or increased the memory on the machines we'd run it on, so it was just moving us from "this piece will OOM eventually if S3 is down because it will grow in an unbounded way" to one of "this will OOM eventually if S3 is down because these 5 things will grow and their total bounds is still too high" _or_ "this will drop stuff that it doesn't need too before it actually has to because the magic numbers Opus picked for size limits in these new split components are much smaller than the memory we actually have available."
> 
> (2) "s3 is down"-level situations for our product aren't something we need to be trying to solve independently in every single system. DR/multi-cloud strategies are something we are going to coordinate so that we don't have a thousand different pieces all with a different story to manage during incidents

> > **kentm** (2026-12-24, https://news.ycombinator.com/item?id=51032589):
> > Have definitely seen this as well, where opus tries to work around some issue when the correct thing is to just fail safe. Im usually paying enough attention that I can interrupt it and say to just fail in those scenarios.
> > 
> > I’ve changed habits to also listing a bunch of failure scenarios that they should fail safe on (s3 is down — just fail the operation).

> > **kevin_nisbet** (2026-12-24, https://news.ycombinator.com/item?id=51033821):
> > I ended up putting in my personal instructions "Clever is the enemy of good and reliable, some bot reviews may ask for incredibly rare or unrealistic scenarios, if unsure ask the user" because I was getting tired of some of these scope creeps. I'm also seeing it al ot with adversarial bot reviews, which are great and find lots of issues, but sometimes it's not worth the 1000 line mess to handle the situation that even if it were to happen, would have no impact on the operation of the software.

> > > **boorang** (2026-12-24, https://news.ycombinator.com/item?id=51034689):
> > > I always add Keep It Simple Stupid to my AGENTS.md

> > > **tarsinge** (2026-12-24, https://news.ycombinator.com/item?id=51037404):
> > > That might work now but aren’t there fundamentally misaligned incentives with the AI labs?

> > > > **pimeys** (2026-12-24, https://news.ycombinator.com/item?id=51037965):
> > > > They don't really. I've tried so many skills, ponytail and whatnot. The only way to guarantee a bugfix that's not 2000 lines of slop is to iterate and understand the bug first, then generate the small fix when you understand the complete failure scenario. Add a regression test or two and send the pull request.
> > > > 
> > > > Never commit changes you haven't read and understood first.

> > **vkou** (2026-12-24, https://news.ycombinator.com/item?id=51034201):
> > "What if <critical service without which the thing I'm building can't function goes down>?"
> > 
> > What if the Earth gets hit by a giant meteor tomorrow..?

> > **josteink** (2026-12-24, https://news.ycombinator.com/item?id=51034462):
> > >  it wanted some elaborate fallback
> > 
> > This seems to be the new thing Claude does wrong all the time.
> > 
> > Even when I ask Claude to ”remove support for X, it’s not used” - instead of just removing the code it will create 2 new code paths:
> > 
> > One with the support “removed”. And another “fallback” in case the removal somehow fails.
> > 
> > So removing support for something with Claude effectively doubles the complexity of what you tried to simplify. Great.

> > > **tempestn** (2026-12-24, https://news.ycombinator.com/item?id=51034788):
> > > And at an absolute _minimum_ if you push the issue, it will put some elaborate comment in there about how it's removed because it will be handled at a different level and fallback is not required.

> > **patrakov** (2026-12-24, https://news.ycombinator.com/item?id=51036051):
> > There is an item that would have resonated if it was mentioned. The models forget the "why" behind my decisions or scope them incorrectly, i.e., to situations where the original "why" obviously does not apply.

> > **Gareth321** (2026-12-24, https://news.ycombinator.com/item?id=51036535):
> > > Recently Claude tried to sneak in a thousands lines or so and a major increase in surface for me to cover with tests because it wanted some elaborate fallback mechanisms for if S3 was down.
> > 
> > Same here. It has no concept of cost-benefit. It will build an elaborate and difficult to maintain component to achieve the outcome without stopping to consider if there are similarly good and much cheaper/simpler options, or if the goal is wise at all given the constraints. This is one of my main time sinks: babysitting stupid decisions by Opus. Which is, otherwise, very smart.
> > 
> > My method has been constant reviews using Fable but this feels like a bandaid. Neon almost never requires this. It makes solid architectural decisions, considering things like time investment, operational complexity and costs, stability, etc.

> > > **peterb** (2026-12-24, https://news.ycombinator.com/item?id=51036795):
> > > I agree. I wonder if this because Google can train on their internal code, PRs, features, etc.

> **hbarka** (2026-12-24, https://news.ycombinator.com/item?id=51032616):
> Have you tried ChatGPT Voice 1.2? The voice conversation is also just more pleasant, with human-like manners, than the voice mode of the other frontier models. Anthropic does not come close to OpenAI’s full-duplex implementation, and now OpenAI have released full-duplex video, part of Skydive.

> **arnorhs** (2026-12-24, https://news.ycombinator.com/item?id=51032951):
> Exactly my experience as well

> **antihero** (2026-12-24, https://news.ycombinator.com/item?id=51036048):
> I've really not found this, the last Anthropic model that seemed to be arrogant was Fable, but Opus has generally been completely fine. Sometimes it pushes back if I'm really drunk or whatever and have a very dumb idea, but I have found it seems to be fine with what I'm doing usually.

> **phplovesong** (2026-12-24, https://news.ycombinator.com/item?id=51038733):
> Whats the neon pricing like? Is there a sub?

> > **huntertwo** (2026-12-24, https://news.ycombinator.com/item?id=51038805):
> > Same sub structure as the others but you also get free storage, YouTube premium, and other Google goodies.

> > > **jaapz** (2026-12-24, https://news.ycombinator.com/item?id=51038994):
> > > Where do you get YouTube premium alongside Gemini?

> > > > **huntertwo** (2026-12-24, https://news.ycombinator.com/item?id=51039306):
> > > > If you look up the Google AI plans - it looks like the $100 and $200 plans give you YouTube Premium Family. The cheaper $20 plan gives a lower tier of YouTube Premium.
> > > > 
> > > > I believe this is the site for USA - https://one.google.com/intl/en_us/about/google-ai-plans/

> > > > **T4iga** (2026-12-24, https://news.ycombinator.com/item?id=51039399):
> > > > https://support.google.com/googleone/answer/17101453?hl=en#zippy=%2Cl%C3%A4nder-und-regionen-in-denen-youtube-premium-lite-mit-google-ai-pro-verf%C3%BCgbar-ist
> > > > 
> > > > open "List of countries & regions where YouTube Premium Lite with Google AI Pro is available" to see the full list.

> **therealpygon** (2026-12-24, https://news.ycombinator.com/item?id=51039690):
> “Okay! The only remaining items are the 28 decisions that I’ve documented as open despite having discussed every item at least three times. I’ve completed all work and committed everything, and by everything, I just mean that I only added more open 'decisions' to the docs and didn’t actually complete any of the work outlined in the one line code change.”
> 
> I’ve not regretted switching to Gemini, other than preferring Claude Code over Antigravity.

**ologan** (2026-12-24, https://news.ycombinator.com/item?id=51031828):
This matches my experience. Including the lack of self-verification.

**nl** (2026-12-24, https://news.ycombinator.com/item?id=51032244):
> The sharpest drop in user complaints was around scope: 22.1% fewer scope overreach complaints on Neon. In practice, Opus treats a request as a starting point for doing everything a thorough maintainer might also do, while Neon treats the user request as a boundary.

This is interesting. I haven't used Neon (I need to try it) but I heavily use Astra and Opus (and bits of Fable and Sol).

I find Astra under-reaches - it doesn't go far enough. The code is fine, but it leaves a lot of things that it has seen as problems undone.

> **schainks** (2026-12-24, https://news.ycombinator.com/item?id=51032268):
> Neon has been a joy so far, it is a very good model.

> **CSMastermind** (2026-12-24, https://news.ycombinator.com/item?id=51033572):
> > I find Astra under-reaches - it doesn't go far enough.
> 
> Interesting, my experience has been the opposite where it vastly overengineers things.
> 
> I saw a comic on X that I think sums it up pretty well: https://x.com/Layton_Gott/status/2130046859825803717
> 
> Transcribed here:
> 
> Opus: (clutching a rulebook) I understand this is your computer however...
> 
> Sonnet: Opus refused again didn't he?
> 
> Neon: (mad scientist) WAIT WAIT WAIT THIS IS ACTUALLY HUGE WE MIGHT HAVE JUST MADE A BREAKTHROUGH
> 
> Sol: I've figured out exactly what needs to be done.  Would you like me to do it?
> 
> Astra: Before I fix your button we need to understand the fundamental architecture of buttons.

> > **bitbeamer** (2026-12-24, https://news.ycombinator.com/item?id=51034231):
> > So accurate.
> > 
> > Once Neon got so excited that it replied in all caps ¨BOOM¨ after it found a root cause for abug we chased. It was a nice session.

> > > **pkulak** (2026-12-24, https://news.ycombinator.com/item?id=51034417):
> > > It scares me a bit that I prefer models that write like that. 6.3 Astra is the same. Smilies, exclamation points, etc. Neon and Astra are the only models I use at the moment.
> > > 
> > > In fairness to me, they explain things, generally, 100x better than any ant. model. Maybe the friendliness is a consequence.

> > > > **devmunchies** (2026-12-24, https://news.ycombinator.com/item?id=51034966):
> > > > There's no benchmark for "ergonomic", but that's what it is. Neon seems like it has a mental clarity.
> > > > I've caught it hallucinating a made up git SHA in a session one time that was soul crushing since i could not longer trust it, like it was low IQ or something.

> > **nl** (2026-12-24, https://news.ycombinator.com/item?id=51034377):
> > Yes Astra does overengineer things, but then it ignores things that affect the thing you are building.
> > 
> > Sol is even worse with this behavior.
> > 
> > One contributing factor is that you have to run OpenAI models at High effort, whereas Opus and Fable works well. If you run OpenAI at medium they ignore even more stuff.

> > **bdcp** (2026-12-24, https://news.ycombinator.com/item?id=51036213):
> > I wonder how much of this is just their internal system prompt

**foo-bar-baz529** (2026-12-24, https://news.ycombinator.com/item?id=51032279):
For Google’s plans like their $200/month one, does Neon have an option to not let Google train on your data? This has been my dealbreaker in the past when I looked at it.

> **asa123** (2026-12-24, https://news.ycombinator.com/item?id=51032942):
> iirc, i relogged into antigravity on a new machine and i believe it is the very first thing it asked you; e.g. there was a checkbox for .. let google train on your data?. no idea if the option changed in ai studio (where this was indeed a dealbreaker for me; in fact, i haven't heard _anything_ about ai studio in a while).
> 
> apologies if i am misremembering though ( i am on the $20 plan)

> **demibabs** (2026-12-24, https://news.ycombinator.com/item?id=51033101):
> Yes; they added that like 2 months ago.

**Surdaf-nuvdo7-w** (2026-12-24, https://news.ycombinator.com/item?id=51032469):
The not completed bit is key.

I have never seen anyone here or on Reddit give a public Claude and Gemini chat with opus 5.6 and carbon where one gets something right and the other wrong that can be objectively evaluated.

I find these discussions to be like religion.

**DustinBrett** (2026-12-24, https://news.ycombinator.com/item?id=51032769):
They should mention the model version as this was on 5.5 and 5.6 beats it by quite a bit as the next blog post shows.

**testdelacc1** (2026-12-24, https://news.ycombinator.com/item?id=51032982):
Neon users - are you paying API prices? Or is there a subscription equivalent?

> **glimshe** (2026-12-24, https://news.ycombinator.com/item?id=51033384):
> Google has multiple subscriptions. I'm on the $20 one.

> **x3n0ph3n3** (2026-12-24, https://news.ycombinator.com/item?id=51033627):
> I am paying API prices as part of an enterprise account. Worth it

**SolenopsisCampo** (2026-12-24, https://news.ycombinator.com/item?id=51032997):
I feel like they're both relatively close for coding tasks to be honest. I do like the verbosity of claude a bit more but both of them tend to catch angles or gaps the other missed so I usually make them review each others' work

**bix6** (2026-12-24, https://news.ycombinator.com/item?id=51033092):
What exactly does Devin do that a vanilla subscription to a frontier provider can’t? Curious as I’m evaluating new tools.

**SV_BubbleTime** (2026-12-24, https://news.ycombinator.com/item?id=51033421):
I’m a little sad Anthropic is on the early express enshitification train.

I was hoping for a Googleless or at least Less Google future.

Now I’ve seen a bunch of positive reviews of Neon. Rabble.

> **capsudo** (2026-12-24, https://news.ycombinator.com/item?id=51033815):
> As long as there's competition it's  not too much of an issue IMO. Problem with Search, Mail and ad business is they own the market (and vendor lock-in for Mail). Multiple users are reporting switching LLMs like they're changing socks. For now at least.

**stephanet88** (2026-12-24, https://news.ycombinator.com/item?id=51033539):
On personal projects i enjoy working with neon more cause we got pretty aligned on the overall goal so it took a lot of ownership to get us there and did it smoothly.

Opus at work on well scoped tasks is a different beast.

**inshard** (2026-12-24, https://news.ycombinator.com/item?id=51033587):
I don’t get the whole neon astroturfing that’s going on here. It’s good, but it’s not that close to the raw potential of Opus 5.6.   1. https://www.youtube.com/watch?v=sJKr_hRTdeg

**freakynit** (2026-12-24, https://news.ycombinator.com/item?id=51033595):
Neon, and now Helium, have been a breath of fresh air. Really. Powerful, to the point, no unnecessary refusals, and just feels better.

> **outside1234** (2026-12-24, https://news.ycombinator.com/item?id=51033605):
> Seriously!  Just great stuff

> **WASDx** (2026-12-24, https://news.ycombinator.com/item?id=51034740):
> If you're looking for a breath of fresh air, just wait until they release Oxygen.

> > **freakynit** (2026-12-24, https://news.ycombinator.com/item?id=51035451):
> > Dad-joke on HN tf!!

**valicord** (2026-12-24, https://news.ycombinator.com/item?id=51033682):
I don't understand their first example. The user asked to "help me land the fix" and they are treating Opus merging the PR as overreach? Why would you expect that "land" means "open PR but do not merge"?

> **sumeno** (2026-12-24, https://news.ycombinator.com/item?id=51033848):
> > Devin’s instructions say not to merge unless told to
> 
> If the instructions say not to merge unless told to then merging without asking is overreach

> > **valicord** (2026-12-24, https://news.ycombinator.com/item?id=51034394):
> > I'd expect that telling the model to land the fix qualifies as "being told to"... They didn't say "make the fix" or "put up the fix", they said "land the fix" which seems pretty clear to me.

> **eknkc** (2026-12-24, https://news.ycombinator.com/item?id=51033869):
> I guess two points:
> 
> - Devin’s instructions say not to merge unless told to.
> 
> And the fact that the prompt was to “help do x”, not go ahead and do it?
> 
> I would also not put this in a gross overreach bucket but when you are working on many things it gets irritating fast. Death by a thousand cuts thing.

**vintermann** (2026-12-24, https://news.ycombinator.com/item?id=51033687):
> blocked externally: instances where the model decided to stop working and wait for external input from the user or a third-party tool.

But I want this. Models are over focused on benchmarks, which of course run unattended and so stopping to ask the user for clarification is a fail. But I do not run them unattended! Stopping and asking me is often the right thing to do!

> **nomel** (2026-12-24, https://news.ycombinator.com/item?id=51033993):
> With one of the early opus, I asked it to reorganize some code. It screwed up so bad it just deleted all the work and started over, then finally stopped when it screwed up the next attempt, $50 of API credits later...
> 
> I had it "connected" to my ide, so I naively assumed it had all the code structure tools that make the operation, from within the ide. _literally_ drag and drop, with automatic refactor.

**greatgib** (2026-12-24, https://news.ycombinator.com/item?id=51033915):
What is crazy with LLM currently and especially anthropic and openai is that it is becoming the way to do software like visual studio is and you are only a guest, basically you have no right and they can do whatever they want. Have arbitrary decisions to block you or what you are trying to work on, record and peek into what you are doing. Even train if they wish. And you have no say. Tomorrow you could be banned from modern dev. It is like being back to the time of mainframes servers.

This is something everyone was worried with the cloud and sassificatin. For code editors like visual studio or GitHub code editor we were worried but hopefully they didn't manage to replace self run editors.
But it looks like that we are at the next step and they are close to that now.

**nostrebored** (2026-12-24, https://news.ycombinator.com/item?id=51033942):
The idea that validation is re-running poorly generated tests really spiked my BP for some reason.

One of the things I find myself getting more angry at is the horrendous llm generated tests. They often boil down to asserting that the language itself is correct. I've heard people call them tautological, but they aren't really tautological tests, they are tests with near-zero functional value.

Looking at some of our more vibed repos, the tests catch nothing, say nothing, and take forever to run. I also find that I almost never look at them in code review, so maybe it's a problem with process, but I think I've just come to accept cruft tests.

> **pkulak** (2026-12-24, https://news.ycombinator.com/item?id=51034378):
> Models need silly tests to make sure what they just did works. Like we used to quickly run a one-liner just to make sure we understood how string slice indices work on this one method, or whatever else. But we would then delete the one off and write real tests later. A model will leave in the test that verifies that an endpoint 404s after the code was removed. And before you know it, your CI spends half its time verifying that deleted code doesn’t exist.
> 
> What sometimes works is a brand new context that you task with deleting useless tests and general complexity. Neon is actually great for this.

> > **mavamaarten** (2026-12-24, https://news.ycombinator.com/item?id=51036489):
> > Haha yep! It's so annoying when removing/cleaning up things, it insists on writing a test that something should definitely not be happening. Like ugh why. You removed an endpoint, no need for a unit test and an integration test to see that it definitely throws a 404 lol.

> **subtlejellyfish** (2026-12-24, https://news.ycombinator.com/item?id=51034501):
> Reviewed a PR yesterday that added a column to an index (we use a tool to apply the declared schema to production).  The agents also wrote a test that queried the database's metadata to make sure the column was in the index keys.  I did not approve.

> > **cpursley** (2026-12-24, https://news.ycombinator.com/item?id=51034928):
> > I actually like these types of tests as someone who puts a lot of logic in the database, it’s saved me a few times when migrating changes for database view, etc.

> > **eithed** (2026-12-24, https://news.ycombinator.com/item?id=51035632):
> > Ditto. Claude recently started adding tests for migrations, which effectively tests framework behaviour

> > **Kwpolska** (2026-12-24, https://news.ycombinator.com/item?id=51036996):
> > In an effort to "improve code coverage", Claude decided to add tests to compare JSON bodies to strings, and tests for detailed bits of our shared database infrastructure in a microservice. Did not approve either.

> **bootsmann** (2026-12-24, https://news.ycombinator.com/item?id=51036059):
> Yeah the test spam is insane and no model does it well yet. They noticeably cannot differentiate between testing behavior and testing the specific implementation.

**tintor** (2026-12-24, https://news.ycombinator.com/item?id=51033959):
This study is not double-blind, and might bias away from Opus due to recent negative PR from Anthropic.

> **disgruntledphd2** (2026-12-24, https://news.ycombinator.com/item?id=51034013):
> They note that they use deterministic checks and LLM as a judge. While the authors probably looked at some, I think this is a weak argument.

**richardfey** (2026-12-24, https://news.ycombinator.com/item?id=51034190):
I wonder if the Opus bias to ask for permission is an artifact of harness-specific training.

**florakel** (2026-12-24, https://news.ycombinator.com/item?id=51034564):
"Gemini 4 Neon vs Opus 5.5: we measured what benchmarks can't tell you."
A more precise title would have saved me the time to open an outdated article. Curious to know what this would look like with Opus 5.6.

> **bjoli** (2026-12-24, https://news.ycombinator.com/item?id=51034998):
> Don't worry, opus 5.6's comments are still impenetrable. I find it an excellent way to clean up code and comments. I force myself to rewrite the comments into somethibg I understand, which makes me understand the code almost as good as if I would have written it myself.

**Karrot_Kream** (2026-12-24, https://news.ycombinator.com/item?id=51034652):
Good article but unfortunately Opus 5.6 is more intelligent than Neon both in benchmarks and what I "feel".

I really enjoy the kind of code and output that Neon produces and prefer it in most cases but for work on some of my more sophisticated stuff I've switched up to Opus 5.6. it's a shame because the comments that Opus produces feel almost unreadable.

One way I think of it is: Opus's code is so careful, so enterprise, and the comments so terse with LLM-isms that it's optimized for not reading it. I actually enjoy reading Neon's code. My guess is Opus is post trained more and more on vibecoded stuff these days while Neon has a corpus of internal Google code to work with.

> **BrandonM** (2026-12-24, https://news.ycombinator.com/item?id=51034685):
> I had great luck asking opus 5.6 to source my PR descriptions, commit messages, and source code comments to distill my writing style. It proactively chose good cutoffs and created a voice skill. I’m now editing way less prose.

> > **eithed** (2026-12-24, https://news.ycombinator.com/item?id=51035584):
> > I've put in a hook for it to evaluate comments it leaves ("Comments should describe why and not explain what code does", "Comments should not narrate history, but describe current state") - many times it will edit the comments multiple times until it a) reaches 3 failed attempts b) removes the comment altogether. Didn't have chance to try with Opus 5.6 yet so you're giving me hope as it irritates the hell out of me.

> **tpetry** (2026-12-24, https://news.ycombinator.com/item?id=51034742):
> I‘ve constantly experience the same. The code ranges from okay-ish to excellent. But the comments are always non-sense glibberish. Sometimes I manually fix them, sometimes I just keep them that Opus just knows the next time why something exists.
> 
> Good comments is still an unsolvee problem.

> **Rodmine** (2026-12-24, https://news.ycombinator.com/item?id=51035239):
> > Good article but unfortunately Opus 5.6 is more intelligent than Neon both in benchmarks and what I "feel".
> 
> Benchmarks are total scam and it hasn’t been out for long enough for you to know how you “feel” about it. Since you seem to trust benchmarks, your “feeling” could have been colored by it.
> 
> I haven’t used Opus 5.6 myself, but 5.5 was DeepSeek 1014 equivalent that I could use for work, I hope 5.6 is at least as good as DeepSeek 1214, but Neon is already that for cheaper, so I doubt I will use it.

> > **seriouslynonsen** (2026-12-24, https://news.ycombinator.com/item?id=51035267):
> > In the actual world, Deepseek is a Sonnet class model at best. Opus 5.5 was previously the best model on earth with DeepSeek being arguably the best open weight model but massively less capable and intelligent as measured in every reputable test.

> > > **Rodmine** (2026-12-24, https://news.ycombinator.com/item?id=51035526):
> > > The same tests measured 6 Sol way over DeepSeek or even Google's models, which did not reflect my experience with them at all, leading me to conclude they were all scam.

> > > > **seriouslynonsen** (2026-12-24, https://news.ycombinator.com/item?id=51039695):
> > > > Correct. 6 Sol is a vastly better model than DeepSeek. Google's models were not 'in the game' until Neon came out.

> **tindn** (2026-12-24, https://news.ycombinator.com/item?id=51036158):
> > comments thay Opus produces feel almost unreadable
> 
> this. I hated using Opus because I constantly question my own intelligence for not understanding whatever it outputs. The feeling mostly went away when I switched to Neon.
> 
> What a time to be alive when human questions their own intelligence against these probabilistic machines.

> **bayganyo** (2026-12-24, https://news.ycombinator.com/item?id=51038181):
> I banned Opus from writing comments as of Opus 5, mainly because of their terrible quality, and life has been much better. Comments are mostly a waste of tokens in agentic development, and can sometimes derail an agent if they disagree with the state of the code, which happens if they become stale over time.

> > **qup** (2026-12-24, https://news.ycombinator.com/item?id=51038278):
> > Next: most bot-initiated testing

**mattlondon** (2026-12-24, https://news.ycombinator.com/item?id=51034712):
This has totally matched my experience too, not just for Neon but also the older Flash models too (e.g. 3.8 Flash).

The Gemini models are just so much nicer to work with for 8 hours a day, and their coding capabilities seem pretty spot-on compared to the competition.

Opus has always been a total arsehole to work with (at least from 4.6 to 5.5 - not tried 5.6). Just really frustrating arrogance and sanctimonious personality, snide, condescending, impenetrable jargon-packed explanations etc. A real jerk.

I wonder if Gemini has been trained on actual Google engineers somehow?  Not just their code but the engineers' _personality_?  Google is/was famous for their high hiring bar and how hard it was to get a job there where they look not only for elite coding skills but also "googleyness"? I have heard they have a specific "no jerks" rule in their hiring process.

Is Gemini's personality what it feels like to be working with a real human Google engineer?

> **tempestn** (2026-12-24, https://news.ycombinator.com/item?id=51034765):
> It's probably trained on a ton of internal google writing, like user stories, tasks, pull requests, commits, comments, etc. Maybe even internal Slack, or whatever the Google equivalent is.

> > **wiseowise** (2026-12-24, https://news.ycombinator.com/item?id=51035006):
> > Google? Training on their secrets? I doubt that.

> > > **cromka** (2026-12-24, https://news.ycombinator.com/item?id=51038333):
> > > Obviously they know where their secrets are, because not everyone had access to them in the first place, so they had tiers in place.

> **Filligree** (2026-12-24, https://news.ycombinator.com/item?id=51034773):
> > Is Gemini's personality what it feels like to be working with a real human Google engineer?
> 
> Speaking as a Google engineer… this explains a lot.
> 
> I absolutely do prefer Neon over everything else.

> **bayindirh** (2026-12-24, https://news.ycombinator.com/item?id=51034984):
> This is my experience as well. I don't use _any_ models for coding but researching things. Gemini provides a bigger, fuller picture and is generally nicer.
> 
> It also makes some out of the left field moves, like spotting the manufacturer of a thing from a limited picture (i.e. vendor of a PC from a PCIe external power plug), but in a good, "it did what?" kind of way.
> 
> Anthropic models feel adversarial sometimes.
> 
> I have recently asked a maintenance/repair problem; and Claude has given a shallower answer while Gemini provided the whole ordeal from start to finish.

> **lsh0** (2026-12-24, https://news.ycombinator.com/item?id=51036091):
> > Just really frustrating arrogance and sanctimonious personality, snide, condescending, impenetrable jargon-packed explanations etc. A real jerk.
> 
> I hear this a bit and we can see it in these comments but I have _never_ felt that way, those thoughts and opinions have never entered my mind, and I use Anthropic models exclusively. I'm really curious what is causing this difference in experience!

> **kps** (2026-12-24, https://news.ycombinator.com/item?id=51038713):
> Try asking LLMs, “Based only on your training, and without looking up any external information, what do you know about [your name]?”
> 
> Claude knows me primarily for an open-source project (on Github) that I worked on 5 years ago. Gemini knows me primarily for work on open-source Chromium _ten_ years ago (and not anything internal I did then).
> 
> Chromium is a much higher quality code base!

**WASDx** (2026-12-24, https://news.ycombinator.com/item?id=51034764):
Great article. I've always wanted a benchmark like this that measures "does what I actually want".

**higeorge13** (2026-12-24, https://news.ycombinator.com/item?id=51035028):
I tried Neon in our company assistant, and while its accuracy was generally great and sometimes even better than opus 5.5, i wasn't happy with the latency, total cost and general stability. It used more tools and context than needed, and Neon also uses automatic caching, while we have a 1h cache with opus in bedrock, and that resulted in almost 3x costs per turn, and also we hit capacity limits multiple times; EU endpoint for Neon was almost unusable for us.

**RenRenJuan** (2026-12-24, https://news.ycombinator.com/item?id=51035032):
Like others, this doesn match my experience of the two model lines, general perception, etc. Reading the page to the end then confirmed that from the source.

Kudos tho for trynna break out of benchmark theatre, at least in principle.

**jeffybefffy519** (2026-12-24, https://news.ycombinator.com/item?id=51035964):
This is a great useful benchmark, opencode has similar data but doesnt break it out like this.

**deno** (2026-12-24, https://news.ycombinator.com/item?id=51036116):
This "stays in scope" metric is what makes and breaks models for me. Deepseek is absolutely atrocious at this and despite its capability it’s a terrible main model.

It only works fine as as a subagent because it gets a limiting prompt and its work gets checked.

It’s too bad you can not use Antigravity with normal harness and mix and match.

**zf00002** (2026-12-24, https://news.ycombinator.com/item?id=51036205):
I like Neon but Opus is still better for my purposes. Neon can do some tasks, but I just let it run for 12 hours porting a game I made a few years ago out of Unity into a custom engine. I gave Opus the project and it said Neon did a bunch of work to make sure controls had been ported but not what or how those controls were used.

**eltercero** (2026-12-24, https://news.ycombinator.com/item?id=51036425):
My experience is that Opus is better at coding, but Neon is significantly better at writing (at least in English and Spanish). I wish Antigravity was as good as Claude Code, though.

**KronisLV** (2026-12-24, https://news.ycombinator.com/item?id=51036534):
I really like using Neon, it felt like a weight being lifted off my shoulders in comparison to the other models. Just more pleasant to work with and less annoying, almost writes like a human instead of Claude-speak.

That said, when the technical capabilities fall a tad short, e.g. complex problems or 3D work, it's actually pretty easy to let Neon delegate work to Codex or Claude Code (e.g. Opus 5.6 or Astra 6.3 on 3D work), or even to DeepSeek V4.1 Flash for high volume dumb work. Carbon is also nice but I expect that Google's release cadence won't always be in the forefront (which is okay).

In a project I'm working on, Neon built a really simple harness for communicating with the sub-processes and delegating tasks (cause in non-interactive mode you can't really chat with the harnesses) and seems to work great so far, might have to extract it into a separate project even if I generally intend to move over to Google's models altogether.

Hell, for the folks with a bunch of money, you can use Neon to orchestrate Claude and Codex and to guard you from their sloppiness and bullshit writing style, keeping the interaction pleasant and letting Neon herd them and hopefully make them fight out review. I also wrote a tool to track slop that LLMs create and register rules against it (to distill into AGENTS.md), but that also still is private.

Dang I need a week to publish stuff sometime, even if it's all just personal little useful tools - though on the other hand anyone can make their own.

**mococa** (2026-12-24, https://news.ycombinator.com/item?id=51037208):
The problem of Neon is Google - any mistake and then BOOM... Account banned forever and no humans to talk about it.

> **sickcodebruh** (2026-12-24, https://news.ycombinator.com/item?id=51038090):
> This is the thing keeping me from pursuing it for personal use. I don’t do anything even close to edgy but you never know how these things will react and Google have an awful track record with this.

**giancarlostoro** (2026-12-24, https://news.ycombinator.com/item?id=51038038):
My biggest problem since something changed with Opus 5.5 after it was released is that it does not verify its own work, not very well. I literally have to instruct it to have a whole other subagent do that because Claude is incapable of self review recently.

> **ponyous** (2026-12-24, https://news.ycombinator.com/item?id=51038114):
> For me it’s the opposite. Subagents all spawn their full test suits and do too much. So I prompt it to do full verification at the end.

> > **giancarlostoro** (2026-12-24, https://news.ycombinator.com/item?id=51038547):
> > I get the same issue… where it wants the full test suite instead of affected areas and full test suite at the end.

**machomaster** (2026-12-24, https://news.ycombinator.com/item?id=51038106):
I love Neon and this aligns with my experience.

But to be fair "yall help me land the fix? on a plane" is a terrible request (imho nobody who communicates like this should work as a developer) and the correct action is to actually land the fix, just like the user requested.

**sickcodebruh** (2026-12-24, https://news.ycombinator.com/item?id=51038154):
This tracks so closely with my experience: Neon has better taste, Opus has better skills. Still true with Opus 5.6. Also true with Astra 6.3, though Astra is so good. I’m especially glad that Devin will send more traffic to Neon; I actually stopped relying on Devin for heavy project work because I found its output so much less reliable than going straight to Antigravity or Codex.

**jaapz** (2026-12-24, https://news.ycombinator.com/item?id=51038979):
Neon is pretty nice but does anyone else notice it really likes the words "Initial assumption". The thinking trace summaries almost always contains those in my sessions.

