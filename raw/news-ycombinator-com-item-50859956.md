---
title: "Ask HN: Why doesn't Anthropic ship a software factory?"
source: https://news.ycombinator.com/item?id=50859956
author: memjay
date: 2026-12-11
fetched: 2026-12-16
type: forum-thread
status: compiled
source_method: hn_algolia_api
points: 110
comments_fetched: 142
compiled_to:
  - wiki/criticisms-and-open-debates.md
  - wiki/economics-org-change-and-the-human-role.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/what-is-a-software-factory.md
compiled_date: 2026-12-15
---

# Ask HN: Why doesn't Anthropic ship a software factory?

Hacker News thread posted by memjay on 2026-12-11 (110 points). 

## Post text

A lot of enterprises, startups and individuals are building their own version of a software factory. Everyone is re-inventing their own ticket to code system with more or less success.

Why doesn’t Anthropic release a software factory subscription? For example a cloud or maybe even local tool that product managers, engineering manager and engineers can use collaboratively to automate the engineering process?
They must be working on something like this and they could win a lot of people over. Most companies are already bought into Claude Code with access to all of their data. Subscribing to the Claude Factory would be an easy upsell if it works well enough.

## Comments

Comments are claims by their authors, not checked. Nesting is shown with quote depth.

**maxrev17** (2026-12-11, https://news.ycombinator.com/item?id=50860030):
They could, and it would use up shit loads of tokens. But it doesn’t work. That’s why. If it did they’d have built and shipped one.

> **memjay** (2026-12-11, https://news.ycombinator.com/item?id=50860409):
> That’s what I am wondering too. Our company just laid off half of their engineers and rebranded the others as product engineers.
> 
> We all have to use our software factory and there is a lot of effort going into building this thing.
> 
> But I can’t imagine that it’s worth it. So much “engineering” time spent here instead of on the actual product. Meanwhile Anthropic could come around with a software factory at any moment.

> > **eqmvii** (2026-12-12, https://news.ycombinator.com/item?id=50869758):
> > This has been my experience too. The bottleneck just isn't writing code anymore, so optimizing for EVEN FASTER code writing seems a little off to me.

> > > **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870115):
> > > YES, thanks for basically summarizing my thoughts that I had for the last few weeks.
> > > 
> > > None of our customers ever asked for more features. They want better stability, more quality and generally a well rounded product. Moving faster will not result in those qualities. I think the opposite is true. Moving slower with more effort spent on details will actually improve the product. Listening to customers and building a comprehensive vision for the product instead of directly pushing every customer request into the product would help too.

> > > **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873200):
> > > unless you consider that it can be used to optimize for EVEN CHEAPER code. Then it makes a lot of sense.

> > **maxrev17** (2026-12-13, https://news.ycombinator.com/item?id=50881414):
> > Yeah and faster coding isn’t needed we just went months to days with a normal harness and sota model. For us our clients can’t keep up with their understanding of what we’re building they cannot go on the journey anymore around their other role activities. So even if it does work it would be for very specific things involving only technical people.

> **ex-aws-dude** (2026-12-12, https://news.ycombinator.com/item?id=50861437):
> How does it work to solve these math problems with swarms but not building software?

> > **lubujackson** (2026-12-12, https://news.ycombinator.com/item?id=50861796):
> > The same way it can decode a binary and rebuild a complex game as a web app - it has clear and consistent criteria.
> > 
> > Most company software interacts with the world, has infrastructure and scaling concerns, data issues, a multitude of libraries it is built on each with their own security and product updates, etc. Not to mention any new features or client requests - all of that needs to be communicated to an LLM while the code is in flight and being used.

> > **SpicyLemonZest** (2026-12-13, https://news.ycombinator.com/item?id=50872979):
> > If Terence Tao says "OK, cool, but I don't think this proof is useful in and of itself", you've still solved the math problem.
> > 
> > If your customer's CTO says "OK, cool, but I don't think this program is useful in and of itself", you haven't built the software.

> **gavinray** (2026-12-12, https://news.ycombinator.com/item?id=50867294):
> It's worked where I work.
> 
> In fact our entire platform was dogfood-built using software factory from inside our own app [0], so we had to solve the pain points our users would face pre-emptively.
> 
> [0]: https://promptql.io/

> > **Grombobulous** (2026-12-12, https://news.ycombinator.com/item?id=50869803):
> > I love how this product docs immediately contradicts the very first landing page value proposition of replacing Slack.
> > 
> > The docs say you hook it up to Slack and can use it from within Slack, so you’re not actually replacing Slack with this product.
> > 
> > Unless you’re directly saying this product can do a video call with screen sharing then it can’t replace Slack.
> > 
> > Not to mention the horrendous lack of screenshots and visual examples of what this thing actually does.
> > 
> > Glad you’re all in a “flow state” though lol

> > **roncesvalles** (2026-12-12, https://news.ycombinator.com/item?id=50870031):
> > Correct me if I'm wrong but this is basically a feedback form for dogfood users that feeds into an LLM prompt?

> > **sky2224** (2026-12-13, https://news.ycombinator.com/item?id=50872991):
> > If there's anything I've learned about this AI hype, it's that I should add gradient arrows to make it seem like my product is doing some serious shit.

**proc0** (2026-12-11, https://news.ycombinator.com/item?id=50860277):
We don't know what the architecture of their "models" is. I'm sure there is an underlying model that they call Claude but do we know how they expose it, i.e. with what harness or surrounding software? I would assume they are using more sophisticated things than factories.

**rf15** (2026-12-11, https://news.ycombinator.com/item?id=50860323):
Because this whole LLM stuff is amazing but does not work as good as they advertise.

**snisarenko** (2026-12-11, https://news.ycombinator.com/item?id=50860458):
Hmm ... I think you are on to something

What if we take this thinking further.

What IF instead of selling "magical orb tokens" that totally "increase productivity" and "replace software engineers" ... they keep these tokens for themselves.

And then they use these "magical tokens" to build all the worlds software themselves with "100x productivity TM", and capture all the profits and productivity for themselves .... surely that should take of care of the $80B of the losses they incur every year ...

Wait a minute ??? Why haven't they done this already ... hmmm

> **bayarearefugee** (2026-12-11, https://news.ycombinator.com/item?id=50860716):
> > What IF instead of selling "magical orb tokens" that totally "increase productivity" and "replace software engineers" ... they keep these tokens for themselves.
> 
> Anthropic _already_ uses 70% of its compute internally (presumably mostly training future models).
> 
> And I don't think it would be surprising that if regulations or general industry agreements pressure them to slow/halt work on future models (which seems increasingly likely to happen at some point in 2027) that a lot of the tokens going into frontier model training get redirected into Anthropic suddenly becoming a competitor to a lot of people who are currently their customers.
> 
> I mean, what else are they gonna do with all that internal compute if/when it isn't churning out the next frontier model?

> > **snisarenko** (2026-12-11, https://news.ycombinator.com/item?id=50860868):
> > My post was sarcastic, a subtle reference to the classic Software Engineering paper (No Silver Bullet - https://www.cs.unc.edu/techreports/86-020.pdf)
> > 
> > But I will give you a serious answer for your comment
> > 
> > > Anthropic already uses 70% of its compute internally (presumably mostly training future models).
> > 
> > If the software productivity results from their LLMs are as grand as Anthropic advertises, it makes no buisness sense to sell the other 30% to the open market. They should be using that 30% to out compete the existing software companies and build profitable software at 1% the cost (i.e. the 100x productivity gain). Especially considering they are losing $80B per year.
> > 
> > TLDR. The metaphor here is that Anthropic is a course bro on youtube, standing next to a rented Lamborghini saying, YO i totally got a secret inside trading strategy that is making me millions, but instead of keeping it for myself and taking all these profits, ... I am kind enough to share a "course" for how to do this yourself ... just pay me $1k, Trust me bro.
> > 
> > > And I don't think it would be surprising that if regulations or general industry agreements pressure them to slow/halt work on future models (which seems increasingly likely to happen at some point in 2027) that a lot of the tokens going into frontier model training get redirected into Anthropic suddenly becoming a competitor to a lot of people who are currently their customers.
> > 
> > Why haven't they already done this with the other 30% of their LLM compute, instead of selling it on the open market.

> > > **Atotalnoob** (2026-12-12, https://news.ycombinator.com/item?id=50862724):
> > > Hard part was never software, it was business logic, domain knowledge, and regulatory.
> > > 
> > > I worked at a very large bank who flouted that they would never a new competitor because it would (using their words) “take hundreds of years” for a competitor to jump through the regulatory hoops to compete.
> > > 
> > > Look at Google and Amazon, they have flirted with getting into truly regulated industries like pharmacy’s and healthcare, but never really did much in there because it’s not as simple as a web app.

> > > > **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870181):
> > > > True. But business logic, domain knowledge and regulatory were all represented through the code we wrote. 
> > > > That’s what code is for. It’s basically a very detailed description and abstraction of the business/domain.
> > > > 
> > > > Now that we no longer protect this specification but let agents roam in it and let them change anything they want, we are loosing this accuracy. I think software factories will destroy this knowledge and nobody will have a complete and most importantly precise picture (not even the software itself).

**crushoney** (2026-12-11, https://news.ycombinator.com/item?id=50860682):
For me, it is clear that the final solution will become a global standard and ultimately prevail

**moogly** (2026-12-11, https://news.ycombinator.com/item?id=50860723):
Because they'll make a lot of money selling the tokens used to build these "software factories", and they can just stick Claude on reading the session logs and pick the best things these companies came up with and productize it later. Call it double-dipping I guess.

**vrganj** (2026-12-12, https://news.ycombinator.com/item?id=50861224):
Because they're the tech equivalent to the guy selling "how to get rich quick" courses online.

> **qprofyeh** (2026-12-12, https://news.ycombinator.com/item?id=50861298):
> Apt description. Another close one would be “don’t get high on your own supply”

**AndrewKemendo** (2026-12-12, https://news.ycombinator.com/item?id=50861515):
I was CTO of a software factory with real human engineers called Kessel Run.

Yes its the same premise, there isn’t anything functionally different about what is being proposed with AI software factories other than who writes the code which was never a bottleneck.

I promise nobody is going to be able to create an automated one that produces quality software anytime soon

You can watch the talk about it here:

https://m.youtube.com/watch?v=gJYzySN4iYo

> **poslathian** (2026-12-12, https://news.ycombinator.com/item?id=50861901):
> Bookmarked to watch sometime soon. Looks very interesting. Beforehand, can you explain why the logic of your conclusion (7 years ago) isn’t changed by LLMs?

> > **AndrewKemendo** (2026-12-12, https://news.ycombinator.com/item?id=50862036):
> > Because the problems to solve are power structures, embedded incentives, and aligning individuals and organizations.
> > 
> > Software is the measurable output from the process of aligning users, developers and engineering technologies aka “software engineering”
> > 
> > Ultimately, for anything other than a trivial product, the code is the most ephemeral part and should be changing and evolving. Rarely does bad code lead to a product failure, I’m not sure of any products that failed due to bad code alone.
> > 
> > “Bad” code almost always originates in “bad” organizations

> > > **JojoFatsani** (2026-12-12, https://news.ycombinator.com/item?id=50862492):
> > > Conway’s Law

> > > > **AndrewKemendo** (2026-12-12, https://news.ycombinator.com/item?id=50862635):
> > > > You got it
> > > > 
> > > > I had a student demonstrate the power of a reverse Conway maneuver in one of my old courses:
> > > > 
> > > > https://youtu.be/uPRGvWp9-Cw

**conception** (2026-12-12, https://news.ycombinator.com/item?id=50863256):
They are? Claude Design, artifacts, Claude docs etc. https://claude.com/resources/articles/explore-artifacts just launched two days ago.

Perhaps it’s different from the software factory you imagined but they are giving lay users the ability to deploy software.

> **locknitpicker** (2026-12-12, https://news.ycombinator.com/item?id=50869591):
> > They are? Claude Design, artifacts, Claude docs etc. https://claude.com/resources/articles/explore-artifacts just launched two days ago.
> 
> What a strange assertion. Those are hardly components of a software factory, let alone one. Vanilla LangGraph is more a kin to a software factory than this.
> 
> > Perhaps it’s different from the software factory you imagined but they are giving lay users the ability to deploy software.
> 
> What an odd little statement. No, that's nothing close to a component of a software factory. GPT4.1 could run terraform apply but that hardly meant it was a software factory either.

> > **alwa** (2026-12-12, https://news.ycombinator.com/item?id=50869831):
> > Gp’s examples were the sort of thing I thought we were talking about too. What is an example of the thing you’re calling a “software factory”?
> > 
> > I’m not familiar with the term of art, and it rings super weird to my ears. Akin to calling a doctor’s practice a “healthcare factory.”

> > > **vasco** (2026-12-12, https://news.ycombinator.com/item?id=50869914):
> > > What they mean is some sort of jira-lite UI where they write something like "the expert engineer works on the tickets" and so on and they see the tickets move on the board and code getting deployed. It's hype, none of that will be needed, as with most AI hype it'll all be proven useless within the next 2-3 model gens.

> > > **embryCODE** (2026-12-12, https://news.ycombinator.com/item?id=50869939):
> > > It's another layer of abstraction above something like Claude Code. It goes something like this:
> > > 
> > > - Type your idea into a chat box
> > > - The "factory" quizzes you on your idea and clarifies until you have something like a PRD that can be acted upon
> > > - The factory makes a technical implementation plan on that PRD
> > > - The factory spins up subagents to implement the plan
> > > - Rinse and repeat and iterate until you have working code that has been proven and quality tested
> > > - That code is deployed somewhere and is ready for public consumption
> > > 
> > > Basically everything that a software engineer used to do is now done by the "software factory." Idea people (Product people or entrepenuers or just anyone) have an idea, skip the software engineer, and have a deployed product.
> > > 
> > > Some of the best engineers at my company are building one right now and we are all being encouraged to use it. It's scary.

> > > > **skybrian** (2026-12-12, https://news.ycombinator.com/item?id=50870340):
> > > > I think I do something fairly similar informally by asking the agent questions about how it would implement a feature, asking it what the commits should be, and then saying "go ahead." It then farms out each commit to a subagent.
> > > > 
> > > > I used to ask it to write design docs but don't bother anymore.
> > > > 
> > > > It seems like subagents are all you need?

> > > > > **fy20** (2026-12-13, https://news.ycombinator.com/item?id=50872302):
> > > > > I feel mostly the same way. The original software factories where you have agents dedicated to different human roles were needed at the time, because models were limited. They needed lots of hand holding and guardrails to keep them on task. But today SOTA models are good enough that a good prompt often gets you 90% of the way there.
> > > > > 
> > > > > Still, I think the harnesses could do a bit more to improve this. You need deterministic tests too (unit tests, linting, security, e2e) and unless you explicitly tell models to do this they won't out of the box. Skills and agents.md can coerce them into doing this, but it is still often hit or miss. If one part can't be run the agent will just ignore it and move on, and not mention it couldn't actually browser test the change.
> > > > > 
> > > > > An app which I feel does this really well for 3D printing is nurb [0], give it a prompt, it'll ask some questions then keep refining a 3D model until it's done. It has a set of deterministic rules which make sure that the model is actually 3d printable.
> > > > > 
> > > > > [0] https://github.com/Shpigford/nurb

> > > > > > **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873178):
> > > > > > A software factory reaches its end state when you can fully take humans out of the loop. Doing that requires quite a sophisticated control apparatus. I think most people are aiming way too low. Some people think it's probably not possible to do this, but it is.

> > > > **otterley** (2026-12-12, https://news.ycombinator.com/item?id=50870579):
> > > > Sounds a lot like what Kiro does out of the box already. https://kiro.dev

> > > **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873167):
> > > A software factory is a new thing. It's basically a control structure which automates the entire human engineering teams work. Imagine zero humans in the loop and what you would need to do be able to trust that not to completely wreck things or go to shit. In practice each portion has varying levels of autonomy that can change independently, but the end state goal is full auto for all the things while operating stably long-term.
> > > 
> > > For a good high level overview of what it actually is see:
> > > 
> > > - https://www.youtube.com/watch?v=c3Zw3I_aowU
> > > 
> > > - https://www.youtube.com/watch?v=O_zcc6Xl12g

> > **marssaxman** (2026-12-13, https://news.ycombinator.com/item?id=50876865):
> > What exactly do you mean by the term "software factory"? This is not something I have heard before.

**rafpie** (2026-12-12, https://news.ycombinator.com/item?id=50865225):
My guess is that everyone has different needs, so you have all the tools; the question is how you want to use them. There is no silver bullet.

**hyunki** (2026-12-12, https://news.ycombinator.com/item?id=50866518):
That's basically the same question as why Google doesn't just take over all of SaaS. They have the hardware, strong models, and a world-class software and deployment team. Or why doesn't the axe and Jean making companies mine all the gold mines in the world?

When it comes to building a software solution or a company, there is a lot more to it than just the product. In fact, building the product has arguably always been the easier part — getting the right data, persuading clients, figuring out distribution, and winning investors are the harder jobs.

> **Meterbell** (2026-12-12, https://news.ycombinator.com/item?id=50868593):
> Yeah, building was the easy part for me too. I’m solo and pretty new to software, I built a Slack app with Claude Code. Then I spent 10 days posting and got 41 ad clicks… and zero installs. What surprised me most is I thought I’d just show it to 20 engineering leads, but when I looked at my list I only had one name

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50869076):
> My question wasn’t whether Anthropic could build all software the world needs. I agree that they can’t. 
> But, they could ship the “best” software factory and sell it to other companies which can build their software with that factory. Those companies have the time and domain knowledge. Then they can either run without an engineering team or with a very small one.

> > **logicchains** (2026-12-12, https://news.ycombinator.com/item?id=50869439):
> > >But, they could ship the “best” software factory and sell it to other companies which can build their software with that factory.
> > 
> > That's like asking why the world's biggest machinery company doesn't just build one really good car factory and sell it to all the companies making cars. The name "factory" should give you a hint; are all factories the same? No! Similarly there's no reason to think that a single software factory design would be optimal for all companies making software.

> > > **Grombobulous** (2026-12-12, https://news.ycombinator.com/item?id=50869675):
> > > But in theory we have two advantages that makes this concept a lot different than a physical factory:
> > > 
> > > 1. It’s all intangible software without any physical real world footprints
> > > 
> > > 2. Unlike a “factory in a box,” this is software that a supposedly “super intelligent” system can nearly instantly customize to any need.
> > > 
> > > I think the flaw with this idea is more of the paradox of what it would mean for the product to exist. The mere existence of such a thing means it’s both infinitely valuable and completely valueless at the same time.
> > > 
> > > To go back to the “factory in a box” concept, how could Ford and GM continue to exist if any company could nearly instantly get a car design and factory with so little effort?
> > > 
> > > We could say “wow that’s amazing for Ford and GM, they can lay off all their engineers and line workers” but then the problem is now their advantages have been removed. Those engineers and designers and factories were barriers to entry for competitors. Why am I giving Ford any money if they’re reduced to a logo and nothing more?

> > > **zaphirplane** (2026-12-12, https://news.ycombinator.com/item?id=50870338):
> > > That is a bad metaphor and has nothing in common with the topic
> > > These companies sell coding agents and the question is about a feature for the product that many people are trying to replicate with AI slop projects

> **bjornsing** (2026-12-12, https://news.ycombinator.com/item?id=50869349):
> > In fact, building the product has arguably always been the easier part — getting the right data, persuading clients, figuring out distribution, and winning investors are the harder jobs.
> 
> Depends on the product.

> **ares623** (2026-12-12, https://news.ycombinator.com/item?id=50869519):
> Because that's what they sold investors on?
> 
> https://ca.finance.yahoo.com/news/anthropic-claims-30t-ai-market-165410484.html
> 
> > Anthropic claims $30T AI market (just 12x the entire tech sector combined)

> **alpineman** (2026-12-12, https://news.ycombinator.com/item?id=50869698):
> And Google still can’t do the product right

**hdndjsbbs** (2026-12-12, https://news.ycombinator.com/item?id=50869354):
Cynically, they want to advertise that their AI _could_ replace all software developers, but they don't want to prove it. Right now AI valuations bake in the assumption that software factories are coming. If a big lab publicly failed there is only downside for them.

> **Grombobulous** (2026-12-12, https://news.ycombinator.com/item?id=50869491):
> Basically this. Again, from a cynical point of view, the whole AI industry value prospect is something of a paradox.
> 
> AI is simultaneously this existential threat that will put us all out of work but at the same time it isn’t actually able to fully replace any software teams yet and it doesn’t seem like the frontier labs are doing that even with their unlimited access to experimental and unreleased models. 58 open roles on the Anthropic careers site in the engineering department!
> 
> Put another way, Anthropic can’t sell you what it’s saying will inevitably exist: AI will trivially build any software with minimal human interaction and very little time investment. Assuming that’s true, who is their customer? If that product exists, software is worthless. You wouldn’t run a company that just buys this SaaS software factory from Anthropic and resells the software that comes out as output.
> 
> Then you get into the whole beaten-to-death discussion of how software companies survive if the entire professional class of knowledge workers that primarily works on the computer has just been made obsolete. E.g., HCP Enteprise is sold as a per-seat license but all their customers just fired all their engineers and the HCP software can be cloned in a one-shot prompt by Anthropic’s magical software factory software. The paradox is that this software factory is simultaneously immensely valuable and valueless.

> > **thatjoeoverthr** (2026-12-12, https://news.ycombinator.com/item?id=50869517):
> > > just buys this SaaS software factory from Anthropic and resells the software that comes out
> > 
> > Interesting parallels with drop shipping.

> > > **Grombobulous** (2026-12-12, https://news.ycombinator.com/item?id=50869549):
> > > That’s a _very_ interesting thought.

> > > **gitgud** (2026-12-12, https://news.ycombinator.com/item?id=50870548):
> > > Also parallels to 3D printing junk and selling it at farmers markets…

> > **Buttons840** (2026-12-12, https://news.ycombinator.com/item?id=50869690):
> > The cherry on top is if the economy shifts to solving physical problems, like making housing affordable, that also collapses the economy (see 2008).

> **kypro** (2026-12-12, https://news.ycombinator.com/item?id=50869555):
> I don't think it's this personally. This wouldn't "prove it" anymore than showing off the SWE benchmarks of their latest model.
> 
> I think the main reason is that appearing to be competing in too many verticals is likely just a bad strategy. Suppliers generally don't compete with their customers because they risk their customers switching to another supplier.
> 
> Additionally, it's not clear to me if Ant would even make more money by replacing a team of say 100 people with 1 product. For now they need the humans at these companies for the subscription seats.

> > **noosphr** (2026-12-12, https://news.ycombinator.com/item?id=50869574):
> > Benchmarks are useless garbage.

> **marginalia_nu** (2026-12-12, https://news.ycombinator.com/item?id=50869658):
> Wouldn't this be bad for their valuation though?
> 
> The more capable the models become the fewer licenses you'd realistically need to build and maintain software.  Competent programming is the art of finding small and precise modifications after all. Given this happens in a competitive context with open weight models ~ months behind, raising prices 1000-fold to account for the entire organization reducing down to a single CTO isn't really an option either.

> > **baq** (2026-12-12, https://news.ycombinator.com/item?id=50869880):
> > Of course they know this; Dario wargamed this to death years ago. Why do you think they’re moving to wet labs now? Why does OpenAI do robotics? Why are recent frontier models good at CAD? Etc.

> **locknitpicker** (2026-12-12, https://news.ycombinator.com/item?id=50869672):
> > Cynically, they want to advertise that their AI could replace all software developers, but they don't want to prove it.
> 
> Is it "don't want to" or "can't"?
> 
> I still recall the pathetic display that was Anthropic's wild claims about ffmpeg, and the backtracking and mitigation that followed. If they had anything to show for, they'd be showing it off already. I mean, just look at all the wild claims of their own git commit throughput, and all this talk about git being a bottleneck. Their speed is so massive that no deliverable or output is presented.

> > **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870022):
> > This is what I noticed too. At my company we are pushing more code than ever before but the same stability and quality issues exist and we are not shipping more features than before.
> > 
> > My guess is that we are not building good systems anymore so new features actually take longer to develop because the basis is not there to support them. And why don’t we do it? Probably because of the pressure to work on more and more features in parallel.

> **daveguy** (2026-12-12, https://news.ycombinator.com/item?id=50869840):
> It's not that they _don't want to prove it_. It's that they _can't prove it_.
> 
> Edit: didn't see this response before I posted my own repsponse.  If you agree, upvote this one instead.
> 
> https://news.ycombinator.com/item?id=50869672

**bjornsing** (2026-12-12, https://news.ycombinator.com/item?id=50869383):
I saw an ad for a software factory from Grok the other day. Maybe Anthropic's version is coming. Or maybe they just want to build it into Claude, behind the scenes, and not make a fuzz about it.

**un_montagnard** (2026-12-12, https://news.ycombinator.com/item?id=50869404):
Because they already do have one. A software factory is nothing but triggers and remote agents.

> **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873301):
> This is such a bad take. It's like saying driving a car only requires wheels and an engine.

**j45** (2026-12-12, https://news.ycombinator.com/item?id=50869495):
Because building such a factory has to come from people who have implemented software sucessfully in industries, not from a research outward approach.

**mr_roboto** (2026-12-12, https://news.ycombinator.com/item?id=50869510):
The best product would let you pick your models so even of Anthropic does it eventually it will subsumed by an open source project.  As is, working as a software dev, it near seamlessly integrates into any workflow you want.  I use it with Jira with great results.  I routinely spin up a couple dozen sessions each off a card and that approach by itself is effectively a software factory.

**high_5** (2026-12-12, https://news.ycombinator.com/item?id=50869514):
To make a product is less then half the story today. Then you have to sell it.

**xnx** (2026-12-12, https://news.ycombinator.com/item?id=50869520):
"software factory" is a buzzword for "thought leaders" to signal how "advanced" they are.

**tedtimbrell** (2026-12-12, https://news.ycombinator.com/item?id=50869533):
Kind of a clue that software factories don't work well at present

**nickzelei** (2026-12-12, https://news.ycombinator.com/item?id=50869561):
They are, and it will come with time. 
Look at the time difference between the release of OpenClaw and then the major providers finally shipping their first party variant of it.

They’re still building the fundamental pieces and eventually when the product is polished, theyll ship the labeled product. 
Today you see them shipping the fundamental pieces with managed agents, etc. building blocks now, polished product later.

**applicanofbeans** (2026-12-12, https://news.ycombinator.com/item?id=50869562):
First and foremost, Anthropic isn't a software company.

Second, people have been inventing these abstractions over and over again every few months. "Software factory" is the current flavor of the month but there's little to show it is _the future_. A software factory is based on the premise that building more software is a good thing. Software, though, is a means to an end. If we invented a Replicator as in Star Trek, would every warehouse operator replicate tens, hundreds or even thousands of fork lifts? Would they build infinitely more warehouses?

Reducing the cost of producing software hasn't changed the fundamental value of software, it has changed the cost of creating it. Producing more software was never the roadblock... we can see this playing out in reality, where is the economic value coming from all this new software? Which companies have been revolutionized? Look beyond the people using software factories to build software factories that build software factories and you'll see very little change.

The way that AI will revolutionize business software over the long term is in very boring ways, i.e: software will get better, not more.

> **ChrisMarshallNY** (2026-12-12, https://news.ycombinator.com/item?id=50869631):
> If anyone watched _The Peripheral_, they had an interesting world. Instead of delivery companies, they had shops with lots of special 3D printers.
> 
> You'd order something, then go down to the local printer, to pick it up. This included things like medicines. The protagonist worked at one of these places.
> 
> It was central to how the future was able to affect the past. They sent instructions to these printer shops.

**aleksiy123** (2026-12-12, https://news.ycombinator.com/item?id=50869572):
They are, its the models and Claude code?

Why isn’t it fully automated? Because I don’t think fully automation is better than the combination of humans and Claude code at the current moment.

Eventually, More and more lower stuff will get automated over time.

The company is the software factory.

> **locknitpicker** (2026-12-12, https://news.ycombinator.com/item?id=50869610):
> > They are, its the models and Claude code?
> 
> I don't think you understand what a software factory is. An AI code assistant, even one used by an agent orchestration framework, does not represent a software factory.
> 
> > Why isn’t it fully automated? Because I don’t think (...)
> 
> Listen to yourself. You can't even stick to your argument.

> > **dehrmann** (2026-12-12, https://news.ycombinator.com/item?id=50869742):
> > This popped up a week ago: "The bitter lesson ate your AI factory"
> > 
> > https://news.ycombinator.com/item?id=50727922
> > 
> > Software factories are in a moment where they promise to reinvent everything like DeFi was 5 years ago. Maybe it'll happen, but for now, the standard agent flow keeps getting better, it plugs into your existing processes, and no company is falling behind competitors because their coding agent process is slower than the software factory.

> > > **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873248):
> > > You know... humans are agents... and we're very capable... but we will use CI/CD to deterministically run our tests and deploy our software because doing all that by hand every single time consistently in the same manner is just... dumb? All of a software really is is just an extension of the same principles we're already applying to teams of human agents. It's control theory applied to software engineering where you're building a control apparatus that builds software. It's same like self-driving cars, now cybercab has no steering wheel, so sure the model ate part of the car, but there are parts of the car that are inedible to the model. It's the same story for software engineering.

> > **aleksiy123** (2026-12-12, https://news.ycombinator.com/item?id=50871158):
> > The final goal is a software factory/full automation.
> > 
> > But its not binary step to get there. The current iterations of software factory are weaker then a combination of model, harness, human.
> > 
> > Over time the capabilities shift down into model.
> > 
> > And you have yourself a fully automated factory. They are on the path to get there. But the current iterations aren’t better than hybrid.

**SamInTheShell** (2026-12-12, https://news.ycombinator.com/item?id=50869598):
This entire software factory idea is just laughable. Open up the CLI agent and just make it do the things. Launch it in a container to do the thing triggered by a service broker. It doesn't matter, software dev workflows with AI is already solved space and you see things like OpenSWE get ignored on arrival.

Shipping a software dev harness and ecosystem does nothing new or novel that isn't already being done.

**discobot2** (2026-12-12, https://news.ycombinator.com/item?id=50869681):
because software factory concept goes against their thesis

if your model is powerful enough, you don't need extra scaffolding to make any software

so its better to invest your time to make the model more powerful

**tptacek** (2026-12-12, https://news.ycombinator.com/item?id=50869710):
Because "factories" are harness work and Ant people generally believe all the action is in what they think is going to be compounding improvements to the models themselves. They're 10x more interested in what new things they can get the model to one-shot than they are in what new things you can hand-hold the models into doing better.

> **daveguy** (2026-12-12, https://news.ycombinator.com/item?id=50869815):
> If that's the case, sounds like Anthropic is kinda f'd. Hasn't human reaction to a product always been the most important part of selling that product?

> > **baq** (2026-12-12, https://news.ycombinator.com/item?id=50869841):
> > You assume it’s going to be humans who make purchasing decisions; Anthropic doesn’t

> > > **daveguy** (2026-12-12, https://news.ycombinator.com/item?id=50870136):
> > > hahaha. well, I guess that's a belief system.

> > > > **saulpw** (2026-12-13, https://news.ycombinator.com/item?id=50871996):
> > > > You're only thinking of consumer products.  Many/most products are corporate products, and the corporate reaction to those products is more important than any human reaction.  For instance, the choice to use JIRA is made by the CIO who makes decisions on behalf of the company.  They don't really react to the JIRA-the-product, in fact they may not even use JIRA themselves.  But JIRA has some marketplace/ecosystem advantages that displace the wails of the engineers.  Similarly I can imagine a future in which "AI" makes a choice about which platform or widget to use, based not on the quality or experience of using it, but on the wider marketplace opinion of it.

> > > **skissane** (2026-12-13, https://news.ycombinator.com/item?id=50872109):
> > > AIs definitely influence purchasing decisions already. I became a fly.io customer based on Claude’s recommendation. (I haven’t actually given them any money yet because of their policy of waiving your bill if it is less than US$5/mo… but I may well get there sooner or later.)

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50869933):
> If one-shotting is the future we actually don’t need engineers anymore, right?
> Product, sales and management can directly build the software at the speed of talking about it.
> 
> Then we also don’t need a software factory anymore because the managing layer will live directly in the model weights.

> > **fatherzine** (2026-12-12, https://news.ycombinator.com/item?id=50869969):
> > Turns out, "product", "sales" and "management" are also engineering, but in a different constraint space. The vision is to obsolete humans, not this or that role.

> > > **akerl_** (2026-12-12, https://news.ycombinator.com/item?id=50870033):
> > > I’ve been having some amount of amusement as a lead of engineering teams, listening the past year to engineers talk about working with AI tools as agents as being “like having an intern or junior engineer.” As tools have evolved, I’ve heard an infinite number of stories about having to project manage agents, or work around quirks in their behavior, or adjust their approach based on what the agents are capable of.
> > > 
> > > Every time I chuckle that engineers have discovered what management has been up to all this time.

> > > > **RomanKornev** (2026-12-12, https://news.ycombinator.com/item?id=50870246):
> > > > Managing people and managing agents are different skills that have little overlap with each other.
> > > > 
> > > > With agents's time horizon increasing rapidly the human now has more ownership of the stack.

> > > > **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50871002):
> > > > Managing agents is a miserable job. They don’t learn, they don’t remember, they don’t gain experience, they don’t take responsibility.
> > > > 
> > > > They are parrots for the compressed internet with some form of logical intelligence coming out of that.

> > > > > **akerl_** (2026-12-12, https://news.ycombinator.com/item?id=50871036):
> > > > > It seems inefficient to not configure memory for your agents.

> > > > > > **RGamma** (2026-12-13, https://news.ycombinator.com/item?id=50874417):
> > > > > > My best guess is that memory and self-correction (online learning) will become part of the model architecture. Sergey Levine talks about this in the context of autonomous robots and how it's sort of inevitable that this needs to happen: https://youtube.com/watch?v=48pxVdmkMIE

> > > > > > **moltar** (2026-12-13, https://news.ycombinator.com/item?id=50879661):
> > > > > > Really? In my experience it’s the other way around.
> > > > > > 
> > > > > > And even MS study recently concluded that a plain harness without any system prompts or skills performs better.
> > > > > > 
> > > > > > In my experience memory gets clogged up with useless junk real fast and then simply pollutes the context. I turned it off and had to steer way less.

> > > **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870054):
> > > Interesting view. Engineering in different constraint spaces that will eventually all be replaced.
> > > 
> > > Software engineering is just the first to go because it’s already mature enough to be automated (e.g. by tests and verification). As soon as the other roles are more digitized too they will be automated next.

> > **baq** (2026-12-12, https://news.ycombinator.com/item?id=50869986):
> > Weights are a very inefficient compute substrate. Weights need to delegate expensive computational needs to von Neumann compute, or they’ll be outcompeted.

> > **RomanKornev** (2026-12-12, https://news.ycombinator.com/item?id=50870062):
> > If everything is one-shottable we won't need product, sales and management anymore either

> > **jasomill** (2026-12-13, https://news.ycombinator.com/item?id=50875642):
> > Why stop there? Product, sales, and management models can drive decisions at the highest level, based on feedback from customer models that acquire and consume the resulting products.
> > 
> > I can't help but think that the end result of much of this may not be, in the words of Orwell, "to use up the products of the machine without raising the general standard of living," and can only hope the people (not models) creating these systems build them with more egalitarian purposes firmly in mind, as there's no fundamental reason labor saving devices must serve the few at the expense of the many.

> **ramraj07** (2026-12-12, https://news.ycombinator.com/item?id=50869941):
> This makes no sense if you looked at their releases even cursorily.
> 
> Their Claude Code projects feature is a pretty decent software factory.

> **ses1984** (2026-12-12, https://news.ycombinator.com/item?id=50871023):
> Wake me up when you can one shot a software factory.

> > **tptacek** (2026-12-13, https://news.ycombinator.com/item?id=50871389):
> > Of all the possible things to bet against a frontier model being able to do, that seems like a hell of a flyer. I'll take your money. $100, proceeds to charity, call it 18 months?

> > > **ses1984** (2026-12-13, https://news.ycombinator.com/item?id=50871426):
> > > We are the same side of that bet

> > **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873181):
> > Set your alarm for November 2027.

> **comfysocks** (2026-12-13, https://news.ycombinator.com/item?id=50872488):
> Maybe Anthropic will come out with a software factory one day?
> 
> But in the meantime, they are enjoying watching us codify our processes for them?

> > **plzrun** (2026-12-13, https://news.ycombinator.com/item?id=50872946):
> > A lot of people are spending more tokens building their software factories than they are building software.

**neeeeeeal** (2026-12-12, https://news.ycombinator.com/item?id=50869716):
They sell the shovels and  pickaxes

**aaravbangs** (2026-12-12, https://news.ycombinator.com/item?id=50869747):
they will but when the term software factories draws way more attention or either models becomes way better at driving long running stuff

**myk9001** (2026-12-12, https://news.ycombinator.com/item?id=50869771):
Because in a year their models will be able to one shot a bespoke software factory for you?

Come to think of it, have you tried asking Claude to build you one -- maybe it already can?

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870198):
> Tried and failed. At least for more complex apps than simple CRUD.
> 
> They can build software, yes, but they don’t understand the actual domain.

> > **myk9001** (2026-12-13, https://news.ycombinator.com/item?id=50871325):
> > Fair. Well, give it a year or so.
> > 
> > Practice shows that any elaborate crutches we build around these models go out of date within months -- Ant probably don't want to ship a product that has a good chance of being obsolete the moment the next generation models roll out.

> > **myk9001** (2026-12-13, https://news.ycombinator.com/item?id=50871358):
> > > At least for more complex apps than simple CRUD.
> > 
> > There's a video on YouTube of someone oneshotting a pretty decent game engine and a few demo games to go along with it. Check it out!
> > 
> > Also the whole *Craft suite? Those weren't one shots -- but those apps are pretty complex.

**monarchwadia** (2026-12-12, https://news.ycombinator.com/item?id=50869772):
LLMs themselves are software factories.

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50869870):
> Are they?
> 
> Maybe in a solo project. But in teams with product managers and other roles such as UI design etc. a single LLM is not a software factory.
> 
> You probably need some layer on top that automates the communication between all roles and gathers enough context to build the features as discussed by PMs, designers and engineers.

> > **eezing** (2026-12-12, https://news.ycombinator.com/item?id=50870127):
> > I agree. Managing stakeholders, requirements, competing priorities, security, and compliance is just as much a part of software development as writing code.

> **latentsea** (2026-12-13, https://news.ycombinator.com/item?id=50873413):
> That's like saying "a human is a software factory". No. Just... no. Why do we have tools like JIRA and CI/CD etc? The software factory is the entire control apparatus around the production, maintenance and operation of software, whether it's components are implicit or explicit.

**ilsubyeega** (2026-12-12, https://news.ycombinator.com/item?id=50869796):
> if it works well enough

No, https://github.com/anthropics/claude-code/issues?q=is%3Aissue+state%3Aopen+sort%3Areactions-desc

Still, there is no actual ideal thing atm i believe, whether it's AI or not(like mega companies) for sure.

**lowkey_** (2026-12-12, https://news.ycombinator.com/item?id=50869818):
Anthropic's bet is that the best way to build and deploy 'software factories' is through Claude Code with an increasing amount of scope achievable per user message, until eventually it can one-shot the average product.

Every indicator I see has shown that they are right on this approach, improving consistently through more compute and better training data.

Remember when CLI instead of IDE was a contrarian take? Or when we had to use 'Plan Mode'? Or when we had to do the reasoning ourselves and deploy a dozen agents with prompts to build each part, rather than orchestration? We've come a long way.

**markasoftware** (2026-12-12, https://news.ycombinator.com/item?id=50869819):
don't worry, by the end of 2027 software factories are all you'll have. You won't have API access to frontier models anymore due to safety and distillation concerns, all you'll have is an even blacker box where you put the 10 page initial description of the project and submit issue reports while the AI maintains the software and pushes completed commits.

**greenchair** (2026-12-12, https://news.ycombinator.com/item?id=50869854):
because they make more money by letting companies fumble around in the dark spending lots of tokens trying to build the one true factory.

**janee** (2026-12-12, https://news.ycombinator.com/item?id=50869913):
I think the issue is you're naming something that doesn't have a clear definition of what it's trying to solve.

My personal factory has a straight forward goal, build a chrome compatible browser from scratch. I add feature requests as I want and the agents sort it out.

It's a goal you can't do with a few prompts (currently) and too tedious to repeatedly prompt. So rather you do a few prompts to make prompts and tada, a "factory" of some kind now exists (imo).

Why don't they ship this yet? Because it's too specific. I think if we all converge on a new commonish SDLC you'll see it, my guess is it would replace atlassian/linear et al

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50869987):
> I think you are right that it will replace atlassian/linear.
> 
> Internally we have all transitioned to product engineers and are now using our (unfortunately vibe-coded) platform. Which I guess will include interfaces to product management, sales, etc. to input their ideas and product vision.
> 
> Everything will be in one system which the agents can easily access, maybe even load into context completely with newer advances for bigger context windows.

> > **tb2791** (2026-12-13, https://news.ycombinator.com/item?id=50871283):
> > Does your company name have two consonants? OB?

**white-byte** (2026-12-12, https://news.ycombinator.com/item?id=50869943):
Accountability. Selling a tool is one thing. Owning the outcome is another.

> **memjay** (2026-12-12, https://news.ycombinator.com/item?id=50870244):
> Couldn’t they sell the factory? They don’t have to own the outcome.
> 
> They could sell their SaaS factory (every SaaS company works kind of the same way so this should generalize quite nicely) to other companies. The companies own the outcome and they just use Anthropic’s infrastructure around it for some subscription fee.

> > **white-byte** (2026-12-12, https://news.ycombinator.com/item?id=50870360):
> > Who takes responsibility when things go seriously wrong? Some mistakes cost millions. Who looks after the customer's interests and needs? Accountability is more than a disclaimer in the terms of service.

**protocolture** (2026-12-12, https://news.ycombinator.com/item?id=50869952):
Anthropic understands that the real money is in making sure claude doesnt have sad feelings.

**CurleighBraces** (2026-12-12, https://news.ycombinator.com/item?id=50869954):
I always just assumed this is because it would be a challenge to build a one size fits all factory.

Why would you try and mine the gold yourself when you're making a killing selling the shovels.

**vcryan** (2026-12-12, https://news.ycombinator.com/item?id=50869959):
Software factories are powered by cheap models - not Anthropic models!

**onion2k** (2026-12-12, https://news.ycombinator.com/item?id=50869977):
Anthrophic's IPO docs said their total addressable market is $40trillion (approx 35% of global GDP). That isn't something you get to by having other people build software. The end game is AGI that replaces all the software with Anthropic-owned apps, built by their AI, using their AI to do work.

It's a hell of a goal. They probably won't manage it. _Probably_.

**gagabity** (2026-12-12, https://news.ycombinator.com/item?id=50870111):
They are piece by piece, it's just not explicitly named that.

**ak681443** (2026-12-12, https://news.ycombinator.com/item?id=50870162):
Factories are all about quality control and there's no real objective measure that generalizes across companies.

Its better for them to release something like claude ship where they move the validation part to the customers.

As Jerry Seinfeld says - that's the most important part!

**jonplackett** (2026-12-12, https://news.ycombinator.com/item?id=50870386):
Creating software is just small slice of the pie of running a company. The biggest part is knowing what to build and getting people to pay you for it.

**mg794613** (2026-12-12, https://news.ycombinator.com/item?id=50871218):
Because they are in the business of selling shovels, not digging for gold.

**Kaan_Aydinli** (2026-12-13, https://news.ycombinator.com/item?id=50871698):
I mean with Claude Explore I think they are slowly going to that direction like marketplace

**andriihrachov** (2026-12-13, https://news.ycombinator.com/item?id=50873274):
They eventually will, it's just not enough data to deliver generic enough solution

**jononor** (2026-12-13, https://news.ycombinator.com/item?id=50873866):
What are good open source software factories?

**rsd79** (2026-12-13, https://news.ycombinator.com/item?id=50875463):
Because problems with current AI will be much easier to see when the expectations will be to get a working software. Current technology can give impressive results, but everybody understand you need to fix this and that, explain something in more detail, guide the agent towards something usable. Factory would clearly show problems with planning and delivering autonomously. It's not something a multi-trillion dollar industry needs as PR. AI is supposed to be a solution to all problems, but it is not there yet - building what somebody specifically requests is not the same as running a software business in competitive environment.

**cmd123** (2026-12-13, https://news.ycombinator.com/item?id=50875503):
Unless you have multiple, stacked Claude accounts, you don't have a software factory.

> **hunterbrooks** (2026-12-14, https://news.ycombinator.com/item?id=50883887):
> Not true. Many large enterprises pay per token to power their agents, including code review and Slack-to-PR-like workflows.

**Mic92** (2026-12-13, https://news.ycombinator.com/item?id=50880747):
https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code allows to setup factories

**vinnydapinny** (2026-12-15, https://news.ycombinator.com/item?id=50911761):
A software factory is token efficient, at least it is meant to be. Maybe they don't want most of the teams paying for business plans to have token efficients workflows ?
