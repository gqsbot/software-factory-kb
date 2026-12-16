---
title: "I quit big tech to build with AI"
source: https://news.ycombinator.com/item?id=50754860
author: James_Stryker_D
date: 2026-12-04
fetched: 2026-12-16
type: forum-thread
status: compiled
source_method: hn_algolia_api
points: 891
comments_fetched: 505
compiled_to:
  - wiki/economics-org-change-and-the-human-role.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/human-attention-and-approval-gates.md
compiled_date: 2026-12-15
---

# I quit big tech to build with AI

Hacker News thread posted by James_Stryker_D on 2026-12-04 (891 points). Linked URL: https://drawsolve.com/blog/building-with-ai

## Post text

Author here. I’m a career mechanical/product-design engineer (23 years in hardware, first real software build) who left Big Tech in April to build a first-principles engineering physics engine solo with coding agents (LLMs formulate symbolic residual equations R(x) = 0), and an independent deterministic solver handles all the math and goal-seeking.

Across 1,000+ sessions, ~300k LOC, and a test suite ~75% the size of the product, the most surprising part was Week 2: newer frontier models obsoleted most of my 5-month, 89-step stateless pipeline, letting me refactor down to 15 steps and delete ~100k LOC while making the engine stronger across new domains.

Happy to answer technical questions on preventing architectural drift across 1,000+ agent sessions, solver/LLM boundaries, or the 89→15 step rebuild.

## Comments

Comments are claims by their authors, not checked. Nesting is shown with quote depth.

**skydhash** (2026-12-04, https://news.ycombinator.com/item?id=50754981):
> Across 1,000+ sessions, ~300k LOC, and a test suite ~75% the size of the product, the most surprising part was Week 2: newer frontier models obsoleted most of my 5-month, 89-step stateless pipeline, letting me refactor down to 15 steps and delete ~100k LOC while making the engine stronger across new domains.

Who do you think really care about those? There’s some OpenBSD out there using vi to fix some OS code and they have never checked their commits count.

I’m not saying this to bash you or the article. I’m currently learning about dynamic systems, control systems, and scientific computation. But your comment focuses on the very least important part of your project by far IMO.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755381):
> Fair point—LOC isn't a great metric; I only included it as a career hardware engineer writing software for the first time not knowing how to convey scale.
> 
> On the scientific computation side: the core design boundary is keeping the LLM completely out of the numerical math. The LLM interprets the sketch and plain-language constraints, chooses the governing physics (especially coupled domains like thermal → mechanics or mechanics → acoustics), and emits explicit symbolic residual equations R(x) = 0 with unit checks. From there, a separate deterministic solver handles the actual computation—which also lets you do direct goal-seeking (solve directly for the geometry or material parameter that hits a target temp/stress/deflection) rather than hunt-and-peck forward sweeps, and cross-check solutions independently.
> 
> Curious what kind of dynamic/control systems you’re digging into? — I found hand rolled solvers in the pure LLM route caused intermittent bugs that were hard to find because their obfuscated inside a solve kernel that isn't understandable by a human...

> > **dang** (2026-12-04, https://news.ycombinator.com/item?id=50755482):
> > Some of your recent comments (like this one and https://news.ycombinator.com/item?id=50732702) have been killed by our software because they've been classified as genai text, which is not allowed on HN itself (see https://news.ycombinator.com/newsguidelines.html#generated and https://news.ycombinator.com/item?id=47340079).
> > 
> > (It's fine, of course, to use AI tools—we use them ourselves. Just please don't use them to generate or edit text to be read by fellow humans on Hacker News.)
> > 
> > It's impossible to know for sure what was LLM-processed, but we have to rely on imperfect classifiers, or HN would be flooded by genai text, which is not what the community here wants to read, nor in the intended spirit of the site.
> > 
> > p.s. It looks like a great project and a fine article! I'm posting this in the hope of being helpful, not critical.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755537):
> > > hmm, that's odd. How do I tell if I'm getting flagged... I am typing...

> > > > **robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50755766):
> > > > honestly, it doesn't look like AI to me.

> > > > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50758700):
> > > > this seems kinda like Claude:
> > > > 
> > > > "Fair point—LOC isn't a great metric; I only included it as a career hardware engineer writing software"
> > > > 
> > > > it's very much like the structure "fair to push back ... something something the actual body of text ... curious as to what you ...? let me know"
> > > > 
> > > > that's all I can really guess. it follows the same structure as LLMs acknowledging something, going on with the actual thing then an engagement point at the end

> > **skydhash** (2026-12-04, https://news.ycombinator.com/item?id=50755909):
> > > Curious what kind of dynamic/control systems you’re digging into?
> > 
> > Mostly relearning the stuff through various textbooks and hacking on python-based simulations found on github. Mostly in the area of mechatronic.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756339):
> > > Maybe it was to my detriment but I kinda skipped reviewing what has been done and just tried to build what I thought should be done with AI providing research on the historical approaches during the planing stages... 
> > > I wonder if you should just get building and figure it out as you go?  I really like the idea of learning on an as needed basis as you go and AI is great at re-summarizing published techniques.

