---
title: "Multiagent coding is the future"
source: https://news.ycombinator.com/item?id=50645541
author: akalin
date: 2026-11-25
fetched: 2026-12-16
type: forum-thread
status: compiled
source_method: hn_algolia_api
points: 82
comments_fetched: 84
compiled_to:
  - wiki/case-studies-and-implementations.md
  - wiki/criticisms-and-open-debates.md
  - wiki/economics-org-change-and-the-human-role.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/factory-reference-architecture.md
  - wiki/factory-security-and-governance.md
  - wiki/getting-started-playbook.md
  - wiki/hpma-highly-persistent-multi-agent-models.md
  - wiki/hpma-runtime-design.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

# Multiagent coding is the future

Hacker News thread posted by akalin on 2026-11-25 (82 points). Linked URL: https://www.kalzumeus.com/2026/11/25/multiagent-coding-is-the-future/

## Comments

Comments are claims by their authors, not checked. Nesting is shown with quote depth.

**slezica** (2026-11-25, https://news.ycombinator.com/item?id=50645581):
> One reason I do not love [the word "vibecoding"] is that the discourse convinced both engineers and outsiders that the ceiling to modern coding tools is non-rigorous toys.

This is a good point, though the term does emerge from a dynamic that justifies it. I do think it's time to leave it behind in professional contexts, and reserve them for hobby or no-code development.

**RGS1811** (2026-11-26, https://news.ycombinator.com/item?id=50649992):
> Situational Awareness begins with an excellent line: “You can see the future first in San Francisco.” I consult on software development for the eponymous hedge fund.

Enough said.

> **esalman** (2026-11-26, https://news.ycombinator.com/item?id=50650150):
> That's where I stopped reading too.

**daylily** (2026-11-26, https://news.ycombinator.com/item?id=50649998):
> Stripe has published that thousands of pull requests each week are coded and merged by autonomous “minions.”

This line was directly contradicted by the Stripe blog post [0] he linked (emphasis mine):

> Over a thousand pull requests merged each week at Stripe are completely minion-produced, and while _they’re human-reviewed,_ they contain no human-written code.

[0]: https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents

> **avarun** (2026-11-26, https://news.ycombinator.com/item?id=50650343):
> SOC2 compliance requires all lines of code be reviewed by a human prior to being deployed. Thus, company blogs are incentivized to emphasize the _de jure_ truth of human code review, while personal blogs can point out the _de facto_ truth of minimal human oversight on a micro level.

> > **nh2** (2026-11-26, https://news.ycombinator.com/item?id=50650481):
> > > SOC2 compliance requires all lines of code be reviewed by a human prior to being deployed
> > 
> > Source?

> > > **lgas** (2026-11-26, https://news.ycombinator.com/item?id=50650729):
> > > There is no source because it's not true.

> > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50650930):
> > > > It is a very common misconception, though! People are far too uncreative with their security controls. "The Phoenix Project" gets into this a bit, could be a good gateway drug if you are struggling with any of your more annoying compliance compatriots.

> > > > > **majormajor** (2026-11-26, https://news.ycombinator.com/item?id=50651106):
> > > > > The most critical resistance I've seen in the past around "creative" approach to security controls isn't from coworkers, it's from customers. If you're in a business with high-dollar contracts with customers with their own legal depts/guidance/preferred practices and/or even auditors... good luck with creativity.

> > > > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50651220):
> > > > > > Sure. But you can show this stuff off. SOC2 has auditors after all. They will tell you what is acceptable. By creativity I don't mean cheating - instead things like rolling up changes together for human review, rather than line-by-line scrutiny. Or Infrastructure as Code plus pull requests rather than a ticket queue someone thinks was necessary for "change control".

> > **driverdan** (2026-11-26, https://news.ycombinator.com/item?id=50651083):
> > That's not how SOC2 works. SOC2 is a framework, not a set of policies. You can pretty much define your own process and follow it. If you want to have all code reviewed by humans that can be your policy but it's not at all required.

> > **majormajor** (2026-11-26, https://news.ycombinator.com/item?id=50651084):
> > Seems from some replies here that there's some quibbling about if that's technically/lawyerball-y 100% accurate but e.g. https://www.probo.com/blog/2025-11-09-do-you-need-code-reviews matches my experience with some auditors expecting/requiring it. The auditors I saw last year did not have any "no human saw it but this is still a process we can consider managed and auditable" AI-native guidance.
> > 
> > You might get away with passing the audit by setting PR approval enforcement on your repos and then just telling your Claude to log in as you and approve stuff without you seeing it, I'd be very curious to see what happens in a serious post-mortem after that...
> > 
> > And last time I went through PCI - which is possibly very relevant to Stripe - it's definitely what I was told there.

> **mmasu** (2026-11-26, https://news.ycombinator.com/item?id=50650418):
> I wonder what human reviewed means; it might be a quick skim through or a rubber stamp approval (because after all you still need accountability, no matter what), though i doubt people read every PR line-by-line anymore; PRs are too many anyway, and you’d spend all day reading code you might not fully understand or are too fatigued to understand after a given point. This will become the norm for better or worse: a colleague says that soon having a human reviewed code to him would be equivalent to asking his wife doing it (she is a not an engineer).

**jameskilton** (2026-11-26, https://news.ycombinator.com/item?id=50650033):
Correction: is a future.

> **justinleeus03** (2026-11-26, https://news.ycombinator.com/item?id=50650360):
> right, things may change next month, AI is super fast.

> **archagon** (2026-11-26, https://news.ycombinator.com/item?id=50651852):
> Folks sucking the AI tailpipe want to feel like they’re heading the vanguard.
> 
> Looking forward to the surprised Pikachu face when unbridled populist rage brings forth a wave of odious regulations or even outright AI bans, economics be damned. Oops, maybe shouldn’t have provoked literally everyone outside the tech bubble.

> **popkkksidhd** (2026-11-26, https://news.ycombinator.com/item?id=50655672):
> Yeah, I can see its usefulness in certain areas. It’s funny the author mentioned the bun rewrite (or any of the video game ports we’re seeing) - when you have a well understood and easily verifiable problem, coding time really is the bottle neck and lots of agents can knock it out. But these are the exception, not the rule.
> 
> However, many problems are not well understood nor easily verifiable. And agents fall off hard when left to make their own choices for trade offs.

**georgemcbay** (2026-11-26, https://news.ycombinator.com/item?id=50650058):
> He has spent $1,700,000 on inference. This October.

So, basically, if you accept the premise of the article then it costs almost 2 million dollars a month to participate in the future of coding.

Well, it sure is a good thing everyone's net worth went up by 3 billion dollars the past 2 years.

https://www.reddit.com/r/economy/comments/1xr893w/donald_trump_claims_everyones_net_worth_went_up_3/

Otherwise a lot of us would be immediately shut out of this future.

**digitaltrees** (2026-11-26, https://news.ycombinator.com/item?id=50650062):
So these systems dont implement duplicate parallel code paths anymore? Until that is a certainty, then these systems are not ready for autonomous development.

> **HumanOstrich** (2026-11-26, https://news.ycombinator.com/item?id=50651284):
> What?

**reticulates** (2026-11-26, https://news.ycombinator.com/item?id=50650076):
If it weren't for the date on the article, I'd think this was written 6 months ago.

> Situational Awareness begins with an excellent line: “You can see the future first in San Francisco.” I consult on software development for the eponymous hedge fund.

Does Patrick mean the hedge fund that has blown up multiple times and is now barely holding it together? Writing an article about the virtue of Situational Awareness spending $1.7 million on inference over the last month seems ill-timed given the absolute disaster they've had this year. They're a modern day Softbank.

> I remarked at the time that it included a remarkable line about Nvidia and then promptly continued not buying Nvidia.

The linked tweet is from June 7th 2024. On June 7th 2024 the stock price of Nvidia was $120. The stock price of Nvidia last week was $125. This article would have been great 6 months ago, before the bottom fell out of the market.

I'm, like, 90% sure this article was written 9 months ago and a tweaked a little before being published today. Gas Town? Nobody has said that name in 8 months.

> **maddie0** (2026-11-26, https://news.ycombinator.com/item?id=50650299):
> This is at the top of the Wall Street Journal _now_ as an exclusive --
> 
> "Leopold Aschenbrenner, whose Situational Awareness hedge fund nearly unraveled over the summer after its borrowing-fueled bets on artificial intelligence soured, told investors it lost 65% after fees in the third quarter as it worked to learn from its mistakes."
> 
> So, yeah, Situational Awareness has seen more influence.
> 
> I was told their problems include Not Being a Hedge Fund and just being a leveraged fund instead, with _lots_ of risk exposure on the books

> > **bagacrap** (2026-11-26, https://news.ycombinator.com/item?id=50650989):
> > I have no idea what he even needs one coding agent for much less 200. There are more sophisticated portfolios on wallstreetbets.

> **bbor** (2026-11-26, https://news.ycombinator.com/item?id=50651027):
> Yeah, I think they're one of Today's Lucky 10,000[1]. In other words: I totally agree, but don't blame them.
> 
> It's a weird feeling being one of the first few people to stumble into some lucky-10,000 knowledge, long before it reaches the true ubiquity where 10k just keeps up with the birthrate; it's probably more like... 1k, right now?[2] It's especially weird when it's something so emotionally & practically impactful, and something that starts from _active denial_ rather than total ignorance.
> 
> Reminds me of being a little early to Game of Thrones as a novel series, just with the smug satisfaction replaced by dread.
> 
> ---
> 
> [1]: https://xkcd.com/1053/
> 
> [2] It spiked among us obnoxious (STEM-)literati post GRH for sure, but we're such a small percentage of the national population --much less global-- that we can't count for much. You'd also think it would've been a short spike, but based on the science subreddits and AcademicSky, I'm not so sure...
> 
> Now I kinda want to estimate it. NGL.

**crq-yml** (2026-11-26, https://news.ycombinator.com/item?id=50650392):
If one LLM is smart and makes good decisions, you could just keep using the one and enjoy the lion's share of upside instead of trying to anthropomorphize them into minions that suffer all the problems of communication bottlenecks found in human organizations.

Like, I do think there is a use-case for multi-agent, but it's similar to the observed outcomes for parallelization of computing tasks: you can't do it for everything, you have to spend a while architecting it, and the returns are going to be sharply diminishing.

> **handfuloflight** (2026-11-26, https://news.ycombinator.com/item?id=50650435):
> Maybe it's less about anthropomorphizing and more about cognitive compartmentalizing?

> **antoineMoPa** (2026-11-26, https://news.ycombinator.com/item?id=50650691):
> Non-technical folks will always prefer spinning up 100 sub agents for a task that can be done with a bash loop.

**dofm** (2026-11-26, https://news.ycombinator.com/item?id=50650519):
> We’re going to spend so much money on inference

I think all the evidence is we are not. "We" as an industry are limiting our team spends, not showing excitement about $ANT, watching $NVDA in freefall, rehiring people, trashing the Proton CEO, evidently yawning somewhat at GPT-6.2, and getting overexcited about quite small open weights models. None of it shows anywhere near as much excitement to spend so much money on inference, and even the market knows.

(And that's just inside our industry. Outside our industry, kids use "that's so AI" as an insult)

Is this a blog post from a year ago written in San Francisco that through some freak of nature slipped out of the drafts folder and fell through the porthole to the future?

> **skybrian** (2026-11-26, https://news.ycombinator.com/item?id=50650749):
> This implies that Anthropic revenue is going to peak soon and they timed their IPO perfectly to get it done before it peaks.
> 
> While they do seem to have timed it pretty well, I'm not sure I believe that. But we'll find out more in January.

> > **dofm** (2026-11-26, https://news.ycombinator.com/item?id=50651652):
> > I said before that they dropped and rolled under the garage door just before it closed but they had to leave a fairly big bag of swag to do it. They floated only a relatively small amount of the company; they may not get that price again.
> > 
> > But no, I am not sure it necessarily means that Anthropic's _revenue_ has peaked. Clearly the market can still grow at a lower rate.
> > 
> > I suppose I do necessarily mean that their _growth_ will slow and it's going to be difficult for Anthropic to make enough money to meet its non-revocable commitments.
> > 
> > One way or another, it's clear Anthropic has at least a year's worth of cash, and a year is a very long time. They may find a more efficient form of AI and be the only one that can capitalise on it, or they may find that someone else does.
> > 
> > It's a bigger problem for OpenAI; it's just difficult to believe the market will take their IPO well.
> > 
> > It is, perhaps, an opportunity for someone like Thinking Machines Lab or Recursive to come along as a more sane option for the markets to get excited about.

> > > **skybrian** (2026-11-26, https://news.ycombinator.com/item?id=50651770):
> > > How do we know they're non-revocable commitments? I doubt Anthropic's lawyers are incompetent at negotiating deals.
> > > 
> > > They might turn out to be rather negotiable, particularly if some counter-parties have trouble getting data centers built and running on time.

> > > > **dofm** (2026-11-26, https://news.ycombinator.com/item?id=50652331):
> > > > Because they say so in their S-1, generally speaking.
> > > > 
> > > > Of course, if the other party breaches contracts, that's different. Nobody can write a contract that one side is bound by even if the other side breaches. But that's basic stuff.
> > > > 
> > > > Of course some of those commitments will fail to deliver or breach contract in other ways, and then again some of their suppliers will simply crash out of business when the Bank of Nvidia closes to new loans.
> > > > 
> > > > The problem is Anthropic has made _enormous_ commitments for things that they may not be able to use but will still have to pay for. It's basically at an unprecedented level (unless you include OpenAI as a precedent before Anthropic got into it even deeper)
> > > > 
> > > > Some of them are things like them having committed to buying a certain amount of compute from AWS. If they don't use all of it they have to pay the rest, non-cancellable. That is not something they can amend (though in part AFAIK it's backed by circular financing)
> > > > 
> > > > From what we know, the money they raised in their IPO would only cover next year's non-cancellable commitments, which stand at $71B. (The remainder would cover their likely Q4 2026 losses). If 2028 was the same, they have enough cash to get through that (not including quarterly losses)
> > > > 
> > > > They appear to be walking away from cancellable aspects of their SpaceX deal; I just read something about that today but I can't find where.
> > > > 
> > > > But generally they have $900B of commitments through to 2045. Over $700B of that cannot be cancelled/unilaterally amended according to Anthropic's S-1.
> > > > 
> > > > Over half of that comes due by the end of 2030.
> > > > 
> > > > https://www.fool.com/investing/2026/11/19/anthropic-s-amended-s-1-shows-usd901-billion-in-spending-commitments-here-s-how-much-flows-straight-to-spacex-and-when/
> > > > 
> > > > (Motley Fool because I didn't want to link to Forbes)

> > > > > **skybrian** (2026-11-26, https://news.ycombinator.com/item?id=50652617):
> > > > > ChatGPT tells me that based on the S-1, they had about $130 billion in cash already and the IPO proceeds (+$90B) and private placement (+$26B) bring that to well over $200 billion.
> > > > > 
> > > > > Contractual payments due in next 12 months are about $70.7B. I couldn't get a good sense of how quickly their obligations will go up in the following years.
> > > > > 
> > > > > Annualized Q3 revenue is $67.8B. So, reasonably profitable after perhaps 2x revenue growth?

> > > > > > **dofm** (2026-11-26, https://news.ycombinator.com/item?id=50652988):
> > > > > > Yes that's about the right cash figure I think.
> > > > > > 
> > > > > > They have enough cash to get their next 12 months paid for, but things get _very_ steep after that — another $400B is due before the end of 2030. It does not seem like that cash pile will get them much beyond the end of 2028.
> > > > > > 
> > > > > > And they are almost certainly going to have an awful lot more trouble raising any more money.

> > > > > > **skybrian** (2026-11-26, https://news.ycombinator.com/item?id=50656471):
> > > > > > How long the cash lasts depends very much on your revenue assumptions.

> > > > > > **dofm** (2026-11-26, https://news.ycombinator.com/item?id=50657641):
> > > > > > Also on your operating losses. If Anthropic keeps making a loss, it’s going to get deeply into that money; I think it’s clear that they will have to raise money again late next year.

> > > > > > **skybrian** (2026-11-26, https://news.ycombinator.com/item?id=50658995):
> > > > > > They made money in Q2 and lost money in Q3. For Q4, who knows?

**ttthkim** (2026-11-26, https://news.ycombinator.com/item?id=50650542):
In my experience running multiple coding agents, code generation speed is rarely the real bottleneck—keeping file ownership isolated and having deterministic tests to verify outputs is much harder.

**amluto** (2026-11-26, https://news.ycombinator.com/item?id=50650567):
Where’s the “multi agent” part?

I’m all for better tools. I’m all for tokens getting cheaper.  But sometimes the parallel algorithm takes more overall computation than the serial one, sometimes the parallel algorithm makes silly compromises, and sometimes the single agent is plenty fast.

Also, sometimes the problem is too much code and too little design.  When you fix your problems with more code, you might just be digging in deeper.

> **bbor** (2026-11-26, https://news.ycombinator.com/item?id=50650922):
> Multiagent is more about division of labor on a level we'd normally think about as happening in one mind, which in LLM terms comes down to not filling up the orchestrator's context up with all the little details and tool calls and such.
> 
> Like, you sit down to tackle a Jira ticket in 2019: how do you do it? For me (and ignoring TDD fanciness), it'd look something like: 1) Read the ticket closely, 2) Review related tickets, emails, reports, etc., 3) Search for the related code and make sure you understand its context & tests, 4) write out the spec (requirements) and plan (expected changes) in your own complete terms, 5) make some changes and test them, repeating until happy, 6) send it out for review, 6.5) respond to any comments and loop back to 6 if there are any, and 7) merge in line with CI.
> 
> That ran a little long even for a knowingly-insufficient example, but my point is simple: a single agent will/should be the _glue_ that manages that from end-to-end, without doing basically any of the tasks itself other than (1) and some verifications and/or debugging along the way. This is a huge save on Opus/Fable tokens, cause all the smaller steps can be Sonnet agents with shorter AGENTS.md headers, due to their small scope.
> 
> All that to say: it's still effectively serial! There are some parallel opportunities I suppose, but only when you explicitly opt in: say, sending out five additive searches for (2) for a problem with lots of history (internal or otherwise), or fanning out three competing implementations for (4) for a super open-ended problem.

> > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50650970):
> > What about the null hypothesis? Why can't the agent have the end-to-end context AND implement the change? Simply to save tokens? Are we sure we're saving tokens? Do we need to save tokens?
> > 
> > Sorry, I'm very curious.

> > > **IncreasePosts** (2026-11-26, https://news.ycombinator.com/item?id=50651108):
> > > Multi-agents probably use more tokens than single agents, because they need to coordinate. You also have  details like context caching which may stop working when you're spawning a bunch of new agents with unique contexts. What they do is make it easier to keep your context length in the sweet spot where it is useful while still tractable for the model.

> > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50651214):
> > > > This is my experience too. I often point towards the parallel computing craze and how the industry collectively learnt about the cost of putting it all back together.

> > > **majormajor** (2026-11-26, https://news.ycombinator.com/item?id=50651133):
> > > Last year a single agent would start to lose the plot relatively quickly if you weren't careful to manage the context yourself, and then start doing things you'd already corrected or redirected it about. Or even get into a loop.
> > > 
> > > This seems largely tuned out of the current models, and I'm not sure there's an advantage anymore. In particular, I've sometimes seen luck recently for asking the long-running agent to step back and do a outside-the-box thought experiment to see if there could be other angles to attack the problem from (such as when we've just added more and more code on top of code for a change). These days I'm finding those thought experiments need a lot of that context of what the story so far has been to find creative new but not-redundant-or-irrelevant ideas.

> > > > **amluto** (2026-11-26, https://news.ycombinator.com/item?id=50651154):
> > > > Current models (at least OpenAI’s and I imagine all the others) have a tendency to continue to believe their own context. I get _much_ better reviews by wiping the context than by using the context that wrote the code.

> > > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50651226):
> > > > > Interesting. I have mine test the service interface, don't bother at all with code reviews. Will consider introducing an overall "true up" task to see if this behavior has bit me.

> > > > > > **amluto** (2026-11-26, https://news.ycombinator.com/item?id=50651493):
> > > > > > Another thing to watch out for: recent models are very strongly tuned to “succeed” at their task. They are not necessarily tuned to evaluate whether the task is specified right or whether they have interpreted it usefully.
> > > > > > 
> > > > > > I find that I get a lot of code out of the models that comes with a test, passes the test, and does something that at least resembles the instruction.  And a good fraction is completely wrong if you step back at all and think about it.

> > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50651233):
> > > > Ah, nice. Yeah, this is my experience. This isn't to say I have a single agent go through all these steps in one go - but I do have one that is in charge of the code, writing the black box tests, and analyzing the telemetry before proposing a change to prod. For the other stuff, I do periodic pen tests, fuzz tests, etc.

> > > **bbor** (2026-11-26, https://news.ycombinator.com/item?id=50651679):
> > > Hmm. I guess the simple answer is that I did that exclusively for something like two months, but as it got easier (read: models got better, my policies & tooling got better at fitting me/my work, and I got better at this new skill), I gradually discovered that I could be stepping back more and more. In tangible terms, this looked going from:
> > > 
> > > _2026-07-26:_ There's ~12-16 multiplexed Kitty windows open at all times on my 49" ultrawide, most with agent TUIs in them. Maybe 4-8 would be active at any given moment on average (when I'm "in the zone" at least), each of which would be started manually with a description or (ideally) a reference to a Plane task ID. They'd close out tasks by themselves where possible, but in practice I had to do a lot of the verifying and closing out myself. Lots of time went into color-coding, naming, tracking, fixing collisions, asking for followups, etc.
> > > 
> > > _2026-11-26:_ There's one Kitty _tab_ (i.e. collection of "windows") open for each project I'm working on that day, each with one or _maaaaybe_ two active agent sessions via TUI (Claude, Droid) or GUI (GPT, Gemini, GLM). The vast majority of my time is spent in Sublime, writing relatively-long Markdown docs of three major types: A) initial prompts, B) replies to QUESTIONS.md files an orchestrator wrote for me, or C) replies to an orchestrator that thinks they finished but the work needs corrections, or even (very rarely) failed my code review.
> > > 
> > > Behind all that, the orchestrator is juggling the work I'm effectively handing to it in batches: decomposing it into a hierarchy of Plane tasks, finishing Specs and writing out Plans, spinning up lanes, catching workers' mistakes (usually regarding policy adherence, cleanup, or paperwork, but yes also sometimes correctness problems), answering worker questions and clearing technical blockers, coordinating in case of collisions, etc.
> > > 
> > > ---
> > > 
> > > I can say for sure that it's a lot less exhausting and a lot more fun/satisfying, but the headline is: I share your comendable skeptical mindset, but measuring definitive, exact answers to those questions is effectively impossible for those of us without F500 resources!
> > > 
> > > The best I can do is collect vague or potentially-misleading observations over time and try to intuit the direction myself. I suppose I can answer the final one definitively --yes; I run out every week!-- but that's it. (_EDIT:_ there's also theory that goes into it, e.g. "clearly the orchestrator doesn't need to have all the greps and zsh mistakes and long files that turned out to not be relevant in mind 40 minutes later, when it's validating the results against the spec and writing the wrap-up report". Any info _could_ be relevant I guess, but there's some obvious 99.5% truths, still.) This is because of a few things, I think:
> > > 
> > > 1. _Experiments:_ Tokens are at a premium and the tasks I'm concerned with are large, so runnning experiments with a semi-respectable _n_ is impractical.
> > > 
> > > 2. _Retrospectives:_ Trying to infer efficiency post-hoc is hard even if you keep good data, because the industry is changing so fast: harnesses update daily, personal policies & tooling change multiple times a week (tho slowing now...), model releases change the game entirely every ~month, model capabilities are jagged in ways that change every release (which makes it impossible to adjust for any differences reliably), etc. In short: the pool of comparable data is smaller than you'd think.
> > > 
> > > Maybe more important tho, on second thought, is same reason good engineering managers don't stress metrics or micromanage: it's kinda inherently hard to quantify efficiency (read: difficulty) and efficacy on small-to-medium scales. I guess that applies to experiments as well, in a way.
> > > 
> > > 3. _Measurement:_ "Are we sure we're saving tokens?" turns out to be a really hard to answer because "how much effort did we expend?" is surprisingly hard to answer. Of course you can trivially pull _a_ tokens spent number, but it's gonna be misleading without taking into account cached vs. unchached input, harness-specific differential-pricing schemes, peak times, quota usage ambiguity, etc. You can set up a system to (mostly-)mechanically crunch it all into a shared unit --for me, USD-- but that introduces a huge uncertainty factor.
> > > 
> > > 4. _Opportunity:_ Most controversially and greedily: Agentic engineering has unlocked so much productivity (both in terms of quantity and --in many but not all contexts-- _quality_) that dedicating a whole day to retrospectives or experiments feels much more costly than before, when it'd often be a nice break of sorts.
> > > 
> > > ---
> > > 
> > > _TL;DR:_ You'll be happy or distraught to know that your intuition to thoroughly test & justify each harness change is shared by the agents! Over time, though, I've learned to limit or even straight up deny those proposals.
> > > 
> > > _EDIT/TL;DR;II:_ Something important I left unsaid that justifies this long answer is that "getting better at this new skill" involves not-infrequent sessions where you ask too much of a single agent --orchestrator or otherwise-- and it either gets stuck, returns triumphantly with terrible results, or --god forbid-- returns triumphantly with _invisibly_ terrible results that you only find out about days/weeks later. So that's another reason you can't just tell an Fable 5.2 agent "serially clear the backlog by yourself, please", even if you set autocompact to ~333k to make token usage relatively comparable-ish. And you _definitely_ couldn't do it with a Sonnet 5.5 agent!

> > > > **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50651752):
> > > > I appreciate the thorough response! My intuition is that anyone doing agentic programming is running a token furnace, due to the compounding error of chained steps as well as the coordination tax of putting it all together. But it has been very difficult to make any progress here. So my null hypothesis ask is really - what's token spend and wall clock time of the process as designed versus token spend of single agent - both measured against the same criteria. But of course this is very easy to get tainted by even the session history itself.
> > > > 
> > > > I think this is maybe where benchmarking can help, what comes to mind is in Team Topologies when they found peer companies to benchmark against that did similar things.
> > > > 
> > > > Though honestly it might be impossible. How do you assess that your token spend is good or bad for a given problem class? Maybe this is a fun opportunity to ship something that gives a token spend per Leetcode... but those are largely not realistic problems either! Going to noodle on this a bit, feels like a fun experiment, sure people will cheat but it's easy to trim outliers.

> > > > **oidar** (2026-11-26, https://news.ycombinator.com/item?id=50652009):
> > > > Do you find that the orchestrators require different setups per harness/LLM provider? I can get Claude app to orchestrate really well, but Claude Code in the CLI and OpenAI's offererings don't keep up as well. Any hints?

**ilaksh** (2026-11-26, https://news.ycombinator.com/item?id=50650642):
You don't need to spend $1.7 million to get something like Grimm. Claude has built-in sub-agent capabilities. You can just tell it something like "spawn and coordinate/supervise sub-agents to efficiently manage the tasks I give you". The sessions it spawns will show info at the bottom of the terminal window.

Next time I am going to just use Opus 5.5 for the supervisor though. I think Fable 5.2 was mostly just a waste of money for that job. It didn't normally try to override the  Opus 5.5 workers or anything that generally justified the extra expense.

> **unrented7977** (2026-11-26, https://news.ycombinator.com/item?id=50650721):
> I go one step further and have Claude orchestrate my local LLM as a subagent simply by pointing it at the IP address of my server. Works great.

> **fny** (2026-11-26, https://news.ycombinator.com/item?id=50650786):
> You can also have Claude spin up other agents via tmux -- even from other providers.

> **conrs** (2026-11-26, https://news.ycombinator.com/item?id=50650911):
> Precisely. FWIW I've used Opus 5.5 for everything, including subagent orchestration. It has never done a poor job. I've never even bothered to try Fable - a sin I know.

> **IncreasePosts** (2026-11-26, https://news.ycombinator.com/item?id=50651090):
> I think the lengthy(/s) history of AI agents has shown that any capability or framework which a human thinks they can layer onto the agent to get better results quickly becomes subsumed by the agent itself. I notice no one talks about "prompt engineering" any more, even though 3 years ago people were arguing that prompt engineers are going to be the only ones with jobs in the future.

> > **dada216** (2026-11-26, https://news.ycombinator.com/item?id=50651802):
> > "prompt engineering", or better put "context engineering" is alive and well. Don't you have .MD files in you repo?

> > > **IncreasePosts** (2026-11-26, https://news.ycombinator.com/item?id=50659524):
> > > Sure, but no one pretends like you need some arcane knowledge to do this. Effectively you can give modern models a simple prompt and it can expand it out on its own to get high quality prompts

> > > > **dada216** (2026-12-01, https://news.ycombinator.com/item?id=50714222):
> > > > Yes and no.
> > > > There is stilo a size where the context is everything.
> > > > I would say past 25k loc you definitely need a lot of coordination to not get slop

> **mortsnort** (2026-11-26, https://news.ycombinator.com/item?id=50652051):
> I think when the author says mutliagent coding he means like thousands of agents, not some small scale Claude Code orchestration. The $1.7M spend is inference spend from Grimm running thousands of agents, not the cost of developing Grimm.

> **jvanveen** (2026-11-26, https://news.ycombinator.com/item?id=50652053):
> I haven't found any usecase for Fable as well. Most coding / research seem to be handled better by Opus. Isn't it that Fable is supposed to be better for research topics? Having a small session layer on top of the coding agent seems quite useful though, because sessions/agents (with their potential subagents) can easily collaborate on landing features and using build/test resources more efficiently. Something I let Claude cook to replace my CI: https://code.garage44.eu/jeroen/midas

> **asd88** (2026-11-26, https://news.ycombinator.com/item?id=50653187):
> Multi-agent gives you horizontal scaling though. I can have dozens of top-level “leads” (one per large project, not task), each managing dozens of concurrent worker agent sessions running in my company’s cloud infra. This wouldn’t be feasible to run locally with subagents.

> > **everforward** (2026-11-26, https://news.ycombinator.com/item?id=50654434):
> > I strongly suspect you could do that locally. Each agent is a negligible amount of compute, you could probably run thousands of them. Memory in a well-designed system is pretty low too.
> > 
> > Tool calls are the only bit that would consume real quantities of CPU and memory.
> > 
> > I would napkin math a decent laptop at 50ish agents and a good desktop at 100ish.
> > 
> > Ie it feels like enough agents that they’re probably faster than you.
> > 
> > I’ve honestly not seen a legitimate use for that large of a fleet. I’m also bearish on multi-agent fleets, though I do still see promise in multi-agent with specialties (each agent has its own tools, memory, etc and specializes in a subfield). An agent that does DB things, an agent that does frontend things, etc.

> > **ilaksh** (2026-11-26, https://news.ycombinator.com/item?id=50659149):
> > Yes it can help to have a shell or multiplexer around multiple Claude instances for that. I have my own which is Turbo Pascal style (runvnc/tvclaude on GitHub) but kind of basic. Or tmux or herdr.
> > 
> > Where I think that type of thing is more useful is running multiple providers at once like Antigravity and Claude Code instances in different windows. I haven't got to that yet with my client but there are several out there.

**dools** (2026-11-26, https://news.ycombinator.com/item?id=50650745):
The guy who writes Grimm must be doing the same coke as Steve Yegge

**preommr** (2026-11-26, https://news.ycombinator.com/item?id=50650804):
Multiagent coding is definitely not the future.

The models are smart and fast enough that you only need a single entrypoint for main work, and misc. setup for however you want to organize secondary tasks. The latter can be a dumb agent that loops to find small issues, monitors reported issues, does chaos monkey, and whatever else. Low effort, but also low-risk stuff that gets cleaned up and mostly accessed by a single agent. If I need to interact with it, I can get the agent to create a dashboard, or whatever else.

The more people mess around with complex setups, the more it distracts from creating simple domain models of the actual problem that requires actual human thinking to problem solve.

**g_a_a_s** (2026-11-26, https://news.ycombinator.com/item?id=50650896):
I have a silly harness I made that can run sub agents and direct many instances of itself to complete a task. It has so far,probably cost about $100 in tokens to build. 
It also improves itself over time by analyzing the outcome of the sessions it ran for the day in a nightly cron.

Being fully transparent its main use is to be bossed around by a claude instance.

I really want to consume the drugs these people are to come with the spend needed to create anything useful.

**petesergeant** (2026-11-26, https://news.ycombinator.com/item?id=50650897):
This is a bad article by an otherwise reliable author.

**conrs** (2026-11-26, https://news.ycombinator.com/item?id=50650898):
While I enjoy discourse here, I wish just once one of these articles will show the outcome.

I have many software engineer friends. They have all built software factories. None of them have used them to build software that is not explicitly in service of the factory.

I could get into the mathematics and token burn side of this, but there is an easier concept to grok called the theory of constraints. Here the bottleneck is either your ability to comprehend the changes or your users ability to understand them without you breaking the product. Neither of those are served by even more coding.

**octoberfranklin** (2026-11-26, https://news.ycombinator.com/item?id=50650934):
_Situational Awareness begins with an excellent line: “You can see the future first in San Francisco.” I consult on software development for the eponymous hedge fund. They showed me Grimm, which is their internal orchestrator for modern coding tools._

This guy is holding up as his prime example the codebase of an FTX-alumni-founded hedge fund that famously imploded with $35 billion in losses four months ago, requiring a rescue by Citadel to prevent a disorderly liquidation.

https://en.wikipedia.org/wiki/Situational_Awareness_LP#Situational_Awareness_hedge_fund

Um, yeah but no.  I am not gonna go near anything Leopold Aschenbrenner has touched, ever.

**xiaodai** (2026-11-26, https://news.ycombinator.com/item?id=50650961):
my question is this, why does it have to be multiagent? why can't one agent be good enough?

> **arach** (2026-11-27, https://news.ycombinator.com/item?id=50661213):
> different agents typically come with different cost/speed/capabilities. Currently for example Opus 5.5 is much better at design tasks and very token efficient. But Neon came out with a really solid profile as well and sometimes even more pleasant than Opus. Sol and Luna are beasts at computer use. And so on.
> 
> Add to that the whole data and training profile might vary vastly so Astra might struggle at different things vs Fable.
> 
> The question is super valid though. If the model RSI to orders of magnitude better, they might saturate these nuances and the whole thing will be moot

**gavmor** (2026-11-26, https://news.ycombinator.com/item?id=50651098):
The future? I've been doing things this way for over a year now; the purpose of multiple agents is discrete a) RAG knowledge bases, and b) context windows.

One agent is steeped in the libraries' documentation, another in the codebase's ADRs, and a third in user personas.

Or one in the latest Lean drops and another in music theory. The "work" is like a candle, dipped in one session, then another.

The confluence of themes isn't something I would strictly trust agents to negotiate themselves, or maybe I haven't found the right harness—I use `aoe` for a lot of this, but it's still quite semi-manual.

I did use Munder Difflin for a minute; it was completely opaque and I hated it. Maybe time to try it again.

**avinoth** (2026-11-26, https://news.ycombinator.com/item?id=50651101):
Multiagent is no similar to a multi-team or multi-people collaboration. For every developer you add to a project, you add a small delta of additional work to co-ordinate, that wouldn’t have required otherwise. So much so, we have entire functions and roles whose exclusive job is to co-ordinate understanding.

With multi-agent you run into the same problems, and for worse, the context needs to be spoonfed and iterated on continuously. And it’s pretty evident that Human in the loop setup consumes less token as compared to letting agent ruminate. And you also get an understanding of what is being built.

I don’t understand this fascination towards velocity. On one hand we’re racing to automate it end-to-end as much as possible, skipping reviews. On the other hand, we’re getting new attack vectors opening up, where a compromised developer access lets them push code to production- because no one’s reviewing it.

**driverdan** (2026-11-26, https://news.ycombinator.com/item?id=50651128):
For the naysayers, keep in mind that we are a minority. Most people are not even using LLMs, let alone using complex custom multi-agent orchestration. If you're not already doing this you may feel like you're being left behind. You're not.

The first time you have something orchestrate a multi-step task using multiple agents with a good result it's like magic.

ChatGPT is going to turn four in five days. Four!!! This stuff is moving _incredibly_ fast.

> **dada216** (2026-11-26, https://news.ycombinator.com/item?id=50651820):
> Attention is all you need is from 2017.

**asd88** (2026-11-26, https://news.ycombinator.com/item?id=50653124):
Multiagent coding is the present. Where has the author been this year?

**bnh** (2026-11-26, https://news.ycombinator.com/item?id=50653610):
The bottleneck as i see it is at the checking phase. If the code we generate is meant to be used by humans, you ultimately will need some form of QA by humans. And that doesn't scale

**JustFinishedBSG** (2026-11-26, https://news.ycombinator.com/item?id=50654158):
I can't help but find it slightly funny that (mostly) the exact same people who used to very loudly proclaim, "You can't make a child in 1 month with 9 women," are now just as loudly pushing insane, token-guzzling, multi-agent workflows.

So, can you improve throughput by putting more "people" to work on the same subject, or what?

I have my own opinion on the subject (which may very well be incorrect), but I can't help but smile at the fact that, whatever is true, it means those people are incompetent:

Either they were correct before and are incompetent and wasteful now, or they are correct now and they were incompetent and lazy/incapable of cooperation before.

> **keeda** (2026-11-26, https://news.ycombinator.com/item?id=50658450):
> I’m not quite sure they were the same people but the two perspectives are not incompatible, and in fact logical if you consider the principle underlying their initial Mythical Man Month-based argument: coordination costs.
> 
> Adding more people does not scale velocity linearly because these people must coordinate to work towards their shared goals, and even with efficient communication structures, the ”Conway Overhead” scale superlinearly.
> 
> Those costs evaporate when there is only one person driving multiple agents (which are the “people” in TFA.) Agent swarms coordinate much faster than humans can imagine, and do not have the hurdles that people have, like lack of specialization or vested interests like career growth,
> 
> There are new costs for sure, mainly ensuring things don’t go off the rails, but TFA covers that aspect, and that is the frontier to be developed. Coordination costs sneak back in the moment there are more people, but if you consider that each person does the work of multiple teams, or heck, entire departments, the velocity is insane, and probably more than justify these insane token guzzling schemes.

**thefz** (2026-11-26, https://news.ycombinator.com/item?id=50654352):
>  was fairly obvious, almost immediately, that the production function of software engineering had fundamentally changed. (Some very talented engineers disagreed. They were wrong.)

LOL

**1236hga** (2026-11-26, https://news.ycombinator.com/item?id=50655038):
Patrick, your historical posts were great. It is sad that you are being used for advertising now. I'm sure the agents can code a Bingo Card Creator.

**xnx** (2026-11-26, https://news.ycombinator.com/item?id=50655100):
Tldr, but multiagent coding is the present. Antigravity has a /swarm command that will use a big/smart orchestrator to plan and delegate to many smaller/cheaper/faster sub agents.

**arach** (2026-11-26, https://news.ycombinator.com/item?id=50657634):
I fully agree that the future is multi multi. And also deeply believe that as software eats the world goes, agents eat the tasks and that's is well beyond coding and I think there will need to be a set of successful bridges between the Grok Bot / Claude Tag view of the world and the Claude code + Codex + managed agents view of the world.

I've been working on many ideas around this and shared a few around https://openscout.app and love seeing the experimentation around this problem space
