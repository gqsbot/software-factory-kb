---
title: "Three bugs in Anthropic's verified Rattle parser"
source: https://news.ycombinator.com/item?id=50958822
author: modulovalue
date: 2026-12-18
fetched: 2026-12-19
type: forum-thread
status: compiled
compiled_to:
  - wiki/verification-and-review.md
compiled_date: 2026-12-19
source_method: hn_algolia_api
points: 541
linked_url: https://modulovalue.com/blog/bugs-in-a-verified-parser/
comments_fetched: 141
---

# Three bugs in Anthropic's verified Rattle parser

Hacker News story posted by modulovalue on 2026-12-18 (541 points). Linked URL: https://modulovalue.com/blog/bugs-in-a-verified-parser/

## Comments

141 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**vatsachak** (2026-12-18, https://news.ycombinator.com/item?id=50959302):
Separate keywords from identifier names people!

Great article!

> **yyny** (2026-12-19, https://news.ycombinator.com/item?id=50963928):
> Not a great solution when you have hundreds of keywords. Some of those words you might want to use for variable names. It always annoys me when I have to use `kind` instead of `type` because the latter is a keyword. Now imagine `kind` was a keyword too.

**tgma** (2026-12-19, https://news.ycombinator.com/item?id=50959386):
The trend to generate a specification based _from_ the code or prompt itself and then verify against it is not _verification_. Don't get me wrong it can still be useful. It is a form of _validation_, and effectively helps with catching bugs by redundancy, and also can reduce drift over time.

But if your specs are just as stochastically generated as your actual code is nothing guarantees the intent is formalized correctly.

> **jpgvm** (2026-12-19, https://news.ycombinator.com/item?id=50959525):
> It's definitely lower value but it does provide a much smaller review surface.
> 
> Of course ideally you create your formal spec with care before writing code or from some other spec, i.e recently I did a formally verified PCIe controller by first translating the PCI SIG spec and producing traces useful for full verification.
> 
> I am working on something very similar to Rattle but for formally verified RTL/hardware so I am a bit biased in thinking there is legs to this approach.

> > **tgma** (2026-12-19, https://news.ycombinator.com/item?id=50959565):
> > Sure if you are assuming in these contexts the spec is written to get reviewed [and that it is more readable or concise than the code itself, which isn't necessarily true.]  I do not assume that will happen long term from these kinds of effort. I absolutely take the under.
> > 
> > In fact, if that were the goal, I'd argue the best path forward is to design higher level descriptions that systemically and deterministically generate correct-by-construction code, not writing in lower level primitives and then pad them with specs.

> > **gleenn** (2026-12-19, https://news.ycombinator.com/item?id=50959627):
> > "Having value" is a low bar. I don't want a Lean program validating grandiose mathematical proofs to have value, I want it to prove the math is correct.

> > **foohis** (2026-12-19, https://news.ycombinator.com/item?id=50961400):
> > Yah I pretty much did the same, a Rust-like correct-by-construction HDL with built in formal methods. Already have the simulators/synthesis/validators/etc.
> > 
> > Started this last year in the Sonnet 3.7 era when the LLMs just kept on writing buggy RTL, so a new HDL with built-in validation was necessary. It was obvious that the languages we've all been writing in were half-assed.

> > > **jpgvm** (2026-12-19, https://news.ycombinator.com/item?id=50962117):
> > > Yeah it's very clear to anyone building large designs (and hasn't been living in a cave) that SystemVerilog and VHDL have outlived their usefulness for actually authoring hardware at this point.
> > > 
> > > Similarly once you have a higher level / more expressive language you end up with higher level IR that is substantially faster to simulate... which is also good for agents and easier to tie to a functional model... etc.
> > > To be clear I don't mean "higher level synthesis" which is detached from hardware, but zero-cost abstraction style languages that are still fully explicit but have expressive generics/traits/behavioural constraints/contracts etc that are amenable or directly formally verified by construction.
> > > 
> > > Probably preaching to the choir if you have already gone down this route but I think HW is probably the most immediately disruptable field right now because it's about to not only get hit with the AI hammer but also about 30 years of programming language research.

> > > > **foohis** (2026-12-19, https://news.ycombinator.com/item?id=50963189):
> > > > Indeed. Funny you mention the higher level, because I ended up using concepts from Meta's Helion to allow deterministic algorithms as well as GNN optimizations on hardware intermediate representation. That basically means today's announcement from OpenAI & Ectched designing inference engines directly translates fast hardware design and optimization.
> > > > 
> > > > Like, building large asics is easy now.

> **xyzzy_plugh** (2026-12-19, https://news.ycombinator.com/item?id=50959550):
> Ding ding ding!
> 
> This is why the vast majority of trendy "proofs" being stapled to software projects is just theater.
> 
> All you've proven is that you could write a proof in parallel. Does the program actually match? Does either actually implement correct business logic?
> 
> Sure, something was proven, perhaps, but it's hard to say what exactly.

> > **vikramkr** (2026-12-19, https://news.ycombinator.com/item?id=50959763):
> > This is also true of unit tests. And all tests. And all verification and validation practices. And all of QA. In other words yeah welcome to the real world it's a powerful new tool and the rest we have plenty of experience with

> > **latentsea** (2026-12-19, https://news.ycombinator.com/item?id=50960404):
> > This why conformance checking tools exist. As the saying goes "all models are wrong, some models are useful".

> **RomanKornev** (2026-12-19, https://news.ycombinator.com/item?id=50959563):
> The value of being correct got reduced massively. It's much more important to be correct and fast. Just how a math proof a year too late would be obsolete.
> 
> Having these massive swarms replace the human-in-the-loop is a quality of its own.

> **fwlr** (2026-12-19, https://news.ycombinator.com/item?id=50959716):
> Exactly. You have your idea A made of thoughts, you write a text description t(A) of it, the AI interprets t(A).
> 
> Best case, it has a representation B made of vectors, and it writes a text description t(B), a code implementation c(B), and a valid proof p(B). B is now all verified, but you still have no guarantee that B is A.
> 
> (Worst case you get t(B), c(D), and p(Z), ie the AI describes one thing, implements a second thing, and proves a third thing, with no guarantee of those three things being the same.)

> > **0xdecade** (2026-12-19, https://news.ycombinator.com/item?id=50959827):
> > Put another way, the map (t(A)) is not the territory (A). Information is not its referent, the word fire has no heat.

> > > **fwlr** (2026-12-19, https://news.ycombinator.com/item?id=50961177):
> > > I had not heard “the word fire has no heat” before, did you come up with that? It’s brilliant, thank you.

> > > > **Pokepokalypse** (2026-12-19, https://news.ycombinator.com/item?id=50962562):
> > > > Or "Ceci n'est pas une pipe", from Magritte's Treachery of Images.

> > > > > **fwlr** (2026-12-19, https://news.ycombinator.com/item?id=50964095):
> > > > > I do like Magritte’s commentary on it:
> > > > > 
> > > > > 
> > > > > ```
> > > > >   “The famous pipe. How people reproached me for it! And yet, could you stuff my pipe? No, it’s just a representation, is it not? So if I had written on my picture ‘This is a pipe,’ I’d have been lying!”
> > > > > ```

> > > > **0xdecade** (2026-12-19, https://news.ycombinator.com/item?id=50966504):
> > > > Glad you like it, I did not. It showed up when I was searching for examples of information =/= referent, others being “the menu is not the meal” or “the chemical formula H2O will not quench your thirst” :)

> > **latentsea** (2026-12-19, https://news.ycombinator.com/item?id=50960397):
> > If that's the problem, that's what you work to engineer a solution around.

> **pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50959993):
> I agree with you, but who is proposing generating specifications from code/who is this in response to? I don’t think this was a proposition of Rattle.

> **rkangel** (2026-12-19, https://news.ycombinator.com/item?id=50963069):
> I agree but you've got the terms the wrong way around, as I understand them.
> 
> Verification means "does the thing do what I specified it to do". Validation means "did I specify the right thing, that is useful to my users/customers".
> 
> LLMs in general and formal methods in particular can do a great job at verification. Validation is still a human job, as exhibited by this post.

**jakubadamw** (2026-12-19, https://news.ycombinator.com/item?id=50959401):
As soon as I heard about Rattle, I asked Claude to help me compare it against projects like CakeML. When I asked it whether Rattle is verified end-to-end, Claude told me:

> Almost, but not fully. Even setting aside the CPU and the kernel, Rattle has two notable trusted gaps: one at the top (source code to MIR) and one in the toolchain itself. Everything in between is covered by theorems. This is based on the project's own threat model; I haven't run anything.

So this shouldn’t really be a surprise. But it probably hasn’t been communicated properly by the authors.

**olaird25** (2026-12-19, https://news.ycombinator.com/item?id=50959538):
The recent Lean proofs have everyone excited about formal verification, but formal verification is much messier for software than for math.

Specifying correctness for a mathematical theorem is a few lines of Lean and precise (assuming the background is already established).

Specifying correctness for a program is often thousands of lines, lots of edge cases, and somewhat subjective. So in software, unlike mathematics, it is far easier to have bugs in the correctness specification itself (like happened here).

The disturbing reality is that the property of software correctness is a fuzzy property, not a formal property.

(Some examples and discussions of this point: https://vitalik.eth.link/general/2026/05/18/fv.html)

> **tmpz22** (2026-12-19, https://news.ycombinator.com/item?id=50959659):
> I mean its crypto all over again. All of a sudden a bunch of people who are bad at math are really excited about math because this changes everything. It does not.

> > **pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50959978):
> > Really? You’re claiming that math has not been fundamentally changed by LLMs and Lean?

> > > **Lebenita** (2026-12-19, https://news.ycombinator.com/item?id=50960127):
> > > The comparison was made between crypto and formal verification of software, not crypto and the recent advances in math achieved by LLMs, no?

> > > > **pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50960438):
> > > > I thought the “really excited about math” suggested that they were just talking about automated theorem proving in general, but yeah I may have misunderstood

> > **hellohello2** (2026-12-19, https://news.ycombinator.com/item?id=50960098):
> > LLMs sure changed nothing!

> > > **bigstrat2003** (2026-12-19, https://news.ycombinator.com/item?id=50960608):
> > > This, but unironically. They haven't actually made anything better yet.

> > > > **serf** (2026-12-19, https://news.ycombinator.com/item?id=50960867):
> > > > it's unreal to me that this opinion exists after so many folks including myself have found use for these things, demonstrated their use, demonstrated _how_ to use these things, and done so in a completely open and transparent fashion..
> > > > 
> > > > .. but then I remember the compiler/linker squabbles on comp.compilers and comp.programming in the 90s that were advocating for hand unrolling loops and bit-shifting instead of multiplying because the grey-beards of the 70s were _absolutely sure_ that modern compilers couldn't do these things as well as they could.
> > > > 
> > > > (... but the compilers could, and they did -- that didn't matter, the grey-beards were _right no matter what_ )

> > > > > **geaibleu** (2026-12-19, https://news.ycombinator.com/item?id=50962465):
> > > > > 90s compilers were not very sophisticated, hand unrolling and bit magic was absolutely necessary if you wanted to get everything out of CPU.  Famous example is fast inverse square root.  It stil holds for current state of the art compilers except now same can be achieved via unroll pragmas and templates.

> **RGS1811** (2026-12-19, https://news.ycombinator.com/item?id=50959726):
> This is my personal hobby horse, but folks in tech love logically pure, atomic systems (a la Wittgenstein's _Tractatus_), but fail to grasp that human language, knowledge, and behavior -- the things ultimately served and modeled by technical systems -- are inherently ambiguous and incredibly resistant to formalization (a la Wittgenstein's _Investigations_).
> 
> Formalization is wonderful, but it's not magic.

> > **skydhash** (2026-12-19, https://news.ycombinator.com/item?id=50959829):
> > It’s quite easy to verify the core logic of a program. But interface it with the real world and everything becomes a mess. Especially when what seems to be the correct action does not cleanly translate across systems (remind me of the push button issue in electronics).
> > 
> > This is one reason most architecture books will told you to extract the core logic and push dependencies to the edge. It’s easier to monitor the latter that way and have a trace of bad inputs and not suitable output. Because that’s mostly what you’ll be doing after you become confident of the core logic.

> > **fc417fc802** (2026-12-19, https://news.ycombinator.com/item?id=50961365):
> > Sure, but (for example) my network stack doesn't need to be ambiguous or fuzzy in any way. In fact I'd argue any instance of that is almost certain to pose a serious security issue.

> > > **StilesCrisis** (2026-12-19, https://news.ycombinator.com/item?id=50962272):
> > > Sadly, network stacks are far from idempotent pure functions! UDP arrives in whatever order it feels like, or never. The NIC can autonomously split up large TCP packets on your behalf, or not.

> > > > **fc417fc802** (2026-12-19, https://news.ycombinator.com/item?id=50962324):
> > > > That's fine, we should still be able (at least in principle) to formally and exhaustively specify how each of those pieces of logic works. We don't even necessarily need to guarantee that a given communication stream will be reconstructed correctly, merely that there are no memory, concurrency, or other logic errors that could result in RCE, DoS, or similar.

> > **wahern** (2026-12-19, https://news.ycombinator.com/item?id=50961515):
> > I still like Perl, too.

> **onlyrealcuzzo** (2026-12-19, https://news.ycombinator.com/item?id=50959727):
> > Specifying correctness for a program is often thousands of lines, lots of edge cases, and somewhat subjective.
> 
> It doesn't have to be if the language is designed for this _NOT_ to be the case.  It's obviously never going to be as easy as untyped Python...
> 
> That is how Rattle _SHOULD_ be designed.  I don't know how it _actually_ is.

> > **majormajor** (2026-12-19, https://news.ycombinator.com/item?id=50959832):
> > >It doesn't have to be if the language is designed for this NOT to be the case.
> > 
> > Unless you're writing a new language for every problem or business I don't think you can avoid it.
> > 
> > Trying to formalize a business process often reveals that the process was actually fairly underspecified, with people filling in with their judgement on the fly before.
> > 
> > When writing code this often results in weird edge cases doing things you don't expect. When trying to write a specification for the process you can front-load your _noticing and considering_ of all those weird cases but you don't get to avoid actually nailing them all down.

> > > **onlyrealcuzzo** (2026-12-19, https://news.ycombinator.com/item?id=50960006):
> > > > Trying to formalize a business process often reveals that the process was actually fairly underspecified
> > > 
> > > I don't think this is for your standard awful ECOM Crud app...
> > > 
> > > This is likely for building databases, operating systems, caches, things of that nature.

> > **stouset** (2026-12-19, https://news.ycombinator.com/item?id=50959998):
> > It _must_ be the case because any nontrivial software project has thousands of requirements, some unstated, some conflicting, some implied, some intentional, some unintentional, etc.

> **vikramkr** (2026-12-19, https://news.ycombinator.com/item?id=50959741):
> I feel there's a huge disconnect between mathematicians and engineers here because mathematicians and theoreticians keep pointing that out as if it's some sort of big deal breaker. Engineers work in the rel world none of our tools are perfect it's fine. Human written codebases could get 100% test coverage but still have bugs because unit tests are just asserting buggy behavior is correct - it's the same thing. Yeah it's a fuzzy property - we use tools literally called fuzzers it's fine it's not a big deal.
> 
> It's just a more powerful tool and extends our ability to verify and validate systems even more. For security critical stuff you spend a shit ton of time and human effort and tokens on locking in a few critical specifications, maybe these are a few core open source projects where everyone just puts crazy effort into making sure the verification is doing what we want or it's a new NIST standard/spec that we battle test that we tell agents to formally verify against. And then like what's happening in this thread it'll be immediately and continuously battle tested by critical humans and swarms of agents and you keep fixing what you can until it's good enough (bar for good enough keeps going up)
> 
> What if there are subtle edge cases and issues that a more capable generation of llm could catch that a less capable one couldn't? Then wouldn't there be a risk that a future llm would compromise systems verified by specs developed by current LLMs? Well yeah that's what's happening anyway. The way to mitigate that is to make sure you are the one who gets the more powerful llm first so you can fix it first. Oh look it's the incentive structure for an arms race. Specifically for the arms race we're currently already in.
> 
> What if the spec is so subtlu wrong it's in a way that no human or llm ever finds out? Then that means it wasn't hacked mission accomplished we're good.
> 
> Basically this is not new stuff if it's weird for theoreticians but for engineers it's like oh cool new tool we get to brute force a bunch of math and it's probably better than unit tests hooray. It's fine we'll figure it out. The test conditions here are also pretty realistic we'd be verifying it by setting a ton of agents on it which is what the adversarial actor would be doing too that's really nice that we get to stress test iy under realistic conditions

> > **gr_norm** (2026-12-19, https://news.ycombinator.com/item?id=50959876):
> > You're right that the looser applications of proof assistants are still useful, but many of them should probably be called something other than '(formal) verification'. It should always be clear _exactly what you've verified_ when you invoke that concept.

> > > **latentsea** (2026-12-19, https://news.ycombinator.com/item?id=50959975):
> > > Formal Vibefication.

> > **ShinyLeftPad** (2026-12-19, https://news.ycombinator.com/item?id=50960332):
> > > What if the spec is so subtlu wrong it's in a way that no human or llm ever finds out?
> > 
> > that never happens with math lean proofs?

> **crystal_revenge** (2026-12-19, https://news.ycombinator.com/item?id=50959775):
> > is much messier for software than for math
> 
> It also doesn't solve the problem I've seen most frequently on teams building software heavily using AI. The problem has not been bugs around correctness, it's the people driving the software development process have no idea what they actually want to build.
> 
> Questions around what _precisely_ is being built and why has, from what I've seen at multiple places and heard from others, largely been met with whip cracks to get shipping faster.
> 
> The most common source of errors I've seen is typically when an engineer, rushing to build a product they don't understand (because nobody does), asks the agent to do two things that are subtly contradictory. It does it's best to solve an impossible task, but can't so there are errors.
> 
> Verification requires more effort on the part of making software that people are currently failing at.

> > **DriverDaily** (2026-12-19, https://news.ycombinator.com/item?id=50959851):
> > > the people driving the software development process have no idea what they actually want to build
> > 
> > Same as it ever was

> > > **grebc** (2026-12-19, https://news.ycombinator.com/item?id=50959927):
> > > I mean, usually the paying customer tells you very vaguely what they want and you spend time getting something in front of them only for them to tell you it is completely wrong.
> > > 
> > > Now it seems the paying customer is MIA but devs are cranking… something.

> > > > **jeffbee** (2026-12-19, https://news.ycombinator.com/item?id=50960293):
> > > > You can find out what the customer wants, but never by listening to what they think they want.

> > > > > **ChrisMarshallNY** (2026-12-19, https://news.ycombinator.com/item?id=50961179):
> > > > > What was that famous Ford quote?
> > > > > 
> > > > > _> "If I had asked people what they wanted, they would have said faster horses."_
> > > > > 
> > > > > I've learned not to ask what do people _want_, but rather, what do people want _to do_.

> > > > > > **grebc** (2026-12-19, https://news.ycombinator.com/item?id=50962639):
> > > > > > To be fair to Ford the car was a step change in personal transportation.
> > > > > > 
> > > > > > The average bit of software is not that, especially in regards to prompters.

> > > > > > **ChrisMarshallNY** (2026-12-19, https://news.ycombinator.com/item?id=50963926):
> > > > > > In my experience, same thing applies; maybe more so, because they already have the thing in front of them to constrain their imagination.
> > > > > > 
> > > > > > I've found watching people use the thing, hit some friction, and then ask them about it, works.
> > > > > > 
> > > > > > _"See? I just want a button, here, that tells the app to send a message to this person."
> > > > > > 
> > > > > > "What do you want to do here?"
> > > > > > 
> > > > > > "I need to let the other person have access to the calendar, so they see that I need them to start working on this account."
> > > > > > 
> > > > > > "Do you want them to stop working on what they are doing now, and start on it? Or do you want them to stop working on what they are doing now, so they can review the calendar?"
> > > > > > 
> > > > > > "No, I just want to add it to their queue."
> > > > > > 
> > > > > > "How about editing a persistent job list, with a notification badge, so they see that there's new tasks, and maybe highlight the uncompleted tasks?"
> > > > > > 
> > > > > > "You know, that might be better."_
> > > > > > 
> > > > > > And so on...

> > **ativzzz** (2026-12-19, https://news.ycombinator.com/item?id=50960067):
> > > Questions around what precisely is being built and why has, from what I've seen at multiple places and heard from others
> > 
> > > The most common source of errors I've seen is typically when an engineer, rushing to build a product they don't understand
> > 
> > This is just a fundamental of our job no? Software is very hard to define - that's why code is so good - it defines very precisely what should happen. Everything else, feature definitions/specifications, customer requests, etc are an approximation. The value of an engineer who's worked for several years at an organization is they develop a sense of what questions need answering by someone else early on in the process and what they can just answer themselves.

> > > **overfeed** (2026-12-19, https://news.ycombinator.com/item?id=50961961):
> > > > This is just a fundamental of our job no?
> > > 
> > > It is, but a lot of AI-pilled senior engineering leadership and the fine folk at Anthropic think that you can sprinkle magic AI-dust and have more provably correct software built by fewer engineers.

> > > > **eek04_** (2026-12-19, https://news.ycombinator.com/item?id=50963202):
> > > > You absolutely can, the question is how much more software and by how much fewer engineers.  Is it 1% more software with 1% fewer engineers, or 500% more software with 90% fewer engineers?
> > > > 
> > > > Google published some numbers a while back - they said engineering teams got 40% more productive, which I found impressive, because I don't think pre-AI Google engineers spent 40% of their time writing code.

> > > **crystal_revenge** (2026-12-19, https://news.ycombinator.com/item?id=50962121):
> > > > they develop a sense of what questions need answering
> > > 
> > > I'm guessing you haven't worked at an AI-pilled startup recently?
> > > 
> > > My point is precisely that there is a penalty, currently, for trying to get these questions answered.
> > > 
> > > Shipping speed is _all_ that matters right now, it doesn't matter if what you ship makes sense, and if you do try to make sense of it, and that costs time, you'll be let go. Turn around time, in my experience, from inception to shipping to prod and being ready for customers is two weeks. Someone has an idea for what should be in the product, if that's not live and functioning in the product in two weeks, that's late. If that happens twice, you're fired.
> > > 
> > > In a sane world, AI would mean that we have plenty of time to make sure we understand the requirements, how the product should behave, whose needs the product/feature is meeting, etc. Unfortunately, I have seen no evidence we live in such a world.
> > > 
> > > The spirit of your comment is perfectly rational, but that does not reflect what I've observed in the wild.

> > > > **CuriousSkeptic** (2026-12-19, https://news.ycombinator.com/item?id=50963880):
> > > > This isn’t necessarily new with AI. Putting speculative code into production as quickly as possible has long been a thing. It’s a perfectly viable strategy to navigate the complex quadrant of cynefin.
> > > > 
> > > > https://en.wikipedia.org/wiki/Release_early,_release_often
> > > > 
> > > > https://en.wikipedia.org/wiki/Lean_startup

> > **drdexebtjl** (2026-12-19, https://news.ycombinator.com/item?id=50960399):
> > I think this may be getting worse now.
> > 
> > A few weeks ago a stakeholder very unprofessionally snapped at me in a meeting when I was trying to understand some edge cases from their own feature request. This is someone who’s done these types of meetings many times in the past, so they know how it goes.
> > 
> > People are getting accustomed to using agents that take a very vague prompt and, without asking questions, scour private messages and meeting notes for context and build something subtly wrong.
> > 
> > Then when they interact with an engineer and we need to understand their problem and ask them questions, not only are they increasingly _worse_ at expressing themselves, they are less patient and less tolerant of these interactions.

> > > **ethin** (2026-12-19, https://news.ycombinator.com/item?id=50960625):
> > > This is why when I do use agents to write code I use the superpowers plugin and similar ones like it. I can architecturally plan out what I want to build before I or my AI of choice actually goes forth to write it, and they will point out open questions or vagueness/ambiguity and we'll go through them one by one. It isn't perfect, obviously. But it's way better than "do this vague thing and I don't really know all the problems with it".

> > > > **nugator** (2026-12-19, https://news.ycombinator.com/item?id=50965605):
> > > > Totally agree.
> > > > Even if you don't want AI to write your code, using Superpowers/grill-me skills etc. is very valuable.
> > > > To me it even feels unprofessional not to use it now when it's so easy to get automatic critique on your solutions.

> > > **dml2135** (2026-12-19, https://news.ycombinator.com/item?id=50961067):
> > > I feel like part of this is that AI usage has sped up so many things, and increased the expectations around delivery so much, that when one needs to slow down just a bit to have a human conversation, it feels like it is much slower and carries a much higher relative cost than it did before.
> > > 
> > > There are some things that AI just can't replace but people are not receptive to hearing that right now. Hopefully the fever will break at some point.

> > > **Pokepokalypse** (2026-12-19, https://news.ycombinator.com/item?id=50962483):
> > > Yes; when the solutions guys decided to vibe-code a customer demo, sell a product, and find that it's fundamentally flawed (usually either a fatal security issue, or inability to scale - because they don't pay any attention to our platform's scalability features). Then engineering has to spend the next 9 months unwinding the foolishness, to get to a viable product.

> > > > **damowangcy** (2026-12-19, https://news.ycombinator.com/item?id=50962693):
> > > > And the worse part is that now the engineering team become the bottleneck and the problem from a business perspective.

> > > > **locknitpicker** (2026-12-19, https://news.ycombinator.com/item?id=50964082):
> > > > So they work like a 10x principal engineer.

> > > > > **lokar** (2026-12-19, https://news.ycombinator.com/item?id=50966037):
> > > > > lol.  I guess I spent my time as a 1/10th principle engineer, digging out from messes like that.

> > **01100011** (2026-12-19, https://news.ycombinator.com/item?id=50961377):
> > On the other hand, the biggest source of delayed features and unsatisfied customers on my product is the smartest engineer on the team who refuses to ship features until they’re perfect and wants everything to be composable and perfect.
> > 
> > Practical software is a tug of war between business demands and correct design. And, sure, there is some software that needs to be more perfect, and some can be much less.

> > **raincole** (2026-12-19, https://news.ycombinator.com/item?id=50962368):
> > > it's the people driving the software development process have no idea what they actually want to build
> > 
> > I think LLM is the _only_ tech that ever solved this issue, at least partially. Many people can't describe what they want or don't want in words no matter how many meetings you have with them. But if you show a product in front of their face they know if it's what they want. LLM shortens the path from meetings to a product in their face dramatically.

> > **alex_smart** (2026-12-19, https://news.ycombinator.com/item?id=50964206):
> > > it's the people driving the software development process have no idea what they actually want to build
> > 
> > While that is true for vast majority of software being written, there is a lot of software where this isn't true. Think libraries for data-structures, algorithms, reading and writing file formats and so on.

> > **solatic** (2026-12-19, https://news.ycombinator.com/item?id=50964583):
> > This is why the AI revolution in software engineering inevitably transforms teams that were several engineers plus a product manager, into  1-3 “product engineers” who combine Product and Engineering skillsets. Engineers must start talking to customers - the returns from doing so successfully are much too high to ignore.

> **Verdex** (2026-12-19, https://news.ycombinator.com/item?id=50959788):
> Yeah, so in the computation sense the program problem is about the same as the math problem.  However, programs aren't just computing a result.  They also have to have some amount of IO that interacts with other programs.  And sometimes physical (!) processes.
> 
> Computing the right value might still result in you being sad because you didn't get the keep alive signal sent at the right time.

> **pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50959941):
> I’ve sort of had this idea for the past couple of years as LLM-verification talk has been happening that in many cases, if it’s possible to write a spec that is shorter than the implementation, that’s a failure of the libraries and frameworks that we use.

> > **dboreham** (2026-12-19, https://news.ycombinator.com/item?id=50960884):
> > Kolmogorov enters the chat..

> **skybrian** (2026-12-19, https://news.ycombinator.com/item?id=50960013):
> These is research extending fuzzing that seems quite promising:
> 
> https://www.anthropic.com/research/formal-verification
> 
> If you can write a property test, it will prove it holds or find a counterexample.
> 
> Though it will only help for properties that you think to write a test for, it seems like it will be pretty good if it works.

> **hellohello2** (2026-12-19, https://news.ycombinator.com/item?id=50960111):
> What is your personal experience on that topic if I might ask? (i.e. "have you been trying it" or are you guessing?) Thanks for the article BTW very interesting.

> > **modulovalue** (2026-12-19, https://news.ycombinator.com/item?id=50964506):
> > Thanks!
> > 
> > I'm using deterministic methods for guiding a search through the space of possible programs based on a custom specification of syntactical languages which allows me to find edge cases and inconsistencies across various language implementations.
> > 
> > In this case it's my own spec of Rattle's syntax and their spec written in AnTT.
> > 
> > I've been refining these ideas over many years while trying to formalize the syntax of Dart it just so happens that the methods I'm using are general enough to be applicable to any programming language.

> **closetheloopdev** (2026-12-19, https://news.ycombinator.com/item?id=50960414):
> > The disturbing reality is that the property of software correctness is a fuzzy property, not a formal property.
> 
> While I agree that full-program correctness is hard to specify, some specific aspects of programs can be formally specified and verified.
> 
> For example, let's say my program's input is a 64-bit integer (int64), and that number is run through a complex chain of 64-bit integer computations (+ - * / %) along with conditional statements in my program, you can formally verify that there is no overflow occurred in the intermediate or final results, or show an input and a computational path where the overflow happens. Similarly, if the input is a float instead of integer, you can formally verify that neither NaN nor +/- Inf can happen.
> 
> If your program deals with string operations, you can specify some properties of the desired final string, like the minimum or maximum length. The min length can be used to detect empty strings, while the max length is useful if your database column is a VARCHAR(n) instead of TEXT.

> **nonethewiser** (2026-12-19, https://news.ycombinator.com/item?id=50960844):
> > The disturbing reality is that the property of software correctness is a fuzzy property, not a formal property.
> 
> Also why closed loop software factories don’t work. You can never completely split the planning/product work from the implementation.

> > **dboreham** (2026-12-19, https://news.ycombinator.com/item?id=50960871):
> > Some things are unknowable until the software is used.

> > > **samosa_fan** (2026-12-19, https://news.ycombinator.com/item?id=50960945):
> > > We also have Tarski's Undefinability Theorem.

> **oneshotcult** (2026-12-19, https://news.ycombinator.com/item?id=50961064):
> How does formally verifying software programs that might have subtle race conditions or dead locks and such actually work? There are examples where such bugs never manifest untill one day a seemingly unrelated memory page load happens to be somewhat slower for unknown reasons or something like that. I'm sure there are many other even more subtle edge cases which I'm unaware of. How do they deal with the halting problem? Excuse my ignorance, I'm just curious how such problems can be completely eliminated by a formal verifier.

> > **olaird25** (2026-12-19, https://news.ycombinator.com/item?id=50961708):
> > Concurrency bugs are well-suited to formal verification. For example you could prove that dead locks never occur by proving that some thread always makes forward progress, no matter how they are interleaved.

> > **hansvm** (2026-12-19, https://news.ycombinator.com/item?id=50963205):
> > > halting problem
> > 
> > The usual strategy is to ignore the issue completely. The halting problem says that if you can catch all bad programs then you'll block some good ones. The thing is, those "good" programs technically passing the spec probably weren't what you wanted anyway. When you write code, there's some reason you believe it to be correct. Lean is one tool to check your work. Just transliterate your rationale into Lean, and if your internal proof is any good then you'll get an external validation. The halting problem doesn't come up because you're not trying to verify impossible to prove spaghetti.
> > 
> > Some people might argue that with LLMs writing more code you maybe could actually get away with trying to verify that spaghetti and then have to worry about halting, but then (1) from an engineering perspective you don't care; the program is "invalid" if you can't prove it valid, which includes prover timeouts, and (2) LLMs are subject to similar constraints as people in some sense, and building blocks you can reason about locally and prove something about is very important for producing correct software without spending your left nut on tokens.

> > **eek04_** (2026-12-19, https://news.ycombinator.com/item?id=50963250):
> > The halting problem just says that it is possible to construct a program that cannot be easily proven whether halts or not.  It doesn't say that it is impossible to construct a program that is easy to prove if halts or not.
> > 
> > In practice, most programs we care about will have relatively easy halting conditions.  One trick that is used is to find some estimate of work that has to monotonically decrease for each time a loop runs; this can be done either automatically or by having the person that writes the loop write it out.

> > **hansvm** (2026-12-19, https://news.ycombinator.com/item?id=50963322):
> > > subtle edge cases
> > 
> > A pretty normal thing is to verify some sort of abstract machine and not consider things like memory page load performance at all. If you did have to consider that sort of thing, it'd get messy in a hurry, largely because the code people typically write isn't well suited to reasoning about machine performance, and even if it were you don't have enough insight into issues like instruction warmup times or thermal throttling to fully encode it into Lean.
> > 
> > Other race conditions are moderately better suited to formal verification since you can tie them to program input/output correctness. Practically speaking, you often have to build something more robust than needed and prove properties about that robust thing (as a bad but understandable example of the concept -- using locks when acquire/release would suffice), since squeezing out every last drop of performance leads to code too complicated to reason about and therefore expensive/impossible to verify. SOTA tooling in that space for a long time was exhaustively checking every possible instruction interleaving for a small number of steps.

> > **naasking** (2026-12-19, https://news.ycombinator.com/item?id=50965811):
> > > How do they deal with the halting problem?
> > 
> > Just like type systems: some programs that are actually ok will be rejected as unsafe. Typically they aren't useful or good programs.

> **KingOfCoders** (2026-12-19, https://news.ycombinator.com/item?id=50963249):
> I think, if you don't have a detailed spec, e.g. tcp/ip, compression etc., the biggest problem is to decide what correctness for your software is.

> **pflenker** (2026-12-19, https://news.ycombinator.com/item?id=50964406):
> It also transforms the problem of “does the code do what I think it does?” to “does the proof prove what I think it proves?”

> > **mike_hock** (2026-12-19, https://news.ycombinator.com/item?id=50964559):
> > Which, qualitatively, leaves you exactly where you were before.
> > 
> > Which is why it has always been a niche and the name of the game is designing programming languages that make accidental fuckups harder, rather than trying to write a spec about as complex and with about as many pitfalls as the code itself.

**jdw64** (2026-12-19, https://news.ycombinator.com/item?id=50959575):
I heard it was an AI language, so I thought it would feel completely different from human language, but it’s almost similar—why is that?

> **nicce** (2026-12-19, https://news.ycombinator.com/item?id=50959616):
> Because it was probably created mostly by AI, which is trained on human language. There is no similar human made effort to make something different as programming languages used to have.

> > **skeledrew** (2026-12-19, https://news.ycombinator.com/item?id=50959742):
> > The human made effort to differentiate C#, Dart, Go, Java, JavaScript, PHP, etc from C/C++?

> > > **nicce** (2026-12-19, https://news.ycombinator.com/item?id=50959762):
> > > The goal would be more like human made effort to differentiate C from Assembly. The purpose is similar here. New abstraction for new purpose.

> > > > **skeledrew** (2026-12-19, https://news.ycombinator.com/item?id=50959874):
> > > > C is literally on another level from Assembly. Assembly is essentially raw machine code with mnemonics (hence it only needs to be "assembled", ie. map the instructions to their binary equivalents). C is basically macros which need to be expanded (aka "compiled") into assembly, which is then assembled into the final machine code. Of course nowadays the assembly step is an implicit part of the pipeline, and no need to even be aware of its existence. There want human effort made to differentiate them as much as it would've been very painful to attempt to use Assembly syntax for a higher level language.

> > > > > **catlifeonmars** (2026-12-19, https://news.ycombinator.com/item?id=50960482):
> > > > > All the interesting things happen during optimization.

> **cerved** (2026-12-19, https://news.ycombinator.com/item?id=50959667):
> Because it wasn't trained on assembly

> **dnautics** (2026-12-19, https://news.ycombinator.com/item?id=50959760):
> AI's consume tokens, which are mostly human language constructs, and tokens used in PLs embed, after being applied through layer transformations, the "semantic meanings" of their programming language construct.  Conceptual slippage {/} <-> begin/end is possible, but if you don't want unnecessary friction for the LLM's understanding of the code content, you'd probably best not stray too far from what's expected.

> **Kuyawa** (2026-12-19, https://news.ycombinator.com/item?id=50959817):
> That's exactly why, LLMs want to parse tokens, they don't need extra points of confusion that may cause hallucinations like Rust, they need simplicity, one way to do things and never doubt, less ambiguity and more conciseness

> **vikramkr** (2026-12-19, https://news.ycombinator.com/item?id=50959820):
> It's specifically based on rust, they have an acknowledgements section in their readme: https://github.com/anthropics/rattle
> 
> Claude models are really good at rewriting stuff to rust, probably those human engineers are familiar with and like rust, the design brief was probably just "make it like rust but let's do xyz." Maybe they were thinking about incremental adoption too idk
> 
> Edit actually from the open qs:
> 
> > Incremental adoption: How can we make it easy to incrementally adopt Rattle within an existing Rust crate graph as well as from other language ecosystems, like JavaScript, the JVM, and .NET?
> 
> That tracks. If it's broadly incrementally adoptible that means you don't have to migrate everything all at once, which makes rewrites super parallelizable and amenable to swarming

**chris_money202** (2026-12-19, https://news.ycombinator.com/item?id=50959655):
Ah yes didn't do formal verification to their formal verification programming language, wonder why

> **q4y2u35uk** (2026-12-19, https://news.ycombinator.com/item?id=50960655):
> Because Gödel’s second incompleteness theorem says you can't.

> > **samosa_fan** (2026-12-19, https://news.ycombinator.com/item?id=50960806):
> > Tarski handily dismantles the booleans in the code, as well. Also Lean 4 != ZFC. An embarrassment of riches for the computing philosopher.

> **raincole** (2026-12-19, https://news.ycombinator.com/item?id=50962418):
> They can and they did.
> 
> And people telling you that a formal verification language can't verify its own parser (bonus point if they cite Godel incompleteness) don't know what they are talking about at all.

**hadlock** (2026-12-19, https://news.ycombinator.com/item?id=50959756):
I wish it had been called Athena, since the point is the final product springs fully formed out of your head

> **catlifeonmars** (2026-12-19, https://news.ycombinator.com/item?id=50960453):
> Too bad it also requires some head trauma to activate.

**Havoc** (2026-12-19, https://news.ycombinator.com/item?id=50959801):
The trajectory here seems clear.

Initially everyone did python because that was the LLM training data.

The rust because it was the logical conclusion for agents (if it compiles its probably right).

Then the math lean thing happened but there wasn't really a clean programming equivalent.

Then rattle.

Then people realized you're sorta just moving the question mark up to a higher level - this post - did the specs you're "lean'ing" against truly capture 100% of possible situations.

> **20k** (2026-12-19, https://news.ycombinator.com/item?id=50959903):
> We'll need a formal spec language with a well defined grammar at this rate, which can capture all the precise nuances of what the resulting code can express so there's no ambiguity or gaps in the mapping
> 
> I vote we call it C

> > **KerrAvon** (2026-12-19, https://news.ycombinator.com/item?id=50960022):
> > Personally, I think "RISC-V $alphabet_soup_variant assembly language" sounds better

> > > **winocm** (2026-12-19, https://news.ycombinator.com/item?id=50960268):
> > > RISC-V Zefvr?
> > > 
> > > Experimental but formally verified representation?

> > > > **NooneAtAll5** (2026-12-19, https://news.ycombinator.com/item?id=50965790):
> > > > risc-v used Sail for formal definition almost since very beginning

> **kccqzy** (2026-12-19, https://news.ycombinator.com/item?id=50960415):
> Lean _is_ a programming language. It’s even faster than other comparable functional languages due to FBIP. Rattle is clearly both syntactically and semantically similar to Lean.

> > **cosmic_quanta** (2026-12-19, https://news.ycombinator.com/item?id=50961106):
> > Had to look it up : FBIP = functional but in-place

> **ece** (2026-12-19, https://news.ycombinator.com/item?id=50961393):
> I am for whatever helps with robots that can actually help around the house.

**pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50959895):
From the Rattle README:

> Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted.

So in fact they do acknowledge that the frontend of their compiler (which generally includes the parser) may be incorrect. They even have a “Known bugs in the front end” section in the threat model README: https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md#known-bugs-in-the-front-end

This is explicitly stating that their parser is _not_ verified. I don’t know why they chose to not formalize the syntax, perhaps just because it wasn’t the purpose of their demo, but I don’t think this is quite the gotcha that the title claims.

> **mbrubeck** (2026-12-19, https://news.ycombinator.com/item?id=50960277):
> While they didn't formalize the entire front-end, they _did_ formalize the parser (which is just one part of the front-end), as you can see here:
> 
> https://github.com/anthropics/rattle/tree/main/rattle/compiler/syntax

> > **pastel8739** (2026-12-19, https://news.ycombinator.com/item?id=50960348):
> > Ah, missed that

**skissane** (2026-12-19, https://news.ycombinator.com/item?id=50960147):
Looking at these bugs, they all involve orthogonality violations—constructs which are allowed individually, but cannot be combined, for no good reason.

I wonder if it could be possible to catch these spec bugs, by adding some kind of orthogonality property to the spec?

**mattdeboard** (2026-12-19, https://news.ycombinator.com/item?id=50960355):
"Beware of bugs in the above code. I have only proved it correct, not tried it."

This quote is on repeat in my mind as the buzz grows around verification being the gateway to reading code being unnecessary. And of course, "no reading code" is the gateway to being able to sell AI as a total replacement for human labor in software.

This has all happened before; it will happen again.

**gavinray** (2026-12-19, https://news.ycombinator.com/item?id=50960450):
I spent +3hrs earlier today building the Rattle compiler

Wasn't sure if I believed this, but it checks out when I try locally:


```
  error: expected a pattern
  --> /tmp/rattle_repro/bug1_fail.rt:3:9
    |
  3 |         #[allow(unreachable_patterns)]
    |         ^

  error: expected `{`
  --> /tmp/rattle_repro/bug2_fail.rt:2:14
    |
  2 | trait Shown: spec {}
    |              ^^^^

  error: expected another token
  --> /tmp/rattle_repro/bug3_fail.rt:3:5
    |
  3 |     for "x86-64-v3" {}
    |     ^^^
```

> **modulovalue** (2026-12-19, https://news.ycombinator.com/item?id=50964652):
> Thanks for taking a look, I appreciate it!
> 
> I've added your repro to the addendum section.

> **NooneAtAll5** (2026-12-19, https://news.ycombinator.com/item?id=50965801):
> you mean 3+ hours?
> 
> "+3" means "additional 3", "3+" means "3-or-more"

**Root_Access** (2026-12-19, https://news.ycombinator.com/item?id=50960728):
Rattle has me Rattled.

Verification proves the code matches the spec but not reality. This will always be true for all systems because reality is not a spec. Any system that claims formal correctness will hit this same wall. You want to outpace Rattle? Build from failures and not proofs.

And we might want to tread carefully, or verification is going to be used to justify removing humans who might have caught it on first contact.

Every dependency is a stranger's promise that you stopped checking and every one of those if a locked room you walked away from, forgetting what was inside.

The old ones didn't break locks they just walked through doors nobody remembered was there. Then they sat inside for months because nobody was looking. The point is comfort is why you stop looking but convenience is why you don't start again. You think, great, that door is shut now, I can relax... Company MCstealallmydata will take care of my needs. OFC! Put your code on GitHub and share it will the world! https://knoxcall.com/blog/article/redis-github-breach-package-signing-key

We did every bit of this to ourselves.  The less we do for ourselves and the more trust we freely give away to others the more of a slave we become.

Strip away the intermediaries and go to the ROOT. Go to the source, rid yourselves of every library and dependency until you're sitting at the roots looking up wondering what you want to build clean for the first time in your life.

**wseqyrku** (2026-12-19, https://news.ycombinator.com/item?id=50960757):
No software is more verified than ChatGPT's web interface

**juped** (2026-12-19, https://news.ycombinator.com/item?id=50961065):
My takeaway from this piece of the hype cycle is that people who have never heard of ACL2 are very easily impressed.

**dymk** (2026-12-19, https://news.ycombinator.com/item?id=50961114):
The bugs are all incorrect rejections of  code that should be accepted - this seems like, if there are to be bugs in the parser, the correct side to err on.

It’s still wrong, but it’s not the same sort of critical bug that accepting code which should have been rejected represents.

**bitwize** (2026-12-19, https://news.ycombinator.com/item?id=50961267):
"Beware of bugs in the above code. I have only proven it correct; I have not tested it." —Donald E. Knuth

**Creamsicle47** (2026-12-19, https://news.ycombinator.com/item?id=50961290):
Who cares? I'm sure I can find 3 bugs in the Rust parser right now if I looked hard enough.

**quuxplusone** (2026-12-19, https://news.ycombinator.com/item?id=50961528):
> The words always, canceled, panics_only_if, spec and total_if start contract clauses but are ordinary names elsewhere.

This idea in C++ is called "contextual keywords," and it is widely known to be a terrible idea that we got forced into because backward compatibility. Why on earth would a _new_ language, with no backward compatibility concerns at all, immediately introduce contextual keywords and all the problems they bring?

**sujayakar** (2026-12-19, https://news.ycombinator.com/item?id=50962427):
hey, sujay, one of the rattle creators here (if a bit late)! happy to answer any questions.

and yep, capturing the developer's intent (including what would surprise them) in a formal spec is still a big open design problem.

reading through these three examples, I wonder if there's a good way to articulate higher level theorems about the parser that would help prevent these types of bugs in the spec. would appreciate pointers/papers!

> **kennethanceyer** (2026-12-19, https://news.ycombinator.com/item?id=50962921):
> Have you tried a printer round trip property like parse(print(ast)) = Ok(ast)? Won't catch dropped hints, but it catches a lot of spec gaps.

> > **sujayakar** (2026-12-19, https://news.ycombinator.com/item?id=50967286):
> > yeah, that's a great idea -- will try it out.
> > 
> > I think that'll push us to make the AST more intrinsically typed in AnTT too.

> **robertwer** (2026-12-19, https://news.ycombinator.com/item?id=50962951):
> I sense a broader excitement for proofs but I wonder if that includes a lot of false hopes and misunderstandings?
> 
> You probably talk consciously only about the "developer's intent". Because proofs are not for everyone and even with the help of AI tools will not be for everyone. Or do I misunderstand?
> 
> It makes sense (or soon will) in the context of compilers/systems tools because it is worth it and because the type of logic fits the proof systems better.
> 
> But what about typical enterprise applications?
> Domain experts provide the the intent. Often they have already a hard time to express the exact desired system behavior in natural language. It would have to sound like a law text ...and even can sometime leave room for interpretation.
> 
> The way I understand the current progress in proofs, I cannot see that this would help in this field. Or am I missing something?

> > **yyx** (2026-12-19, https://news.ycombinator.com/item?id=50964125):
> > We can settle on being able to define ranges, catch overflows and out-of-bounds access at compile time.

> > > **robertwer** (2026-12-19, https://news.ycombinator.com/item?id=50964335):
> > > Yes, that is useful. But what I meant is that those are the kind of checks I see on the "computer science side" of things. On the other hand, I cannot see that we get proofs for the things that domain experts want to implement and ask the AI to vibe code.
> > > I think there is a big misunderstanding and wrong expectations.

> > **sujayakar** (2026-12-19, https://news.ycombinator.com/item?id=50967173):
> > I think this likely breaks down into a few buckets:
> > 
> > 1. safety and correctness proofs for heavily reused codebases, like compilers, foundational libraries, and kernels: I think the burden of writing proofs is really worth it here since the cost of bugs is so high.
> > 
> > 2. safety proofs for application code: rust makes it so programmers don't have to do _too_ much work to get memory safety, so it makes sense for a lot of applications to at least prove memory safety. similarly, in rattle you (generally) shouldn't have to prove much if you're just sticking to rust's guarantees and not using unsafe.
> > 
> > 3. correctness proofs for application code: this is where things currently get expensive and require lots of domain specific knowledge to write a good spec that isn't just the code. I think there are a ton of open research problems here for how to make this cheaper and more "pit of success" than having subtle specification bugs (as evidenced by this post :-p)

> **ilikebignumbers** (2026-12-19, https://news.ycombinator.com/item?id=50964151):
> i have absolute shtuki higher level theorems; rfc 3161, all done, definitions are on github. CS is good. ada/spark was there first, not sure about the rest.

**Root_Access** (2026-12-19, https://news.ycombinator.com/item?id=50963617):
I spent 20 minutes writing a post here all for it to get sent to the bottom of the page with an asterisk that never appears.  No AI just me and my thoughts, I don't understand why I am not allowed to speak to the world.

> **Root_Access** (2026-12-19, https://news.ycombinator.com/item?id=50963769):
> I guess I can just reply back and forth to myself and my little hidden asterisk world...

> > **pygy_** (2026-12-19, https://news.ycombinator.com/item?id=50966200):
> > Was it this post ?
> > 
> > https://news.ycombinator.com/item?id=50960728
> > 
> > It is visible now, at least.

**gw0** (2026-12-19, https://news.ycombinator.com/item?id=50965125):
More bugs/limitations: Rattle rejects constants above 65,536 scalars, and the Unicode decomposition string was 278 KB.

**giancarlostoro** (2026-12-19, https://news.ycombinator.com/item?id=50965579):
There are a few bugs in Claude Code both on desktop and mobile, its frustrating. The tool that is supposed to be the best at coding, the company thats worth so much, and the QA process there is pathetic.

That and if the model acts dumb the only way to report issues is to send my entire convo, but some code is proprietary or under NDA, no thanks.