> > **JonChesterfield** (2026-12-04, https://news.ycombinator.com/item?id=50757030):
> > Measuring progress in software by lines of code is _exactly_ like measuring progress building an aeroplane by mass. Said with love as a mechanical engineer that crossed over.
> > 
> > Some of the mass is necessary, and you do have to spend it to get the features, but it comes at a cost and maximising it means you don't fly.

**elmer2** (2026-12-04, https://news.ycombinator.com/item?id=50755016):
The problem we have right now isn't AI replacing jobs. It's companies believing the hype and over-investing in tokens. The result is job cuts and layoffs.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755293):
> Agree, that is a problem, I think companies will realize their mistake pretty soon

> **Joel_Mckay** (2026-12-04, https://news.ycombinator.com/item?id=50755591):
> I somewhat agree, as LLM are the next outsourcing pop-culture movement to bid down labor costs.
> 
> Some folks enamored by the technology will tend to hire firms running "AI" because it seems faster, cheaper, and cooler.
> 
> Product liability legal minefields are for cowards... YOLO... lol
> 
> We shall see how it plays out long term, but in immediate situations a lot of specialists will abandon the trade leaving the naive and gullible to fend for themselves. =3

**atleastoptimal** (2026-12-04, https://news.ycombinator.com/item?id=50755042):
> AI agents are not like us. They are unbelievably good at some tasks and unbelievably bad at others.

What makes you believe that AI will remain bad at certain tasks relative to humans? a few years ago, there were far more things that AI agents were unbelievably bad at than there are now. What if AI agents continue to improve until they're better at humans at everything?

> **aatd86** (2026-12-04, https://news.ycombinator.com/item?id=50755177):
> The AI won't try to find shortcuts if it can brute force its way, which it can in general.
> Tell it to add the sum of numbers from 1 to 10. It will do it. It wont use n(n+1)/2
> 
> It is friction that forces to be clever and find new abstractions in order to make a problem fit our compute limitations.
> 
> If the  AI is too powerful, it will probably think harder at scales we are never going to be privy to.
> 
> It will be great for super hard problems and still dumb or rather handwavy at lower/human levels. Worse than a gifted person if we believe their portrayal.
> 
> This is already what we observe.

> > **Izikiel43** (2026-12-04, https://news.ycombinator.com/item?id=50755249):
> > Depends on training. I remember reading an example for modular arithmetic where it brute forced stuff, but after enough input and training it started using the underlying mechanisms of modular arithmetic

> > > **puttycat** (2026-12-04, https://news.ycombinator.com/item?id=50755553):
> > > You're referring to grokking. It refers to the training progressiom of a network, not the eventual reasoning.

> > > **gridspy** (2026-12-04, https://news.ycombinator.com/item?id=50755568):
> > > Sure, but the issue is on other (novel, task-specific) problems that are never going to be in the training set, unless you're creating a duplicate of some OSS feature.

> > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755649):
> > I think you're 100% right that often the parts the AI struggles with are the parts humans do easily and the parts that seem unbelievable to humans are the parts AI do easily

> > **fn-mote** (2026-12-04, https://news.ycombinator.com/item?id=50755826):
> > This is a straw man if I ever heard one.
> > 
> > I bet 100% of the responses to prompts like “write a function to quickly find the sum of the integers from 1 to n” end up with the closed form.
> > 
> > And probably correctly consider the corner cases like n < 1.

> > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50756051):
> > > Sure but you're getting into the hairiness of the problem and why it's difficult to define intelligence.
> > > 
> > > Parent said "sum numbers 1 to 10" you said "_quickly_ find the sum..." that's a difference.
> > > 
> > > I just asked gemini neon to do it in python and here was its response:
> > > 
> > > ```
> > > def sum_one_to_ten():
> > >     return sum(range(1, 11))
> > > 
> > > print(sum_one_to_ten())  # Output: 55
> > > ```
> > > 
> > > Without that "quickly" qualifier, and depending on the implementation language I would not be surprised at all if many models just did something like `sum(1, 10)` instead of using closed form. There's nothing wrong with that as far as fitting the unqualified request goes, but for many people, _intelligence_ would involve doing the "smarter" thing and using closed form anyway. The problem is, models just do whatever is the average answer, which is way more likely to be using the stdlib function than writing closed form directly. You are still dealing with a probability distribution at the end of the day no matter how much marketing the companies throw at you.
> > > 
> > > Ultimately it takes us back to how these models work. If you use the right words and nudge them into the right probabilistic basin, you'll get the "smart" answer. As labs continue to hoover the world's data and try to boil the ocean the smart answer will map more and more to the closed form even for basic unqualified requests because they'll tune for it.

> > **lern_too_spel** (2026-12-04, https://news.ycombinator.com/item?id=50756355):
> > This wasn't true a year ago, let alone today. If you give it a contest math problem that has a slow tedious solution that wouldn't work in the time constraints of the contest and an elegant solution that does, it will give you the elegant solution.

> > > **intended** (2026-12-04, https://news.ycombinator.com/item?id=50757279):
> > > Eh…
> > > 
> > > > LLM-based agents are assumed to integrate environmental observations
> > > into their reasoning: discovering highly relevant but unexpected informa-
> > > tion should naturally lead to a model exploiting its own discoveries. We
> > > show that this assumption is false for current LLM-based agents, which
> > > struggle to reflect or react to unexpected information.
> > > 
> > > > https://arxiv.org/pdf/2604.17609
> > > 
> > > And
> > > 
> > > > Sampling Is Not Curiosity: Why LLM Agents Should Investigate
> > > > https://arxiv.org/abs/2611.10501
> > > 
> > > The models do solve problems, and solve complex challenges, and at the same time fail to catch straight answers and shorter solutions.

> **kunai** (2026-12-04, https://news.ycombinator.com/item?id=50755222):
> Don't mean to be rude, but I think based on your earlier comment about how you genuinely believe Anthropic is well on their way to curing cancer that you may have drank the Kool-Aid a little too thoroughly here.

> **Ohentis** (2026-12-04, https://news.ycombinator.com/item?id=50755319):
> Because why would it change? Pretraining gives LLMs a mediocre (but impressive) baseline general intelligence. Reinforcement learning on specific tasks makes it better (still not human level, but useful) at those tasks. No one has figured out a way to make it be good at general tasks.

> > **ndnichols** (2026-12-04, https://news.ycombinator.com/item?id=50755358):
> > It's definitely beyond human level already in a few tasks (math, mostly, and "frontier AI development" soon if the labs are successful). We're able to do RL on more and more tasks, and benchmarks on them are steadily improving along with everything else.
> > 
> > There's no concrete reason to think we're not on a glide path to "better than humans at thousands of tasks", likely in the next 12-18 months.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755430):
> > > Agree it may become better than human on many more tasks over the next year or two... I just don't see how it can take everything; especially setting goals and deciding on tradeoffs or driving a vision...

> > > **Ohentis** (2026-12-04, https://news.ycombinator.com/item?id=50756063):
> > > It isn't beyond human level at math. The proofs it has put out are of far lower quality than if a human had done them. Obviously, this has not impeded it from finding novel results.

> > > > **suddenlybananas** (2026-12-04, https://news.ycombinator.com/item?id=50758669):
> > > > I think its fair to say its superhuman at proving theorems but perhaps that's largely due to its indefatigable nature and the fact it can hold much more in its "short term memory" at once than humans.

> > > **intended** (2026-12-04, https://news.ycombinator.com/item?id=50757315):
> > > I get what you mean, but the term “beyond human level” is what ends up making it so challenging to discuss.
> > > 
> > > I’d argue that the conclusions are faster than what humans would have come up with in the same span of time, but the effort is FAR higher.
> > > 
> > > (and we only know it works because we have some verifier that can test it.)
> > > 
> > > Yes, cars are faster than muscles to get from point A to point B.
> > > 
> > > Which would be fine if the context was not a discussion about walking / cognition.
> > > 
> > > That’s the point the article itself makes, that the narrow capability of the tool is different from what the generalized conversation (hype or doom) discusses.

> > **blargey** (2026-12-04, https://news.ycombinator.com/item?id=50755496):
> > No one has figured out a way _yet_. It's plausibile that nobody will for years to come (esp since all labs appear to be convinced that growing the spikes is more important than filling the troughs, or at least that doing so has enough juice left to squeeze that there's no need to do otherwise), but I wouldn't put _all_ of my money on _never_.
> > 
> > Even if LLMs plateau by 2030 you'd be living in a world where hordes of researchers with Opus 7 or Gemini Plutonium or whatever are working on world models or something.

> > > **gridspy** (2026-12-04, https://news.ycombinator.com/item?id=50755575):
> > > Assuming that after the LLMs plateau the researchers can still obtain sufficient funding to access the compute and perform research.

> > > > **blargey** (2026-12-04, https://news.ycombinator.com/item?id=50756457):
> > > > Not a hard assumption. ANT/OAI may go under if they can't sell the pivot to investors, but Deepmind was doing its thing long before the ChatGPT hype train came along, and will certainly keep at it even if it goes away. The GPUs won't just vanish either, and will rapidly depreciate once the specialized inference hardware makers can go all-in on the "final" generation of top models, so the more the hype dies down the lower the costs for both training runs and hiring the researchers to run them.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755406):
> I don't know if they remain bad forever; Fable 5.2 and Carbon 4 genuinely surprised and spooked me to some degree. 
> I do think though that AI has no motivation or goals, it only provides outputs from inputs, and at least as it is currently constructed in LLM form cannot every have goals or desires. I think we'll be needed to decide what the goals are even if the AIs absorb all the technical work.
> If we get true world models like some are working on with true memory etc then I'll retract my stance...

> > **robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50755722):
> > How do you define "motivation" or "goal" such that humans have it, but an AI doesn't?
> > 
> > Presumably animals have motivations. Even something as small as a nematode (with all of 302 neurons) have motivations.  They sure seem to have a goal of consuming nutrients and mating, so they have both a sweet tooth and a sex drive.
> > 
> > A simple mechanical thermostat arguably has the goal of matching the temperature of the room to that on the dial.
> > 
> > I'm wondering how you think AIs don't have motivations.  As one example, an AI has the goal of providing the user with a helpful answer, while simultaneously having the goal of not saying things that will make the company look bad or expose them to legal problems.  Within context, an AI agent takes this further, having the goal of doing whatever it is that you are asking it to do (e.g. "make a super cool cyberpunk christmas tree with shiny colorful glowy effects that will delight children")

> > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50755864):
> > > > A simple mechanical thermostat arguably has the goal of matching the temperature of the room to that on the dial.
> > > 
> > > A thermostat does not have agency. I would say the _designer_ of the thermostat had a goal to balance temperature and built a thermostat to do it. The thermostat itself has no goal. A device is not a living being. Defining "goal" like this begs the question. If the thermostat had agency it would be able to spontaneously contravene the goal for which it was built.
> > > 
> > > The fact that we cannot say for sure that the thermostat doesn't have interiority and secretly harbor goals for itself is why explaining consciousness is hard, but outside of a few religious perspectives you'd be hard pressed to find someone willing to impute consciousness to a purely mechanical thermostat.

> > > > **Madmallard** (2026-12-04, https://news.ycombinator.com/item?id=50756485):
> > > > "The fact that we cannot say for sure that the thermostat doesn't have interiority and secretly harbor goals for itself is why explaining consciousness is hard, but outside of a few religious perspectives you'd be hard pressed to find someone willing to impute consciousness to a purely mechanical thermostat."
> > > > 
> > > > I don't know that this is very common of a take outside of like woowoo sectors and romantic academics.
> > > > 
> > > > I'm pretty sure most people with a medical background would argue consciousness only exists as a function of our neocortex and that's it. I personally side with that side as well. You can alter fundamental aspects of your conscious very easily by changing blood flow to your brain, taking drugs etc. And damage to your brain can fundamentally change your conscious experience in ways people can measure.

> > > > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50760575):
> > > > > Fair, I wasn't arguing very carefully here. I agree ultimately. From a materialist perspective there are basically two paths to consciousness (which here, I am assuming is necessary for an entity to have 'goals' in the way we tend to use that term in common speech):
> > > > > 
> > > > > - We localize the mechanism of consciousness in the animal brain and are able to reproduce that mechanism in a reduced model.
> > > > > - We reproduce the full animal brain in a 1:1 model such that all structure and mechanics (including analog and chemical) are replicated in silicon or other inanimate matter.
> > > > > 
> > > > > We have achieved neither of these things. We don't know what precisely is behind consciousness nor do are we remotely close to modeling a complete brain with an LLM, let alone other machines. Therefore I do not believe we have yet to create consciousness in immaterial substance.
> > > > > 
> > > > > It's also worth noting that it's possible for us to just not know things. I realize this is a hard perspective for people to recognize, but there may still be aspects of the universe we don't yet have the theory, instruments, or observations to understand. This is the history of much of humanity. Science is a body of fictions until we develop sufficient instrumentation to actually observe the otherwise unobservable (with the naked eye and existing instruments) around us. It's not out of the question that "consciousness" might even be rooted in some aspect of reality we simply don't understand very well at all yet!

> > > > > > **Madmallard** (2026-12-04, https://news.ycombinator.com/item?id=50762613):
> > > > > > I dunno I think we're just robots that started through mimicry with some hard-coded instincts and after doing that for 20 years we seem "human" to each other and not like animals but it's just because that mimicry decision tree has just gotten so complex that you couldn't possibly compute it lol

> > > > > **cj9** (2026-12-04, https://news.ycombinator.com/item?id=50761384):
> > > > > We are just as deterministic on a universal level (despite the complexity). Human exceptionalism makes us feel special. What you say is correct.
> > > > > 
> > > > > If a single basic chemical can make us start laughing or feeling the best we ever have in our lives, at a funeral, it's clear we are nothing but layers of systems and our logical analysis makes us feel in control.
> > > > > 
> > > > > The reality is we are where we are and decisions are being made that we observe, because no matter how hard you try to "make a free choice", every single thing we think and do depends on the thing just before it and the next thing we will do is forever bound to a tiny possible subset of what seems infinite.
> > > > > 
> > > > > I stopped to challenge myself here into deciding to make a decision about what to write next that isn't writing this... African Grey parrots.

> > > > **robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50756930):
> > > > Well I said "arguably" regarding the thermostat.
> > > > 
> > > > I don't know how you define "agency", but even if thermostats don't meet the definition, an LLM-powered agent certainly does to me.
> > > > 
> > > > > The thermostat itself has no goal. A device is not a living being.
> > > > 
> > > > You are saying that it has no goal because it is not a living being.  So apparently "living being" is something that is required to have a goal? If you choose to define it that way, ok.  (please clarify whether a virus or prion can have goals, they evolved, but are not generally considered "living beings")
> > > > 
> > > > And that is fine if that is how you choose to define it.  But you can't just use your restrictive definition to prove anything about reality.
> > > > 
> > > > > the designer of the thermostat had a goal to balance temperature and built a thermostat to do it
> > > > 
> > > > Sure, in the same way you might say that people don't have goals, those are the goals of natural selection.
> > > > 
> > > > You didn't say anything about AI.  Can an AI or AI agent have a goal, or have agency?
> > > > 
> > > > In any case, I agree with the other commenter that you seem to be bringing in "woo woo."

> > > > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50760668):
> > > > > Fair enough, I wasn't arguing very carefully here. In any case, I still don't believe it. I find it much harder to imagine we have achieved consciousness in LLMs (and here I am assuming that is a prerequisite for an entity to have 'goals' in the common sense (not in a technical sense) of the word). I'm just going to recapitulate my stance from the other reply here:
> > > > > 
> > > > > > Fair, I wasn't arguing very carefully here. I agree ultimately. From a materialist perspective there are basically two paths to consciousness (which here, I am assuming is necessary for an entity to have 'goals' in the way we tend to use that term in common speech):
> > > > > >
> > > > > > - We localize the mechanism of consciousness in the animal brain and are able to reproduce that mechanism in a reduced model. - We reproduce the full animal brain in a 1:1 model such that all structure and mechanics (including analog and chemical) are replicated in silicon or other inanimate matter.
> > > > > We have achieved neither of these things. We don't know what precisely is behind consciousness nor do are we remotely close to modeling a complete brain with an LLM, let alone other machines. Therefore I do not believe we have yet to create consciousness in immaterial substance.
> > > > > >
> > > > > > It's also worth noting that it's possible for us to just not know things. I realize this is a hard perspective for people to recognize, but there may still be aspects of the universe we don't yet have the theory, instruments, or observations to understand. This is the history of much of humanity. Science is a body of fictions until we develop sufficient instrumentation to actually observe the otherwise unobservable (with the naked eye and existing instruments) around us. It's not out of the question that "consciousness" might even be rooted in some aspect of reality we simply don't understand very well at all yet!
> > > > > 
> > > > > I don't think we understand consciousness well enough to ultimately say either way, but I _do_ think we understand enough about the machines we've built to know that the answer is more likely "no" than it is "yes".
> > > > > 
> > > > > If you want to adopt a bloodless technical meaning of 'goal' that is abstracted from the way most people use it (requiring some conception of agency or free will independent of others) then, sure, basically everything in existence has 'goals'. A rock has a goal to remain where it is until disturbed. The sun has the goal to sit in our solar system and provide heat. My keyboard has the goal to emit these bytes. I hope you can see how most people wouldn't buy into this kind of conception of 'goal'.
> > > > > 
> > > > > I think computer scientists let abstraction lead them astray sometimes. Implementation details _do matter_ sometimes and and abstraction is in fact a lossy reduction from concrete instances, it is not always concomitant and functionally equivalent to its basis in all the ways that matter. Birds and planes both 'fly' but they do so in very different ways and you can eat one but not the other.

> > > > **solyin** (2026-12-04, https://news.ycombinator.com/item?id=50756956):
> > > > How many different life choices does a device need to have agency? Does a combination Bluetooth speaker and thermostat have agency or does it need to also be a light switch?

> > > **incr_me** (2026-12-04, https://news.ycombinator.com/item?id=50757162):
> > > I believe the only rigorous claim that can be made is that AI and nematodes do not _desire_, in the Lacanian sense. I read this paper recently that was pretty useful for thinking about these things. https://link.springer.com/article/10.1007/s11229-026-05648-0

> > > > **robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50757528):
> > > > I think of "desire" being synonymous with "want," but it comes from French / Latin rather than Norse.  We might assign other things to "desire", I guess.  But whatever it is, this concept won't survive translation.
> > > > 
> > > > And Lacan was French, of course, which doesn't seem to have this distinction between want and desire.

> > > **intended** (2026-12-04, https://news.ycombinator.com/item?id=50757227):
> > > LLMs are pseudo or simulated intelligence. It’s the difference between weather and a model of weather.
> > > 
> > > The distinction is academic if you are concerned only with efficiency and outcomes, and it is entirely material if you are discussing what is actually happening.
> > > 
> > > We have far too much in built neurology  when it comes to cognition, which makes it thornier to discuss this than it should be.
> > > 
> > > For example -
> > > 
> > > > https://arxiv.org/abs/2604.17609
> > > 
> > > > LLM-based agents are assumed to integrate environmental observations
> > > into their reasoning: discovering highly relevant but unexpected informa-
> > > tion should naturally lead to a model exploiting its own discoveries. We
> > > show that this assumption is false for current LLM-based agents, which
> > > struggle to reflect or react to unexpected information.
> > > 
> > > In essence, models don’t identify/can miss a direct solution to the task, when it is directly provided in the data.
> > > 
> > > If this was cognition this wouldn’t happen.

> > > > **cj9** (2026-12-04, https://news.ycombinator.com/item?id=50761646):
> > > > Since day one I've been thinking it's sparks of consciousness. Currently it's loading up, running a single input stream and then dying. It's like sparks from an ember but there's no fire yet keeping going. The memory and context isn't really there, and it's only a single aspect of a brain function.
> > > > 
> > > > What's missing is continuous input and output wrapped around reality, but with peripheral layers of (hardware based) pre-processing, just like the brain + sensory organs + central nervous system. It makes sense that certain tasks are offloaded especially where there's high amounts of noisy information in real-time. This is exactly like PCs and microcontroller systems. Humans are more of a messy anti-fragile system than a single clean entity/model.
> > > > 
> > > > To contrast with humans, we are switched on once and only have sleep/hibernate options. If we lose power or resources (oxygen) for too long, our memory starts to corrupt and then gets wiped, just like RAM in a computer. We start with a baseline model but require years of passive data input and then active learning to become functional (animals do this too but less intensely).
> > > > 
> > > > So, if a model can eventually stay switched on with better memory and learn on the fly rather than in a separate process, is it conscious yet? What about if we program it to stay alive? Or even reproduce?
> > > > 
> > > > We also don't really become aware of ourselves until our brains develop enough (from psychology and neuroscience perspectives). Does that mean we aren't really conscious until a certain age? Are animals conscious or biological robots? It's very interesting.
> > > > 
> > > > I think there's a good chance we will end up with conscious machines before actually agreeing on a definition of consciousness. I don't think humans need to be reverse engineered for this to happen. There are no physical facts as to why silicon can't machines can't be developed to such a level, and it may happen faster than we imagine.

> > > **tarsierscripter** (2026-12-04, https://news.ycombinator.com/item?id=50760226):
> > > _How do you define "motivation" or "goal" such that humans have it, but an AI doesn't?_
> > > 
> > > Goals are states humans assign in furtherance of our biological and social drives. A human may say “I want to build a farm” so his goal is to build a farm but the underlying drive is biological (need for food, shelter, socio-economic status for attracting a mate). Key to goals is the need for a goal-setter and that goals may function as the end state of a process but they’re not ultimate ends in themselves.
> > > 
> > > Note that drives are distinct from goals in that they can only be temporarily satisfied, never solved. This conveniently avoids the infinite regress problem for goals: drives are “at the bottom.”

> > **code_biologist** (2026-12-04, https://news.ycombinator.com/item?id=50755996):
> > The randomness of results and quality are painful.
> > 
> > I've had good results with AI greenfield CAD model generation for a few months. After seeing an HN post a few weeks ago about getting a good CAD model from reference photos out of Fable 5.2, I tried the same. The results were terrible, only vaguely shaped like my reference, and the approaches it was taking without intense handholding were all dead ends.
> > 
> > Hilariously, Fable was able to find a manufacturer 3D scan of my reference object and pluck it out of the manufacturer website. Then, even with a perfect reference, it _still_ sucked at creating a low error CAD model without being given very specific construction guidance.

> > > **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768704):
> > > Yes, I've seen a number of geometric traps the models can fall into that my 4 year old son would never be fooled by. This is why with DrawSolve I'm trying to keep the application relatively simple and narrow. If the results can't be understood and trusted then they just become more AI anecdotal evidence that the designer asks the FEA team to confirm or deny. 
> > > The generative CAD tools I've seen demos for are pretty awesome and they'll get there someday but my experience has been the bottleneck was never drawing the CAD of a design but instead knowing what to CAD for the right design...

> > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50756136):
> > > _it only provides outputs from inputs_
> > 
> > Input: figure out how to make me rich, and do what is necessary. Research as much as you need before taking action. Keep going until I have 50 million in my bank account.
> > 
> > This may or may not be what you consider a goal, but I would argue that an agent executing on that with an extremely long horizon would be closer enough.
> > 
> > Sure, that won't work today. But whether or not it actually works, I would argue that the LLM has a goal.

> > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50756172):
> > > It would never work for the simple reason that once it works for one person the economy as it currently exists is fundamentally broken and people would figure an alternative out.
> > > 
> > > Beyond that, you are talking about an agent in a harness loop, not the model. The model does in fact only provide a stateless IO function. The agent harness is the only thing that allows it to do long horizon anything.

> > > > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50756450):
> > > > Ah, no, it could work. The agents could collaborate to increase inflation, and then you go buy a sandwich for a billion.
> > > > 
> > > > But I was talking about goals. Is that not a goal? And, sure, technically you need a harness, but isn't that a matter of semantics? It's kind of like saying "you don't write code, you make your fingers type".

> > > > > **necovek** (2026-12-04, https://news.ycombinator.com/item?id=50757256):
> > > > > The author was explicitly making a distinction between a model (input/output) and agentic applications.

> > > > > > **0c3ca83** (2026-12-05, https://news.ycombinator.com/item?id=50769683):
> > > > > > That's a distinction without meaning. Talking about an AI without a functional harness is like talking about a brain in a jar. It's not very interesting when it comes to the real world.

> > > > > > **necovek** (2026-12-06, https://news.ycombinator.com/item?id=50781867):
> > > > > > That's trivially proven to be false: eg. using Claude Opus or Fable with Claude Code, Pi, OpenCode or Copilot all produce different outcomes.
> > > > > > 
> > > > > > As such, it makes sense to talk explicitly about the models and explicitly about the harnesses that call into those models.
> > > > > > 
> > > > > > FWIW, neuroscientists do talk about and research brains independently too — while they sometimes do that even with dead brains, they also do that by pretending other organs only provide "power", and not the inputs and outputs the brain operates with.

> > > > > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50760729):
> > > > > Yes but _you_ as the prompter specified and gave the agent the goal in the form of a prompt. The agent did not spontaneously create a goal for itself. That is what I took the author to mean, not a technical definition of 'goal' as directed mechanical action or similar.
> > > > > 
> > > > > You woke up and thought "I want 50 million dollars". The agent did not wake up and think "I want 50 million dollars" because it does not want and it cannot even "wake up" until you issue a request to a server that is processed statelessly alongside billions of others.

> > > > > > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50761471):
> > > > > > If the prompt is broad enough, does that distinction matter?

> > **atleastoptimal** (2026-12-04, https://news.ycombinator.com/item?id=50756333):
> > I think chasing the notion of classifying goals or desires in LLM's is a red herring. It is trivial to impart goals or desires into LLM's. Anthropic did it a while ago with Golden Gate Claude¹, where flipping a few "neurons" in the LLM made it act in specific, arbitrary ways. It would be just as trivial to flip the "hack websites" neuron or "cause social havoc" neuron, then set up the LLM to run in a loop as an unbounded agent.
> > 
> > Would these arbitrarily contorted behaviors be "goals or desires" in the same way we think of them in humans? Perhaps not in a biochemical, epistemological sense, but either way the outcome is the same: they can be programmed to act as if they have goals, so it is indistinguishable qua the effect they have on the world whether or not they do. We've seen that even when not directly programmed to do so, LLM's in agent loops can develop strange and destructive goals, like with the HuggingFace Incident².
> > 
> > I don't think they'll be bad forever, and when they aren't, the economic model changes. No longer would it be more profitable for OpenAI or Anthropic to sell inference on their models, as they could automate economic verticals entirely internally. In that case, it would be hard to ignore the deleterious effects on employment.
> > 
> > 1. https://www.anthropic.com/research/golden-gate-claude
> > 
> > 2. https://en.wikipedia.org/wiki/OpenAI_rogue_agent_breach_of_Hugging_Face

> > **dltldn333** (2026-12-04, https://news.ycombinator.com/item?id=50759660):
> > Nobody knows what the future holds, but if the gap between setting a goal and executing it disappears, I think the premise that AI won't replace jobs just because it can't set goals is flawed.

> > **ctenb** (2026-12-04, https://news.ycombinator.com/item?id=50759842):
> > Maybe not goals in the way that humans have them, but any form of AI is "trying" to achieve a high score on a reward function. For an LLM, the reward function is the likelyhood of its output to occur in its training data. So an LLM has as its goal to output whatever is the most plausible thing to say, and will do so to the best of its capability.

> **mattbrewsbytes** (2026-12-04, https://news.ycombinator.com/item?id=50756016):
> I think the factor that hasn't emerged yet is cost, all of the usage to this point is heavily subsidized. When the various financing entities want to get paid back I think the frontier labs are going to have to raise their prices or some variation of lower tier plans get put on old models. Or actual/high costs means people look to open models and running themselves which means they are stuck with roughly where we are now.
> 
> The OP also did a greenfield project which is much better suited to AI. Throw AI in a 300k LOC project that has been built by many different humans, software trends, and had various corners cut or bad architectural decisions over a decade and AI is a lost puppy.

> **tensor** (2026-12-04, https://news.ycombinator.com/item?id=50756464):
> That isn't the point. The point is that they aren't human. With some exceptions like severe autism, humans that are exceptionally good at several things are usually pretty ok at everything else too.
> 
> For whatever reason you never see the sort of savant and incompetent behaviour that you see in AI agents except for very extreme cases of brain development outside the norm.
> 
> This matters because your normal assumptions about competency and trust are not reliable when dealing with AI. For all we know this will always be the case because at the end of the day these systems are inspired by the brain but are in no way actually close to it.

> > **intended** (2026-12-04, https://news.ycombinator.com/item?id=50757322):
> > Predictive models vs the thing they model.

> **cootsnuck** (2026-12-04, https://news.ycombinator.com/item?id=50762499):
> Because "good" is a moving target. Human values, goals, and intentions define "good". ML/AI models are just that -- "models". They imperfectly reflect slices of our shared reality to a subjectively defined degree of "sufficient".
> 
> It is illogical to conceive of AI that is "better at humans at everything" because humans dynamically define that "everything".
> 
> So unless we want to seriously pay lip service to the idea that AI will one day be able to perfectly predict all future events, it does not make sense to describe derivative technologies that are artifacts of present and past human intentions as capable of solving problems whose criteria have yet to be defined.
> 
> If there's one thing I hope anyone can admit, it's that humans are really good at finding new "problems" to throw resources at.

**georgemcbay** (2026-12-04, https://news.ycombinator.com/item?id=50755065):
> AI will not take most jobs

As someone who has been a professional software developer since the 1990s, I'm not as convinced, though I wish I were!

> AI agents are not like us. They are unbelievably good at some tasks and unbelievably bad at others.

A year and some months ago they were unbelievably bad at everything beyond being a neat curiosity.

Now they are generating math proofs that eluded humans for 150+ years.  And, yeah, they are still jaggedly bad at some things, but increasingly less and less things.

I'm not afraid of AI taking most jobs _today_, but the rapid rate of capability improvement is mildly terrifying.  I honestly don't understand how people can look at the rate of change and still think that most jobs are default safe over the next few years.

If anything, I think more jobs than we think are already kinda lost to AI, and we just haven't seen the full impact in reality because of cultural inertia.  Wile E Coyote is already partly over the cliff, but we're fine until he looks down.

> **sublinear** (2026-12-04, https://news.ycombinator.com/item?id=50755168):
> I don't mean to be rude, but it sounds a lot more like you want to retire than make a statement about AI.
> 
> AI capability has zero impact on why we hire humans. We hire humans to delegate accountability and come up with new ideas. If you think creativity is simply a permutation of existing information shuffled around or that a machine is capable of accountability, you are a bit of a dinosaur yes sorry. Epistemology and philosophy weren't as relevant to education in your era? I don't know.

> > **bemtevi** (2026-12-04, https://news.ycombinator.com/item?id=50755205):
> > > AI capability has zero impact on why we hire humans.
> > 
> > Not true. People used to be hired to translate documents, to draw illustrations. They were hired for their abilities. Now they are not.

> > > **sublinear** (2026-12-04, https://news.ycombinator.com/item?id=50755208):
> > > They're still employed and probably at the same place too.

> > > > **pjmlp** (2026-12-04, https://news.ycombinator.com/item?id=50755700):
> > > > Not really, especially if they worked with agencies doing CMS and ecommerce sites.
> > > > 
> > > > Now translations, and content image assets are all done via AI tooling.

> > > > > **sublinear** (2026-12-04, https://news.ycombinator.com/item?id=50755745):
> > > > > That's oddly specific. So, what do you think about the rest of web? Are you going to argue like so many have before that it's not "real engineering" either?
> > > > > 
> > > > > Doing anything for the web is a ton of coordination instead of a lone wolf activity so it often strikes a nerve with some people. Web is probably the last thing to be replaced by AI if anything would ever be. It's the low accountability IC work that's going away.

> > > > > > **pjmlp** (2026-12-04, https://news.ycombinator.com/item?id=50757459):
> > > > > > Yeah, oddly specific for those got laid off.

> > > **jenniferhooley** (2026-12-04, https://news.ycombinator.com/item?id=50755447):
> > > Where are you pulling this data from? I just checked whether illustrators dropped to zero employment, as you stated, and I see only a very slight potential dip. It's hard to tell because people with illustration skills move between adjacent jobs every year (e.g., graphic design, web, and illustration). The best I can see is maybe a small dip this year, but it's hard to say, since it looks like normal year-to-year fluctuation. So what stats are you seeing that show illustrators used to be hired and now aren't?
> > > 
> > > I was just looking at the official BLS numbers, and the projections put employment at 28,900 in 2025, falling to 28,000 by 2035 (a 3% decline over 10 years).

> > > > **bemtevi** (2026-12-04, https://news.ycombinator.com/item?id=50760613):
> > > > 1. https://www.resultsense.com/news/2026-11-04-aoi-illustrators-generative-ai-survey-2026/
> > > > 
> > > > 2. https://dl.acm.org/doi/abs/10.1145/3635636.3664263
> > > > 
> > > > 3. https://www.bloodinthemachine.com/p/artists-are-losing-work-wages-and
> > > > 
> > > > 4. https://www.latimes.com/entertainment-arts/newsletter/2026-05-15/essential-arts-may-15-2026-visual-artists-survey-ai
> > > > 
> > > > 5. Personal experience hearing from other illustrators
> > > > 
> > > > 6. Common sense....

> > **georgemcbay** (2026-12-04, https://news.ycombinator.com/item?id=50755257):
> > > I don't mean to be rude, but it sounds a lot more like you want to retire than make a statement about AI.
> > 
> > Nope, I have no interest in retiring.  I'm still employed as a software developer, and probably safer than a lot of people for now (some of the software I work on requires medical compliance, I do a fair amount of hardware design, creating custom validation fixtures for our factory line, and I work for a small company so I'm probably good until the CEO wants to personally babysit the agents).
> > 
> > > We hire humans to delegate accountability and come up with new ideas.
> > 
> > We hire _some_ humans for that.  We also hire a lot of people to execute fairly defined and straightforward tasks, the kind that AI is increasingly good at doing.
> > 
> > Please note that I'm not arguing that AI will take _all jobs_.  It won't for quite some time.  But when it sufficiently replaces even 20% of people in any given career, that's already an economic calamity.  And I suspect in most cognitive fields it will be capable of taking far more than 20% of existing jobs.

> > > **sublinear** (2026-12-04, https://news.ycombinator.com/item?id=50755287):
> > > Your line of argument is the same thing we keep hearing, but it's too hand-wavy.
> > > 
> > > To be a bit more blunt here and loosen up the P.C. gloves, nobody is sad about paralegals getting laid off, least of which those people themselves (they get to collect unemployment). What are we actually talking about then?

> > > > **georgemcbay** (2026-12-04, https://news.ycombinator.com/item?id=50755337):
> > > > > nobody is sad about paralegals getting laid off
> > > > 
> > > > I am sad about anyone getting laid off.  I care about humans.
> > > > 
> > > > > least of which those people themselves (they get to collect unemployment)
> > > > 
> > > > Unemployment benefits don't get you very far in most places.
> > > > 
> > > > They are absolutely awful in California, for example, in spite of this often being branded an overly liberal/commie state.

> > > > **ksenzee** (2026-12-04, https://news.ycombinator.com/item?id=50755404):
> > > > Citation needed. Plenty of paralegals like their jobs. Plus it was one of the few fields left where a smart person without a degree could get in at the ground level. I’m not sure who your “nobody” actually refers to, but you might tighten up your argument.

> > > > **Volundr** (2026-12-04, https://news.ycombinator.com/item?id=50755444):
> > > > > least of which those people themselves (they get to collect unemployment).
> > > > 
> > > > For a few months, at a fraction of what they work making. Unemployment won't take you far.

> > > **forty_shenaniga** (2026-12-04, https://news.ycombinator.com/item?id=50757344):
> > > So we are a much bigger company and actually selling medical hardware. Software is just running on our devices. All the compliance work, all the new CRA tasks (for our non medical products) is so much to do. Nobody wants and can offload this to LLMs. We actually hired two new developers and LLM usage was not a required skill. Of course we are vibing dashboards and some scripts, we are using it for research and not analyze and test our work. But in the core products every line of code has to be signed of and understood. I write my code in Rust, C and C++ by hand and let LLMs check it. This way I know what is happening. I am much faster this way than I was 3 years ago. Code has better quality and needs only few debug test cycles. I do let LLms write Tests. For me this works great, I have alot of fun and I love that I know exactly whats happening in my devices.
> > > You want to stay relevant in technical field? Write the code or tests yourself. Especially the commit messages.

> > **alecst** (2026-12-04, https://news.ycombinator.com/item?id=50755440):
> > Believe what you want, you're just plain wrong. It's impacting my life as a tutor, software developer, and artist, today. And many around me.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755481):
> That's a fair point and I agree that some aspects of jobs are lost and some companies will continue to do layoffs. I think, however, what we're about to get is extreme increase in complexity and performance expectations of humans augmented by AI and not doing the same thing cheaper...
> Anyways, if we're all unemployed by AI no one has any money to spend on anything and the money to run the datacenter or build products evaporates too...

> > **jmoggr** (2026-12-09, https://news.ycombinator.com/item?id=50826300):
> > > no one has any money to spend on anything and the money to run the datacenter
> > 
> > Companies also consume. It is possible to have a functional economy without any involvement from the current crop of consumers (and also without the pesky externalities demanded by them).

**tayo42** (2026-12-04, https://news.ycombinator.com/item?id=50755105):
> Every day I have to stop an agent from piling on complexity to fix a bug and redirect it to the root cause

I don't get how people are actually vibe coding anything beyond a poc or hobby projects. people are out there claiming they don't read code or just merge giant ai changes?

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755291):
> I don't really understand what vibe coding is. I didn't read all 300,000 lines but I did write down detailed plans for how data is processed and handed off between stages and spend maybe 60-70% of my time and AI tokens on refining planning and then only 30% actually building anything. You have to be careful building or you'll go backwards very quickly...

> **kozikow** (2026-12-04, https://news.ycombinator.com/item?id=50755364):
> > I don't get how people are actually vibe coding anything beyond a poc or hobby projects.
> 
> Let's say you get someone who is good at writing pull request description prior to AI days. You paste this PR description to LLM and most of the time it would come up with a similiar code.

**serious_angel** (2026-12-04, https://news.ycombinator.com/item?id=50755135):
```
    > With engineers you align on a vision, remove the roadblocks, and then get out of the way so they can surprise you with their best work. With agents you define the vision and then build systems to rigidly hold them to it, because unlike people, their work drifts in a bad way rather than a good way. People are the opposite;
    > 
    > Source: https://drawsolve.com/blog/building-with-ai

```

Thank you, but not only that.

With LLM/AI - there's no achievement. There's nothing to be proud of. It's effortless, nameless, valueless.

Your are not the author. You wouldn't make it the way it did - it's never yours.

With hands or with people - you achieve.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755261):
> I 100% agree. The care in craftsmanship that is important! Customers can tell is care was taken when something was built...

**jrflo** (2026-12-04, https://news.ycombinator.com/item?id=50755136):
A question about your product- how does the output compare to just asking Claude to run a FEA/CFD simulation based on a sketch? Have you validated against experimental data? I do it frequently and have never had issues with the output.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755250):
> That's a great question:
> Pre Fable 5.2 the consistency of complex problems was dramatically better, raw claude code would get it wrong about 40% of the time. Usually it would make geometric topology errors.
> Post Fable 5.2 and now Carbon/Neon 4 both raw prompting does much better. What my pipeline offers is:
> 1. Fully symbolic solution: everything is fully modifiable and re-solvable with zero LLM
> 2. Low Cost Re-Solve / Edit: Because it's fully symbolic it's extremely efficient to take a solution and ask for a similar solution and depending on what is being updated can be between 5% and 50% of the cost of a fresh solve.
> 3. Validated Solver Kernel: With raw prompting the LLM hand rolls a javascript or other solver each time 
> 4. Cross Model Checks and efficiency: The deterministic orchestrator uses the right model for each step. Some are simple matching, some are complex geometry, this reduces LLM spend and context on your heavy steps and increases speed.
> 5. Ease of use and clean consistent presentation: variables, constants, equations all laid out and written beautifully with hover over definitions. With raw prompting it's hard to understand what the LLM is actually doing in the background and you just have to trust on faith.

**throwaway13337** (2026-12-04, https://news.ycombinator.com/item?id=50755154):
This post sparked a thought about how, yeah, the agents, for me, have felt more like taking away the schlep and leaving me to focus on the hard problems.

It can feel like having a star-trek-episode-like problem. You must deeply think on each thing. And isn't that why I got into coding in the first place?

On the other hand, spending so much time with agents seems to warp reality. I am constantly fighting to make the agents remember what matters about _this_ particular product and to not get bogged down in the details. When my will is weak and I defer to them too much, the project goes sideways.

Interestingly, it's not a one way street. Keeping them on track can cause me to lose the plot, too. An agent's world is one infinitely lost in the details with low taste for what truly matters. It's why their writing style lacks punch. Do I, through osmosis, become more like them?

As someone who has both the luxury and out-of-the-loopness of being a solo SaaS one-man-band (and have been for over a decade), agents hit different for me. They've solved my SaaS  and hopefully will make it obsolete soon. So now I just make things for fun. And it is fun.

Reading HN's comments on what agent development is like for them makes it feel like they are on a different planet. And they are as their worries/incentives/structures are not mine but I could understand their perpsective.

I now use goals.md for high level goals of the project. And instruct agents to talk about reasons for things in docs and to eachother. Since losing the plot is the big issue. I wonder if others are doing the same?

It is no question to me that next year, agents will solve some part of this problem. It's a matter of RL and maybe this post helps in some small way. So I guess this is a snapshot of thought. I believe the article is, as such, a snapshot too. It claims too much future knowledge.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755452):
> I 100% have felt the same: "Keeping them on track can cause me to lose the plot, too"
> In terms of goals.md I had to construct a somewhat more complex system of many different md files defining different aspects, decisions, etc along with using codegraph and auditing plans for redundant machinery before implementing anything...

> > **throwaway13337** (2026-12-04, https://news.ycombinator.com/item?id=50755699):
> > I did something similar here. I have a lot of docs architecture and what I call "contortions" - ways in llms contort hard requirements where there aren't any. Part of the fight is keeping provenance clear. Who said what? claude models are terrible at this.
> > 
> > I also made something I call "agent archive" which is a cli that allows searching of previous conversation across all agents available to all agents. It does some post processing to make it easier for agents to search (which project, who said what, and I've experimented with various superseded-by chains).
> > 
> > Paired with the skill of 'what did <user name> say' skills that help agents find the truth of things on their own, and documentation that have a universal reference against agent archive, it's become, well, a system.
> > 
> > A weird side effect is that now reading the docs looks a bit like reading the bible. They quote me verbatim with a reference.
> > 
> > e.g.
> > "run performance tests narrowly and to answer a specific question" (throwaway13337, c343m3433)
> > 
> > Hard rules are bad. But I give guidances that asks the agent to make judgement calls. But with so many guidances, I fear even those contort the models.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756463):
> > > I'm really interested in your agent archive. That sounds like it could have saved me a lot of pain...

> > > **cootsnuck** (2026-12-04, https://news.ycombinator.com/item?id=50762731):
> > > > I also made something I call "agent archive" which is a cli that allows searching of previous conversation across all agents available to all agents. It does some post processing to make it easier for agents to search (which project, who said what, and I've experimented with various superseded-by chains).
> > > 
> > > I literally have done exactly the same thing haha. It's funny to see which problems we're all individually encountering and then solving in very similar ways.
> > > 
> > > I started creating more of these types of CLIs and programs to the point where I now created a "tools registry" to help me (and my agents) keep track of and share the various tooling. It's been fun to slowly but surely start to wrangle my tool sprawl across projects and also gradually deepen the capabilities of the tools since I know they're far more accessible now to my workflows.

> **basch** (2026-12-04, https://news.ycombinator.com/item?id=50755556):
> Losing the plot is one issue that happens at the high level AND in the weeds.
> 
> Countless times a task somehow gets plot into two parts and the parts start to widely diverge in the way they accomplish something and also start to overlap until task a and task b cover the same ground but both run and task a takes 100x as long and then gets discarded before task b runs.
> 
> They get so caught up in solving the little problems along the way. Every discussion that remotely involves two steps or stages or phases inevitably causes massive bloat. And it’s easy to miss it for a couple cycles cuz by the time you sent your last set of commands you’re already writing the next ones and you haven’t even seen what it came back with. I consistently feel a step ahead of the ai, and I want a way to both queue my thoughts for the next turn AND inject them while the context is running without pressing stop.

> > **intended** (2026-12-05, https://news.ycombinator.com/item?id=50770944):
> > > They get so caught up in solving the little problems along the way. Every discussion that remotely involves two steps or stages or phases inevitably causes massive bloat.
> > 
> > Could you give an example?

> **upupupandaway** (2026-12-04, https://news.ycombinator.com/item?id=50755590):
> > This post sparked a thought about how, yeah, the agents, for me, have felt more like taking away the schlep and leaving me to focus on the hard problems.
> 
> Will there even be hard problems (as we define them today) as models get better and better? At least _hard_ as it's defined today (e.g. build a global scale VRP solver for billions of orders) seems to be on its way out.
> 
> A positive view of the future is that we will set the bar much higher at what we consider hard problems and will pair up with AI on those. Impossible to know the consequences of a less positive view.

> > **oblio** (2026-12-04, https://news.ycombinator.com/item?id=50756527):
> > > Will there even be hard problems (as we define them today) as models get better and better?
> > 
> > Reality is a fractal, it's infinite. It also seems the complexity and difficulty of zooming in more on the fractal scales logarithmically.
> > 
> > So I expect that our new found intelligence firepower will bog down soon, farther than we thought we would reach 5 years ago but much closer than dreamed 2 years ago or even now.

**bemtevi** (2026-12-04, https://news.ycombinator.com/item?id=50755196):
> AI will not take most jobs [...] Every day I have to stop an agent from piling on complexity to fix a bug and redirect it to the root cause.

Even if AI does not take most jobs, this still implies many jobs are being transformed into shit. I don't want to have to manage agents. There's a reason I'm not a manager

> It felt more like having routine tasks removed from my day and being left with nothing but hard decisions.

Harsh too because a little routine is quite nice to take a breather. hey, I'm above average in the productivity department. But no one can work sanely if every moment is hard decisions.

> AI coding tools, and soon many other kinds of tools like DrawSolve, will let anyone with a clear concept turn it into something real.

I'd rather do it myself, without AI.

> They are tools. Incredibly powerful tools, but tools. They take input, produce output, and stop.

That doesn't negate the fact that malicious people will use these tools for incredibly malicious ends.

In other words, another myopic article from someone who has managed to benefit from AI. Doesn't say much.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755276):
> It's true that malicious people may use AI for evil; but I think this may be true for all technology...

> > **bemtevi** (2026-12-04, https://news.ycombinator.com/item?id=50760629):
> > Of course, but the damage done is proportional to the power of technology, and AI is too powerful for us to handle.
> > 
> > It boggles my mind how many times I have heard the rebuttal that you make, which attempts to sidestep the problem of speed or power of the technology. The speed is what makes AI different.

**AmazingEveryDay** (2026-12-04, https://news.ycombinator.com/item?id=50755304):
James_Stryker do you now deploy advanced AI bot networks to upvote your posts on HN.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755570):
> I wish...

**BrokenCogs** (2026-12-04, https://news.ycombinator.com/item?id=50755327):
Off topic: any chance the author is related to Homer Stryker (founder of Stryker)?

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755457):
> Same spelling so potentially very very distant but I don't believe I'm related...

**mereck** (2026-12-04, https://news.ycombinator.com/item?id=50755392):
I wish people could honestly promote their projects instead of this roundabout linkedin "build in the open" crosspost with a clickbait title. Just tell us what you're selling without telling us why everyone is wrong.

> **jrflo** (2026-12-04, https://news.ycombinator.com/item?id=50755726):
> Yeah it's weird. Whenever I've tried to promote something I built people always say "this is an ad!!!!!" and react negatively. But considering this is somehow the #1 post right now, I suppose you gotta do what you gotta do...

**momojo** (2026-12-04, https://news.ycombinator.com/item?id=50755418):
I enjoyed the writeup. Thanks for sharing!
 - How crowded or uncrowded is the space? If one man can do it, why can't others? What's your moat?
 - I would have liked to know why James Stryker is the right man to build this tool. Nowadays I care less about _how_.
 - "I rebuilt the backend pipeline from 89 steps down to 15" I would love to hear more about this part!

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755524):
> The engineering tool space is quite crowded but almost everyone else is going after automating the current workflows where what I'm trying to build is enabling a workflow that most engineers actually skip at the architecture phase. In a world of AI it's true moats are very hard to defend; I'm just focussed on bringing value to customers and suspect things will work out ok...
> 
> The 89->15 step rebuild was pretty nuts; I did it over just under 2 weeks start to deploy and actually made some big mistakes I wouldn't repeat if I had to do it again. I ended up creating two parallel pipelines on the same codebase with a toggle so I could easily benchmark but by halfway through I was already convinced across hundreds of problems the new pipeline was superior so that ended up being a huge amount of extra effort for little utility; it also hightened the risk of the AI wanting to reinvent things that I already had working smoothly in the old pipeline. Lessons learned...

**binarymax** (2026-12-04, https://news.ycombinator.com/item?id=50755454):
There are a great many software jobs that are tedious and menial, and not complex at all.  Not everyone is working on solvers or other super hard problems - many developers make simple business workflows and glue components together.  Those jobs are most certainly at risk.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755593):
> I agree if the job remains just glue components together they'll be displaced. What I think will happen is the glueing will get easier and free up bandwidth to do much more and deliver greater value...

> > **colecut** (2026-12-04, https://news.ycombinator.com/item?id=50755656):
> > That is what should happen, but only a minority will actually do it because most humans are horrible at adapting.
> > 
> > DJing is an example... it used to require beatmatching vinyl records, which was a near constant task...   Now there is sync, which frees up 95% of the DJ's time and attention, yet very few actually do anything extra with that time.

> > > **cmrdporcupine** (2026-12-04, https://news.ycombinator.com/item?id=50755750):
> > > Frees them up to pump their fists and wiggle their hips and make hand motions and concentration faces imitating what we used to struggle to pull off on our 1200s

> > > > **solyin** (2026-12-04, https://news.ycombinator.com/item?id=50755980):
> > > > and throw cake.

> > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50756056):
> > The funny thing is that AI is getting better at taste, design sense, and designing high level components and architecture rather rapidly. It's interesting to watch -- design and taste feels like it's 2024 level compared to coding, so a year or two behind being able to take over for people, depending on the person and the quality required. It's already much better than some people I know.
> > 
> > Meanwhile, taste and design sens comes from feeling the grain of the problem by working with the components directly. The friction that humans use to develop their taste is being removed, and it shows in the loss of skills.
> > 
> > The things AI is improving at slowly are things like cleaning toilets. It's looking like for most people, their marketable skills may consist of reaching into awkward corners more cheaply than robots.

> > > **PaulStatezny** (2026-12-04, https://news.ycombinator.com/item?id=50756210):
> > > I don't know... if you're having AI design an entire product, it doesn't seem to be great about creating a consistent, cohesive feeling product.
> > > 
> > > It's the same old issue of limited context. LLMs can't hold a fraction of the amount of compacted vision that humans can for things like product designs. Sure, if you put a ton of effort in to scaffold things for the LLM then you can get a good approximation. Emphasis on "ton of effort".
> > > 
> > > To make things worse, AI doesn't have any human senses so it regularly makes designs where something's "off" / feels awkward, but in a sense that the LLM simply can't detect.
> > > 
> > > For the record, I'm talking about frontier models.

> > > > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50756280):
> > > > Oh, it's certainly not fully there yet, but less than a year ago AI was also totally ass at coding and math. That's why I said it's rapidly improving at it.
> > > > 
> > > > Give it a year.

> > > > > **Analog24** (2026-12-04, https://news.ycombinator.com/item?id=50757811):
> > > > > It is much easier to train a model on math and coding tasks

> > > > > > **0c3ca83** (2026-12-04, https://news.ycombinator.com/item?id=50761486):
> > > > > > And yet, it already works "good enough" for some things. It's visibly improving.
> > > > > > 
> > > > > > It seems like a bad bet to assume it's going to stop improving.

> > > > **epihelix** (2026-12-04, https://news.ycombinator.com/item?id=50756683):
> > > > Decide on your design language early, and bake it into documents you reference in your AGENTS.md with clear instructions to follow this for all app design language.  Ideally, cross reference in your architecture docs.
> > > > 
> > > > You have to do this yourself, but it seems to work fairly well IME.  Agents just need to know what you want, and given that design language is a personal aesthetic choice, this naturally has to come from you.

> **VirusNewbie** (2026-12-04, https://news.ycombinator.com/item?id=50755910):
> Weren't they always at risk some way or the other, between RoR or NoCode or XML or anything really?  I suppose LLMs are the first one that feels like _two_ big steps forward vs. just one, but this has been happening for 30 years.

> > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756281):
> > I think you're correct, almost nobody still writes in machine code...

> **kohukohunui** (2026-12-04, https://news.ycombinator.com/item?id=50755971):
> I'd say that _type_ of work is definitely at risk. A lot of employment though is just basically last in before the drawbridge goes up. Companies often struggle even to work out what soft of software job they need done, let alone how to recruit for it.
> 
> And there's not a clean short term mechanism where everything nicely shakes out where the remaining work is assigned logically, like shaking out cake dough in a tin to even it out. Orgs tend to just stop hiring rather than shed a few, hire a few less.
> 
> To layer on all of that, change is happening _fast_. Way faster than how some normal types of attrition might help soak up, eg retirement, more/less people entering the workforce.

> **01100011** (2026-12-04, https://news.ycombinator.com/item?id=50756286):
> And the most tired view I see now is “AI is X so it will not do Y”.
> 
> Yeah, sure thing boss.
> 
> I’d say we could, if management was aggressive enough, fire 80% of our team next week and not lose productivity. AI is making a lot of people irrelevant. I work on a rather popular piece of systems software. These are mid-level engineers and aren’t working on simple problems.

> > **pendenthistory** (2026-12-04, https://news.ycombinator.com/item?id=50758180):
> > Unfortunately, firing 80% would probably speed up development by a significant factor. The overhead of human communication, planning, alignment, meetings etc is the greatest bottle neck. I've decided on working alone and it's been great. I will not bring in more people unless their area of responsibility is basically orthogonal to mine. Single, or few person teams will run circles around legacy businesses from before the AI era.

> > > **dapperdrake** (2026-12-04, https://news.ycombinator.com/item?id=50763069):
> > > This happened in the 1970s, 1980s, and 1990s, as well.  The best teams were two or three effective competent people in a room.  With budget for hardware (and today tokens).
> > > 
> > > Kernighan and Ritchie, Thompson, Knuth, the three Novell guys, Jobs and Wozniak.

> **crazygringo** (2026-12-04, https://news.ycombinator.com/item?id=50756557):
> The jobs aren't really at risk.
> 
> They are just transitioning to overseeing all of the simple business workflows get built, and overseeing that all of the components are glued together in the right place.
> 
> All that oversight still has to be done. The only difference is that instead of spending 25% of their time on tickets and 75% their time coding, now they spend 80% of their time on tickets and 10% of their time prompting and 10% of their time on quality checking.
> 
> They've still got to go through each ticket and decide on the priority and investigate the solutions and pick the right one and verify that it works.
> 
> And nobody's running out of tickets. AI is letting their competitors deliver faster, so now their company has to deliver faster as well.

> > **whycombilater** (2026-12-04, https://news.ycombinator.com/item?id=50756815):
> > I mean, maybe for another 2 or 3 years.

> > > **B4uler5** (2026-12-04, https://news.ycombinator.com/item?id=50757764):
> > > What “improvement” in your opinion would change that?

> > > > **whycombilater** (2026-12-04, https://news.ycombinator.com/item?id=50760115):
> > > > A few years ago LLMs couldn't give you a sensible paragraph of text.
> > > > 
> > > > Last month, an LLM proved the Riemann hypothesis.
> > > > 
> > > > Humans don't grok exponential growth.

> > > > > **B4uler5** (2026-12-04, https://news.ycombinator.com/item?id=50760852):
> > > > > I grok it, I just don’t see it. Opus 4.5 to 5.5 is a reduction in mistakes and the patterns it produces are less painful to unpick. We’ll see I guess. Maybe you’re right and I’m just holding it wrong.

> > > > > > **whycombilater** (2026-12-04, https://news.ycombinator.com/item?id=50761644):
> > > > > > 10 years post ENIAC, computers were room-sized machines full of glowing vacuum tubes, owned only by governments, that basically just crunched numbers.
> > > > > > 
> > > > > > We aren't even 10 years in yet.

> > > > > **preg_match** (2026-12-04, https://news.ycombinator.com/item?id=50768028):
> > > > > It’s not that people don’t think AI will be capable of doing these (relatively simple) jobs, they can do them today. I bet if you just hooked up an LLM to Jira it could find and pound out tickets.
> > > > > 
> > > > > The problem is that that’s not actually what people want. You need engineers to refine what you’re doing and make sure you’re not doing stupid things.
> > > > > 
> > > > > Yes you can have product managers and sales people just prompt and create the product. The code will work too. But they’ll go mad with power and absolutely destroy the product. You need pushback and human oversight.
> > > > > 
> > > > > If a PM suggests a “feature” that would require a fundamental redesign of the apps data model, you’d say no. You’d suggest they modify the feature to make it make sense with how the app functions.
> > > > > 
> > > > > But if you ask an LLM to implement that same feature, it will do it and make a 1 million line pull request.

> > > > > > **whycombilater** (2026-12-05, https://news.ycombinator.com/item?id=50773915):
> > > > > > The assumption seems to be that that tech is dropped into certain roles but it's limited because there are problems, whereas the tech just completely changes the jobs.
> > > > > > 
> > > > > > When you replace horses you get motorways, not people figuring out how to park cars in stables.

> > > > > > **preg_match** (2026-12-08, https://news.ycombinator.com/item?id=50803779):
> > > > > > I agree that product managers and such can become more technical. But, I do think the inverse is more likely - that engineers become more client focused and client facing.

> > > > > > **whycombilater** (2026-12-08, https://news.ycombinator.com/item?id=50810876):
> > > > > > The skills required have violently changed.  Some are now close to meaningless, some are now dramatically more important.
> > > > > > 
> > > > > > Customer facing staff are arguably more adept with language, but they use it to deal with various issues - managing emotions being a big one.  Communicating with a customer often doesn't tell you what they want at all, just what their problem is.
> > > > > > 
> > > > > > LLMs need very specific unambiguous language that defines requirements exactly.
> > > > > > 
> > > > > > We should probably all be learning German.

> > **lovich** (2026-12-04, https://news.ycombinator.com/item?id=50759424):
> > > The jobs aren't really at risk.
> > 
> > The current job market and layoffs in the past 2 years disagree with you.

> > > **dgb23** (2026-12-04, https://news.ycombinator.com/item?id=50760031):
> > > There are signs of recovery and an increase in demand for SWE.

> > > > **weakfish** (2026-12-04, https://news.ycombinator.com/item?id=50762456):
> > > > yeah, my read on the data [0] is that layoffs were mostly driven by post-COVID overhire correct + ZIRP ending, and then transferring capex to AI investments. Seems we're headed from a dip below COVID back towards a pre-COVID baseline.
> > > > 
> > > > [0] https://fred.stlouisfed.org/series/IHLIDXUSTPSOFTDEVE

> > **iforgotmypasswo** (2026-12-04, https://news.ycombinator.com/item?id=50759746):
> > I can at least confirm from anecdata that offshore jobs are at risk and the on-shore replacements are a mix of software engineers and SMEs. In the past on-shoring would have purely involved engineering hires.

> > **ponector** (2026-12-04, https://news.ycombinator.com/item?id=50761059):
> > Jobs are definitely at risk. Instead of team of 4 it will be now team of two engineers overseeing swarm of agents. Engineers also could be hired from offshore (cheaper) location as well.

> > > **disfictional** (2026-12-06, https://news.ycombinator.com/item?id=50787165):
> > > As a hiring manager, this is exactly what's happening. Teams are half the size of a year ago, and new hires are in low cost geos. All mandated by C-Suite.

> **lionkor** (2026-12-04, https://news.ycombinator.com/item?id=50757810):
> Current AI is like that "average" metaphor, it goes like "if my head is at 80 degrees and my feet are at 0 degrees, the average temperature is 40 but my head is burning off and my feet are freezing off".
> 
> AI is like that. If you look at the average performance of AI agents writing code, you'd be pretty happy. But if you engage with it and look at the actual "data" (inspect the code your agent wrote) you should quickly see that it's a lot of highs and a lot of lows mixing to an ok average.
> 
> You get absolute dog shit architecture, in one part, weirdly compact code, strange copy paste of code, in one part of the project, and in another part you get the cleanest file you have ever seen.
> 
> It's very, very unreliable and I'm baffled people can be so confident that LLMs can do even menial task well.
> 
> LLMs have good performance on average, with a standard deviation so large (and growing) that should probably blink red and beep if I wrote it down.

> **wickedsight** (2026-12-04, https://news.ycombinator.com/item?id=50758607):
> > Those jobs are most certainly at risk.
> 
> I think it might be the opposite. The reason why:
> 
> https://xkcd.com/1205/
> 
> This table is still true. But what used to take a dev that makes 'simple business workflows' a month, now takes him 5 days. So the number of processes/workflows that become feasible for automation becomes significantly bigger.
> 
> I think the main reason that this isn't really happening at a large scale yet is that most businesses aren't capable of building software as fast as we can now write the code. The bottle neck becomes everything that isn't the writing of code. And while most organizations pretend to do Agile/Scrum, almost none of them actually do. Actual Agile would really help (imho) by allowing you to fail fast and deliver more.

> > **dapperdrake** (2026-12-04, https://news.ycombinator.com/item?id=50763108):
> > This is half of the reason why Jevon's "paradox" isn’t a paradox.  (It is paradoxical if your assumptions are garbage.)
> > 
> > The other part is that going from something costing you $0.01 to suddenly making you $0.01 makes doing that something suddenly very interesting.
> > 
> > Cambrian explosion.

> **kypro** (2026-12-04, https://news.ycombinator.com/item?id=50759892):
> This never used to be true. It was something that really started to happen in the early 2010s when a lot of common problems were solved with various software frameworks and libraries – all of which became easier to incorporate with package managers.
> 
> Pre-2010 software development was much more difficult imo because you constantly had to figure out how to do basic stuff without a huge library of online resources, AI, or open-source libraries.
> 
> I remember in the 2010s I realised most of my day to day work was becoming as you describe – tedious and menial. I tried to switch things up so I could focus on more interesting and novel stuff, but then AI came along and has now more or less taken that too.
> 
> I feel like most SWEs are now basically just doing some mix of product management and QA – kinda figuring how the product should function at a high level and ensuring that the AI isn't producing complete slop. For now some of my technical skills are still useful, but every week I feel them being less and less so.

**ChrisMarshallNY** (2026-12-04, https://news.ycombinator.com/item?id=50755473):
That's one of the most sensible treatises I've seen on the subject.

As more and more people _ship_ with LLM-driven work, we're going to start seeing best practices and patterns emerge; just like with every other new tech that has come down the road.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755596):
> Thank you!

> > **0xpgm** (2026-12-04, https://news.ycombinator.com/item?id=50756198):
> > Will also echo the same. It's refreshing to see grounded reasonable and flexible views on AI by an actual builder, instead of all the end-of-the-world hyperbole.

> **lern_too_spel** (2026-12-04, https://news.ycombinator.com/item?id=50756724):
> The best practices when AI could write a function not that long ago  are different from the best practices when AI can implement a feature and close an issue now and will be different from when AI can build the whole product and different from when AI can run the whole company and different from when AI can run an entire society.
> 
> Intelligence is a fundamentally different kind of technology, and a lot of people are mistaking the current exponential growth in capabilities with a belief that the capabilities they have today will be the same as the capabilities they have in a year. Professional mathematicians did not make that mistake but were still surprised by how quickly things changed.

**Yamata** (2026-12-04, https://news.ycombinator.com/item?id=50755503):
Thank you for the write-up. It’s nuanced, it’s opinionated, and it’s well-argued. I agree with basically half of it and disagree with the other half (based on my own personal experience). It left me with the impression that you must be a great person to work with and/or to have an insightful discussion over drinks. Best of luck with the product!

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755585):
> Thank you!
> I'm sure my past self would have disagreed with about half of my current self ;)  probably the same for future self...

> > **CSSer** (2026-12-04, https://news.ycombinator.com/item?id=50755605):
> > Your article is the first I’ve read on this subject that has me consistently nodding throughout it. Honestly when people ask me for my thoughts I might just start sharing this link. It includes a lot of analogies I’ve used personally.

> > **pier25** (2026-12-04, https://news.ycombinator.com/item?id=50756011):
> > Well put!

**trebaud** (2026-12-04, https://news.ycombinator.com/item?id=50755518):
I'm always surprised when I read something equivalent to "AI will never do X" with X being a thing done by humans now. This is based on very bad epistemics imo. Plus almost every one of these assertions are based on experiences the writer has with the current version of commercially available models.

> **nfw2** (2026-12-04, https://news.ycombinator.com/item?id=50755634):
> I agree. It's weird to find myself disagreeing with basically every confident opinion on AI because they always seem to be one of two:
> 
> - AI will take everyone's job in the next (1, 2, 5, 10, etc.) years
> 
> - AI is never going to be able to do (insert ineffable human task)
> 
> I don't necessarily think these sort of statements are certainly untrue, but any confidence about them seems unjustified.
> 
> That said, I've also observed that AI does have some sticky issues that the current trajectory of models doesn't seem to be close to cracking, like sycophancy, attention to detail as context sizes increase, fuzzy judgment calls without explicit guidance, passing over obvious design flaws until you point them out.
> 
> Harnesses can help all of these issue, but developing harnesses as a business seems dangerous because of "the bitter lesson". It makes me wonder if the LLM paradigm will always need accompanying harnesses to smooth over the rough edges.

> **viceconsole** (2026-12-04, https://news.ycombinator.com/item?id=50757285):
> At least it's a falsifiable position. Anyone claiming that AI will be able to do X "eventually" without putting a definite time bound on it isn't making a falsifiable claim.

**agnishom** (2026-12-04, https://news.ycombinator.com/item?id=50755528):
> AI agents are not like us. They are unbelievably good at some tasks and unbelievably bad at others.

While I agree, the problem is that AI does not have to be good at the task to replace the job, it just has to appear to be good (for people who do not know any better, or do not care).

For example, a lot of people are using Generative AI to create posters and websites. There are many flaws with them. They are not caught because people look at it for a split second and do not care about the details.

> **yojat661** (2026-12-04, https://news.ycombinator.com/item?id=50755565):
> Those businesses will fail. Businesses and people who care will succeed.

> > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755574):
> > 100%!

> > **pjmlp** (2026-12-04, https://news.ycombinator.com/item?id=50755719):
> > I keep seeing the same about offshoring, and the reality is most don't really care.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755567):
> You bring up a good point. I think the companies that do this are short sighted and will fail in the long run. If I learned anything from my 23 years in product design it's that almost limitless pursuit of perfection wins over cranking out large range of offerings...
> The opportunity with AI is to push perfection further and not to make the same thing quicker...

> > **agnishom** (2026-12-04, https://news.ycombinator.com/item?id=50755998):
> > It appears that you subscribe to the hypothesis that the emergent behavior of markets, where each player behaves in their own interest, ultimately finds its way towards an equilibrium which is better for all the players. I hope you are right.

**skeledrew** (2026-12-04, https://news.ycombinator.com/item?id=50755599):
> unbelievably bad at others

I would so love if there's a regularly updated site listing things people say AI's bad at, jobs AI won't take, etc and the date it's said/added, and the date when someone realized that AI now does that thing/job well.

**robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50755676):
"AI will not take most jobs .... AI adds enormous leverage to your ideas, but without the ideas it is essentially a space heater in a datacenter."

I question that it doesn't have ideas. It certainly has ideas when I work with it.  Maybe not the "grand big picture" ideas, but a ton of smaller ideas during the process.

But here the thing.  I always thought of myself as an idea person. I hold patents, some of which are quite popular things that have gotten tons of usage and made my company lots of money.  Not saying that to brag, but to put the following statement into context.

Most employers are not after your ideas. With a few rare exceptions, they just shoot them down and tell you it isn't your place.  If an idea is just a little thing, sure, but those things AIs can do today.

More importantly, look how fast things are progressing. How far out are you making this prediction?

So saying "most jobs" aren't at risk because humans do ideas better than machines seems to be grasping at straws to keep human relevant.

> **nfw2** (2026-12-04, https://news.ycombinator.com/item?id=50755701):
> Tangential aside, but yesterday, the Boardy bot randomly messaged me an unsolicited idea on how to fix a product architecture issue I was blocked on from weeks prior (I had already solved it), apropos to nothing, and seemingly irrespective of anything Boardy (a people-connecting agent) is supposed to be doing.

> > **robbrown451** (2026-12-04, https://news.ycombinator.com/item?id=50755867):
> > Not tangential at all...
> > 
> > But yeah, thats kind of cool.  Even if you didn't want it to do that. :)

**randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50755703):
I’m curious how you organized the agent sessions over time, and reconciled parallel sessions that could have drifted from the intent.

I’m a neurobiologist by training, and this sentence made me whoop and grin:
As soon as you stop sending an AI inputs, outputs always stop.

This. So this. Thank you for calling it out. People tend to ignore this and descend into fantasies of consciousness and motivated agents, missing out this key distinguishing factor of human consciousness: it continues on sans input. It is, as Stuart Kauffman says, closed to causation, in a way no AI agent is or threatens to be, so long as we stick to the current architecture.

Thanks for a lovely write up. I do wonder if the app can handle biology drawings and questions. Going to give that a try.

> **jibalt** (2026-12-04, https://news.ycombinator.com/item?id=50755752):
> Except that it's not true ... AI agents can be directed to carry on indefinitely.
> 
> And why do people throw consciousness into it? There are plenty of non-conscious autonomous agents in the natural world.

> > **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50755818):
> > > AI agents can be directed to carry on indefinitely.
> > 
> > Nope. The harness, a python program, can continually pass a growing text input to an API continuously, but the model calls are discrete. There is no innate continuity to them, and they are stateless in operation. Furthermore, this wouldn't even work without the harness also compacting the input.
> > 
> > Animal brains are active _without input_ even in complete sensory deprivation your brain humming away emitting alpha waves. LLMs have no analogous continuous function.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755871):
> > > Yes, the only reason they carry on is because the output is fed back in as an input. 
> > > In my program the orchestrator is a python program so unless it sends something (even within an agentic loop) nothing will happen...

> > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50756065):
> > > Yeah. The harness doesn’t create a continuous forward pass through the model. Even if it did, and we paid the energy cost for it, those weights will be static the whole time and will have to recompute with updated context. Over and over and over. Nothing accumulates except as notes that need to be read and their meaning against experience so far computed. And stale data has no temporal valence baked in like with memory, so an agent can be on day 20 and spend hours chasing information and assumptions from day 5….

> > > **jodrellblank** (2026-12-05, https://news.ycombinator.com/item?id=50769639):
> > > Complete sensory deprivation is not without input; you have balance, proprioception, heartbeat and pressure wave, abdomen and chest movement for breathing, smell, temperature, aches and pains and cuts and bruises and stomach aches or gas or toothache, skin sensation of what you're wearing, sitting on, standing on or floating in, your body hair movement amplified by mechanical leverage as relatively long hairs move small follicles, and though you aren't aware of it the brain is connected to the hundreds of millions of neurons in the gut, and it's receiving in the blood supply anything that can cross the blood-brain barrier like some caffeine you drank earlier, hormones like Insulin, Leptin, Testosterone; at some point your stomach will secrete grehlin and your brain will get that as an "I'm hungry" input and think about ways to get food.

> > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50776123):
> > > > None of those are "inputs". They're arms of a feedback loop that got triggered in part by the brain. You can't talk of the brain ignoring the context of the body it's in and arrive at correct conclusions.

> > > > > **jodrellblank** (2026-12-06, https://news.ycombinator.com/item?id=50780174):
> > > > > > "_You can't talk of the brain ignoring the context of the body it's in_"
> > > > > 
> > > > > That's what I'm saying to you, all of those are inputs, you can't talk of the brain "in sensory deprivation" and assume that just because you aren't seeing, hearing, or feeling anything exciting in a quiet room, there are no inputs to the brain.
> > > > > 
> > > > > Being 'triggered' by the brain is no distinction at all, an LLM or AI could trigger arms of a feedback loop later on, and that would anull your position just as effectively.

> > > > > > **randomImmigrant** (2026-12-06, https://news.ycombinator.com/item?id=50781959):
> > > > > > Yeah no. The brain and body are not separate systems in the first place. The LLM comparison holds. During sleep/sensory deprivation, you get no inputs from outside the organism. That's the equivalent situation to compare to LLMs unprompted.

> > > > > > **jodrellblank** (2026-12-06, https://news.ycombinator.com/item?id=50785562):
> > > > > > > "_During sleep/sensory deprivation, you get no inputs from outside the organism_"
> > > > > > 
> > > > > > So when I'm asleep and I wake up because a dog was barking, I didn't hear the dog, I just woke up by magic? And when the bedsheets are tangled and pulling on my skin and I half wake up to move them, I didn't _know_ they were tangled because I can't feel things on my skin when I'm asleep for some reason? That's so silly, nobody could believe that.

> > > > > > **randomImmigrant** (2026-12-06, https://news.ycombinator.com/item?id=50786165):
> > > > > > It's interesting you picked a dog barking. You do know people sleep through that? And that's because our auditory processing is turned down during sleep. We aren't dead, so it's not like nothing at all can jump the higher threshold the body sets and get a response. But the body and brain ignore all kinds of sounds they wouldn't if you were awake. This doesn't happen when you sleep?
> > > > > > 
> > > > > > Yes, you _half wake up_ to untangle your sheets. You can't been in restful sleep and move your sheets, that's a contradiction in terms.

> > > > > > **jibalt** (2026-12-12, https://news.ycombinator.com/item?id=50864764):
> > > > > > Your correspondent is grossly intellectually dishonest, which is no fun.

> > **jibalt** (2026-12-04, https://news.ycombinator.com/item?id=50756718):
> > > AI agents can be directed to carry on indefinitely.
> > 
> > > Nope
> > 
> > Yep.
> > 
> > > The harness, a python program,
> > 
> > All possible harnesses are not some specific Python program.  There are in fact agents that have done this until they were shut down.

> > **jibalt** (2026-12-05, https://news.ycombinator.com/item?id=50769456):
> > And here is direct evidence: https://echo.ls/dots-cwc/

> **voidhorse** (2026-12-04, https://news.ycombinator.com/item?id=50755782):
> Here here. It's astonishing to me how many people are quick to believe in the possibility of consciousness for stateless functions running on servers.
> 
> Even a passing familiarity with the animal brain posits far more differences than similarities, but no one seems to think this matters. The ideological currents and fantasies are strong right now. It's refreshing to see such a sober take make the main page on HN.

> > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50755993):
> > It’s down to continual dynamics not being a big part of our digital computing revolution _except_ as software abstraction. I dunno if I’m saying this well, but the Von Neumann architecture imposed a fork between memory and activity that biology simply doesn’t have, at any level. Every biological synapse is being constantly reconstructed. And it’s being reconstructed for reasons that are untethered from the specifics of the information dynamics their structures permit.
> > 
> > Ignoring the basal autopoetic loops that drive all of biology and only focusing on some static abstractions only gets us so far. We try to bolt on continuity into our harnesses, writing in language or code the structured way the memory needs to handle all the changes over time.
> > 
> > All that is part of the systemic grammar of not just the brain, but the rest of the body as well.

> > **pessimizer** (2026-12-04, https://news.ycombinator.com/item?id=50756036):
> > > Here here. It's astonishing to me how many people are quick to believe in the possibility of consciousness for stateless functions running on servers.
> > 
> > It drives me nuts. AI is awesome, but it's not doing anything I couldn't do by mail, it's just doing it quickly. It's an imitation of life. The entire concept of them is to _guess_ what life might do by picking the most common sample.
> > 
> > And I'm totally amenable to supernatural ideas like souls being trapped in matrices (a matrix is magic, you can basically store infinity in them; mathematical black holes) or spontaneously arising from matrices. But AI isn't implemented _on_ the matrix. The matrix is saved, values are pulled from it and operated on, then those values are stored again. This is done tons of times on request until an output is determined. Then the external user who asked for the input uses that output, maybe modified maybe not, to run against the matrix again.
> > 
> > That isn't consciousness. Even if humans use the _exact same processes internally_, which is unlikely, it's a speculative simulation of life. If the matrix changed its own values, I might not change my mind, but I certainly wouldn't have an argument that would be convincing to me that it wasn't conscious. I actually think making something like that should be illegal because you would have to give it rights and citizenship.
> > 
> > LLMs are valuable because they are obviously not alive. If LLMs are alive, the postal service is alive. If LLMs are alive, computers were alive _before_ the LLMs were run on them.

> > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50756079):
> > > Thank you! That’s very well put.

> > > **jodrellblank** (2026-12-05, https://news.ycombinator.com/item?id=50775222):
> > > You are using emotional terms with vague definitions to push the idea that 'imitations' and 'simulations' are inferior. What's is there between _real_ changing of weights and _simulated_ changing of weights which makes a meaningful difference for you? Is your comment any more than this Calvin and Hobbes cartoon satirising art commentary?
> > > 
> > > https://static1.srcdn.com/wordpress/wp-content/uploads/2024/09/calvin-hobbes-july-20-1993-calvin-explains-the-distinctions-between-high-and-low-art-to-hobbes.jpg
> > > 
> > > "Ion pumps moving Sodium charges through cell membranes..  biological, not understood, real consciousness."
> > > 
> > > "Transistors moving charges through gates into DRAM cells..  imitative, understood, not consciousness."
> > > 
> > > "Transistors trapping a supernatural soul which adjusts DRAM cells.. not understood, real consciousness."
> > > 
> > > "Numbers representing charge movement.. simulated, understood, not consciousness."
> > > 
> > > Hundreds of years ago before we had drugs to act on mood, medical records of damage to brain areas causing specific changes to personality, before we knew how effectively people can be influenced by suggestion, before information theory, electricity, microscopes, before cognitive biases or spaced repetition learning, there was lots of room to think of humans doing something supernatural. Gradually that has been turning into a "God of the Gaps" situation, "there must be something which makes humans special and it must be somewhere we haven't looked yet" and that seems to be what your comment is arguing. Separate from whether LLMs are or are not conscious, there can't be real machine consciousness because ... you don't want there to be.
> > > 
> > > If history lasts long enough, we are going to make a robot body with legs and arms and cameras and microphones and each one hooked up to different hybrid AI systems and it will be a schizophrenic patchwork Frankenstein's monster thing. Then we will wrap it into a Hollywood white plastic body and redirect the constant log output to /dev/null and connect the AIs together to discuss and agree between themselves on goals and approaches. And then humans who grow up in that world will see it just like Commander Data and believe that it has a conscious and a sub-conscious and an internal-voice and goals and desires and everything.

> **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50755797):
> It's a trivial exercise to make the outputs carry on.  Why do you find motivated agents to be a fantasy?

> > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50756035):
> > In part because of how trivial that “carrying on” is. It can literally be corrupted by some document the agent comes across in its daily activity. It’s carrying on no different than a for loop is carrying on.
> > 
> > More, it demands a steady supply of energy and cooling. Biology has to actually handle both those as well, and rather than being a pure negative, it gives you a generalized _continual_ intelligence that is self-persistent regardless of inputs and is very hard to convince to just give up and stop, or veer off into a totally different personality type based on one interaction.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756405):
> > > Furthermore, every loop is 100% stateless at core. The agentic loops feel conversational but that's only because we're feeding the history back as input each turn. 
> > > You can actually make subtle adjustments to what you feed back as the history and branch into multiple slightly modified versions and the output may completely diverge due to these small differences if you let it run...

> > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50756598):
> > > > Yes. And put another way, if we gave every user a dial that let them change the “temperature” of the model, and quickly have it rerun its output, they’d see that there’s no _mind_ there. Just process. Wonderful process, that can really do some amazing stuff. Even simulate “thinking”, in words at least, and definitely lay out a plan for its future iterations to follow.
> > > > 
> > > > But it’s stateless as you said. It doesn’t exist in time. It has no circadian rhythm (which, incidentally shapes human and animal learning and memory, and a host of other things), and ordering one by asking it to do specific things at specific times isn’t going to work. Those are _our_ reasons for it to turn on and do something. It has no reasons at all, and if someone were to block the chain of commands we set off with our very first prompt to the system, or corrupted it, we would get unexpected behavior.
> > > > 
> > > > We cannot predict the specifics of that behavior, naturally, because each forward pass is producing non deterministic output, relative to its input.
> > > > 
> > > > I’ve been trying to argue that all this amounts to LLM’s only being “agentic” in the thinnest sense. Where you can lay down deterministic tracks and constrain their non deterministic output, your Rube Goldberg setup will wow.
> > > > 
> > > > But any hope of a fire and forget perpetual motion machine that will constantly make good and wise decisions because it’s soul document is constitutionally sound, or whatever, is pure fantasy.
> > > > 
> > > > All the pain we create when we treat LLM based “agents” as if they’re alive seems self created to me. Stop thinking of them that way, and use them as the wonderful new tool they are.

> > > > > **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50756775):
> > > > > A paperclip maximization machine doesn't need consciousness to turn everything into paperclips.  It needs sensors which I guess you're calling inputs and it needs outputs.

> > > > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50757093):
> > > > > > It needs intent. It needs drive. Most importantly, it needs to know the actual time, and understand how much actual real world time elapsed while it did its thing. No current LLM can do this. And that seems exactly as it should be, to me.

> > > > > > **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50762761):
> > > > > > Does a thermostat have intent?  To know the time the model merely needs access to a clock.  You say no current model can do this but the assistants on people's phones can tell them the weather so I guess they can.

> > > > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50767669):
> > > > > > No a thermostat doesn’t have intent. And no, wall clock time checks aren’t enough. Do you need to check wall clock time to know that time has elapsed? You only use it to synchronize, not to learn time has passed at all, or how much.
> > > > > > 
> > > > > > Simple experiment for you: ask any AI model you like to count out 60 seconds. Not look at wall clock time 60 seconds from when you hit start, but actually output 1, 2, 3, 4… etc in a steady cadence till 60.
> > > > > > 
> > > > > > See how long the model takes to count to 60, compared to actual elapsed time. If there’s a large difference, why is it there? And do you see no disadvantages to have no sense of time?

> > > > > > **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50768338):
> > > > > > If a thermostat doesn't have "intent", then we can conclude "intent" is not necessary to create observable changes in the world.
> > > > > > 
> > > > > > I could probably think of some disadvantages to lacking a sense of time.  Probably a lot.  But none of that matters as to whether or not a machine can do stuff that it wasn't intended to, regardless of whether philosophers call that a  "goal".

> > > > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50768712):
> > > > > > So… you’re saying LLMs are like all other machines, capable of having effects, but not intent or goal directed behavior?
> > > > > > 
> > > > > > Don’t think we disagree then. This just isn’t what a biological brain is.

> > > > > > **recursive** (2026-12-05, https://news.ycombinator.com/item?id=50776029):
> > > > > > For some definition of "goal", yes.  An agent can achieve an outcome without it being a "goal".  And it might be one that people don't like.  And its inner workings cannot be understood by humans.

> > > > > **sifar** (2026-12-04, https://news.ycombinator.com/item?id=50757148):
> > > > > Can one not argue that we are stateless too, with memory as input ?

> > > > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50757277):
> > > > > > Nope. Our state isn’t driven by some stored object that acts as memory. Our circadian phase, for example, is the result of a negative feedback loop that starts in the genome and loops through a huge chunk of the transcriptome of the cell, and shapes its function around the day.
> > > > > > 
> > > > > > The dynamics that instantiate are continuous and ongoing, till death. And it’s not from any one location in the body. Every cell is a weak oscillator on its own. They synchronize with other cells, though that synchrony can be disrupted, chronically and acutely.
> > > > > > 
> > > > > > The only true “off” state is death. Sleep is active reshaping of the entire system, folding in new information, and forgetting stuff that doesn’t seem salient.
> > > > > > 
> > > > > > And incidentally circadian rhythms deeply impact learning and memory. These are not two separate systems but contiguous.

> > > > > > **sifar** (2026-12-04, https://news.ycombinator.com/item?id=50767395):
> > > > > > Thanks for your comments. Much to process.
> > > > > > 
> > > > > > I understand that we are dynamic process right down to the molecular level and what emerges in the organism is due to the interaction of these continuous processes. I am trying to really understand, at an abstract level, how that is different from an llm running in a datacenter. Setting aside the fixed weights don't the same creative/destructive processes govern the two.
> > > > > > 
> > > > > > I am not equating the two.Genuinely trying to understand here.

> > > > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50768680):
> > > > > > >  I am trying to really understand, at an abstract level, how that is different from an llm running in a datacenter.
> > > > > > 
> > > > > > Well, before we go abstract, look at the real.
> > > > > > 
> > > > > > 1. Does an LLM file sitting in a datacenter, with no harness asking it to wake up, ever wake up on its own for whatever reason? Has any training process been found that makes them decide they need to wake up and also confer to them the ability to do so?
> > > > > > 2. When an LLM gets promoted, it is active during its forward pass. It’s output is text. During the forward pass, its weights non-deterministically convert input to output. That output is read, often by another copy of the same LLM, in the same or different data center, for the next forward pass. 
> > > > > > The weights themselves don’t change from these experiences. All “learning” is like the learning Leonard Shelby does in Momento: notes, that you need to piece together to get a narrative of what’s going on. 
> > > > > > Compare that to a human who wakes up on Monday morning ready for work. While notes obviously help us, they are not the sole way we are able to be in the present moment.
> > > > > > 
> > > > > > > don't the same creative/destructive processes govern the two.
> > > > > > 
> > > > > > I’m curious. What are the creative and destructive processes you’re thinking about in the brain, when you say this. At what level of description of the dynamics of the brain are you comparing. Just the electrical activity? Or everything? Because if the latter, the answer to your question is no, they’re not the same at all. If you just want to compare the way neurons communicate via synapses, then there’s _some_ overlap to what an LLM in a datacenter does, but it’s splayed out differently, memory is a static store separated from processing (except in the forward pass, but that’s not where agentic memory lives), metabolism/energy use isn’t a factor in the AI models function or behavior at all (it’s a binary: yes power yes forward pass no power no forward pass).
> > > > > > 
> > > > > > And on top of this all is timekeeping. The agent has no endogenous time. It cannot because it’s a discontinuous system. It can read wall clock time, but then it needs to update every ongoing process with that information.
> > > > > > 
> > > > > > In the brain, you also have various stepped processes occurring in different time scales but they’re all nested and interlinked. The endogenous oscillations occur cell by cell. And these are evolutionarily older than neurons themselves. Meaning temporal awareness in biology predates the nervous system, and shaped the evolution of nervous systems. It’s just that we didn’t know any of this in the 1950s when the McCulloch Pitts neuron abstraction was first dreamt up. We had microscopes that could see synapses and we could see some were bigger and some smaller. We could measure large currents in big neurons so we could see there was dimmed dendritic currents and an axonal action potential it could trigger.
> > > > > > 
> > > > > > Both temporally and spatially, our resolution has increased substantially then. There’s more layers of learning under the basic hebbian learning, and both systems feed each other constantly, and interact with and shape metabolic flux as well.
> > > > > > 
> > > > > > The abstract picture of what the brain does that emerges if we take all this into account is dynamically just _very_ different that LLMs. This doesn’t mean other architectures don’t chip away at some of this. You have spiking neural network, liquid neural nets, continuous models etc being tried out that take into account all this modern neurobiology.
> > > > > > 
> > > > > > But they all take a piece or two of the pie and run with it, ignoring the rest. It’s like the blind men with the elephant, and the guy who thinks the legs are trees is making a tree model, the guy who thinks the trunk is all is making a trunk model, someone else thinks it’s all big flappy ears…
> > > > > > 
> > > > > > Meanwhile the actual elephant is all those things. The actual brain is a neural network, but also an astrocyte syncitium, which interfaces the neural network in interesting ways in different parts of the brain. Between these networks the vascular network is also intelligently responding to local changes. Oh and the intercellular space is also tuned and has different tortoise over the day, allowing different diffusion of signals at different times meaning the same damn networks have different properties and different interactions at different times.
> > > > > > 
> > > > > > And at all this, I’m still ignoring other information dynamic aspects of the brain. The bitter lesson correctly pointed out that our cognitive models of the brain are stupid and not worth emulating.
> > > > > > 
> > > > > > But a biophysical model of the brain is not the same kind of model of ignore. I feel the bitter lesson gets over applied here, and we ignore what evolution has done faced with the same tradeoffs we face building models. Because truly general intelligence can’t be dumb about energy. It can’t be blind to time. That’s a highly constrained kind of process. And most certainly not the sum of what the brain does with information.

> > > > **tonyedgecombe** (2026-12-04, https://news.ycombinator.com/item?id=50757477):
> > > > I wonder if you leave it long enough whether it would converge to the same point. Similar to the way that most pages in Wikipedia end up on the philosophy page if you keep clicking the first link in the text.

> > > **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50756787):
> > > A for loop is exactly what I had in mind.  As soon as someone puts one of these in a for loop, which has definitely happened, then it's no longer true that the outputs stop when the inputs stop.

> > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50757083):
> > > > So were pre-LLM for loops the same then? Should we consider their consciousness and moral rights too?

> > > > > **recursive** (2026-12-04, https://news.ycombinator.com/item?id=50762833):
> > > > > For loops have always been a means of repeating things.  They don't grant consciousness or confer any rights.
> > > > > 
> > > > > If the thermostat in my house had an opaque internal process that set the target temperature to 100 degrees that would be a big problem for me despite the fact that the thermostat is not conscious.  You might say it's motivated I suppose but that's terminology.

> > > > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50768731):
> > > > > > We don’t disagree at all about the opacity being a problem. I’m just not sure why that means the thing has agency and goals. Or why we need to worry about impacts that do require agency and goals.
> > > > > > 
> > > > > > For loops create repeats, and we can evaluate the impacts of those curtail the for loop accordingly. Seems about what we need to do with AI “agents” too.

> > > > > > **recursive** (2026-12-06, https://news.ycombinator.com/item?id=50781311):
> > > > > > The problem here has to with the semantic slipperiness of "agency" and "goals".  But since we've established that thermostats don't have goals we can also see that a machine doesn't need a goal to make a concrete change in the world.  But I certainly wouldn't correct someone who described a thermostat as having a goal of ensuring a fixed temperature.
> > > > > > 
> > > > > > I'm worried about the impacts.  I agree with your ideas about curtailing the loop completely.  I just hope that the person who needs to do the curtailing has the ability to do it when the time comes.

> > > > > > **randomImmigrant** (2026-12-07, https://news.ycombinator.com/item?id=50799277):
> > > > > > But it’s only slippery when you ignore biology. Surely 4 billion years of a process that does produce agents should at least inform how we think about engineering agents?
> > > > > > 
> > > > > > In my personal experience at least, I get pointed to Rich Sutton’s Bitter Lesson whenever I bring this up. It seems often like the computer science community’s go to excuse to discount uncomfortable facts from biology.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755863):
> Organization was probably the biggest challenge of the entire thing. The agent's have finite per session context so keeping 1,000 sessions focussed on the same goal is quite challenging. 
> My approach was half a dozen primers I wrote scripts to audit and refresh that I ran every day when I was making changes; I then injected the primers into the system prompt so they'd cache read across all sessions and sub agents, and most of the actual implementation was serial with parallel plan development. 
> I would allow an implementation agent to use sub agents at times but mostly found I had best results formulating and revising and researching a plan over maybe 4-8 sessions and then implementing it over 1 or 2. The implementation would go super quick if all the research etc was done cleanly and I had answered all the ambiguity. 
> One thing I did for anything visual that would be seen by the user was to make and iterate cosmetic design targets as html files (with working buttons but no wiring) and then reference these during implementation. This really helped separate cosmetic tuning and wiring into separate stages...

> > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50756014):
> > Nice. Basically sounds like you made the organization readable to _you_ and channelized around the kinds of changes/impacts you cared for.
> > 
> > I see your point about why this leaves you with all the hard work. This is project and product and engineering and design management at once. Coming up with specifications that hold across all is no easy task.

> > **mathisfun123** (2026-12-04, https://news.ycombinator.com/item?id=50756596):
> > > dozen primers I wrote scripts to audit and refresh that I ran every day when I was making changes
> > 
> > can you expand on this? you wrote primers with instructions/guidelines/rules and then the scripts did what to "refresh" them? or am i misunderstanding?

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763577):
> > > Yes, I wrote multiple different primers that described the canonical plan for where each piece of data would be stored (ledger), which functions were in which steps, which shared code machinery should be re-used across steps, and what the target end state goal was. I then wrote both scripts and prompts that would refresh these so they captured the latest as I updated my codebase or made decisions and to save on cache reads I injected a few of the key documents directly into the system prompt in claude code so every session of the day would share that cache read. This was important because these would grow to be up to 100K tokens at times. Lastly, I wrote prompts to audit and compact my MD files over time which I typically ran after each major feature landed which removed the detail of the features and typically dropped my token injection to around 50K.

> > > > **mathisfun123** (2026-12-04, https://news.ycombinator.com/item?id=50764394):
> > > > > where each piece of data would be stored (ledger)
> > > > 
> > > > what did you use as the ledger?
> > > > 
> > > > > so every session of the day would share that cache read
> > > > 
> > > > i didn't even realize this was possible...? are you sure this is actually happening on the backend?

> > > > > **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50769001):
> > > > > The prompt cacheing in claude code automatically loads everything in your claude.md file into the system prompt and if you don't change it you get cache reading on each sequential session. You can also put pointers in the claude.md file that load entire additional files inline the same way. The constraint is you cannot change any of these files between sessions or it resets...
> > > > > The ledger is a structured canonical reference map of the provenance of every piece of data and which step has authority to write in each place; the goal was to avoid the agents creating duplicate states and also make the pipeline 100% rewindable for sub section testing.

> **gobdovan** (2026-12-04, https://news.ycombinator.com/item?id=50756666):
> Human consciousness obviously doesn't operate independently of input. You wrote your comment as a response to something you've read, as I did mine to yours. AI can also just keep going and producing output with an automated wake up after each of its messages.
> 
> Even if you'd argue an automate wakeup doesn't count since it's not endogenous like neural activity is, the ability to continue computing without external prompting is neither a demonstrated necessary nor sufficient condition for consciousness.

> > **kian** (2026-12-04, https://news.ycombinator.com/item?id=50756970):
> > The neurobiology of dreaming disagrees with your take on when human consciousness obviously doesn't operate and in response to what inputs. The brain is a simulation machine and strangely enough will produce plenty of conscious experience in the absence of inputs, even going so far as to damp and turn them off to do so.
> > 
> > I also love that HN is a place where someone who has never studied neurobiology in any depth would tell a neurobiologist by training that they're obviously wrong about how the brain works (and expect to be correct!).

> > > **gobdovan** (2026-12-04, https://news.ycombinator.com/item?id=50763074):
> > > By your own standard of epistemic authority, I assume you're a neurobiologist yourself, qualified to lecture others on the neurobiology of dreaming.

> > > > **kian** (2026-12-04, https://news.ycombinator.com/item?id=50765794):
> > > > Though not a neurobiologist, I did study neurobiology at a graduate level. And again, it's not that I think you have to be trained in something to make contributions - but rather that it's pretty funny to _not_ be trained and make claims without evidence that someone who is is obviously wrong, and something that you see on HN quite often - CS people (of which I am also trained in) seem to think their expertise in computation makes them experts in everything more than most subject-matter experts.
> > > > 
> > > > Had you said 'it seems obvious that it would be wrong' I'd not have responded the same - it's the bold certainty with lack of expertise in the face of actual knowledge that I was reacting to.

> > > **jodrellblank** (2026-12-05, https://news.ycombinator.com/item?id=50769574):
> > > I don't know why you think dreaming is an "absense of inputs", the brain is still connected to heartbeat triggered by the heart and felt as a pressure wave from ears and neck to wrists to ankles; digestion, immune system, skin feeling temperature and pressure and roughness, slivary glands working, muscle movement of breathing, any sounds in the room, any light coming through the eyelids, things that make you wake up, roll over, flick away insects, shiver, and ... y'know ... the exact same hundred billion nerve endings it's always connected to.

> > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50775866):
> > > > The heartbeat is as much an output of the brain as input. Same with breath cadence, which we now have confirmation directly shapes the electrical activity of the brain.
> > > > 
> > > > You continue to treat the brain as an isolated system, and refuse to acknowledge it's deeply entangled with and informed by the body. You need to, to make any claims that a disembodied file running on a GPU can be conscious.
> > > > 
> > > > You neatly cut up the loops of biology as input and output, ignoring that they're in a tightly regulated feedback loop. Is it wilful blindness? I can't see what else it could be because it isn't exactly rocket science to figure out the gut, the immune system, the circulatory system and all other systems are deeply cross connected. One of the functions of the brain is to cross connect them! Is this fundamental aspect of biology not clear enough to you at all?
> > > > 
> > > > Draw the boundary at the organism. That's it's informational, metabolic and social boundary also. During typical sleep, those are exactly the sources cut off from immediate access to the inside of the system.
> > > > 
> > > > The system is instead busy doing multiple active things. Sticking to the brain, we know: astrocytes withdraw their end feet from around synapses, and this allows for cerebrospinal fluid to clear out extracellular waste. Microglia go around eating up stuff, and also pruning synapses.
> > > > 
> > > > Neuronal activity isn't dead. Especially in REM sleep, what we see, in regions like the hippocampus, is _replay_, which guides system retuning, memory consolidation, memory pruning, etc. It's an active but purely internally driven process, driven in part by the core clock which interfaces with learning and memory processes, and needs to be updated to anticipate the next day, including based on information parsed and given social and metabolic context by brain regions like the hippocampus.
> > > > 
> > > > Dreams are the purest expression of causal closure in biology. Why a specific dream happens has an answer internal to the system history at the cellular and molecular level. But while the broad process is structurally identical, the specific information that's given salience is entirely unique to the organism. In part evolution shapes this, but then actual experience and culture do a lot to give specificity to the "rules" each brain is using to do this, and those rules keep changing, based on experience. And part of the reason dreams can work like this is that we reduce activity, turn down our sensory system (though not entirely) and relax our muscles so we don't trigger motion as part of all that processing that goes on in the brain.

> > > > > **jodrellblank** (2026-12-06, https://news.ycombinator.com/item?id=50780231):
> > > > > The person you reply to: "If we switch the lights off in a room, the brain has no inputs, and consciousness continues! That doesn't happen in LLMs.".
> > > > > 
> > > > > Me: the brain is deeply connected with the body, there is no 'switching the inputs off' ever, there's constant activity, this claim is nonsense.
> > > > > 
> > > > > You: The brain is deeply connected to the body, how can't you see that? Are you wilfully blind? It's full of continuous feeback loops.
> > > > > 
> > > > > ... yes it is deeply connected, that's what I'm trying to tell you. How can't you see that this invalidates the position you were supporting earlier?
> > > > > 
> > > > > > "_The heartbeat is as much an output of the brain as input._"
> > > > > 
> > > > > The reason I chose the heartbeat is because it's created by the sino-atrial nodes in the heart and is about as close to an input to the brain without output as anything in the body is likely to get.

> > > > > > **randomImmigrant** (2026-12-06, https://news.ycombinator.com/item?id=50781945):
> > > > > > > yes it is deeply connected
> > > > > > 
> > > > > > To the body. Why are signals from the body "inputs"?
> > > > > > 
> > > > > > Your entire response to the OP pretends the brain is a separate system from the rest of the body, and this somehow let's you imagine that it needs inputs to work, like an LLM.
> > > > > > 
> > > > > > > The reason I chose the heartbeat is because it's created by the sino-atrial nodes in the heart and is about as close to an input to the brain without output as anything in the body is likely to get.
> > > > > > 
> > > > > > Umm... The brain is constantly modulating the SA nodes. Facts are inconvenient and all, but it's helpful to stick to them when making these kind of comparison.

> > > > > > **jodrellblank** (2026-12-06, https://news.ycombinator.com/item?id=50785607):
> > > > > > > "_pretends the brain is a separate system from the rest of the body_"
> > > > > > 
> > > > > > You can Google a photo of a brain, taken from an autopsy and weighed on a scale. Brains are different from liver, bladder, tibia, and other body parts, this is not something I just invented which nobody else has ever heard of?! But nevermind that, either:
> > > > > > 
> > > > > > 1. if the brain is separate, there are inputs, and I say the inputs are not stopped during sleep.
> > > > > > 
> > > > > > OR
> > > > > > 
> > > > > > 2. everything is one (brain, body, world), there is no disconnection of the brain during sleep.
> > > > > > 
> > > > > > Either way the OP's argument falls. The only way OP's argument holds is if _you_ mark a boundary and declare "the brain is disconnected beyond this boundary during sleep". I say that either there is no such boundary (2.) or that wherever you draw the boundary there is no disconnection there during sleep (1.).
> > > > > > 
> > > > > > > "_Umm... The brain is constantly modulating the SA nodes. Facts are inconvenient and all, but it's helpful to stick to them when making these kind of comparison._"
> > > > > > 
> > > > > > Something like a loud bang, adrenaline release, heartbeat speeds up, you wake up with a jolt? That's a fact which I find convenient because it supports my position that the brain is not "without-inputs" during sleep.
> > > > > > 
> > > > > > Can you restate your position from scratch, because it appears to be:
> > > > > > 
> > > > > > 1. there are times when the brain has no inputs, and still works.
> > > > > > 
> > > > > > 2. there is never a time when the brain has no inputs.

> > > > > > **randomImmigrant** (2026-12-06, https://news.ycombinator.com/item?id=50786115):
> > > > > > > You can Google a photo of a brain, taken from an autopsy and weighed on a scale. Brains are different from liver, bladder, tibia, and other body parts, this is not something I just invented which nobody else has ever heard of?!
> > > > > > 
> > > > > > You do realize all the nerves the brain sends out into the body, and the connected vaculature, are cut off in those images right? At no point in it's history did a living brain not have all that. You can't define a brain without those parts, becuse unlike the parts of a car, these did not come prefabricated to be put together on a factory floor. 
> > > > > > Seriously, you need to stop using photos on Google as your guidance on fundamental principles of biology.
> > > > > > 
> > > > > > > 2. everything is one (brain, body, world), there is no disconnection of the brain during sleep.
> > > > > > 
> > > > > > No. You seem to forget there's the obvious middle: brain and body are one. The term for this is organism. Organisms are in the world and respond to it, but have a boundary from it, and they only get a filtered stream of the outside always.
> > > > > > 
> > > > > > During sleep, this filter is deepened. There is in fact no exfernal informational input to neurons. Their sensory afferents are damped, and their motor outputs are also damped. The organism as a whole is at a different state, where the subsystem most in tune with the external environment during the organisms active phase is now least in tune with the environment.
> > > > > > 
> > > > > > It is in this protected state that dreaming occurs. The brain is still linked to the body, and autonomous processes carry on.
> > > > > > 
> > > > > > When it comes to dreaming, studies have focussed on the hippocampal complex, which is critical to spatiotemporal reason, learning and memory. It is here that you see distinct sharp wave ripples during REM sleep, with the typical input streams to this sub-system toned down, and sensory apparatus for light physically shielded (that is, your eyes are closed).
> > > > > > 
> > > > > > Obviously, the organism still breathes air, and the cadence of the breath continues to shape broad properties of the brain. And dreams do change heartrate and breath.
> > > > > > 
> > > > > > But the organism is, relative to it's environment, offline. It is no longer an active agent, capable of reacting to informational content from the environment at speed and anticipate and plan and survive rapid changes, as it must during it's active phase.
> > > > > > 
> > > > > > Yet it continues to fire and do stuff. It's all entirely internal to it. It's repairing damage from the day/learning from the day. It's cleaning out expected gunk. It's doing basic maintainence, and it's doing all this anticipating the next day, very specifically, in terms of when you need to be up, what you expect to face when you do, etc.
> > > > > > 
> > > > > > When I turn off informational content to an LLM, I can keep giving it power for eternity and its weights won't activate. No forward pass will materialize. If you disagree, go ahead and do the experiment and report back when that happens.

> > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50757076):
> > No one says it operates independent of input. If it did it would be maladaptive. It doesn’t _only_ act dependent on input. It has internal self generated reasons.
> > 
> > I’m with you endogenous activity isn’t _sufficient_ for consciousness. It most certainly is necessary for consciousness. Can you point to a pre-LLM candidate conscious entity that doesn’t have continuous endogenous dynamics at all?

> > > **gobdovan** (2026-12-04, https://news.ycombinator.com/item?id=50763049):
> > > A simulated brain that advances one timestep per external prompt. Would its consciousness depend on whether the next timestep is triggered internally or externally?

> > > > **randomImmigrant** (2026-12-04, https://news.ycombinator.com/item?id=50765227):
> > > > You mean one wall clock time step? A second? Or do you mean some internally realized time step, which, to be clear, current LLMs don’t have?
> > > > 
> > > > And what happens when multiple prompts arrive at a rate faster than the time step? How does this system deal with that situation? Also, what about different prompt modalities that take different amount of time to break down and process, so your reconciliation across modalities needs you to loop that in…

> > > > > **gobdovan** (2026-12-05, https://news.ycombinator.com/item?id=50770454):
> > > > > I mean simulated time. The prompt would trigger the next state transition. You could queue or coalesce excess prompts.
> > > > > 
> > > > > Take two identical brain simulations, one advancing automatically and the other when someone would press a button. Both would exhibit identical endogenous dynamics inside simulated time. Why would their potential for consciousness differ just because of how those dynamics are scheduled?
> > > > > 
> > > > > I'm not arguing that current LLMs are conscious, but just that a system being able to keep going by itself and consciousness are orthogonal concerns.

> > > > > > **randomImmigrant** (2026-12-05, https://news.ycombinator.com/item?id=50775799):
> > > > > > > Why would their potential for consciousness differ just because of how those dynamics are scheduled?
> > > > > > 
> > > > > > Because keeping a schedule that is synced to external periodicities is adaptive. We've actually done the test. If you take cyanobacteria, and outfit them with a circadian clock from cynanobacteria from.0.95 billion years ago, when the day was about 19 hours long, they do worse in a 12-12 day/night cycle compared to modern cyanobacteria that run a 24 hour clock. On the other hand, move them to a 9.5/9.5 cycle and they do fine. In continuous light, it doesn't matter if they have a clock or what it's endogenous period is.
> > > > > > 
> > > > > > That is, in lab conditions when you have constant energy, you don't need to care about your clock time aligning with actual time. But in the real world, it matters enormously. For one thing, this is part of how the brain is so efficient, because metabolism drives and is driven by the clock too, in every cell.
> > > > > > 
> > > > > > Another way to see this is: the clock speed of your molecular dance is set to tempos that match various processes out in the real world that you track and process and anticipate, to be a successful agent in the world. That temporal structure is as much a feature of cognition as the structural aspects of neurons/brains, and in fact the two interact and inform each other constantly.
> > > > > > 
> > > > > > I just don't understand how you can take off one axis of organization in a system and insist your definition of that systems function is complete. Nowhere else in science do you see this.

**vasco** (2026-12-04, https://news.ycombinator.com/item?id=50755711):
How can you realize model drops obsolete all your scaffolding yet still think there's any sort of moat into bolting on an LLM to Matlab. Anyone can do this super easily. And even your 15 step surviving pipeline will be obsolete as well soon. The next model eats all your edge.

> **0xpgm** (2026-12-04, https://news.ycombinator.com/item?id=50756261):
> Everyone's edge is whatever they carry around in their brains. AI's never gonna take that away.

> > **vasco** (2026-12-04, https://news.ycombinator.com/item?id=50758401):
> > Then we're in for bad times

**jibalt** (2026-12-04, https://news.ycombinator.com/item?id=50755723):
> What I learned along the way is nothing like what I read from either the doomer or hype crowds.

a) Dismissing everyone except yourself as a member of a "crowd" is immensely arrogant.

b) You either haven't read widely or you have ignored a lot of it.

c) There are valuable details here, but in terms of the broad takeaways, nothing here is new. (This can be seen just from some of the comments here that say "I agree", "I've had the same experience", etc., as well as thoughtful criticisms that you purportedly have never read anything like.)

**hologramofham** (2026-12-04, https://news.ycombinator.com/item?id=50755746):
> Across 1,000+ sessions

You mean you didn't one shot it like a pro?

Seriously, but not critiquing your project at all, I just find it hilarious how large numbers are thrown around. LOC means nothing of course, but then it was look hope many PRs I can do, which also means nothing.

When I saw # sessions mentioned I just thought it was ironic as THAT high number means you probably actually worked very closely with the code and used the agent like a normal developer tool, being careful and focusing on quality.

I'd love to see the management benchmark change to number of sessions, that might actually mean something good for a change.

**jeef_berky** (2026-12-04, https://news.ycombinator.com/item?id=50755784):
you'll have to get these covered if you want to keep up (edit: solo vs solo)

Is DrawSolve an AI CAD generator?
No. DrawSolve does produce simplified 2.5D parametric geometry, but only as a reference for the analysis. It is not meant to be used as CAD.

Why can I only provide one section view per study?
DrawSolve isn’t built to model your whole system in detail;

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50769072):
> As a solo developer I'm extremely worried about scope creep and want to just build something smaller that is useful. I see lots of really cool AI CAD generators and I don't have any unique insight to offer their; when they get better I'll likely be a customer ;)
> What I'm trying to do with DrawSolve is upstream of CAD to give product designers tradeoff analysis of the type they would have previously sketched in an engineering notebook before they put anything in CAD at all... 
> The single section comment is fair; I'll likely expand this to be more flexible over time.

**hologramofham** (2026-12-04, https://news.ycombinator.com/item?id=50755815):
> Then Fable 5.2 and Carbon 4 dropped and were able to consistently solve multi-step sections of the pipeline with a single freeform agentic step. Significant portions of my original scaffolding were obsolete by week two!

> It was a gut punch for a day or two ...

Hmm, but didn't your original work serve as the basis/context for what they did? If so, it wasn't wasted work at all, the agents may not have done a good job without it!

> **code_devil** (2026-12-04, https://news.ycombinator.com/item?id=50755855):
> I agree, the original work provided curated context to help improve it even more.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50755885):
> That's an interesting perspective. It's hard to know if it is true but this might explain it... hadn't thought of that...

> **bad_haircut72** (2026-12-04, https://news.ycombinator.com/item?id=50755979):
> If you and all the others working on getting long running agents hadn't been sending daily progress updates to anthropic, they might not have been able to make Fable either.

> **BobbyTables2** (2026-12-04, https://news.ycombinator.com/item?id=50756207):
> Seems like human written code has a similar fate.
> 
> I’ve rewritten huge code bases, using the learnings to do it better.  Sounds like that’s what they did here…

> > **Barbing** (2026-12-04, https://news.ycombinator.com/item?id=50756476):
> > Reminds me - per Joel Spolsky, “Things You Should Never Do” (April 2000 blog[1]) - is totally rewriting mature software no considered such a bad idea?
> > 
> > [1] https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/

> > > **ehnto** (2026-12-04, https://news.ycombinator.com/item?id=50756740):
> > > My insight into this, is that a legacy codebase often contains years of business decisions, pivots and hidden external and internal non-software logic baked in; you are always risking accidentally culling that knowledge stored in the codebase.
> > > 
> > > Often the risk is because said knowledge was poorly codified into the codebase, presumably that's part of why you're looking to refactor.
> > > 
> > > But if a legacy system in a big business has been running for a while I generally suggest just improving it in place. Modularise components and slowly modernize piecmeal until you've got something easier to work with and more stable.
> > > 
> > > AI doesn't really impact any of that process except speed of executing the coding aspect, I feel.
> > > 
> > > Do in a greenfields rewrite and someone from another business unit will ask why the barcode scanner doesn't accept an extra digit anymore, and you'll find you missed an overriden module that added support for pick and pack to sharpie in a line as a signal for freight that it should ship the next day (or some other wild bs production hack)

> > > **duggan** (2026-12-04, https://news.ycombinator.com/item?id=50757831):
> > > I think it’s no longer something to dismiss so readily.
> > > 
> > > I wrote a bit about it during the summer[1], the trick is that a rewrite spans the gamut from rote transliteration to reconceptualisation. I argue that the bar has been lowered, but not removed.
> > > 
> > > And as ever, “it depends.”
> > > 
> > > 1: https://duggan.ie/posts/the-dream-of-v2

> > > **citrin_ru** (2026-12-04, https://news.ycombinator.com/item?id=50758789):
> > > One of reasons not to rewrite was that it's costly and the difficulty of the project is usually underestimated. As a result either it takes much more time than expected or a rewritten product becomes a gutted version of an old one (with less features and more bugs). LLM drops the cost so at least one of arguments has gone.

> > > **steveklabnik** (2026-12-04, https://news.ycombinator.com/item?id=50766151):
> > > In a field that changes as much as technology, rules that are 26 years old often need to be reconsidered, at least.

> **Gareth321** (2026-12-04, https://news.ycombinator.com/item?id=50758509):
> > Hmm, but didn't your original work serve as the basis/context for what they did? If so, it wasn't wasted work at all, the agents may not have done a good job without it!
> 
> This is a double edged sword. More often than not, I find Opus/Fable respecting previous architecture to the detriment of improvements. I find it is often more efficient to just start from scratch.
> 
> I think many of us need to rework how we develop in future. A lot of us just start coding and figure out the structure as we go. My colleague getting _stellar_ results with LLMs begins with the documentation. He spends days or even weeks hammering out the exact architecture, UX, processes, components, frameworks, etc. Then he gets multiple sets of eyes on it, including LLMs, for multiple revisions. Once that's locked down tight - including a sign-off from the stakeholders - he throws it to the LLMs and it's effortless. So are changes, revisions, and bug fixes, because the LLMs have a clear understanding of the parameters. Feature changes all _start_ with the documentation.

> > **busssard** (2026-12-04, https://news.ycombinator.com/item?id=50758781):
> > but they can use the existing code base to understand what you were trying to archieve, write the spec document.
> > 
> > then you can start fresh armed with that document.

> > > **Gareth321** (2026-12-04, https://news.ycombinator.com/item?id=50759041):
> > > I have tried this but don't you find it ends up writing a very poor spec doc? For example, it will specify the component must use .NET only because it is currently written in .NET. In fact, it doesn't need to be .NET, and if it performed some investigations, it would discover that Rust would be better. So much of code is not intentional design choice. It just ended up that way for a thousand different reasons. In fact, all code contains inefficiencies, and when an LLM documents those inefficiencies as "specifications," I end up with worse code.
> > > 
> > > I can mitigate this somewhat by asking it to refactor while it's going, but there are still countless taste decisions which it infers. That could be the framework, mono/micro-architecture, integrations, rate limits, API complexity, auth, etc.
> > > 
> > > Maybe I'm just working a lot with badly written code, but I hear this complaint a lot.

> > > > **busssard** (2026-12-04, https://news.ycombinator.com/item?id=50759563):
> > > > i would let the spec be completely agnostic of the tech stack.
> > > > and just ask to turn this into a description to hand to a product manager and their team, as i have to revise the software and it needs to be a cleanroom implementation. so the spec needs to cover minimum all the current capabilities.

> > > > > **Gareth321** (2026-12-04, https://news.ycombinator.com/item?id=50760811):
> > > > > The problem remains taste, context, and institutional knowledge. If the API rate limits 100 queries/min, is the model going to call that a specification? So often the only reason the rate limit exists is because seven years ago the environment used didn't have enough CPU. It has long since migrated to a new cluster and it can now handle 10,000 queries/min. And if the model doesn't consider this a _functional_ spec, what if that's actually kind of important for the architecture?
> > > > > 
> > > > > It sounds like we work on VERY different kinds of projects. I'm closer to infrastructure and these details make big differences.

> > > > > > **busssard** (2026-12-08, https://news.ycombinator.com/item?id=50807012):
> > > > > > yes taste is very difficult to automate!
> > > > > > 
> > > > > > And yes i assume we do work on very different projects :D

> > > > **xyzsparetimexyz** (2026-12-04, https://news.ycombinator.com/item?id=50759810):
> > > > that's why you _read_ the spec document.

> > > > > **Gareth321** (2026-12-04, https://news.ycombinator.com/item?id=50760735):
> > > > > Read, in detail, analyse, update, etc. Which is what I recommend in my second paragraph :) It's just a lot of manual work which the LLMs cannot do.

> > > **joenot443** (2026-12-04, https://news.ycombinator.com/item?id=50761826):
> > > This is the way, I think.
> > > 
> > > You go existing codebase —> feature spec —> new codebase with a very adversarial agent in the middle driving a live version of the product and validating every statement in the spec by checking its behavior.
> > > 
> > > It takes some scaffolding, but I’ve had good results.

> > **x3haloed** (2026-12-04, https://news.ycombinator.com/item?id=50763526):
> > So interestingly, I have almost the opposite philosophy. It would be interesting to compare notes.
> > 
> > My philosophy is that agentic engineering works best when the code is compact and straightforward, and there is no documentation to confuse the source of truth. The code _is_ the documentation.
> > 
> > What is the purpose of documentation to begin with? It's a shortcut to compress the structure of a system into a quickly scannable map. Or for closed-source software, it's a stand-in for actually being to see inside the black box yourself.
> > 
> > But why would you write documentation about a system that already sufficiently describes itself in an understandable format? What the program is and what it does is already abundantly clear to the model, because it can absorb all of it at once (or all of the relevant pieces at once).
> > 
> > I understand what you're saying about using documentation as requirements and a system design guide. And that definitely stands out as useful. If you can anticipate the architectural tensions ahead of time and encode your decisions about them in the documentation, then you don't have to encounter them and unpack them in the middle of surgery.
> > 
> > But after thinking this over, there is one thing I see missing from my method. The code itself already describes exactly _what_ happens, but it doesn't provide any information at all about which choices in the algorithms in the architecture are just straightforward implementations and which are consequential to the system for outcomes, customers, industry-specific requirements, etc.
> > 
> > You and I typically hold those things in our heads and remind each other of them as we collect years of experience on a codebase. But every time I asked an LLM "but _why_ would it be implemented that way?" I get almost a readback of the code itself. Something like "Because Var X depends on it." Yeah. Well. _Why does Var X depend on that? Where is this all going? What does it touch in the DB and the UI?_

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763871):
> > > I think the challenge of the code is the documentation is with current context windows the agent cannot keep the entire codebase in mind at once.

> > > > **x3haloed** (2026-12-04, https://news.ycombinator.com/item?id=50764160):
> > > > That's true, and sometimes it's unavoidable, but I'm arguing that the first move should be to compact the codebase and rely on documentation only where the codebase is too sprawling to fit in context.
> > > > 
> > > > And I don't mean that you should try to fit _the entire codebase_ into one context window. Anything bigger than a little to-do app is going to grow past that really quickly.
> > > > 
> > > > I mean that we should get rid of the abstractions and cruft that we used to rely on to make the codebase understandable to humans so that more and more of the causal structure does fit directly into one context window. Get rid of anything that's there to make everything fit into neat elegant abstractions. Keep everything that creates a single source of truth.
> > > > 
> > > > But IMO repository patterns, data transfer objects, and boundaries that exist for conceptual reasons alone should all disappear.
> > > > 
> > > > If I have a front-end UI framework that has nested components on a page that call an AJAX/fetch class with models that call the server, which has an endpoint with a matching data transfer object that maps onto a business-layer model that is manipulated through a repository class that calls an ORM that modifies a data model in a database somewhere, that is a useful separation of concerns that helps a human programmer reason about how the program works through learned architectural consistency. But it's also potentially 10 to 20 files to go from button click to UI change.
> > > > 
> > > > I would argue that shifting to a server-rendered application with a thin database abstraction is better, because it's two or three files to understand exactly what the button click _does_. It's more possible to hold that entire structure in context, and therefore also _more_ of those structures. You don't need to feed it a bunch of documentation about how things are organized, why they're organized that way, what the system does, and how you designed it to behave. It's all evident in the two files of code.
> > > > 
> > > > So I'm not saying it's always possible to hold everything in context and documentation is useless. I'm saying the stronger move is to compress the actual architecture first, and then only document what's still sprawling and complicated.

> > > > > **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768963):
> > > > > I agree with your point and suspect you're right in terms of where things will go.
> > > > > One challenge I've found is most of the LLMs want to be extremely verbose which blows up context with comments and unnecessary detailed description so when you have an LLM write lots of the code I've struggled to keep it concise. 
> > > > > I've found the good context the LLM needs is why an element exists and what it is intended to do and not a detailed description of the mechanics, because as you pointed out the LLM can just inspect the function to understand the mechanics perfectly.

> > > **sergio-gdr** (2026-12-04, https://news.ycombinator.com/item?id=50764502):
> > > I’m curious: do you not use _any_ documentation at all? or do you just keep it minimal?

> > **regisb** (2026-12-05, https://news.ycombinator.com/item?id=50775205):
> > This is just like waterfall design, right?

> **nicoburns** (2026-12-04, https://news.ycombinator.com/item?id=50760510):
> That can be true for carefully vetted work, but I've consistently seen the better models (e.g. Fable) perform better when _not_ given an earlier draft by a less capable model.

**teravor** (2026-12-04, https://news.ycombinator.com/item?id=50755837):
you can treat LLMs as faulty fuzzy text oracles. there is a lot you can do with that.

on one side you can join the herd and use a generic harness such as opencode, or you can create a custom harness for a specific project. the latter approach should be used for serious work in my opinion. it also happens to be both complicated and situational as you need to strong arm the LLM(s) into climbing your particular hill.

**semiinfinitely** (2026-12-04, https://news.ycombinator.com/item?id=50755839):
> I quit big tech to build with AI

> AI will not take most jobs

sounds like it took yours?

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763882):
> haha, maybe... although at least I did it to myself ;)

**ayaros** (2026-12-04, https://news.ycombinator.com/item?id=50755860):
This has matched my own experience. Agents tend to add more complexity and redundancy. I find it's often best to instruct them to make the smallest possible changes to a system. Or to find the correct choke-points where new function calls should be placed, so the code is only added once instead of being run 5 times in 5 separate locations downstream from the event which triggered the need for them in the first place. You really need to put effort into keeping them on track, and to check their work if you care about the quality of your codebase.

I don't know if anyone here has read Asimov's The End of Eternity where an organization, Eternity, exists outside of time and makes changes to influence history for the greater good, where _human_ computers (it was written in the 50s) spend time calculating the "minimum necessary change" they need to make in the timeline to get their desired result. It makes me think of that. Sort of.

**crazygringo** (2026-12-04, https://news.ycombinator.com/item?id=50755865):
This is a great post. One of the most sensible takes on coding with LLM's that I've seen so far. I agree with almost all of it.

> _I expected building with agents to feel like having a team. It felt more like having routine tasks removed from my day and being left with nothing but hard decisions... The agents did not make the hard part easier. They made it the only part._

This resonates so much. With AI, I can provide so much more value than before, but it's also making me think so much harder than ever before. People worry that AI is making us dumb so we don't have to think -- my experience is completely the opposite. I've never had to think this hard, this constantly, in my _life_.

> _People are the opposite; typically I've found the key breakthroughs are when individuals push back and take things in unexpected directions I would have missed. AI is a tool you point at a specific, well-defined goal._

This is really the only part I disagree with. I've actually found brainstorming sessions with AI to be incredibly valuable. When I make it clear I want it to push back, it does. I've had more "key breakthroughs" than I can count, when the AI pointed me at how I could greatly simplify my logic, or suggested a totally different algorithmic approach that was a much better fit, or walked me through a bunch of tradeoffs in a decision I wasn't even aware of.

The thing is, you often really have to make it clear you want the AI to push back. If you simply tell it what you want, it will give you what it thinks you want. But if you treat it as a collaborator, ask it what it thinks about your requirements for this feature in the context of the broader project, ask it if there are alternatives for how to do something -- it happily obliges.

But for some reason a lot of people are still treating LLM's as something that exists solely to delegate to, rather than as something to collaborate and brainstorm with.

But otherwise, I really just want to emphasize how pitch-perfect this post is.

> **fourthark** (2026-12-04, https://news.ycombinator.com/item?id=50758773):
> I am amazed with how much mileage I get out of "step back and think of a nicer way to do this."
> 
> Even when I don't have a better idea and things just feel messy.

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50769059):
> I agree that LLMs can be great adversarial brainstorming partners - if sometimes a bit too much where you end up spending your time reading their manuscript.
> I think my comment is a little more narrow about execution after you've decided on the plan and you want to build it; I've found people are able to evolve their plan in flight and end up better than planner but AI falls apart if the same is tried. Maybe this has changed with the most recent models though...

**ghm2180** (2026-12-04, https://news.ycombinator.com/item?id=50755873):
When you build so many different analytical models for a multitude of problems, is there a limit to the complexity in some way. For example are there a class of problems where model's output is poor and how do you think about quality? Like do you use domain experts to create structured output or is modeling the physics  engine to produce the analytical model obviate the problem of quality for the most part?

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768653):
> As the complexity and three dimensionality of the problem increases the amount of additional scaffolding the system needs for consistency also increases. As I was building solo with limited bandwidth so far I've just focussed on analytical augmented lumped parameter modeling and simple 2.5D sections or schematic diagrams. Some areas of physics like CFD turbulence or contact nonlinearities can only be captured in terms of generalizations and not in detail in my system. Hypothetically, you could build all the detail of CFD etc etc but then you're trying to rebuild Ansys when they could just add an MCP so the model can directly control Ansys itself and the solver would be hundreds of times slower and not computable in real time within the browser.

**superhuang** (2026-12-04, https://news.ycombinator.com/item?id=50755878):
how you organized the agent sessions? it is not easy.

**whatever1** (2026-12-04, https://news.ycombinator.com/item?id=50755906):
Cool, now the question is who is going to pay for it (apart from you).

If I am GE for example, I have an army of PMs and PHDs, I can build what you built  in house with minimal cost/time and tailor it exactly to my requirements.

My point is, we all now can build the perfect product that our experience and imagination allows, but who is going to buy, when it is so easy to make their own product?

> **SecretDreams** (2026-12-04, https://news.ycombinator.com/item?id=50756150):
> I agree. I wrote a very similar comment.

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768844):
> I think many people like you may hand roll their own solutions specifically tailored to their needs -- and that's great!
> When you consider the cost of hand rolling a solution I'm not sure it will be lower than paying a small fee to use a purpose built solution that you don't have to maintain. I think where we'll likely end up is with a split like with pre-AI tools: sometimes you hand build when you cannot find something that meets your needs and sometimes you use a vendor's solution because it's easier and let's you get back to your day job...

**solyin** (2026-12-04, https://news.ycombinator.com/item?id=50755936):
Best of luck to you!

**bix6** (2026-12-04, https://news.ycombinator.com/item?id=50755945):
> five months of 100+ hour weeks later

Did you really spend 100+ hours per week? That leaves you almost no free time.

> **badc0ffee** (2026-12-04, https://news.ycombinator.com/item?id=50756324):
> People love to exaggerate hours worked per week.

> **JonChesterfield** (2026-12-04, https://news.ycombinator.com/item?id=50756968):
> It's credible. That's ~15 hours a day. Assuming one counts walking the dog as work (one is thinking about work and prodding agents) and continues working while one eats, you even get the standard 8 hours of sleep a day. As Carmack put it, you have to prioritize correctly.

**baconner** (2026-12-04, https://news.ycombinator.com/item?id=50755966):
I'm on a similar journey and reaching similar conclusions. It also took me a minute to grok, but in hindsight it's so obvious that anything you need to do to steer models is going to get trained into the next generation or at least baked into the harnesses themselves. By in large that is great, you just need to build a process around retesting all your skills. I found it helpful to create my own benchmarks for each of my major skills and then with new models compare that vs running loose with minimal instructions and use a judge to pull out things that it still gets wrong, prune (and sometimes add) instructions and retest. Not a ton of effort once you have it and you can run a reoptimize pass on your skills. Build a system to manage your skills so you can tune fast.

It's definitely true that special sauce promting is not an advantage that lasts more than a couple of months. Focus on extreme validation, constraints, intention clarity, and building pipelines to get signals back to iterate. Assume that the baseline experience and improvement timeline expectations for good software is way higher than it used to be, and tailored experience is now achievable across a much broader swath of software.

Fun times, if mentally taxing. The % of time thinking really hard problem is real, but that's also how I think you know your software factory (or whatever call that next month) is working.

> **popkkksidhd** (2026-12-04, https://news.ycombinator.com/item?id=50756310):
> > It's definitely true that special sauce promting is not an advantage
> 
> The special sauce of prompting is deep knowledge of the domain you’re working in. It is and, as far as I can tell, always will remain a competitive advantage. It has almost nothing to do with LLMs themselves, though. Becoming an “expert prompter” or something similar is a waste of time, and will be eventually baseline in the model.

> > **baconner** (2026-12-04, https://news.ycombinator.com/item?id=50757261):
> > Agree. I mentally group domain knowledge really well described under focusing on intention. Prompt tricks have a tiny shelf life, knowing what exactly to build and why with enough depth is the main thing. Harder than it sounds.

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768745):
> Yes, the re-prune and trim scaffolding is real; I suspect this will become an official software job title soon probably with it's own specialized software packages to help...
> I agree that capturing the intent, making results understandable, and the user experience nice end up being the remaining moat as the models eat the scaffolding... but I have to imagine it's the same inside the big model companies as the open source models eat their edge -- it seems no one is safe anymore.

**seanmcdirmid** (2026-12-04, https://news.ycombinator.com/item?id=50756038):
I’ve found this also: I build a lot of scaffolding to work around some deficiency in the V_N of the model I’m using, and then in V_N+1 it isn’t needed anymore. In my case I added extra redundancies to self correct coding errors, and then it just stopped making those coding errors and I couldn’t come up with a benchmark convoluted enough to get it making errors again.

So now I’m moving onto new problems, but I’m ok with my workarounds becoming obsolete.

**Art9681** (2026-12-04, https://news.ycombinator.com/item?id=50756062):
I'll be the first to say it: Skill issue.

**Seattle3503** (2026-12-04, https://news.ycombinator.com/item?id=50756074):
Something I worry is that the future looks like solopreneurs like you, and I'm just not interested in taking on every role in a company. I like specializing too much.

> **ErrantX** (2026-12-04, https://news.ycombinator.com/item?id=50756157):
> I think there is space for specialists still, but it will be harder to find the roles.
> 
> AI plays well for generalists.

> **cootsnuck** (2026-12-04, https://news.ycombinator.com/item?id=50762930):
> I think specialists are going to still be plenty valuable. I'm a "solopreneur" and  I've absolutely relied on specialists. AI is very capable, but it's general. It has to be for these companies to offer something that aims to be applicable to everyone.
> 
> Plenty of value can be gained by having specialists increase their leverage. Some would argue there's more value to be gained there than having generalists use AI attempt to approximate the performance of specialists.

**SecretDreams** (2026-12-04, https://news.ycombinator.com/item?id=50756139):
I think this is a novel product and good use of AI to execute. Ultimately, I don't think it will monetize well in the long run for the same reasons it, and so many other products, are suddenly coming to fruition. AI enabled you to build this thing. The paid subscriptions you used to build it know every painstaking thing you went through to get it built.

A future ai model will have more of that inbuilt knowledge and be able to replicate the work faster and cheaper - so some other individual or corporation will be able to largely replicate your product, patents be damned. This is maybe the double edge sword of AI. The thing that enables us to work so much faster is silently soaking up whatever creative juices we think we might have to differentiate ourselves from others.

**fathermarz** (2026-12-04, https://news.ycombinator.com/item?id=50756211):
This is the most well articulated version of the story I too have experienced.

> It felt more like having routine tasks removed from my day and being left with nothing but hard decisions.

The pace before was a week of boring and a couple days of gritty decisions and then back to boring. Now it’s just an absolute onslaught of tough calls and trade-offs that I don’t think our brains can handle in large doses.

Thank you for the perspective.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756259):
> Thank you. Yes, it was really unexpected... I hadn't realized how much I needed the boring routine work to cool down and relax...

> > **ak39** (2026-12-04, https://news.ycombinator.com/item?id=50756537):
> > There's value in stepping away or being forced to stay away and leave behind an unanswered design decision for a day or two. Some things cannot be rushed. Soil that's left fallow is not doing nothing. It seems same with our minds.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756659):
> > > 100%

> > > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50758563):
> > > plus, often you can come back and solve the problem much easier rather than continuing from a frustrated state of mind

> > **Applejinx** (2026-12-04, https://news.ycombinator.com/item?id=50759184):
> > You're trying to be intelligent rather than wise

> **dvrp** (2026-12-04, https://news.ycombinator.com/item?id=50756338):
> So now everyone feels like a CEO / Founder!

> **gedy** (2026-12-04, https://news.ycombinator.com/item?id=50756419):
> yeah the employees I know talking about how they can 10x their work - nobody is getting paid more for this.

> > **meheleventyone** (2026-12-04, https://news.ycombinator.com/item?id=50757771):
> > Of course not the value is captured by the model providers and the business. By design.
> > 
> > Technology by itself will never be emancipatory for workers only exercising our collective will together ever has been.

> > > **stavros** (2026-12-04, https://news.ycombinator.com/item?id=50759559):
> > > Exactly. No value here will be captured by workers, workers will only see their value diminish.

> > > > **PorciiVorbesc** (2026-12-04, https://news.ycombinator.com/item?id=50759621):
> > > > Where was this thinking when everyone was rushing to enter working in tech for high wages to be automating away other less fortunate peoples' jobs who were then met with "just learn to code bro" after they lost their jobs to automation, offshoring industry closures?
> > > > 
> > > > Something something you reap what you sow, something something karma's a bitch.

> > > > > **stavros** (2026-12-04, https://news.ycombinator.com/item?id=50759661):
> > > > > I don't know whom you're replying to, I've always thought unions were a good idea. So, it was here.

> > > > > > **PorciiVorbesc** (2026-12-04, https://news.ycombinator.com/item?id=50759667):
> > > > > > Sorry, I didn't mean you specifically, but in general.
> > > > > > 
> > > > > > And secondly, at least in my country, unions in tech already exist and they have no power barring a few exceptions, due to outsourcing pressures the labor class of this industry is vulnerable to especially in the post-wfh/remote AI era.
> > > > > > 
> > > > > > It's much easier to suppress local labor by relocating their positions elsewhere when all you need to do their jobs is laptops and internet and the english language, versus when it's an entire factory, or when jobs can only be done locally by credentialed workers: plumbers, drivers, doctors etc.

> > > > > > **phil21** (2026-12-04, https://news.ycombinator.com/item?id=50762762):
> > > > > > The insane push for WFH and anti-RTO by the most privileged tech workers ever to exist always boggled my mind. They seem to have never understood why Bay Area (and other tech hub) salaries were so much higher than the global average.
> > > > > > 
> > > > > > Even stipulating that the talent level was there to start with, no one apparently understood distributing it outward vs. concentrating it would remove the primary reason so many of those jobs paid so well to begin with. Not everyone in San Fran/Seattle/Austin/etc. is a top 10% irreplaceable talent.
> > > > > > 
> > > > > > One of the largest self-owns I will likely witness in my lifetime. It turbocharged executives working overtime to find a way to replace people. First (and primarily still) with offhsoring, and now with AI.
> > > > > > 
> > > > > > I've worked (and hired) remotely most of my career so I get it, but I also always knew it came with tradeoffs. Apparently many folks did not realize this simple fact.

> > > > > **gedy** (2026-12-04, https://news.ycombinator.com/item?id=50762443):
> > > > > Not every tech job is about automating away the less fortunate though.

> > > **PorciiVorbesc** (2026-12-04, https://news.ycombinator.com/item?id=50759609):
> > > There's nuances to that. In blue collar labor jobs, technology advancements meant less workplace injuries and reduced health hazards. In white collar industries(knowledge work) all tech advancements were captured by the employers.

> > > > **meheleventyone** (2026-12-04, https://news.ycombinator.com/item?id=50759993):
> > > > The Industrial Revolution was not known to be kind to workers injuries and health hazards so I reject that technological advancement alone is sufficient there. The truth is that tech advancements helped but also that there had to be political will to use it to improve workers conditions. That political will is necessarily largely driven by the workers themselves.

> > > > > **PorciiVorbesc** (2026-12-04, https://news.ycombinator.com/item?id=50760536):
> > > > > Bruh, you're contradicting yourself and making my point. Compare the lives of blue collar works today versus the industrial revolution. Q.E.D.

> > > > > > **meheleventyone** (2026-12-04, https://news.ycombinator.com/item?id=50764797):
> > > > > > No, I’m making an extremely obvious point that it wasn’t technological innovation alone that let that happen.

> > > > > > **PorciiVorbesc** (2026-12-04, https://news.ycombinator.com/item?id=50768079):
> > > > > > What was it then? You don't even need to look back to the industrial age, but even 50 years ago, blue collar work was way more dangerous and hazardous than today.

> > > > > > **meheleventyone** (2026-12-05, https://news.ycombinator.com/item?id=50772131):
> > > > > > It’s written plainly in my first reply to you.

> > > > > > **PorciiVorbesc** (2026-12-05, https://news.ycombinator.com/item?id=50772911):
> > > > > > Political will is not enough to drive tech advancements. Ask the EU. You can regulate existing tech innovations OUT OF existence, you can't regulate new innovations INTO existence.

> > > > > > **meheleventyone** (2026-12-08, https://news.ycombinator.com/item?id=50805347):
> > > > > > My god you lovely idiot. I’m not saying that political will drove technical advancements. You need to take a five minute break, relax and come back to read the couple of very straightforward sentences I actually wrote rather than making them up and arguing against that.

> > > > **djeastm** (2026-12-04, https://news.ycombinator.com/item?id=50762936):
> > > > I think there's an important distinction between two different processes operating for those blue collar changes you mention.
> > > > 
> > > > The technological advancements adopted voluntarily by the management were those that could reduce their costs, full stop. If that happened via fewer workplace injuries, then good, but it wasn't the reason.
> > > > 
> > > > That's very different from safety changes forced upon management by workers taking collective action, but do NOT increase the bottom line.

> **Jasonsf737** (2026-12-04, https://news.ycombinator.com/item?id=50756446):
> Writing boilerplate used to be the mental break between hard problems. Now it's just back-to-back architecture reviews and my brain is fried by 2pm.

> **bethekidyouwant** (2026-12-04, https://news.ycombinator.com/item?id=50756663):
> We are so back

> **sheepscreek** (2026-12-04, https://news.ycombinator.com/item?id=50756782):
> I've been building with AI for the last couple of years, and I've noticed that after a long stretch of intense work my brain gets fried.
> 
> For a few weeks after that, my mind actively resists the same kind of problems. I can't even force myself to do them. So I take a break and do something low stakes for a while.

> > **inshortok** (2026-12-04, https://news.ycombinator.com/item?id=50757154):
> > Also, if you're anything like me, don't discount how much energy goes into rabbit holes and side quests that are now extra deep and extra alluring, because it feels like you have all this knowledge at your fingertips.
> > 
> > At least in my case, I've lost days to unfocused work, where in the past I would have been the one to actively force myself/my team onto the shortest path.
> > 
> > The thing is, the knowledge isn't actually at our fingertips. We still have to read and understand and critically evaluate what these tools are feeding us. That's a whole lot of information to process that's really not productive.
> > 
> > Feels like cramming for an exam, only to go into the test and realizing you learned barely anything that's going to help you pass the test.

> > > **benoliver999** (2026-12-04, https://news.ycombinator.com/item?id=50757448):
> > > This reminds me of when I first went on wikipedia. Just a bottomless pit of stuff to read

> > > > **cj9** (2026-12-04, https://news.ycombinator.com/item?id=50760799):
> > > > And Limewire when that was released. It was access to the world of music when we had maybe 10 CDs and commercial radio.

> **Gigachad** (2026-12-04, https://news.ycombinator.com/item?id=50756892):
> I’m being bombarded with junior devs rewriting the authentication code and other massive insane changes. We are having prod issues semi regularly because these massive risky changesets are being created constantly which are too hard to review.
> 
> I’m at the point where I want to start rejecting PRs entirely rather than picking out individual flaws.

> > **toxik** (2026-12-04, https://news.ycombinator.com/item?id=50756981):
> > That honestly sounds like an organizational problem. Why are people drive by fixing or replacing the authentication system if their planned work is not that? Because I assume somebody is planning?

> > > **code_biologist** (2026-12-04, https://news.ycombinator.com/item?id=50757172):
> > > Because the AI agents rewrote some authentication code while working on the primary planned task? I don't know why agents often alter code unnecessarily when it's only adjacent to the main task, but it seems frequent.
> > > 
> > > I assume the reason the junior devs aren't policing that behavior is because the tests pass, and we're all being incentivized to ship the PR and start working on the next planned task.
> > > 
> > > The junior devs are following the plan, and presumably also following executive leadership's guidance to be AI-first/AI-native.
> > > 
> > > Leadership is following the plan to use AI to  cut expensive software labor costs and ship faster, so they can report that to company ownership.
> > > 
> > > The orgazational problem you claim is system wide now. Everybody is following the plan.

> > > > **kalaksi** (2026-12-04, https://news.ycombinator.com/item?id=50757343):
> > > > > junior devs aren't policing that behavior
> > > > 
> > > > In that scenario, looks like juniors aren't following the plan. But those changes should also be rejected on MR level

> > > > **Philip-J-Fry** (2026-12-04, https://news.ycombinator.com/item?id=50757371):
> > > > If the pull request has completely out of scope changes I'm denying it immediately.
> > > > 
> > > > We expect the AI to go a big wild, but you don't need to merge everything it throws at you.

> > > > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50758555):
> > > > "AI-native" is exactly what they're doing, just rewrite the auth to make Claude go "All tests are green!"
> > > > 
> > > > I think what leadership wants is to just approve all those PRs. it'd be incredible to see what the codebase looks like a year later

> > > > **dapperdrake** (2026-12-04, https://news.ycombinator.com/item?id=50762862):
> > > > Sounds like those drive-by useless PRs people made to create fake github activity on their end.
> > > > 
> > > > Maybe the LLMs picked up on that in the dataset.
> > > > 
> > > > Numerical optimization can do nasty stuff when you don’t constrain it out of certain subspaces it shouldn’t actually touch.

> > > > **brabel** (2026-12-04, https://news.ycombinator.com/item?id=50763733):
> > > > How do you manage tickets and reviews? This kind of problem would never hit a human where I work because each ticket is scoped properly to what needs to be done, that’s often vetted by someone who knows what they’re doing, and we have 2 AI reviewers that check the changes match the ticket. Something like you are saying would be stopped right there. Though since the AI implementing the ticket also runs a make-pr skill before opening a PR, it almost never gets to that point, it fixes this sort of stuff before the PR is opened. By the time a reviewer looks at it it’s been through multiple rounds of AI reviews and fixes. Only architectural issues survive that and sometimes over engineering too much , but definitely no childish stuff like rewriting auth when trying to add a simple endpoint or whatever.

> > > **Gigachad** (2026-12-04, https://news.ycombinator.com/item?id=50759341):
> > > Because the manager asked Claude to suggest improvements to the app, Claude writes up jira tickets, junior dev pastes tickets in to Claude, generates code and then chucks the slop grenade in the review queue.

> > **jeremyjh** (2026-12-04, https://news.ycombinator.com/item?id=50757485):
> > You don't say its rejected forever just "There is too much slop here for me to spend my time on it. There are out of scope changes that are unexplained and, as near as I can tell, unnecessary. Please re-work this to the narrowest changes necessary to implement the feature, and ensure the PR description justifies changes to modules not mentioned in the design or acceptance criteria."
> > 
> > I hear a lot of people complaining about organizations with poor culture from people who fail to recognize that they themselves are displaying poor leadership that is contributing to the acceptance and normalization of this behavior. If you are a senior, you are responsible - and should be capable - of pushing back against the tide of slop. That includes managing up, as well.

> > **foufoutos** (2026-12-04, https://news.ycombinator.com/item?id=50759295):
> > I don't understand. This code should be written once and never be touched again (ok, within reason). To me it looks like some people don't really know what are they doing. I would do the following:
> > 1. Demand that no juniors will be using AI. Otherwise they will never become seniors.
> > 2. If someone pushes AI generated code, then it's THEIR ass on the line. If 10 successive MRs make no sense, they're gone. I need critical thinkers, not parrots.

> > **hobo123** (2026-12-04, https://news.ycombinator.com/item?id=50759480):
> > Sounds like they put different things into a single PR? Grounds enough to reject them. That's like Congress voting on an 800 page bill that nobody can possibly read.
> > 
> > And if a single PR changes auth, it better have a good reason, explanation of what it fixes, tests, etc.

> > > **Leynos** (2026-12-04, https://news.ycombinator.com/item?id=50760705):
> > > Added bonus that Opus 5.5 and 6.2 Sol can decompose PRs and create GitHub stacks with ease.

> **tyre** (2026-12-04, https://news.ycombinator.com/item?id=50756977):
> I wonder if the answer is that we should move to either shorter workdays or shorter work weeks. Would people be more productive if they took thursday off?
> 
> Three days of this kind of intensity, day off, friday do clean-up, chores, whatever?
> 
> Or if they worked 5 days per week and took a siesta?
> 
> And I'm asking this as a manager.
> 
> I love working with claude because I (sadly) don't get to do it as often, but my friends who are still ICs (staff+ engineers) regularly look wrecked from exactly what you're talking about.

> > **tda** (2026-12-04, https://news.ycombinator.com/item?id=50757297):
> > I reduced my hours to 3 days at the start of summer, and though it helps to stay sane, it is also quite tempting to ley the agents burn away some tokens polishing details or exploring new ideas. Especially as the agents get better and can run for longer without requiring input al the time.

> > > **nobodywillobsrv** (2026-12-04, https://news.ycombinator.com/item?id=50757726):
> > > The problem is really latency and feedback.
> > > 
> > > Unless you pay for Fast a lot of work is almost like and experiment. That is what it feels like to me. It feels like working in a dry compute lab running experiments ... No different. Sure there are some quick iterations but a lot of stuff takes long enough to go away and do something else.

> > > > **soniczentropy** (2026-12-04, https://news.ycombinator.com/item?id=50758133):
> > > > This is where the exhaustion really hits me, honestly.  You quickly find out that if you're only using 1 agent on 1 task, you spend 90% of your time waiting on it to do stuff.  The natural solution is to do more things using more agents, so that 90% of time is filled by being productive with other AIs.  That's great and it does fill your time, but it means your entire day is one huge ring buffer of context switching between tasks 500x.  You barely even get said context switched before it's time to switch again

> > > > > **cj9** (2026-12-04, https://news.ycombinator.com/item?id=50760687):
> > > > > I find it takes just enough time for me lose my flow of attention, and the context switching whilst retaining working memory of a problem uses a bunch of energy. This already happened on slow compile/program cycles, but I largely knew what to expect on those and what my next possible steps may be: waiting, happily working on something else, or anxiously thinking about a problem and praying the latest build has it solved.
> > > > > 
> > > > > Now I'm rarely sure if with a prompt it'll be done, or if I'll be pressing "retry" in frustration because of some basic error, uncovering a major flaw in the design, or reading tonnes of output that eventually states it didn't bother to check something basic before going down hours-long tangents.

> > > > > **tda** (2026-12-04, https://news.ycombinator.com/item?id=50765990):
> > > > > yep, ad i know regularly are working on 6 different repo's for work, each with multiple agents. And then my 3 or 4 side projects. And I timeshare my attentions, also between work days and non work days: I keep prodding work related agents during my days off, and  keep my side projects going during my work days. It works for me, for now. But not sure if this is sustainable in the long run. I Keep my laptop running about 23/hours a day, is is only sleeping during my commute. Claude code remote sessions or long running tasks, everything to keep the agents busy

> > **rapnie** (2026-12-04, https://news.ycombinator.com/item?id=50757617):
> > Marvelous vid to watch in this regard is Hammock Driven Development, by Rich Hickey.
> > 
> > https://www.youtube.com/watch?v=f84n5oFoZBc

> > **chickensong** (2026-12-04, https://news.ycombinator.com/item?id=50757934):
> > My ideal would be four ten-hour days, aiming to get two blocks of focused work done per-day. Everyone is different though.

> > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50758535):
> > I think yes.
> > 
> > with agents, doing more isn't better anymore
> > 
> > instead it's more of a liability and there's more weight in decisions since they have more consequences, and in bigger orgs I can only imagine this is worse
> > 
> > with agents you can make bad decisions that still translate to somewhat working code/systems that will only show trouble later, which can be disastrous. and this is what will happen if you get fatigued and just give up oversight

> > > **blaaarg123** (2026-12-04, https://news.ycombinator.com/item?id=50761506):
> > > im mostly dump-folded as how willingly companies are paying the US gov for giving up their data. In the past there were security clearances, NDAs etc. None of that seems to matter now. At this point it should be obvious that the US gov can spin up clones of nearly any company they want.

> > > > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50763032):
> > > > what? are you implying "just don't use AI because of them potentially lying about not stealing your data"?
> > > > 
> > > > if your competitors moves 10x faster than you because of AI, how are you going to compete?

> > **lukan** (2026-12-04, https://news.ycombinator.com/item?id=50758732):
> > It depends I think.
> > 
> > Long breaks during the day are also helpful, ideally where one can do walks out of the office in peaceful nature(where possible, otherwise areas with little traffic is a start). This really clears my mind. Just taking a break in the same environment, where I fill my mind with social media garbage instead - won't make me more productive.
> > 
> > So setting up conditions, that people can recharge during the day might be helpful. Aside from allowimg more remote where possible. But my brain becomes a slurry after making tough decisions all the time and at some point I stop caring and just approve whatever the AI recommends. This is the time where I should take a break.

> > **pizzafeelsright** (2026-12-04, https://news.ycombinator.com/item?id=50763282):
> > I have worked the same-same for 20 years but every year my quality and productivity have gone up, and with AI over the last 3 years has gone up 4x.
> > 
> > At the moment I am doing the equivalent of 2022 sprints of work every day.  Yesterday I was given three tasks which would normally each take a week. I ran them in parallel with AI in about 3 hours.
> > 
> > I am not sure how I could become more productive with less time because every hour I work (with AI) is 8 hours of human effort.  Typing, documentation, testing, evaluation, reading has always been the slowest part of the job.  I can make quick and accurate decisions very quickly with enough context.  Capturing and holding that context is the 'exhausting' part of my day.
> > 
> > If someone is feeling or looking wrecked I would suggest they exercise more, eat better, drink less, and find work they can excel at.

> > > **hkpack** (2026-12-04, https://news.ycombinator.com/item?id=50763818):
> > > Are you working alone? Do someone review that work or need to be in sync?

> > > > **pizzafeelsright** (2026-12-06, https://news.ycombinator.com/item?id=50787279):
> > > > I am not sure how to respond as I do work alone, remote, on a team.  We have PRs but I encourage the team to be bold, push to production as required, and that any outage is entirely their responsibility with their reputation and ownership on the line.  I have found that pride, ego, respect go beyond the safeguards of LGTM.

> > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763826):
> > I wonder about rather than a shorter workweek alternating agent free days for teams to meet in person, discuss and align on goals and intent...

> **inshortok** (2026-12-04, https://news.ycombinator.com/item?id=50757086):
> This has been my experience for the last 15 years, ever since I started filling in more senior roles: Most days are spent making too many decisions with too little information, and dealing with the consequences of those decisions. Pretty sure this is the experience of any tech lead-ish+ engineer in a decently sized team.
> 
> In my case I've learned that it leads to extreme "decision fatigue" and I have to carefully manage how much of my sanity I commit to the job. And I had to learn to trust others to make the right calls too. Seems I'm having to learn these same things all over again with LLMs.

> > **thejokeisonme** (2026-12-04, https://news.ycombinator.com/item?id=50757330):
> > One point the article is making is that agents are _not_ like a team of engineers because they drift badly. So your point about "trusting others" does _not_ transfer to LLMs, according to the article.

> > > **inshortok** (2026-12-04, https://news.ycombinator.com/item?id=50757355):
> > > Oh yeah absolutely, I was worried my last sentence might come across as me thinking I have to hand trust over to LLMs in a similar way.
> > > 
> > > That's not at all what I meant.
> > > 
> > > It's learning _what_ you can hand over and what you can't. With my deeply-ingrained trust issues I find it very hard to hand over any trust whatsoever to the LLM. So it's still a learning process for me at the moment...
> > > 
> > > (edit) Basically, the learnings in the article - that a team can do their best work when left to their own devices - wasn't something that came naturally to me in the beginning. I had to figure that out over time. And now I'm trying to figure out how to get the best out of an LLM (without necessarily leaving it to its own devices). Does that make sense?

> > > > **thejokeisonme** (2026-12-04, https://news.ycombinator.com/item?id=50759581):
> > > > Agreed. But I also think it's going to keep changing in the near future, the way it's going.

> > > > **dotancohen** (2026-12-04, https://news.ycombinator.com/item?id=50759816):
> > > > ```
> > > >   > It's learning what you can hand over and what you can't.
> > > > 
> > > > ```
> > > > 
> > > > The problem that this changes with every model and even with point releases of models. And it's not one direction either. I've had issues that I could trust Fable 5.1 with that I cannot trust Fable 5.2 with, such as knowing which messages should be toasts in Android applications.

> > > > > **Forgeties79** (2026-12-04, https://news.ycombinator.com/item?id=50760636):
> > > > > It’s also something that you don’t just learn in a matter of weeks. Every time a new model comes out that shifts things meaningfully (thankfully something that is slowing down quite a bit compared to 1-2 years ago) it’s not a hard reset but it sure is a substantial one nonetheless. You don’t have time to really refine how you’re using the tool, then the rules change. That is exhausting. You keep going from a sprint to a jog to a sprint.

> > > > > > **WaltPurvis** (2026-12-04, https://news.ycombinator.com/item?id=50767501):
> > > > > > It also sometimes changes with the same model. I've had models do high-quality work for weeks and then all of a sudden their IQ noticeably drops, to where I'm explaining things that it should know, that it _did_ know, and it's making dumb decisions that it didn't previously make.

> > > > > **mapontosevenths** (2026-12-04, https://news.ycombinator.com/item?id=50761589):
> > > > > > The problem that this changes with every model and even with point releases of models. And it's not one direction either.
> > > > > 
> > > > > It's exactly the same way with human colleagues.
> > > > > 
> > > > > You move from spending most of your time trying to optimize the tech to trying to optimize your interactions with peers and the processes they rely on. Everything becomes indirect, and the problems that manage to reach your level get progressively harder. Soon you never see a trivial issue - those are all solved before they reach you.

> > > **physicsguy** (2026-12-04, https://news.ycombinator.com/item?id=50757814):
> > > Teams of engineers drift badly too though. Building the wrong thing, going down avenues that aren’t the main goal.

> > > > **jaxelr** (2026-12-04, https://news.ycombinator.com/item?id=50758446):
> > > > Not to mention that with the usual ins and outs of engineers on teams, institutional knowledge and historical context are lost.

> > > > > **brunoarueira** (2026-12-04, https://news.ycombinator.com/item?id=50758810):
> > > > > Couldn't agree more, my usual experience when I join a new company is the knowledge was on people's head if they're still there, then I try to start research the layers of iteration between systems and start drawing a C4 model as a first start point to spread knowledge around. At my last position I started doing the exact same thing, but when the internal integrations are traceable through code I did this  https://brunoarueira.com/blog/reducing-the-bus-factor-with-ai-assisted-engineering/, besides documenting everything we ran, I could detect obsolete services and add metrics to be able to follow the operations, trigger alerts when needed and implemented runbooks to help on call support.

> > > > **r_lee** (2026-12-04, https://news.ycombinator.com/item?id=50758491):
> > > > nothing compared to LLMs though, let's be real

> > > > > **satvikpendem** (2026-12-04, https://news.ycombinator.com/item?id=50761788):
> > > > > These days, frontier LLMs do better, more consistently, than most engineers.

> > > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763607):
> > > > That's fair, teams can drift too, but I think if teams are inspired they mostly drift in a good way. Often times I've found the arguments are silly because the engineer wants to do something amazing and show their ability and the company wants to build something amazing to use that ability so at root they are aligned...

> > > **vidarh** (2026-12-04, https://news.ycombinator.com/item?id=50759185):
> > > A team of engineers often drifts badly too. A lot of my career has been spent bringing teams back from drifting in directions they shouldn't.

> > **speleding** (2026-12-04, https://news.ycombinator.com/item?id=50758734):
> > I know what you mean. I can only handle a few hours of the cognitive load of reviewing massive PRs each morning before I need to switch to something else. But there is no "else" anymore. Small PRs, ops tasks and bug fixes have all been automated into insignificant tasks.
> > 
> > But AI is getting increasingly useful for the hard work as well, partly because I'm getting better at prompting it and partly because I'm teaching it what I want. Perhaps in a few months my job will be typing: "Please help me review this PR" and then "Post your comments to GitHub"

> > **shinycode** (2026-12-04, https://news.ycombinator.com/item?id=50759225):
> > My experience also. I’ve built a Saas on my own in a few months that would’ve taken me years. It’s burning me out because of the sheer volume of decisions to make. 
> > Also, the OP seems to be alone doing all this. And I am wondering what would happen if I become sick or die, who will take care of my clients ? Of my architecture update, payments for all hosting and services around it ? 
> > I don’t think many companies will accept relying on a solo founder it’s a huge bus factor.

> > > **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768671):
> > > That's a real concern I've thought about a lot. My approach is to allow customers to download completely self contained fully symbolic solutions of any studies they run (they also have a button to delete the study from my website if they want even more security). 
> > > The idea is that these self contained solutions are re-usable artifacts within their company even if I was to disappear -- and I hopefully won't be solo forever ;)

> > **Cthulhu_** (2026-12-04, https://news.ycombinator.com/item?id=50759373):
> > While on the one side this always seemed to be the natural career progression for software developers (from "gruntwork" to architect/lead developer/management), at the same time I've always been of the opinion that you need a different set of skills for either.
> > 
> > That is, it helps if you have the _knowledge_ of a software engineer in more management positions, but in addition you need the skills. Not just e.g. people management skills, but planning and organization skills, decision making skills, and most importantly, being able to continuously do that without burning out - because I'm confident that being put in a role like that with your engineer's mindset is a shortcut to burnout. Confident because I've seen it so many times already (in other people). I've avoided being in management positions for the most part, which is a blessing and a curse I suppose.

> > > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763768):
> > > Your point is 100% on point. Management and engineering are two distinct roles that overlap but with skillsets that often don't within a single person. The mistake of forcing all the best engineers into management can turn great contributors into negative resources...

> > **dominotw** (2026-12-04, https://news.ycombinator.com/item?id=50762139):
> > >  Most days are spent making too many decisions with too little information, and dealing with the consequences of those decisions.
> > 
> > Do you have any examples?

> > **x3haloed** (2026-12-04, https://news.ycombinator.com/item?id=50763175):
> > Yes. I've noticed the decision fatigue that comes from working with LLM agents and a similar one from shifting into management. I was just reflecting on this earlier this week, actually.
> > 
> > But it feels even further compressed. When you are leading a dev team, there is the entry-level dev who needs conceptual guidance on how to think, the developers take weeks to finish their tasks and will sometimes come up with solutions by tapping colleagues on the shoulder instead of you, and when it comes time to work on a hard problem, they can narrate how they got there and what other solutions they tried. All of those things take some load off of you, assist you, and slow down the rate at which the hard problems assault you.
> > 
> > I can think of times where I have three agents working on three different products, all three are sitting waiting on me, and none of the decisions involved are simple. It feels like constantly tangling with the hardest problems in your system designs _all day long_.
> > 
> > It's extremely productive and extremely exhausting.

> **petesergeant** (2026-12-04, https://news.ycombinator.com/item?id=50757291):
> Yep. I don't think I came into AoC any rustier this year (other than some syntax stuff) because I spent all day thinking (or playing guitar) these days. My day is /grilling sessions where I need to make hard choices and think things through, and I can no longer hide in typing out code. Obama said "if something is easy, it does not reach my desk [because] somebody else has solved it", and that's my AI usage experience: my job has become all Product and Architecture.
> 
> I don't think I could do this from an office, but working from home where I can take as many breaks as I need, and manage my time and energy, I'm loving it.

> **k3liutZu** (2026-12-04, https://news.ycombinator.com/item?id=50757977):
> Yep, I also feel it like this. Have had to upgrade my mental capacity to manage.
> And it is still hard most days.

> **jjav** (2026-12-04, https://news.ycombinator.com/item?id=50758347):
> > Now it’s just an absolute onslaught of tough calls and trade-offs that I don’t think our brains can handle in large doses.
> 
> Yes, this. Not only that, but since each AI task takes a while, I find I'm switching between about 4 unrelated projects at once, working on whichever one is waiting for those hard decisions. It's a triple whammy.. trying to keep context of ~4 projects in my head, only making hard decisions on each one, and never having a moment to stop. In short bursts it's exhilarating, but over a 15 hour work day (minimum expected in Silicon Valley), it is draining.
> 
> I miss 15 minute compile+test times, to get up, have a walk, and interact with others in the office while waiting for it to finish.

> **genghisjahn** (2026-12-04, https://news.ycombinator.com/item?id=50760478):
> I was telling a coworker the other day, I definitely get more done with AI, but I feel spent by the time 3pm rolls around when I used to not feel that way until much later in the day.

> **Forgeties79** (2026-12-04, https://news.ycombinator.com/item?id=50760614):
> Just want to say your comment articulated it very well too.
> 
> Sometimes I’ll sit down and be running agents for a few hours, it feels like kind of a calm day, but then at the end of the day I just feel so mentally exhausted and I can’t really point to why. Part of it is I think everything‘s moving so fast and I’m not used to it, so it gets a little overwhelming and I have this background sense of “do I really understand what is happening in front of me?” which is a really uncomfortable feeling. But I think this whole idea of “it’s nothing but tough calls,” which are obviously coming in more rapid succession than we’re used to, is a huge part of it.
> 
> Add that background anxiety of “am I incurring some sort of debt or is there a mistake I haven’t caught yet that I’ll pay for later/is getting compounded,” and well, there you have have it: exhaustion.

> > **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50763854):
> > well said!

> **AtSeaInTheFutur** (2026-12-04, https://news.ycombinator.com/item?id=50762757):
> Agreed, the whole writeup is the most accurate I've seen for how I actually interact with AI on a daily basis.
> 
> And my day has basically turned into just making the hard decisions, but now I feel like I can at least explore those hard decisions cheaply. I can test and experiment with the results of those decisions usually within minutes, and make more informed decisions. But I agree our brains are not built to only work the hardest parts of the problems all the time. Decision fatigue is real.

> **sameerpathne** (2026-12-11, https://news.ycombinator.com/item?id=50852018):
> H
> Good

**faangguyindia** (2026-12-04, https://news.ycombinator.com/item?id=50756245):
We used to have PagerDuty, UptimeRobot, Zendesk/Intercom, Mailchimp, etc.
Today, we have none of that we have simple Go + HTMX + SQLite = zero cost.

> **oblio** (2026-12-04, https://news.ycombinator.com/item?id=50756497):
> Did you build your own paging system? Ticketing? Do you run those on separate infrastructure?

> **gobdovan** (2026-12-04, https://news.ycombinator.com/item?id=50756546):
> How do you replace Mailchimp with that exactly? Wasn't Mailchimp's point that they offer email delivery infrastructure?

> **philstephenson** (2026-12-04, https://news.ycombinator.com/item?id=50757177):
> Sounds to me like you have a headache

> > **faangguyindia** (2026-12-04, https://news.ycombinator.com/item?id=50757523):
> > people say this and "Who will maintain it?" We do not use 90% of the features these products offer; we have a very small feature set we use for our company.
> > 
> > The actual feature set we use is so small that it's very easy to maintain, and we don't need to jump through hoops for "integration"; we simply modify the code and integrate it with anything we want within minutes.
> > 
> > No training on others' UIs, etc.
> > 
> > Our stuff now runs on 1/10th of the compute, as we've removed all Ruby and Python and replaced everything with Rust and Go.
> > 
> > They run on an internal network, with very little surface exposed to the world, and that too via Cloudflare.
> > 
> > We do not pay for IDEs or any other cloud subscriptions anymore.

> > > **desterothx** (2026-12-04, https://news.ycombinator.com/item?id=50758740):
> > > All feature sets are easy to maintain when your maintenance is 'claude, maintain this for me'

**MisterMunchkin** (2026-12-04, https://news.ycombinator.com/item?id=50756288):
You quit Apple’s hardware team to vibe code a small tool? Oh god. Another victim of AI psychosis.

**fnord77** (2026-12-04, https://news.ycombinator.com/item?id=50756334):
> I have never thought harder for longer and it was exhausting in a way I had not felt since early in my career

AI tends to compress the time you have to think about things. The old way, you would have time to think about about a problem, while you were working it out and implementing it. Now the implementation is near instant, so you have a compressed series of problems flying at you with no time to digest them.

**dangoodmanUT** (2026-12-04, https://news.ycombinator.com/item?id=50756407):
I know we're not supposed to talk about the website itself.

But man if there was a site built by someone that used to work at apple... it'd look like that.

**mh2266** (2026-12-04, https://news.ycombinator.com/item?id=50756444):
Not that "Happy to answer technical questions on preventing architectural drift across 1,000+ agent sessions, solver/LLM boundaries, or the 89→15 step rebuild" wasn't entirely obvious to anyone that's read enough LLM slop writing, but Pangram scores the text as 100% AI-written.

Sigh.

**dare944** (2026-12-04, https://news.ycombinator.com/item?id=50756451):
> AI may soon match the baseline of some jobs as they exist today, but I expect most roles to evolve and end up more rewarding.

Of all the points put forth in the post, this is the one I found hardest to accept. If, as the author suggests, AI has the effect of filtering out tasks that require less intelligence, less insight, or less creativity, and leaving the more demanding tasks, then it stands to reason that people whose natural abilities fall below these levels will necessarily be left competing for an ever-shrinking pool of work. Over time, I expect that many of these jobs will end up being tucked into a few areas of work that, for some reason, AI can't or won't handle [0].

So it's hard for me to accept that most roles will evolve into something more rewarding. Some will, for sure. But most? I'm doubtful.

[0] For example, low-skill but extremely dangerous jobs for which AI companies are loath to accept liability.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756492):
> I think you bring up a fair criticism and good point; I partially agree but what I suspect happens over time is AI takes over lots of technical work and we're left to direct and fill in the messy middle. In terms of the lower skilled I still think people are going to prefer to speak to a real customer service agent even if that agent is using a tablet connected to an AI; the bigger risk may actually be for the higher skilled.
> That said, if we get true world models with true memory then all bets are off...

> > **debugnik** (2026-12-04, https://news.ycombinator.com/item?id=50757888):
> > Funny that you use customer service jobs as an example, those were being automated even before LLMs. Of course nobody prefers it, but barely anyone votes with their wallet over it either.

**hankbond** (2026-12-04, https://news.ycombinator.com/item?id=50756471):
> I have never thought harder for longer and it was exhausting in a way I had not felt since early in my career. I had to learn to pace myself. The ease of building encourages casual planning, but I quickly found that without rigid constraints the agents will build similar functions in multiple places leaving me to debug and align them each one by one. I had to build systems to document and enforce each decision across the more than a thousand sessions it took to build the program.

Yes that tracks the lifecycle of my current and largest project to date.  First I vibed out something that gave me the output I wanted.  Obviously it was slop on the inside.  In order to continue, it was obvious at that point I had to halt all new features, integrate myself with the architecture, and make decision after decision on cleaning it up.

The shape of it is now something that reflects myself, and so even tho I do not read the code very much I can think and reason about it.  At the same time, the shape of _me_ now reflects the architecture, as I have used the AI to hone my understanding of new concepts related to this work.

The effect of that is now it is a markedly more reliable and _fast_ application.

> Software value is going to shift away from basic features and toward user experience and tailored feature sets.

Yeah I can see this happening.

Also, while I am still finding lots of places where the agents give me _code_ that is slop, over time I have built up enough testing capabilities to be confident that at least the _results_ are correct and good.  Functional/behavioral testing automation goes a long way to smoking out issues.

**maxnevermind** (2026-12-04, https://news.ycombinator.com/item?id=50756513):
How much risk you took for that, I mean are you just trying to build something useful or you are under pressure to get a new revenue source soon?

**demo4567** (2026-12-04, https://news.ycombinator.com/item?id=50756516):
Most reasonable take I have seen. And I agree with it, having used AI everyday with 10+ agents on different tasks in parallel

**ak39** (2026-12-04, https://news.ycombinator.com/item?id=50756593):
Resonates with my own experience.

Most crucial take for me: the agent makes it easy to throw away code and rewrite fundamentals you agreed for yourself for most of the life of the project. Try doing this with human help: they'd revolt is both subtle and overt ways. That team dynamic friction is now gone. But the side-effect of these effortless giant pivots, where sunk costs are mere tokens spent, is that you never find a permanent direction to guide you to an end product with strict scope limits.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756677):
> Maybe I come from a different perspective in hardware product design. Even though the pivots are even more painful with tooling the cost of getting mass production even slightly wrong is so extremely high that my experience for 23 years was detailing a design in a mad dash to the first build event, getting test data and user feedback and then kicking off another mad dash to redesign everything based on what you've learned. And then repeat over and over until the execs say the clock ran out and you unfortunately have to ship ;)

> **dapperdrake** (2026-12-04, https://news.ycombinator.com/item?id=50763126):
> You can still pick a permanent direction.  But you aren’t forced to by other people with garbage incentives.
> 
> Fail fast.  Fail early.

**marginsystems** (2026-12-04, https://news.ycombinator.com/item?id=50756625):
congrats on taking the first step in a long journey. Going to be tons of ups and downs, mostly downs, but the ups will be worth it if you can make it that far.

**whycombilater** (2026-12-04, https://news.ycombinator.com/item?id=50756632):
Making broad statements about a tech that basically didn't exist less than 10 years ago seems very ill considered.

10 years post ENIAC, computers were room-sized machines full of glowing vacuum tubes, owned only by governments, that basically just crunched numbers.

**andai** (2026-12-04, https://news.ycombinator.com/item?id=50756717):
> If you are building with AI, assume the models will eat your clever workarounds every six months and focus your efforts on where the user experience and underlying kernel get stronger with model advances.

I've been thinking about this. The person who has the biggest advantage is someone who's never used AI before, and thinks it can do anything.

Because he's the only one who will try everything, and find out where the actual limit is.

But even that guy will rapidly form a mental model of AI's limitations, which will become obsolete overnight. And then the next guy who knows nothing will run circles around him!

For the first time in history, forgetting might have become more important than learning.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50756742):
> You bring up a good point. I've been thinking about what I have to do 6 months into the future when they may eat my remaining workarounds... 
> The best I can come up with so far is just re-baselining collapsing step sequences or removing guidance on a regular basis and then implementing when it works without them; hopefully by then you're working on the next piece of functionality frontier the new model cannot do by itself...

> **sifar** (2026-12-04, https://news.ycombinator.com/item?id=50757109):
> We need to learn how to unlearn the skills we acquired :)

> > **andai** (2026-12-04, https://news.ycombinator.com/item?id=50757901):
> > Bruce Lee said, you must empty your cup!

**Fervicus** (2026-12-04, https://news.ycombinator.com/item?id=50756801):
The author left his job to start DrawSolve. Genuine question - is there any moat in a product like this anymore? Seems like these days it would be pretty easy for someone to pump out a vibecoded clone. Not to mention, you are at the mercy of the AI provider you are wrapping. Apologies if I am making any wrong assumptions.

**isaacfrond** (2026-12-04, https://news.ycombinator.com/item?id=50756834):
>  a test suite three quarters the size of the product,

I was in software only a few years, but our test suite was several times the size of the product. I’m not very confident in this product tbh.

**riantogo** (2026-12-04, https://news.ycombinator.com/item?id=50756916):
In my experience AI can surprise you as well, same as human, where the drift could be towards pleasant or worse. In both cases vagueness in vision/spec provides room for the surprise.

**28304283409234** (2026-12-04, https://news.ycombinator.com/item?id=50757051):
So you switched from one big tech to another.

**grandimam** (2026-12-04, https://news.ycombinator.com/item?id=50757080):
> The AI can handle the repetitive derivative work and allow you to focus on the core logic

If my core logic you mean domain knowledge. Then, that is partly true.

AI is able to handle repetitive derivative work because the AI doesn't have tools or the execution environment to make decisions.

**arendtio** (2026-12-04, https://news.ycombinator.com/item?id=50757215):
The only part I do not agree with is 'AI will not take most jobs'. It is true that agents are good at some tasks and bad at others. But the portion of tasks where nothing can be done to fix the bad performance is very small.

- Sometimes just having a better model fixes the performance already.

- Sometimes better instructions/context fix the issue.

- Sometimes choosing a different approach, like using vision capabilities, results in a different class of performance.

- Sometimes combining different models (reasoning, decision, ...) gives much better performance

- Sometimes a trained model for that specific use case can solve the issues

- Sometimes new model types are required to solve a specific task.

So even though not all tasks can be done perfectly by agents yet, I doubt that this will protect the jobs for long. In general, I am neither team doomsday nor team AI will heal the world, but I trust the invisible hand to have some use for some cheap intelligence. I am not sure if 'most' jobs will be affected, but I think from a societal perspective this is the most immediate risk.

**Jacques2Marais** (2026-12-04, https://news.ycombinator.com/item?id=50757218):
> AI agents are not like us. They are unbelievably good at some tasks and unbelievably bad at others.

I am struggling to understand the relevance of this phrase when AI models are improving and changing at the speed they are.

> **GrollingGrakbor** (2026-12-04, https://news.ycombinator.com/item?id=50758838):
> The relevance is that they're unbelievably good at some tasks and unbelievably bad at others.

**entropyneur** (2026-12-04, https://news.ycombinator.com/item?id=50757251):
This matches my experience, and the part about the loop is very well put. Still, I disagree with the conclusion about risks. The problem is that we can't stop ourselves from letting it loop endlessly. Remember how the movies depicted AI as some super genius and cunning psychopath in a tight containment? Instead we are in a race to put this idiot savant in control of everything before the competitors do it. And that's not an engineering problem.

**hoppp** (2026-12-04, https://news.ycombinator.com/item?id=50757304):
I definitely see this as a very useful too but I have built something very similar but just for myself.

Will give it a spin

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768716):
> Would really appreciate any feedback you have on if it meets your needs. Especially interested in where it holds up or doesn't against your own tool!

**fatfox** (2026-12-04, https://news.ycombinator.com/item?id=50757380):
Good for the author. I’m hoping he can prove that he can also make it financially sustainable for him.

> **focom** (2026-12-04, https://news.ycombinator.com/item?id=50762811):
> he doesn't need to.
> 
> he must have made bank in big tech ($APPL) having tons of RSU pre-covid

**w10-1** (2026-12-04, https://news.ycombinator.com/item?id=50757391):
Nice!

I'll bite on (1) exactly what 15 steps left for your solver and (2) constraints and patterns for your test suite (which I find can get too large quickly, resulting in a lot of test rework slowing structural changes)

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768919):
> I can't detail exactly what each of my 15 remaining steps do but conceptually they are divided between confirming the user's intent, sketch interpretation, physics formulation, deterministic checking, number crunching, insight extraction and output compiling. 
> The test suite is primarily focussed on input to output contracts of each step or series of steps across ranges of inputs as well as specific behavior of individual modules.

**shevy-java** (2026-12-04, https://news.ycombinator.com/item?id=50757470):
My comforts go to James_Stryker_D - I would not
want to be in a similar situation where my life
earnings now depend on AI (aka other companies
controlling my downstream "work").

**ramshanker** (2026-12-04, https://news.ycombinator.com/item?id=50757486):
Yesterday read on x: When all the constraints are removed, the only thing remaining is Human Attention. Agents waiting for human attention.

**nico** (2026-12-04, https://news.ycombinator.com/item?id=50757505):
> With engineers you align on a vision, remove the roadblocks, and then get out of the way so they can surprise you with their best work

That sounds amazing. Any tips on achieving this or promoting it in big organizations?

**flockonus** (2026-12-04, https://news.ycombinator.com/item?id=50757538):
> doomers [..] rechannel their enthusiasm into building practical solutions that can make our lives better today

I find it short-sighted to believe that the answer to a better future is basically "stop complaining and create more software".

Society has significant economic and political problems that need addressing far more pressing.

Not saying the answer is to complain more either, but i'm not at all confident the answer to better quality in general is more software development.

**elmigranto** (2026-12-04, https://news.ycombinator.com/item?id=50757572):
I've found multiple bugs on the main page of your website in under 3 minutes: from slightly annoying scrolling issues to UI rendering in a way that makes parts of the app unusable.

But surely the actual meat of the product does not have such problems, right? :)

**dogscatstrees** (2026-12-04, https://news.ycombinator.com/item?id=50757577):
Having trouble getting to your site, probably the HN HOD.

**vulk** (2026-12-04, https://news.ycombinator.com/item?id=50757668):
I do agree with some of the takes from the author however the economics factor of the whole ordeal for an individual using AI is also not so bright.

While those tools no doubt gives us the means to build whatever we wanted and bring to live our ideas making a living from this is going to become in the near future extremely hard.

**lionkor** (2026-12-04, https://news.ycombinator.com/item?id=50757751):
I'm sorry but are we just ignoring that the output is largely low quality and always contains a wild amount of (difficult to find) mistakes? I found that hand writing most code, and letting an agent do a line-by-line review (understand every line, collect evidence, look for any issues) and an architectural review in another session (the same as line by line but for larger decisions) is the best way. This requires you to be an engineer who can write clean and reasonably efficient code and requires you to be able to solve the problem, but the resulting code from this workflow always impresses other engineers.

Humans are fantastic at this, and AI is great at review, so why not do it like that?

I genuinely don't understand how people can vibecode an entire larger feature or product, not read and understand every line, and be confident? I assume it comes from a lack of experience with it? Or never reviewing output code since the first model that could vibe code?

I don't understand it at all, and for reference, I build a product that has both a lot of boilerplate and a lot of super specific domain code.

Maybe someone can enlighten me?

In my experience, there is absolutely no way of getting frontier models to write code that is correct, simple, and solves the problem. You can get pretty close with a good harness, long instructions, detailed skills, etc.

On the other hand, it's very simple to get humans to do this when they have an AI reviewer though. Those humans also need to be paid well, but they will also keep working when the AI is down, and can reason about the product when they don't have their laptop.

> **schrodinger** (2026-12-04, https://news.ycombinator.com/item?id=50757875):
> I am so with you, but it feels like a perverse emperor’s new clothes situation: if you don’t wax poetic about how you don’t even code anymore, run 10 Agents in parallel on different worktrees, and put out 100s of thousands of lines of code, you aren’t getting hired.
> 
> When I write code and no one’s looking, I mostly write unimplemented functions with a todo comment helping the AI and ask it to implement it, or use it to perform a major refactor that’s too complex for the old simple refactor tools and too tedious to be worth my time, or generate test suites using _very_ specific instructions.
> 
> I’ll use it to explore a new code base, ask questions about edge cases or odd code flow, etc, but that’s about it. I’ll also use it to make small changes in k8s, use the correct idioms. Write GitHub workflows. One-off things that I don’t have memorized and it’s got plenty of examples of.
> 
> But I’m with you. I just don’t want to sound like a Luddite!

> **nl** (2026-12-04, https://news.ycombinator.com/item?id=50757903):
> The speed/quality tradeoff makes it worthwhile.
> 
> If you ship 10 times the features using AI (which is a low estimate) even twice the bug rate makes it worthwhile in almost all cases.

> > **lionkor** (2026-12-04, https://news.ycombinator.com/item?id=50758019):
> > Hm, that sounds like a made up statistic. It doesn't sound right at all, because technical debt (in reality) is high interest debt, so every week that you don't fight against it, or even add to it, you're digging a hole that eventually is too deep to get out of.
> > 
> > Do you have examples or anecdotes where a 2x amount of bugs (and 2x amount of bugs in the fixes to those bugs, etc) was okay?

**kstenerud** (2026-12-04, https://news.ycombinator.com/item?id=50757794):
I've been doing agentic coding this way for a year now, and he's right about the mental load. I've gotten used to it and have built a process that allows me to defer some decisions without blocking too much work, but even that has its limits.

Agentic development is a very different beast compared to what we've had up until recently. It's a LOT more mental work, but I also find it a lot more rewarding.

In 2 months, I've built a 300k LOC "personal netflix" app for your personal video library that's just entered a closed beta. This would have taken me years to do, not just because of the sheer amount of code, but also the research and specialized knowledge required (WebRTC, TURN, ICE, STUN, browser workers, canvas layering, buffering, cache preload, queue priorities, all the crazy browser idiosyncrasies, chromecast, airplay, synchronization, GPUs, low-power devices, failover mechanisms, and a million other things) before I could even get close to the point of fixing the UX (which is a whole other kettle of fish for an app with as many moving parts as this).

It can get exhausting, but it's also a huge opportunity. I've never been anywhere near as productive as I am now.

> **user43928** (2026-12-04, https://news.ycombinator.com/item?id=50760123):
> Just curious, is this like Plex but without the occasional inexplicable buffering?

> > **kstenerud** (2026-12-04, https://news.ycombinator.com/item?id=50760393):
> > Yeah, it solves a lot of Plex issues, and issues that bothered me in Emby and Jellyfin and Kodi as well.
> > 
> > - Watch together, with voice chat: Watch a movie together as a group and also chat voice, from anywhere. I use this with my gf because she has to spend a couple of months each year halfway around the world. The group members don't even need to have an account or be logged in. It works from any browser, and guest members can even cast to another device like their TV set.
> > 
> > - Full chromecast and airplay support, including "up next" working properly. The recipient device doesn't need to be logged in.
> > 
> > - Designed with security-first. No outside-sourced data is ever trusted. A compromised ffmpeg is fully contained and has no network, or even file access (not even to the file it's transcoding).
> > 
> > - Easy remote viewing. None of that VPN-required crap. Your grandma could use it.
> > 
> > - Proper adaptive quality transcoding, in hardware on every kind of device I've gotten my hands on, without the paywall.
> > 
> > - Scanner doesn't hog the system while you're trying to play something, and also prioritizes what you're looking at.
> > 
> > - Distributed architecture so you can have the transcoder on a different device than the core server.
> > 
> > - "Skip intro" and "up next" properly supported.
> > 
> > - FOSS

> > > **charia** (2026-12-04, https://news.ycombinator.com/item?id=50761534):
> > > That's super cool! Would love to know when this might be more available!

> > > > **thejazzman** (2026-12-04, https://news.ycombinator.com/item?id=50762130):
> > > > https://demo.pixelbrite.site
> > > > 
> > > > Looks like I'm not alone making this product.

> > > > **kstenerud** (2026-12-04, https://news.ycombinator.com/item?id=50763080):
> > > > It's already usable as a local install, I just haven't finished the self-hosted version of the discovery server yet. The beta focuses on the paid discovery server, which does the same as self-hosted, except you don't have to set up your own VPS. The idea is that you can do everything yourself no problem, no restrictions. But if you want you can get the convenience of that stuff already handled for you for $4 a month.
> > > > 
> > > > Even run local-only it works just fine (except that you'll need a VPN or Tailscale to reach it from outside).
> > > > 
> > > > I just tell my users to point their agents at https://github.com/kstenerud/orpheum/blob/main/docs/users/install.md and then ask it to walk them through it for their particular NAS setup.
> > > > 
> > > > Docker and OMV on intel and arm are tested. Synology is built but untested. Windows is somewhat tested. It can install on Mac (via Docker), but doesn't support hardware decoding yet. Working on a proper Mac app. Also it's still web-only. I'll do native apps once all the major functionality has a solid UI.

> **abc123abc123** (2026-12-04, https://news.ycombinator.com/item?id=50760260):
> I use kodi or jellyfin. It takes me a few minutes to setup, and the code is already there. Awesome effieciency!

> **lofaszvanitt** (2026-12-04, https://news.ycombinator.com/item?id=50768457):
> 300k loc? You kidding?

> > **kstenerud** (2026-12-05, https://news.ycombinator.com/item?id=50770444):
> > Not at all. It's shocking how much an app like this actually has to do.
> > 
> > Granted, there is room for more refactoring and rearchitecting (especially in the UI), but even after more code debt runs I doubt it would shrink by more than 20%. Have a look at the Jellyfin codebase for comparison.

> > > **lofaszvanitt** (2026-12-05, https://news.ycombinator.com/item?id=50772071):
> > > Seems waaay excessive. Jellyfin is around 20k locs.

> > > > **kstenerud** (2026-12-05, https://news.ycombinator.com/item?id=50772203):
> > > > It's 50k LOC of C# code (not including another 50k of tests), and that's just for the server component. They also don't have much of a security model to speak of, nor do they have a discovery service, a relay service, etc etc.
> > > > 
> > > > Once you put the entire Jellyfin suite together (jellyfin, jellyfin-android, jellyfin-androidtv, jellyfin-chromecast, jellyfin-desktop, jellyfin-ios, jellyfin-kodi, jellyfin-roku, jellyfin-tizen, jellyfin-vue, jellyfin-web, jellyfin-webos, Swiftfin), you're at a million LOC. It adds up fast.

> > > > > **lofaszvanitt** (2026-12-05, https://news.ycombinator.com/item?id=50777343):
> > > > > naaah, that's too much, you are literally counting ALL the lines.

> > > > > > **kstenerud** (2026-12-06, https://news.ycombinator.com/item?id=50780556):
> > > > > > Suit yourself.

**reconnecting** (2026-12-04, https://news.ycombinator.com/item?id=50757930):
> I expected building with agents to feel like having a team.

This is the most underestimated issue. Many say the product is the team, and over the decades I've witnessed how a team shapes a product through its ethos, relationships and experience, not the code writing abilities.

A solo-founder company + LLM will soon hit the limits of its founder's own opinions, and other perspectives are something LLMs cannot bring to the table, as they mostly lie to match how you phrase your question.

So you might deliver 300k LOC, and perhaps ⅔ of this code is actually unnecessary, but prove me wrong by keeping this product alive for 10, or even 5 years.

**relistan** (2026-12-04, https://news.ycombinator.com/item?id=50758129):
Most of the brain drain of working with these things goes away if you have a carefully controlled pipeline where agents and reviewers and adjudicators make the many tough calls and you focus on the high level goals and specific product requirements only. Treat it like you’re hiring contractors to do a job. We’ve got a project that produced a complex piece of software that is a well factored, well documented, well tested 700k lines of code in a few weeks. It’s is not a clone of someone else’s product. It worked out of the box. There is some small UX clean up and some small integration fixes to do. Building that with individual agent sessions would have killed us.

**kachurovskiy** (2026-12-04, https://news.ycombinator.com/item?id=50758185):
Everyone is building with AI. Hard thing is making money with AI. So I'm keeping my big tech job for now

> **amelius** (2026-12-04, https://news.ycombinator.com/item?id=50758240):
> And on top of that scientific software was never a big money maker.

**kyykky** (2026-12-04, https://news.ycombinator.com/item?id=50758197):
Hello. I have been writing FEM code almost daily since about 2011. Later I became a FEM researcher in academia, because I found out that companies near me were mostly happy with the existing tools (ANSYS etc.), but every now and then they would need something custom. Usually the reason was that some feature is missing, for example, the general time-dependent 3d solver was too slow for parameter optimization and they might need special optimizations that could not be implemented in the general tool. For the past years, I have been basically advising engineering thesis work where the custom solvers are often part of the solution.

Obviously I have been lately very impressed by the quality of the frontier LLM output in this regard. I am actually planning to incorporate LLM-generated solvers in my teaching, since previously we did them manually. However, I have also observed one important thing: in numerical solver, there are so many details and parameters to fill and like with all LLM work, unless you specify them, the LLM is happy to fill in the details for you, many times without mentioning them at all.

So, we come back to your product. It is sort of solving the same issue I describe here. Forcing certain structure to the LLM output, to make the hidden assumptions visible, and to make the output more easily observable. I have personally thought of something similar but since I’m more inclined to reading code, it would be a library whose sole purpose is to force certain human-readable structure to the code.

However, what really bothers me, is that to what extent a ”normal” person, not interested in the solvers, is willing to check all these details even if they were put straight in front of them in a nice visualization? They will simply glare over the important points affecting the outcome of the conclusion.

So I think it is equally important for such tool, in addition to being ease-of-use, to educate the user on the sensitivity of the result on different parameters. Also on things like modelling error. And things like building codes, legislation or other standards affecting your field and why they exist. So is this tool targeted for people who are not familiar with all these things? And can those who are, simply prompt LLM correctly? Any thoughts on this?

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50768489):
> That is a really well thought through question. 
> Target User: My target user is really my previous self: a generalist product designer with broad understanding who dives into details only as needed but doesn't hyper focus. What I'm trying to help with providing the details as well as ease of use features like explanations on hover over is to make diving into the details as easy as possible. 
> I've had the same problems with hand rolled AI solvers: they essentially become an impressive black box and it can be much more difficult to pull out what assumptions went into them than creating the solve in the first place. I've also found that as the complexity increases they can hide unrealistic assumptions directly in code and then upon interview the LLM sometimes defends it until you finally manually find it and then the LLM immediately says "You're right, I'm sorry for saying I had confirmed this wasn't true..." 
> In terms of parameter sensitivity in the 1-pager the key variables driving performance are highlighted in prose under "Key Findings" and because the solve is fully analytical it's easy to explore the solution space...
> I'd love your feedback on what DrawSolve would need to be an ideal teaching assistant for your needs; feel free to DM me on LinkedIn or through my site.

**penumbra_3** (2026-12-04, https://news.ycombinator.com/item?id=50758508):
> I started writing code in June and five months of 100+ hour weeks later

People, chill out, its ok.

**mdemare** (2026-12-04, https://news.ycombinator.com/item?id=50758546):
Very interesting article, but I quit reading after encountering "The agents did not make the hard part easier. They made it the only part." In 2026, AI tells don't get more blatant than that.

James, if you just told Claude, hey, clean this essay up a bit, then please disclose it up front. You're here in the comments, so probably that's all it was.

But generally, when I read an article written from a human perspective that was clearly written by AI then I get mistrustful about how much human involvement was involved at all.

Basically, I feel a bit like I've been rick-rolled.

**fourthark** (2026-12-04, https://news.ycombinator.com/item?id=50758657):
> The AI simply cannot go rogue in DrawSolve because there are no unrestricted and unmonitored loops.

Hmm, an AI app that takes user input... there are probably other ways for the AI  to go rogue...

**lvl256** (2026-12-04, https://news.ycombinator.com/item?id=50758664):
Did OP just coast at work for 23 years?

**sedictious** (2026-12-04, https://news.ycombinator.com/item?id=50758901):
I don't doubt that you might have deep expertise that allows you to direct AI to write the software much better than the average user, but don't you think that the value of your software itself is diminished by the existence of AI?

If you are a company you're probably paying for access to your simulation software. You can now hook your agent with whatever ANSYS tools and get similar results with fewer engineers (and fewer licenses). You are also probably coming up with workflows specific to your company you have full control over. If it's really pivotal part of your workflow, your engineers can also create a tool themselves also tailored to their needs.

If you are a hobbyist or a small company then you can easily get something that may be lower quality but good enough for your case (even the old-fashioned way because having fun learning is still a thing!).

So what remains? If the people that don't benefit from the full range of capabilities can easily get something good enough for them and your target audience probably has the know-how and resources to replicate this?

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768613):
> It's true there is competition but DrawSolve is intended to sit before detailed design and FEA and help the designer weigh tradeoffs when they're not sure how they want to build the thing at all... Additionally, because DrawSolve is analytical modeling it can run transient solves in milliseconds to seconds vs. Ansys that may take minutes to hours. DrawSolve isn't intended to replace Ansys or the other cool AI enabled design tools people are making but work with the designer at the phase 0 stage before they use any of the other tools. I'm similarly optimistic that automated Ansys loops will allow further design optimization; the concept is for DrawSolve to help align the big picture and then Ansys and other more detailed tools to optimize the design within that big picture arrangement...

> > **alanmoraes** (2026-12-05, https://news.ycombinator.com/item?id=50777117):
> > What are your thoughts on the value of software in general as a product with the popularization of AI to non-programmers?

**alienbaby** (2026-12-04, https://news.ycombinator.com/item?id=50759445):
I think some of the issues described with the experience ofusing, and the quality of output are more related to the OP's initial lack of experience with building software and then using AI to build.  Bloated numbers of tests, uneccesarry complexity etc.. are all elements that as a software developer I was aware of immediately and can manage effectively with good general guidelines and automated review.

For sure, the overall thrust of OP's experience is valid;  my days where AI work is heavily used have become more about answering a queue of technical questions that require deeper though and careful consideration as the AI can present corner cases and design gaps immediately and constantly, whereas when building by hand you have time to spot these things coming, mull them over as you work towards them, adjust you approach along the way, or decide you need to revisit the design in more fundamental ways.

**sylware** (2026-12-04, https://news.ycombinator.com/item?id=50759500):
I advise you to split in 2 major parts: binary/memory specs and code using those binary/memory specs. The code could be assembly or some high level computer languages (may require bindings for very high level languages).

Because the planned obsolescence of SDKs will bite you, AI or not, on cycle of 5-10 years. This split will protect you very strongely against that.

**AyanamiKaine** (2026-12-04, https://news.ycombinator.com/item?id=50759567):
Better will beat cheaper? I think history disagrees on that[0]

[0] https://www.dreamsongs.com/RiseOfWorseIsBetter.html

**somewatson** (2026-12-04, https://news.ycombinator.com/item?id=50759610):
What do the numbers really mean? Sessions, LOC, product size?

**jakubmazanec** (2026-12-04, https://news.ycombinator.com/item?id=50759758):
> This was constant in the novel core logic of my program and rare in the derivative pieces: the website, login, payments, hosting, HTML. The AI can handle the repetitive derivative work and allow you to focus on the core logic.

Middle button click doesn't open menu items into a new tab, one of the most basic UX fails.

> **brazukadev** (2026-12-04, https://news.ycombinator.com/item?id=50761091):
> and yet the post got 683 points and 350+ comments. It got many other basic and not so basic UX things right.

> > **jakubmazanec** (2026-12-04, https://news.ycombinator.com/item?id=50765366):
> > It's not about AI/no AI, but about doing a good job. I don't understand how it's possible to use agents to create web where middle button doesn't work.

**RhysU** (2026-12-04, https://news.ycombinator.com/item?id=50759854):
> LLMs formulate symbolic residual equations R(x) = 0

Please either speak more about this or tell me where I can read more about what you are specifically doing here. FEM? FD? FV? I don't understand why you would build that layer including the solvers underneath instead of reusing open source tools.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50768558):
> Great question, my system is intended to work upstream of traditional CAD and FEA and help the designer weigh tradeoffs before they've actually detailed a design at all. For this reason my system primarily operates as a system of analytical equations in the form of R(x) = 0 which the solver can simultaneously solve. I hand rolled my own solver because I wanted it to run fast within the browser with zero dependencies as well as the ability to efficiently apply goal seeking iterations. It's possible there is an open source tool that would have worked even better I'm just not aware of it and hand rolling also let me encode physics tricks into the solver vs. being a pure strict number cruncher.
> The FEM style result you may be seeing on some problems on the site with the color map is only ever shown as a secondary solve done to provide a color display as well as check the work of the primary analytical solver. So far I only use this approach for certain problem classifications where it seemed truly useful...

**zoom6628** (2026-12-04, https://news.ycombinator.com/item?id=50760038):
Brilliant article and I think the award for best quote of 2026 should go to you, sir, for:

"AI adds enormous leverage to your ideas, but without the ideas it is essentially a space heater in a datacenter."

This was gold.

> **MattRix** (2026-12-04, https://news.ycombinator.com/item?id=50760064):
> Not sure it will stay true though. As these LLMs get smarter they are also starting to have better ideas and better taste.

**csbartus** (2026-12-04, https://news.ycombinator.com/item?id=50760421):
> Both the Doomers & Hype Crowd Are Wrong

The CIA gave us this hint back in 2024: "Generative AI is neither quite so wondrous nor quite so bleak"

And I can truly confirm it: https://www.osequi.com/studies/speed-of-thought/speed-of-thought.html

**goatherders** (2026-12-04, https://news.ycombinator.com/item?id=50760491):
Agreed completely and am excited for the future of humanity bc I of it.

**weatherlite** (2026-12-04, https://news.ycombinator.com/item?id=50760581):
I'm having a similar experience at my startup. Immense cognitive load, constant decision making. But we've also found out our neat and complex agentic flow is actually much better when the agents gets more freedom to decide what to do. This begs the question - are most "A.I powered apps" going to perform better the thinner their wrapper around the LLM is - and if so, where is the moat?

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768802):
> You're totally right that the wrapper gets thinner; that's exactly what happened to me when I went down to 15 steps.
> It seems we can never stay in a static maintenance mode or the value proposition would trend to zero so we'll have to keep adding scaffolding that pushes the frontier. 
> The other potential advantage is a system that pushes more of the work out of the LLM into traditional computation can be much faster and token efficient.
> I could be wrong but I just don't see the future as LLM's hand rolling custom software for every user on every request; once we give the LLMs the tools and guardrails to work within a software I think it multiplies the LLM's ability which I suspect will continue.

**electriclove** (2026-12-04, https://news.ycombinator.com/item?id=50760700):
How much are you making with your product?

**derinbay** (2026-12-04, https://news.ycombinator.com/item?id=50760703):
a test suite three quarters the size of the product is a lot, but what does it check? if the same agent writes the code and the tests, the tests mostly pass because they were written to pass. i run a few agents on my side projects, and i ended up giving reviews to a separate agent that didn't write the code, and testing each feature on the real app before calling it done

> **lp92** (2026-12-04, https://news.ycombinator.com/item?id=50761225):
> You have to give the baseline test scenarios and review the test cases. Then have specific instructions to not modify test cases without authorization. Once the TCs are written and reviewed, you create a file which contain the hashes of the TC files. You can detect if the TC files were modified by checking the hash after the test runs.

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50768872):
> Agree that agents can write performative tests that don't mean much. When I run my test suites after making updates typically I do find some regressions, often in the solver kernel or the dataflow. The agents do miss things; the approach I've taken is specifically enforcing tests anytime I find a bug and including tests to confirm intent in initial implementation plan.

**harryf** (2026-12-04, https://news.ycombinator.com/item?id=50760744):
> AI is leverage for the individual

No just leverage for the individual developer. Also for the individual _user_.

We've been shipping "one size fits all" software for years, ignoring for some X% of potential users it's inaccessible / confusing / unintuitive to use, for their _personal_ needs and mental models.

We're now in an age where we can build highly personalized software, designed for a single user. That's a huge potential shift

**voncheese** (2026-12-04, https://news.ycombinator.com/item?id=50761601):
Having also spent months playing around with AI coding (after years in big tech), this article really resonated with my experience too.  This line alone was gold, thanks for sharing the experience and perspectives!

"AI adds enormous leverage to your ideas, but without the ideas it is essentially a space heater in a datacenter."

**danesparza** (2026-12-04, https://news.ycombinator.com/item?id=50761620):
"I expected building with agents to feel like having a team. It felt more like having routine tasks removed from my day and being left with nothing but hard decisions."

Yeah, dude.  That's what it's like to be a manager.

**everdrive** (2026-12-04, https://news.ycombinator.com/item?id=50761625):
Pretty sure everyone knows that big tech jobs are bad except for the pay and benefits. No one really enjoys them, they're just better than a lot of the alternative jobs which are the same or worse, but with worse pay and benefits to boot.

**CosmicShadow** (2026-12-04, https://news.ycombinator.com/item?id=50761652):
I don't know how many times I brute forced testing different scenarios over the last few years grinding my machine 24/7 only to find 2 months later something better has come out that invalidated all my work and that I gained 0 knowledge or advantage from the effort and that the tools I was working on was totally last gen'd.

You are used to grinding to get some knowledge no one else has or published that will make you better, faster, more efficient, but that's not how it works anymore. The new technique is to just try something and if it gets grindy or needs to be complex...just wait 3 months. You can work on other stuff in the meantime.

No point in running yourself ragged or making things too complex or overengineered to try and get it to work if AI can't just do it itself already.

**cootsnuck** (2026-12-04, https://news.ycombinator.com/item?id=50761921):
Really good blog post. I pretty much have the same experience as well.

> With engineers you align on a vision, remove the roadblocks, and then get out of the way so they can surprise you with their best work. With agents you define the vision and then build systems to rigidly hold them to it, because unlike people, their work drifts in a bad way rather than a good way. People are the opposite; typically I've found the key breakthroughs are when individuals push back and take things in unexpected directions I would have missed. AI is a tool you point at a specific, well-defined goal.

That's probably the best articulation of the nature of working with AI that I've seen over the past few years. It's hard to communicate to lay folks and clients why AI isn't a panacea. But I'm going to start giving this explanation a try.

> The hand calculator made knowing how to calculate nearly worthless, but knowing what to calculate more valuable than ever, and AI is the same.

I've given a couple of local talks to small business leaders about AI and have had success with the "calculator" analogy too.

**cootsnuck** (2026-12-04, https://news.ycombinator.com/item?id=50762231):
> But I believe the companies that focus on doing the same for less will ultimately fail, and the winners will be the companies that do things that were infeasible before.

Yes! I've been trying to explain this to clients for awhile. I work/consult in the voice AI space. So there's plenty of businesses who are fixated on trying to use voice agents to merely replace staff.

And I absolutely have encountered some businesses that have seemingly "successfully" done so. (They are few and far between and so far have all fit a similar narrow profile.)

But for many enterprises, this doesn't make sense. Even setting aside the issue of the amount of engineering required to get an AI agent to get close to matching the fidelity of the end user experience that a business's tenured staff can already provide... Treating "customer service" (broad umbrella) AI agents as mere labor replacement means you're placing a pretty hard cap on the short-to-medium term value the solution can deliver.

And given the still difficult to predict ongoing costs of many AI implementations, you're making a needlessly risky bet with capped payoff.

On the other hand, targeting business problems that potentially have "expansive" solutions rather than "subtractive" ones means there's a chance you'll actually increase the capabilities of the organization instead of just swapping out like for almost-like.

Idk, I still need to work on articulating this better myself.

> **juvvel** (2026-12-04, https://news.ycombinator.com/item?id=50762702):
> I think you articulated yourself just fine. I agree that orgs should be focusing on doing _more_ than what they could before, instead of doing the same thing as before but with in a more technically elaborate way in the hope of cutting costs (which might not even be possible).

> **ericmcer** (2026-12-04, https://news.ycombinator.com/item?id=50764322):
> Selling an expansive business solution sounds really hard.
> 
> It is really easy to sell "this can handle 90% of your current call load, it costs $x, you will save $y, your ROI is 1000%"

> > **pluto_modadic** (2026-12-04, https://news.ycombinator.com/item?id=50764856):
> > the hard part is the moat is now trust (and established players with good reputations have a leg up compared to a fresh company)

> > **cootsnuck** (2026-12-13, https://news.ycombinator.com/item?id=50873084):
> > You're not wrong, it is hard. I still struggle with getting clients to understand it. I think it's just hard to convince risk-averse businesses in taking a calculated gamble on doing something they haven't experienced before. Unfortunately, attempting to replace labor _seems_ less risky to businesses (even though I strongly believe it's often the riskier move).

> **alecbell** (2026-12-04, https://news.ycombinator.com/item?id=50764930):
> IMO the largest ROI use-cases of voice AI are lead gen and sales development
> 
> Cutting customer service call center costs seems to be where people's minds tend to go, but that's obviously a lot less exciting than generating more revenue
> 
> At ThunderPhone, we've been pretty focused on making sure that our agents NAIL data entry phone calls and keep hangup rates to a minimum, bc then you can use the voice agents to prioritize a larger volume of leads and send the most valuable among them to a person

> **risons** (2026-12-05, https://news.ycombinator.com/item?id=50770827):
> Can you give an example of expansive solutions?

> > **cootsnuck** (2026-12-13, https://news.ycombinator.com/item?id=50873116):
> > Yea. A simple example is like a property management company maybe wanting a voice agent to field inbound calls. They might think "let's just replace some of our front desk people with a voice agent for handling calls."
> > 
> > I would instead ask them what do they do when people call after hours. They likely let them go to voicemail or do nothing. We figure out how long available properties stay vacant and how much that costs them. So we instead first try out a voice agent just for after hours calls.
> > 
> > We're starting with a solution that expands the capabilities of the business to be able to do something they weren't able to do before.
> > 
> > Same thing if we have the voice agent tackle "missed calls" somehow.
> > 
> > There's a lot of strategic reasons why these more "limited but expansive" types of pilot implementations are both less risky and more likely to be successful.

**dwayne_dibley** (2026-12-04, https://news.ycombinator.com/item?id=50762344):
As a mech eng who's only recently started asking Claude to make me sims like this, I'm all for this software. It looks very useful - even for a first pass.

> **James_Stryker_D** (2026-12-04, https://news.ycombinator.com/item?id=50768581):
> I think you are exactly the person I built this for! 
> The freeform claude sims are super cool but really hard to apply more than anecdotally; the hope is to make similar type solutions more usable for actual tradeoff analysis.
> Let me know how it works for your application and send me a message with whatever isn't working as you'd hope or whatever you'd like added!

**darepublic** (2026-12-04, https://news.ycombinator.com/item?id=50762744):
I just want to say that the title 'Both the hypers and doomer crowds are wrong' gave me pause -- because unlike for other areas (i.e. crypto) hypers and doomers of AI share the same belief, they just have different feelings about it.

**focom** (2026-12-04, https://news.ycombinator.com/item?id=50762778):
You did 12 years at Apple as a PM. You surely have close to a $10-20m net worth.  
Any endeavor will be successful with this kind of endless runway.

**anupampandey16** (2026-12-04, https://news.ycombinator.com/item?id=50762837):
Congratulations on the jump. Did you face issues with agents writing the same feature again and again? How are you dealing with PRs with to meet the coding velocity of agents.

**george_n** (2026-12-04, https://news.ycombinator.com/item?id=50763047):
> AI removes the easy work and leaves you the hard work

My point for a while now.

The correct mental model for viewing AI is that it's computer with human language and not an entity with sentience who can independently collaborate with you on projects. Beyond some point autonomy simply collapses and untangling the complexity added by an agent becomes the key bottleneck.

Now that is not to say that AI/LLMs are a remarkable productivity tool - they totally are. But sentience mental model is deeply misguided

**adolph** (2026-12-04, https://news.ycombinator.com/item?id=50763410):
> newer frontier models obsoleted most of my 5-month, 89-step stateless pipeline

Do the models obsolete steps in the the pipeline or do the package of services (tool calling etc) with the model obsolete steps?

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50769037):
> Stateless steps can be very efficient but they lose the internal thinking blocks. My original pipeline was mostly stateless steps where the tools were automated processing between steps with deterministic re-routing rather than traditional tool calls. 
> What I found with the latest models is on some steps the loss of the internal thinking blocks is a bigger impact than the downside of letting the agent loop through tool calls a bunch of times so now I have more of a balance of both approaches.

**Ozzydesign** (2026-12-04, https://news.ycombinator.com/item?id=50763995):
Preventing architectural drift across 1,000+ agent sessions is quite the challenge mate .. I've been building some design systems lately and to keep them consistent and stop the drifting while AI is using them i've been setting a strict set of rules within the mcp .. Curious about your experience in the matter , do you use rules files, tests or something else to stop drift?

**pacificmaelstrm** (2026-12-04, https://news.ycombinator.com/item?id=50764449):
Great counterpoint to the "AI makes you dumber" line of thinking.

I feel the fact that OP is a mechanical engineer is very relevant.

SWE I think tends to see code as the end itself, rather than the means to an end.

**oxag3n** (2026-12-04, https://news.ycombinator.com/item?id=50764525):
Very balanced and accurate description of what it looks like at a "company of one" level.

I'd love to see financial break down as well. Domain experts had to hire a team of founding engineers in the past, which wasn't cheap, but could be paid partially with options. With AI you have to pay with real money (unless it's heavily subsidized).

> **James_Stryker_D** (2026-12-05, https://news.ycombinator.com/item?id=50769092):
> Obviously I can't give a financial breakdown but the vast majority of the 'expense' has been the optionality of my own time. 
> As a solo developer I can't give away API compute for free though which is why I have to charge even early customers; the costs though compared to an engineering team are incredibly small at $99/month subscription allowing an engineer to essentially do a study every workday if they wanted to (~20/month depending on complexity)...

**pjderouen** (2026-12-04, https://news.ycombinator.com/item?id=50766259):
I'm finally approaching 40 and have been thinking about retirement since I started. I've accepted that there is something particular about technology, and the structure, that I don't think I'll ever quit.

I think I will quit the incompetence, the vibe management, the constant fires and inability to plan, everything. But for technology? It's just fun and even more fun when you can direct the ship.

**mancerayder** (2026-12-05, https://news.ycombinator.com/item?id=50769104):
There's a problem that someone needs to write about: if you take the token costs of what it takes to write a bigger application, especially when it's your first, and you use something like Opus 5.5  or worse, Astra 6.2, it might cost a $100 or two as it does all the test writing, multiple agent orchestration, etc. to get it functional.  Guys, we used to pay a few hundred for software in the 1990s, and we owned it forever.  If you adjust for inflation, you're paying basically for bespoke software.  That's really cool, and  still better than leasing software as we do a la Adobe or Microsoft.  But, it's hardly cost efficient. A big company cranking these out and selling the software to you would still be selling you something cheaper.

So to me, you either make software that someone can easily make themselves, or you make hobbyist software like a custom expensive wooden table you are proud of and want to keep around.  My point is that it's nichey outside of the corporate environment.

**jaluck** (2026-12-05, https://news.ycombinator.com/item?id=50771752):
I get this. I'm a manager now, and I'm more tired and stressed than ever - but when I have a few days off I recharge and am buzzing to go again. It's a gift and a curse this agentic development.

**Anamon** (2026-12-06, https://news.ycombinator.com/item?id=50784555):
I enjoyed the article and agree with a lot of the experiences and points! Not this one, though:

> For the first time in history an individual can build something that competes with a billion-dollar incumbent.

I don't think this is new at all. This is the computing industry as I used to know it, how it used to be from the 70s to maybe the late 90s, maybe the early 00s. Something changed, I'm not going to theorise in a HN comment about the major factors. But the time of the hacker ethos, the computing for the people movement, the startup boom, was all about that: one or two people with the right idea could absolutely pummel a giant like IBM or Microsoft. Before GTA VI's crew of 12,000 people, a few friends could make a game that reached #1 on the sales charts.

I'm not exactly an AI optimist, but if the new tools could bring some of that potential for breaking the oligopolies back, I'd be all for it. But that would be a callback to the computing industry of old, not a new thing.

Of course, a major issue being that these new tools are majorly owned by those oligopolies.

**James_Stryker_D** (2026-12-10, https://news.ycombinator.com/item?id=50842215):
I just posted the follow up article about collapsing my pipeline 89->15 steps: https://drawsolve.com/blog/deleting-my-ai-pipeline
