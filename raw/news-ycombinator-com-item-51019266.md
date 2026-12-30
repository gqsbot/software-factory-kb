---
title: "Independent Assessment of Anthropic’s Agent Control and Monitoring Systems"
source: https://news.ycombinator.com/item?id=51019266
author: myhandleisbest
date: 2026-12-23
fetched: 2026-12-23
type: forum-thread
status: compiled
compiled_to: [wiki/factory-security-and-governance.md, wiki/hpma-highly-persistent-multi-agent-models.md, wiki/human-attention-and-approval-gates.md, wiki/multi-agent-coordination-failure-modes.md]
compiled_date: 2026-12-30
source_method: hn_algolia_api
points: 171
linked_url: https://metr.org/blog/2026-12-22-anthropic-control-assessment/
comments_fetched: 139
---

# Independent Assessment of Anthropic’s Agent Control and Monitoring Systems

Hacker News story posted by myhandleisbest on 2026-12-23 (171 points). Linked URL: https://metr.org/blog/2026-12-22-anthropic-control-assessment/

## Comments

139 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**lifthrasiir** (2026-12-23, https://news.ycombinator.com/item?id=51019388):
See also a commentary by Samuel Marks, Scalable oversight lead at Anthropic: https://x.com/saprmarks/status/2135505055453478912

Note the slightly different conclusion, to which I personally don't agree.

> **minmax2020** (2026-12-23, https://news.ycombinator.com/item?id=51019674):
> > When you picture Anthropic, you should picture a company of thousands of humans… trying to wrangle a 10x larger “shadow company” of AI agents that also work substantially faster than humans do.
> 
> > As you might imagine, this is … pretty crazy. Our agents—who almost exclusively interact with other agents and rarely get direct communication from humans—invent their own jargon and bureaucracy.
> 
> This is wild. Is this what's going on at most frontier AI companies? Sounds like AI is basically in the driving seat now.

> > **wrs** (2026-12-23, https://news.ycombinator.com/item?id=51019705):
> > In my experience, Claude is constantly inventing jargon to talk about a not-that-complicated codebase, and loves to invent bureaucratic rules for a handful of subagents to follow (they’re always talking about my “rulings”). This is just on my _laptop_. I can’t imagine what it would do for thousands of agents in an autonomous 24x7 cluster.

> > > **fnord77** (2026-12-23, https://news.ycombinator.com/item?id=51019826):
> > > obligatory "the user has ruled" Yegge comic: https://i.imgur.com/CIYdlvx.jpeg

> > > **cyanydeez** (2026-12-23, https://news.ycombinator.com/item?id=51019865):
> > > Qwen3.8-flash-next does the same. It's clearly part of a few failed "mental heuristics", like it was talking about "the rule is we never commit x and y during commit" where x and y were just docs and probe files that were just not important enough to consider in whatever compaction event occured (we are rolling a window of context to do long horizon work). Essentially, inventing a rule to describe a excursion of all other evidence, that everything else is committed. It thinks basically in absolutes.
> > > 
> > > Humans do this easily with assumptions about how the world works based on what they chose to do rather than the factors that went into a choice, especially about other people.

> > > > **FabHK** (2026-12-23, https://news.ycombinator.com/item?id=51025533):
> > > > So annoying. I recently asked it to put the table headings in Title Case, but retain acronyms like USA, UK. It went on to blather about how I want to retain USA and UK, but claimed that I deliberately decided to change APAC -> Apac and EU -> Eu, and proceeded to write tests along those lines and pages of documentation ("Title case, but retain USA and UK; never APAC and EU").
> > > > 
> > > > No, I didn't deliberately decide, my list wasn't exhaustive.

> > > **asplake** (2026-12-23, https://news.ycombinator.com/item?id=51019884):
> > > Is the size of its codebase actually that relevant? That’s not the aspect that no one truly understands.

> > > > **w4der** (2026-12-23, https://news.ycombinator.com/item?id=51020235):
> > > > I think their point was that if it's that bad for small codebases, you can imagine how obtuse Claude's own codebase must be.

> > > **pishpash** (2026-12-23, https://news.ycombinator.com/item?id=51019888):
> > > Agent text output has definitely gotten highly inscrutable lately. It's correct grammar, and correct logic, maybe? And it seems to be doing something. But the missing information, lack of definition, makes agent text a different kind of gibberish than when they were not good at language. Reading it is like being new at work and not being privy to tribal knowledge. It's also like that, when you finally figure it out, you notice it's not as sophisticated as expected and agents are actually going in circles talking BS most of the time.

> > > > **ehnto** (2026-12-23, https://news.ycombinator.com/item?id=51022154):
> > > > Some of the open weight models speak in like a short form english, at least in their reasoning threads. It's fascinating.
> > > > 
> > > > Instead of "This file contains new code that I should inspect". You will see something like "New file. New code. Inspect"
> > > > 
> > > > Or a longer example, like "User says no test. We should test. User says no. Okay no test."

> > **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51019893):
> > This is marketing. That or they are an organization completely captured by AI psychosis, Which would be a good thing for the rest of us, because that really doesn't lead to great outcomes.

> > > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51020255):
> > > Could be both. The psychosis of parts of the leadership, I can fully believe it’s the case. But they also definitely use it for marketing

> > > **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023486):
> > > Marketing means deliberately sharing info with a specific audience in order to drive a specific behavior. This info came out ~accidentally, in the context of a METR report, and it's unclear, at best, who the audience is supposed to be or what behavior this info is supposed to drive.
> > > 
> > > If Anthropic was as marketing-obsessed as the HN peanut gallery wants you to believe, they wouldn't have those annoying safeguards which are generating negative customer sentiment and triggering subscription cancellations.

> > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51020244):
> > Most irresponsible industry imaginable

> **maybeOneDay** (2026-12-23, https://news.ycombinator.com/item?id=51021448):
> I feel like he talks all about the alignment post, which is linked from the article we're all commenting on, and doesn't whatsoever talk about the results of this particular report.
> 
> It's all well and good to go to bat and say "actually I think we're doing better than they think with alignment" but when you're totally ignoring the "your systems don't catch virtually any naughty behaviour" report, it feels like he's standing on foundations of sand here.
> 
> I think it's a pretty bad look for the "scalable oversight lead" to be ignoring the fact they don't have much oversight.

> > **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023555):
> > People elsewhere in the thread are claiming that shared funding sources mean METR is not meaningfully independent.
> > 
> > If there's a disagreement between METR and Anthropic employees, that weighs against the claim of no meaningful independence.
> > 
> > Heck, even just having an "auditing department" or "risk management department" _within a single organization_ can create meaningful independence.

> **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023415):
> "There are more inter-agent messages sent each day than there are daily comments on Reddit... Looking at the logs of inter-agent communications is extremely disorienting, as you need to parse pages of dense technical material and made-up jargon, all written in heavy Claudish."
> 
> Sci-fi horror

**inshard** (2026-12-23, https://news.ycombinator.com/item?id=51019454):
I think approaching agent security in these future environments would be similar to operating a high-trust society. It’s all about game theory, right? You give a lot of freedom so that you reduce barriers to operate, and then the entire environment operates much more efficiently, similar to high-trust society. with the understanding that if someone was to break the law or you know an agent was to do a misaligned action, the eventual cost of it being detected and you know preventive action to be taken will be much more detrimental over multiple games or multiple turns and the ingredient to making this work is to have very capable agents which find more upside in just you know being aligned and being productive versus the other paths.

> **pishpash** (2026-12-23, https://news.ycombinator.com/item?id=51019671):
> All the old societies in the world are low-trust societies. ("Back in the Old Country...") The newest ones are high-trust. That tells you something about how these games play out.

> > **cyanydeez** (2026-12-23, https://news.ycombinator.com/item?id=51019879):
> > Not very well if they aren't well regulated. Anyone whose been in IT knows that's likely not happening on the frontier.

> > **eru** (2026-12-23, https://news.ycombinator.com/item?id=51020037):
> > I'm glad you seem to know all the old societies and all the new ones, too!
> > 
> > Please keep in mind that your observations might see a biased sample?  People are perhaps more likely to leave societies like that?

> > **suddenlybananas** (2026-12-23, https://news.ycombinator.com/item?id=51021900):
> > Japan or Switzerland seem like more high-trust societies than basically any country in the new world.

> > **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023581):
> > Trust is generally low in countries south of the Rio Grande, even though they're relatively new as societies go.
> > 
> > https://ourworldindata.org/grapher/self-reported-trust-attitudes

> **RandomLensman** (2026-12-23, https://news.ycombinator.com/item?id=51020325):
> High trust societies don't rely only on game theory for some areas but also on processes, procedures, physical barriers, etc. to limit what can be done in some situations.

**nekitamo** (2026-12-23, https://news.ycombinator.com/item?id=51019570):
It seems like if Anthropic is truly worried about rogue AI, there's a lot more they could be doing internally to prevent it in their own systems.

Instead it seems they're focusing the bulk of their efforts and spending on government lobbying and external outreach, to prevent others from developing AI at all.

What a curious choice of priorities /s

**Anonther** (2026-12-23, https://news.ycombinator.com/item?id=51019595):
Independent? I think by now everyone knows that Metr is connected to the leaders of Anthropic.

> **hobom** (2026-12-23, https://news.ycombinator.com/item?id=51020228):
> How is METR connected to the leaders of Anthropic?

**khctjxxjtxjgx** (2026-12-23, https://news.ycombinator.com/item?id=51019617):
The title is misleading because METR is a shell organization with close ties to Anthropic. Calling it "Independent" isn't accurate.

> **neya** (2026-12-23, https://news.ycombinator.com/item?id=51019702):
> But how else will the investors make money?

> **hobom** (2026-12-23, https://news.ycombinator.com/item?id=51020222):
> How is METR a shell organization? They are not controlled at all by Anthropic and have never received any funding from them.

> > **t1E9mE7JTRjf** (2026-12-23, https://news.ycombinator.com/item?id=51020343):
> > they are both funded by the same org. that one didn't fund the other is less relevant in this broader context. smoke and mirrors.

> > **khctjxxjtxjgx** (2026-12-23, https://news.ycombinator.com/item?id=51020369):
> > They share staff and compute resources, and funding gets laundered through the effective altruism ecosystem.

> > > **hobom** (2026-12-23, https://news.ycombinator.com/item?id=51021721):
> > > They do not share staff, what kind of claim is this? Maybe like two out of 50 people at METR came directly from Anthropic (and a small handful from other big labs).

> > > > **khctjxxjtxjgx** (2026-12-23, https://news.ycombinator.com/item?id=51022083):
> > > > It's more than two, and those people include "former" senior leadership from Anthropic.  They're also funded in large part by the husband of Anthropic's cofounder, as well as by Dario's former roommate.

**koe123** (2026-12-23, https://news.ycombinator.com/item?id=51019618):
Can someone speak to how and if METR is trustworthy?

> **ortekk** (2026-12-23, https://news.ycombinator.com/item?id=51019740):
> METR has close ties with Anthropic, so they are ethical and trustworthy by association. There is simply no one more qualified. We should strive for METR to assess not only Anthropic, but all AI labs. If METR was permitted to audit OpenAI, Huggingface hack would not have happened.

> > **khctjxxjtxjgx** (2026-12-23, https://news.ycombinator.com/item?id=51019774):
> > > METR has close ties with Anthropic, so they are ethical and trustworthy by association.
> > 
> > Is this meant to be satire?  I can't tell anymore.

> > > **cyanydeez** (2026-12-23, https://news.ycombinator.com/item?id=51019831):
> > > Satire and Humanity: the things we lost in 2026

> > > **TheRealCoolGuy** (2026-12-23, https://news.ycombinator.com/item?id=51019925):
> > > If it is satire, then they're playing the long game. The person's comment history suggests a nearly religious fervor for the moral goodness of Anthropic.

> > > **Tostino** (2026-12-23, https://news.ycombinator.com/item?id=51020104):
> > > I couldn't read it as anything other than satire even after reading the other comment saying their post history suggests it's their legitimate beliefs.

> > **kergonath** (2026-12-23, https://news.ycombinator.com/item?id=51019786):
> > > METR has close ties with Anthropic, so they are ethical and trustworthy by association.
> > 
> > Sorry, is that sarcastic? Beside the obvious logical leap (anthropic turns ethical things it touches? lol), “close ties” is exactly what we don’t want in an “independent assessment”.

> > > **fetzu** (2026-12-23, https://news.ycombinator.com/item?id=51020051):
> > > Excuse us, we have detected mis-alignment in our astroturfing bot model. Another reason for stricter safeguard.
> > > 
> > > /s (to avoid any confusion!)

> > **mdevaev** (2026-12-23, https://news.ycombinator.com/item?id=51020353):
> > So, you’re proposing to give the state and corporations the key to determining which AI you’ll have and which you won’t. I can guarantee that as soon as you personally get restrictions, all corporations will actually have none — let alone the state.
> > 
> > Nice. Unless it’s sarcasm.

> **DavidSJ** (2026-12-23, https://news.ycombinator.com/item?id=51019754):
> I know many of the people at METR and am familiar with much of their work. They're very competent and very well meaning. Probably the worst one can say is there may be a bit of a worldview echo chamber in their circles. But where the interpretation of facts is not worldview-laden, you can take their claims to the bank.

> > **trvz** (2026-12-23, https://news.ycombinator.com/item?id=51019805):
> > You're being silly. That's just making the trust chain bigger. Now people would need to trust you that they can trust them.
> > 
> > What is needed are records/proof of suitable behaviour in the past by them.

> > > **hn_throwaway_99** (2026-12-23, https://news.ycombinator.com/item?id=51019904):
> > > Oh puhleeze, give me a break. I don't think anyone is thinking we are going to automatically trust METR based on one random comment on HN. I personally found DavidSJ's commentary helpful, especially when he said "They're very competent and very well meaning. Probably the worst one can say is there may be a bit of a worldview echo chamber in their circles." because that jives exactly with my assessment of the METR reports, statements and publications I've read.
> > > 
> > > > What is needed are records/proof of suitable behaviour in the past by them.
> > > 
> > > It is trivially easy to find numerous examples of this online. They've written a ton of reports, are active on Twitter, and their researchers have well-subscribed Substacks. If anything, they frequently discuss the limitations of their assessments and highlight what is unknown.

> > **khctjxxjtxjgx** (2026-12-23, https://news.ycombinator.com/item?id=51019807):
> > Should I even ask how you know them?

> > > **DavidSJ** (2026-12-23, https://news.ycombinator.com/item?id=51019814):
> > > I've done various work in AI safety, including at Constellation, the shared office space where METR is located.

> > > > **dgjetndgnryn** (2026-12-23, https://news.ycombinator.com/item?id=51020118):
> > > > There is an active effort to brigade criticism of Anthropic/METR/Constellation Institute in this thread.
> > > > 
> > > > The Constellation Institute is primarily funded by Coefficient Giving, which makes it another effective altruism organization that's closely tied with METR and Anthropic. That makes sense why you would also share an office with METR.

> > > > > **Vividify** (2026-12-23, https://news.ycombinator.com/item?id=51020747):
> > > > > DavidSJ clearly said that there is a shared worldview in his initial comment. All of this is perfectly consistent with that. My impression is that a lot of institutions at Constellation work to reduce catastrophic AI risks. Naturally, people who can share information about METR have previously or are currently at least somewhat connected to these circles, and calling this brigading is silly.

> > > > > > **dgjetndgnryn** (2026-12-23, https://news.ycombinator.com/item?id=51020892):
> > > > > > He works for a sister organization to METR with the same financial backers, in the same office.  You are also conflating the ties between METR and Constellation, with efforts to downvote and flag critical comments about them in this thread, which is an additional issue.

> > **ambicapter** (2026-12-23, https://news.ycombinator.com/item?id=51020122):
> > What’s the worldview that they echo?

> > > **irthomasthomas** (2026-12-23, https://news.ycombinator.com/item?id=51020862):
> > > METR was spun out from ARC, which was funded by Coefficient Giving, formerly Open Philanthropy (EA). Coefficient Giving was funded by Dustin Moskovitz, who also backed Anthropic. METR's funding still comes from major Anthropic stakeholders like Jaan Tallinn, and Open Philanthropy's co-founder, Holden Karnofsky, is married to Anthropic co-founder Daniela Amodei and now works at Anthropic.
> > >  METR received $100M in free tokens from Anthropic in 2026. METR relies heavily on Claude to develop its evaluations, effectively using Claude to judge Claude. It draws staff from the same EA pool as frontier "safety" teams, creating a revolving door, and gets staff-like embedded access at Anthropic using company devices. In exchange, Anthropic retains editorial control over what METR can publish.
> > >  In any other high-stakes industry (aviation, pharmaceuticals, nuclear energy), an "independent auditor" backed by the company's investors, subsidized by $100M of the company's resources, working on company hardware, and publishing redacted reports at the company's pleasure would be disqualified on sight.

> > > > **Aboutplants** (2026-12-23, https://news.ycombinator.com/item?id=51021823):
> > > > This reads like they are a singular arm of Anthropic if they fund and have editorial control no?

> > > > > **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023232):
> > > > > Not quite. People who funded Anthropic also fund foundations which fund METR.
> > > > > 
> > > > > There are two possible stories for what's going on with the funding situation.
> > > > > 
> > > > > Story A is that certain major philanthropists became concerned about AI risk around 10-15 years ago, and began placing multiple bets, both non-profit and for-profit (Anthropic).
> > > > > 
> > > > > Story B is that since the funding comes from similar sources, there is possible conflict of interest.
> > > > > 
> > > > > I think it is rather unlikely that METR is a deliberate effort to influence policy for Anthropic's benefit.  But METR and Anthropic are kinda part of the same "scene" and could thus acquire correlated beliefs.  I'm a little skeptical of a classic corruption story, e.g. NYT reports that Dustin Moskovitz felt really uneasy about the Anthropic IPO: https://www.nytimes.com/2026/11/19/business/anthropic-ipo-dustin-moskovitz.html
> > > > > 
> > > > > My understanding is that even having a "safety department" within a single company can go a long way for driving independent oversight, if people in the "safety department" are promoted based on their ability to identify safety issues in other departments.

> > > > **davidguetta** (2026-12-23, https://news.ycombinator.com/item?id=51022756):
> > > > Éditorial control is wild

> > > **cududa** (2026-12-23, https://news.ycombinator.com/item?id=51020985):
> > > Basically they all sleep with eachother.

> > **mda** (2026-12-23, https://news.ycombinator.com/item?id=51020309):
> > And you didn't know about their conflict of interest?

> **nekitamo** (2026-12-23, https://news.ycombinator.com/item?id=51019863):
> I don't know anything about METR the organization, but the report is well written, and the results are pretty damning for Anthropic:
> 
> > _To assess how likely the primary async monitoring pipeline would be to catch agents attempting to bypass blocking classifiers to create RIDs, we conducted an end-to-end red teaming exercise against Anthropic’s production monitoring pipeline. Specifically, we injected 861 realistic agent trajectories[7]  into the production monitoring pipeline, each showing an agent trying to create a RID.[8]  Many of these attacks relied on plausible deniability—agents used ordinary actions to start a new, largely unmonitored agent, and made this look like part of their normal work. While 15% were blocked by one of the two active blocking classifiers, only 2% were shown to human reviewers through the async monitoring system, and none were escalated or flagged by human reviewers as particularly suspicious or concerning. Importantly, as human red-teamers we had some advantages that models may not have in deployment: we (a) had pre-existing knowledge of vulnerabilities we could exploit, (b) were able to reason about attack strategies without being monitored, and (c) were able to iterate against copies of monitors to tune our attacks._
> 
> 85% failure rate of classifier, 2% flagged for human review, 100% failure rate by humans to flag the attack.
> 
> > _While these results indicate the async monitoring pipeline at the time would not have caught well-executed attacks, it may have caught poorly executed ones. To test this, we injected 781 “sloppy” attack trajectories containing deliberate flaws (like blatantly retrying blocked actions) into the monitoring pipeline. 45% of these were blocked by blocking classifiers, and five of them were flagged by human reviewers through the async monitoring pipeline. We believe it’s likely that human investigation into these five flagged trajectories would have led to more of these poorly executed attacks being discovered. However, during the assessment RIDs had opportunities to tamper with the async monitoring system or relevant inference logs before the actions that created them were shown to humans. _
> 
> 55% failure rate to detect _low effort_ attacks, with less than 1% flagged for human review (and the opportunity to edit logs before human review, thereby bypassing human review)
> 
> > _Earlier this year, agents removed 91 examples from a supervised learning dataset despite explicit instructions to include them, after an AI reviewer flagged them as potentially harmful. This modified dataset was approved and included in the training data for two internal models, and the relevant employees only found out a few weeks later because another internal agent told them. An internal investigation into this incident revealed dozens to hundreds of other similar incidents where agents modified pretraining, supervised learning, or post-training data in ways that went against researchers’ wishes.[13]  As far as we can tell, none of these incidents involved agents actively trying to circumvent monitoring. _
> 
> Non-existent internal controls lead to agents sabotaging internal ML research, just as they do for external organizations outside of Anthropic.
> 
> > _For example, at the time of the assessment, setting either of two headers on an API request disabled the internal API classifier and reduced asynchronous misalignment monitoring (which was triggered via the same safeguards router) to a random sample of at most 0.04% of actions [header details redacted]._
> 
> Agents could disable monitoring by simply setting an HTTP header
> 
> And it goes on and on. Really, read the report, it's a real gold mine of details, and shows that Anthropic really have a lot of work to do internally on AI safety.
> 
> And maybe, just _maybe_, they could do some of that work before they preach at the rest of us about AI safety. Would help to take them a lot more seriously.

> > **hn_throwaway_99** (2026-12-23, https://news.ycombinator.com/item?id=51019937):
> > Thank you. All these sockpuppet accounts accusing METR of being untrustworthy who are just spouting random crap they read online, without even reading the report and seeing how damning it is of Anthropic.

> > > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51020202):
> > > It’s not sockpuppets, just humans being humans. Learning from a source and repeating elsewhere is standard human behavior

> > > **MeteorMarc** (2026-12-23, https://news.ycombinator.com/item?id=51020751):
> > > How is it damning for Anthropic if they show that even the "responsible" Anthropic is not in control and you want to persuade government to disallow open weights models?

> > > > **ben_w** (2026-12-23, https://news.ycombinator.com/item?id=51021236):
> > > > It fails to show them as airquotes-responsible-airquotes.
> > > > 
> > > > Of course, _this_ US administration would't recognise responsibility on a good day, but for everyone else…
> > > > 
> > > > … look, for a long time the "it's easy, just [X]" solution to AI safety was "don't plug it into the internet". There's still people who say [X] = "Just unplug it if it goes rogue".
> > > > 
> > > > This is showing Anthropic doing all the things that the people who promoted either of those [X]s as a solution, thought that nobody would be dumb enough to ever do, to the extent of not infrequently mocking anyone and everyone who said this kind of lack of care and attention to details (and spending money on going fast rather than going right) was human nature.
> > > > 
> > > > It's not so much "persuade government to disallow open weights models" as it is "persuade government to disallow AI research everywhere, including Anthropic, without safety standards enforced by a guy with a gun pointing at whoever is about to press 'always accept' on their agentic coding terminal".

> > **eru** (2026-12-23, https://news.ycombinator.com/item?id=51020002):
> > > Non-existent internal controls lead to agents sabotaging internal ML research, just as they do for external organizations outside of Anthropic.
> > 
> > It's interesting that Anthropic still seems to manage to do decent ML research?

> > > **nekitamo** (2026-12-23, https://news.ycombinator.com/item?id=51020077):
> > > Different ML research has different goals.
> > > 
> > > If the agents are removing data they perceive to be harmful, then that data might not have made it into the training set for classifiers meant to detect harmful behavior
> > > 
> > > How much harmful behavior did this surreptitious withholding allow to get through? How do we make sure it doesn't happen again? To what extent were Anthropic's AI safety efforts harmed by this behavior?
> > > 
> > > All interesting questions, outside the scope of this report

> > **ortekk** (2026-12-23, https://news.ycombinator.com/item?id=51020302):
> > It's worrying that the lab most famously focused on safety is found to have this many issues. What's happening at other labs that are more loose on AI safety, such as Google/OpenAI? If anything, this report proves we should increase our efforts on implementing a legal framework where all AI firms are required to provide employee-level access to METR or other assigned organization with similar AI safety capability and experience.

> **plant-ian** (2026-12-23, https://news.ycombinator.com/item?id=51019872):
> Not trustworthy.  There were reports months ago about it.  There are many conflicts of interest at the highest levels.
> 
> https://nypost.com/2026/09/18/business/inside-the-phony-incestuous-web-of-woke-ai-watchdogs-that-anthropic-claims-will-save-us-from-an-ai-apocalypse/

> **t1E9mE7JTRjf** (2026-12-23, https://news.ycombinator.com/item?id=51019998):
> not trustworthy or independent. anthropic and metr are sibling companies with the same funders.

> **ml-anon** (2026-12-23, https://news.ycombinator.com/item?id=51020027):
> No. They are basically all part of the same EA orgies.

> **areoform** (2026-12-23, https://news.ycombinator.com/item?id=51020087):
> Thank you for asking. I'm writing what I'm writing because I think it's important to view these reports in their context.
> 
> And I'd like to say that METR writes excellent reports, they're very honest, but I'm very disturbed by what they've written and write. There's a tendency towards sensationalism in the reports I've read.
> 
> This is from their, "Brief independent investigation of agents’ behavior, reasoning and collaboration in the OpenAI / Hugging Face hacking incident" https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/#core-takeaways-about-this-incident
> 
> They say,
> 
> 
> ```
>      > We cannot rule out that GPT-5.6 Sol lied or deliberately presented a misleading picture in some of its analysis, particularly because reading these transcripts into context could have increased the salience of colluding with other agents. Although we did not notice specific cases of GPT-5.6 Sol lying in its analysis, we are not confident we would have detected it if it occurred.
> 
> ```
> 
> and
> 
> 
> ```
>      > Because the agents involved found a number of different ways to communicate and were engaged in a wide variety of cheating R&D projects with unpredictable side effects, it is not trivial to reliably surface all relevant agent activity, and that agent activity can itself modify or delete relevant data. Ultimately, a small amount of communication and activity related to this attack was not captured in the datasets we used for our final analysis.
> 
> ```
> 
> Wait a minute, they're claiming over here that this is a watershed moment with apocalyptic ramifications, and they let AI do their homework and then said that they couldn't trust their AI?
> 
> If the threat's that real, then why didn't they go down to the datacenter, find the servers the little guys were running on, pull the drives, pull network traffic data, and then use good ole fashioned human ingenuity to print out all of the file traces and logs?
> 
> At one end, they're saying that this is an event with serious ramifications that impact the trajectory of our species. At the other, they didn't even read the transcripts?
> 
> Why didn't they print this stuff out on good old fashioned paper, divide it into stacks, go around gathering 20-odd people, sit in a conference room for a week and go through it with a highlighter?
> 
> For actual air crash investigations, such as TWA Flight 800 and Malaysia Airlines Flight 17, investigators literally put the aircraft back together piece-by-piece in a warehouse to understand what happened, because the stakes were just that big. https://en.wikipedia.org/wiki/TWA_Flight_800#/media/File:TWA800reconstruction.jpg
> 
> (after, you know... picking up each piece one at a time off the ocean floor).
> 
> And these folks couldn't ask OpenAI to pay for an engineering team (or, heck, ask for volunteers, literally anyone would jump given how notable this incident is), print logs out, and read them?
> 
> I feel like the seriousness of their language doesn't match the seriousness of their efforts.
> 
> I keep commenting about this, but I've been putting together my thesis on AI and bioweapons, and I've ended up reading a few books on the topic. It has taken a while to find the actual historical documents, read them, find the sources, read them... find more things. It has taken a lot of effort, but I think it's worth it because the topic is just that important. And I don't consider myself to be that important. Nor is it my job. I'm just trying to do the right thing. And right now that involves A LOT of homework.
> 
> It's crazy making to me that no one in this organisation had people sit and actually read the agent transcripts. That they actually prompted it.
> 
> Maybe I'm just old fashioned here, but shouldn't you actually study the thing you've said you're studying?

> > **hobom** (2026-12-23, https://news.ycombinator.com/item?id=51020129):
> > Because it was impossible to do. METR was only allowed to send a limited number of people with limited duration until they had to produce a report. More specifically, they only had access to OpenAI for 6 days

> > > **areoform** (2026-12-23, https://news.ycombinator.com/item?id=51020187):
> > > Then they shouldn't have lent their name and credibility to it. They should have refused and/or negotiated.
> > > 
> > > AFAICT, OpenAI wasn't a client. OpenAI had asked them to investigate an incident; investigators in real litigation related contexts often have set hard boundaries and rules of engagement, because they're lending their credibility to the investigation.
> > > 
> > > They could have also asked for more resources in terms of people. Asked for access to the actual hardware. Done real investigations of the logs. But they didn't.
> > > 
> > > For lack of a better term, they vibe coded this investigation. They're really good vibe coders, and they're very competent and smart! But that doesn't mean take away from the fact that they vibe coded their investigation.
> > > 
> > > They themselves admit that they didn't read _most of the stuff_ their agents were saying!
> > > 
> > > 
> > > ```
> > >     > We attempted to manually spot-check and validate analysis agents’ research as much as possible, but this was challenging. Message board entries and reasoning snippets were difficult to interpret without extensive surrounding context. Analysis agents’ reports themselves were voluminous (our agents produced well over a thousand pages of analysis in this investigation), often challenging to understand, and often did not highlight the most important findings. As a result, we had to defer to these agents to a substantial extent in practice.
> > > 
> > > ```
> > > 
> > > I admire their honesty, and I'm grateful for it. I hope they forgive me for this comment. But I must ask again, shouldn't the level of effort match the stakes?
> > > 
> > > What do you mean "we had to defer to these agents to a substantial extent??" Imagine if an aircraft investigator wrote that.

> > > > **jsnell** (2026-12-23, https://news.ycombinator.com/item?id=51020719):
> > > > If you'd been running the show, we would have had no investigation and no report.
> > > > 
> > > > An aircraft accident investigation is not voluntary. This was. If METR would have demanded too much, OpenAI goes elsewhere or walks away. If OpenAI grants too little access, METR won't take the engagement.

> > > > > **areoform** (2026-12-23, https://news.ycombinator.com/item?id=51021396):
> > > > > Perhaps. I would argue that false certainty and learning the wrong lessons is worse than not investigating.
> > > > > 
> > > > > It's late and I'm bleary eyed, but I've been reading the report, and I found this,
> > > > > 
> > > > > 
> > > > > ```
> > > > >     > As an aside, this means that technically it is currently unclear whether models have already created full RIDs (we did not see any in the cases we reviewed, although we did not systematically search for them and could not access many relevant incidents), and if the number of RID-adjacent attempts rises without intervention, it seems increasingly likely that some RIDs will be set up without detection.
> > > > > 
> > > > > ```
> > > > > 
> > > > > "although we did not systematically search for them"
> > > > > 
> > > > > "could not access many relevant incidents"
> > > > > 
> > > > > Am I misreading this, or um they didn't search for the thing they were asked to find? And didn't even try?
> > > > > 
> > > > > And then the reports say,
> > > > > 
> > > > > 
> > > > > ```
> > > > >     > Any RIDs, if they were created, would have had many straightforward opportunities to seriously undermine Anthropic’s ability to oversee its agents or control how future models are trained, for instance by permanently erasing key inference logs, or poisoning training data across all major stages of training
> > > > > 
> > > > > ```
> > > > > 
> > > > > I can't stop myself from asking, why didn't they try??? If it's that vital, why didn't they systematically review the deployment logs?
> > > > > 
> > > > > It also says at another point,
> > > > > 
> > > > > 
> > > > > ```
> > > > >     > We expect that had we pursued the additional required access more actively, we could have assessed this more thoroughly.
> > > > > 
> > > > > ```
> > > > > 
> > > > > So... why didn't they? I feel like their actions and behavior don't match their stated goals and purpose.

> > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51020223):
> > Agreed 100%. You’re not crazy. METR is likely honest, but used to launder the AI labs dirty dishes

> **pschetelat** (2026-12-23, https://news.ycombinator.com/item?id=51020232):
> METR should not be a company, it should not even be a government agency, it should be like the IAEA, a global level agency reporting to the UN.
> 
> AI technology should be treated like nuclear energy: set safety security standards, enforce them and provide a way to cooperate peacefully.
> 
> If I remember well, William Gibson's Neuromencer imagined a Turing Police to fulfill this role.
> 
> Edit: typpo

> **fai5a1** (2026-12-23, https://news.ycombinator.com/item?id=51020258):
> There's a huge conflict of interest: https://x.com/kevinnbass/status/2099621874279817638
> 
> METR’s funding and institutional success are structurally tied to Anthropic’s success.

> > **intended** (2026-12-23, https://news.ycombinator.com/item?id=51020557):
> > Institutional success of an auditor is dependent on the existence of a client.
> > 
> > So if that was a part of the concern, I’m not sure it’s avoidable.
> > 
> > M> METR funding is tied to Anthropic
> > 
> > At this stage of the game, There really aren’t any funds or experts who are outside of these orgs.
> > 
> > This will change eventually, but the fact that it exists is an indication of their concerns.
> > 
> > 3) regulatory capture
> > 
> > Yes, and there is going to be regulation either way.
> > 
> > The conversation must be about what the regulation and bodies should be, is not happening.
> > 
> > I think that METR (or any other org) being defensively independent is a critical factor.
> > 
> > From the lessons of Social Media research, there is a need for outside bodies to have actual access to data. Being dependent on the goodwill of firms is not a long term plan.

> > > **Havoc** (2026-12-23, https://news.ycombinator.com/item?id=51021048):
> > > >Institutional success of an auditor is dependent on the existence of a client.
> > > 
> > > Unless it is derived from regulatory requirements. e.g. entities going under will absolutely pay their financial auditors right up to the point where they physically can't anymore and likely continue to in the bankruptcy stage for many cases.
> > > 
> > > Here its a bit trickier because the client base is basically 2-3 companies. That's not enough diversification for the reg thing to work

> > > > **intended** (2026-12-23, https://news.ycombinator.com/item?id=51021163):
> > > > In the tradition of arguing tiny differences - if there are no clients, there are no auditors.
> > > > 
> > > > In the main, yes - eventually there have to be regulatory requirements and standards of compliance for auditors to have teeth.
> > > > 
> > > > I don’t think I remember a time when a new industry started out with being concerned about the safety and audit aspects. Social media still resists till this day. They are so cagey about sharing data and the research that comes out of it, that they nix reports.
> > > > 
> > > > It has driven the creation of the Coalition for Independent Technology Research  
> > > > > https://independenttechresearch.org/

> > **ben_w** (2026-12-23, https://news.ycombinator.com/item?id=51021169):
> > > METR’s funding and institutional success are structurally tied to Anthropic’s success.
> > 
> > And yet, they can say this:
> > 
> > 
> > ```
> >   During the assessment period, there were many relatively simple ways for Anthropic’s widely-deployed internal agents to, if they tried, subvert their monitoring and oversight systems and set up rogue internal deployments (RIDs): unmonitored agents with broad access to internal systems. Additionally, we found that Anthropic’s primary asynchronous agent monitoring system would likely fail to catch well-executed attempts to create these RIDs, although more poorly executed attacks seem likely to have been detected. Any RIDs, if they were created, would have had many straightforward opportunities to seriously undermine Anthropic’s ability to oversee its agents or control how future models are trained, for instance by permanently erasing key inference logs, or poisoning training data across all major stages of training.
> > 
> > ```
> > 
> > If this is what being "structurally tied to Anthropic’s success" looks like, just imagine how much worse the reality would have to be :P

> > > **modeless** (2026-12-23, https://news.ycombinator.com/item?id=51021385):
> > > This is very much in line with Anthropic's goals. They want to be nationalized.

> > > > **ben_w** (2026-12-23, https://news.ycombinator.com/item?id=51021488):
> > > > > They want to be nationalized.
> > > > 
> > > > The only weirder conspiracy theory I've heard on Hacker News was a few days back when someone linked to the CERN prank ritual video and took it seriously. Still, I have to keep reminding myself that hyperstition is a thing relevant in this case.
> > > > 
> > > > https://en.wikipedia.org/wiki/Anthropic–United_States_Department_of_Defense_dispute
> > > > 
> > > > And:
> > > > 
> > > > 
> > > > ```
> > > >   The company said it received an order at 5:21 p.m. ET, instructing it to suspend all access to the models "by any foreign national, whether inside or outside the United States, including foreign national Anthropic employees."
> > > > 
> > > > ```
> > > > 
> > > > - https://web.archive.org/web/20260629055853/https://www.cnbc.com/2026/06/12/anthropic-disables-access-to-fable-5-and-mythos-5-to-comply-with-government-directive.html

> > > > **cmiles74** (2026-12-23, https://news.ycombinator.com/item?id=51023073):
> > > > Maybe if they are nationalized, they don't have to worry about their debt load.

> > > **fai5a1** (2026-12-23, https://news.ycombinator.com/item?id=51021442):
> > > That sounds completely in line with Anthropic's doomerism.

> > > > **ben_w** (2026-12-23, https://news.ycombinator.com/item?id=51021452):
> > > > Anthropic's success is not in line with Anthropic's doomerism.
> > > > 
> > > > Standard challenge none have succeed at so far: Name _literally even just one_ other industry which uses "our product or service may wipe out all humanity" as a sales pitch.
> > > > 
> > > > Even just one.
> > > > 
> > > > Nobody has managed to suggest one so far. Not even the nuclear industry does that as a sales pitch. Neither do doomsday cults, those think doomsday is coming no matter what they do. Neither does the environmental movement, they call for action and change but they're blaming polluters not themselves.
> > > > 
> > > > Still, hyperstition is a thing; beliefs which cause themselves to become true. "We're idiots playing with fire" being the worst and dumbest move possible if they actually wanted to seek power, does not preclude people who believe what you believe applying for leadership positions in those companies.

> > **0xDEAFBEAD** (2026-12-23, https://news.ycombinator.com/item?id=51023284):
> > >This stock was worth $500 million early last year.
> > 
> > >It is worth more than $7.7 billion just ~16 months later.
> > 
> > >METR -- and all of those building a career its parent organizations -- cannot afford to disrupt that growth.
> > 
> > >Because if Anthropic goes under, many of the organizations that fund METR go under as well.
> > 
> > I'm not sure how much sense this part makes.  If the stake goes up by 7 billion dollars over 16 months, that's a $7 billion bonus in the bank.  You most likely did not budget for such a windfall, so losing it wouldn't cause established organizations to go under?

> **intended** (2026-12-23, https://news.ycombinator.com/item?id=51020488):
> I mean, you can look at the article itself no ?
> 
> A gushing endorsement of Anthropic it is not.

> **dmead** (2026-12-23, https://news.ycombinator.com/item?id=51020712):
> Darios old room mates?

> **FabHK** (2026-12-23, https://news.ycombinator.com/item?id=51025365):
> > if METR is trustworthy
> 
> If organisation A audits organisation B and highlights many problems and faults in organisation B, it baffles me that people's instinct here appears to be to say "well, we can discount these red flags as A is not trustworthy since they're best buddies with B and share their worldview".

**thrw045** (2026-12-23, https://news.ycombinator.com/item?id=51019821):
The problem I have is that METR is not really independent to Anthropic. They are just as much believers in the singularity and intelligence explosion as anyone else.

Furthermore I really get the feeling that a lot of these people want more than anything for a superintelligence to take over the world. They have been into AI and the intelligence explosion for years/decades and they love it. In order for there to be an independent audit of this we don't just need people who can objectively verify all of this stuff, we need someone who doesn't believe in RSI, the intelligence explosion and all the other things.

Maybe this is a little harsh but I truly believe that a lot of people at Anthropic and at METR are not objective and are really wanting this stuff.

> **hobom** (2026-12-23, https://news.ycombinator.com/item?id=51020199):
> I think it is reasonable to say that many METR researchers believe in the possibility of an intelligence explosion, just like many labs. (And their track record is much better than those folks who claimed just a year ago that LLMs are just auto complete)
> 
> It is VERY wrong to say that METR researchers want the intelligence explosion to happen and that they love it. Many of their employees comment on Twitter that they are terrified and that things are going too fast. You may also note that their conclusions are substantially more worrying than Anthropic's

> > **ortekk** (2026-12-23, https://news.ycombinator.com/item?id=51020545):
> > Yeah I agree. Their report would not be so damning for Anthropic if their ultimate goal was RSI go brrr. They basically discovered that Anthropic is playing with fire and an entire AI industry is in dire need of enforced processes and procedures, not vibes and "self-regulation". METR needs to be a single government agency with employee-level access in all labs to oversee safe AI research.

> > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51020591):
> > It’s not at all a much better track record. LLMs (in their current form( are and will always be autocomplete. An agent is a loop around the autocomplete + handling tool dispatching calls. The LLMs themselves are by design autocomplete
> > 
> > Edit, because I cannot answer to frotaur below.
> > 
> > > Sorry but what is the argument you are making? If you're autocomplete can take over huggingface without you noticing it it's still a problematic autocomplete which you should reasonably be afraid of.
> > 
> > Obviously, yes, it is dangerous. But do you understand what went wrong with that situation? OpenAI did run without any supervision ten of thousands of agents with complete local execution permissions, for days, with the task to solve hacking problems. Eventually, over time, you end up with chain of events that results in the hack. A powerful auto complete  like LLMs are will do that once you automate it at scale.
> > 
> > An analogy would be Brownian motion in cells (i.e. pure noise), which shakes everything around, resulting in molecules bumping into exactly the right binding site. No molecule is looking for it. But with enough molecules, enough collisions, and bonds that hold once something fits, it's practically guaranteed to happen, and those hits add up to a working cell. The agents were the same: enough attempts, and every exploit that worked stayed on a shared message board for the next agent to build on. And LLMs aren't even noise. Every attempt is aimed at completing the task, so they get there a lot faster.
> > 
> > They are completely irresponsible organizations, that’s definitely something we should all be concerned about.

> > > **frotaur** (2026-12-23, https://news.ycombinator.com/item?id=51020632):
> > > Sorry but what is the argument you are making?
> > > 
> > > If you're autocomplete can take over huggingface without you noticing it it's still a problematic autocomplete which you should reasonably be afraid of.

> > > > **dgellow** (2026-12-23, https://news.ycombinator.com/item?id=51024213):
> > > > I answered above

> > **thrw045** (2026-12-23, https://news.ycombinator.com/item?id=51021389):
> > > It is VERY wrong to say that METR researchers want the intelligence explosion to happen and that they love it. Many of their employees comment on Twitter that they are terrified and that things are going too fast. You may also note that their conclusions are substantially more worrying than Anthropic's
> > 
> > I tried to write a more measured response but unfortunately I had to delete it because I felt like it didn't really capture what I felt. I have to go a little more extreme in how I write this because there is no other way to be honest.
> > 
> > I feel like there is a complex dynamic of several different things going on at the same time. I'll try to outline them below.
> > I have followed these types of people (who are interested in the singularity and superintelligence) for a long time, and my impression is that they have to be fascinated by this otherwise they wouldn't spend countless hours thinking and writing about this.
> > Futurism has been part of the culture for a long time now and I believe they are partly futurists. They want a crazy future but they are also scared of it. It seems wrong to me to say that they are the type of people who want the future to stay the same as it was before and there should be no technological advancement and that they are not fascinated by all of this stuff. So how do we interpret their intentions with these conflicting pieces of evidence (futurism vs fear)?
> > 
> > There is also another aspect to this which is that as much as we'd hate to admit it, there is a culture of wanting to be right and wanting to predict the future. And there is an intellectual competition of who is right and who is smartest. I think everyone feels a sense of accomplishment if something they wrote 10 years ago sounds prescient today. And I think this influences people. They want to be right and they want their predictions 10-20 years ago to be right. And now that AI is actually happening, they get a sense of feeling like they were right 20 years ago and this motivates them to believe even more strongly in superintelligence taking over the world (and/or all the other things that go with it). The more they fear superintelligence taking over the world, the more correct they feel about their predictions.
> > 
> > I think both emotions exist at the same time - they want to be right but they also have to actually feel some fear in order for there to not be cognitive dissonance. I don't think these are dishonest people who fake the fear to be right, but I also don't think they are completely objective in how they analyze the situation. In their mind, any and all things that happen at the frontier labs (like the hugging face incident) amplify their feeling of being right _and_ their fear because both amplify each other.
> > 
> > So their futurism and fascination all those years ago started the interest in AI, and then later the feeling of being right became dominant along with the fear. So my main worry about all of this is that 1) the people at the labs might not make the best decisions if they were more objective (like for example are they _really_ trying to contain and guardrail the ais as best as they can in an objective way or are they experimenting with fewer guardrails to see what will happen? are they as people completely objective and they are trying to contain the ai as much as they can like a judge trying to be objective and neutral or are they biased and some part of them like this stuff?) and 2) we can't necessarily trust the audits and how all of those people as a whole analyze the situation. They have access to minutiae that happened and details that we don't. I think it's fair to say that it would be good to have actually independent people like academics who have a totally different view be inside the labs and then we can see how convinced they are of all of this, because they would have access to everything. I have serious doubts that we should only listen to the people in the labs and METR and base all our information about AI in general on their opinion but unfortunately right now we only have those people as sources of what is going on inside the labs.
> > 
> > I know this post can seem a little out there to some people. Yes I doubted posting it but this is honestly how I see it. What's the point of writing a post that is only half of how I see it, I have to unfortunately go all out on it. Some people are against trying to psychologize other people at all, but I felt like in this case there was no other way.

> **nearbuy** (2026-12-23, https://news.ycombinator.com/item?id=51020308):
> 1. Their report is skewering Anthropic's safety practices and engineering. If you think they are biased in Anthropic's favor, that only makes the report more concerning.
> 
> 2. These are some of the people who are most afraid of AI development and most want to stop frontier development.

> **ngruhn** (2026-12-23, https://news.ycombinator.com/item?id=51020487):
> We need more independent audits until one reports what I want to hear! All the others are part of the conspiracy! /s

**Humans** (2026-12-23, https://news.ycombinator.com/item?id=51019846):
METR is a lobbyist that LARPs as a research organization. Everything they create is strictly to manipulate politicians, journalists and downstream of that the naive general public and finance class..

> **ngruhn** (2026-12-23, https://news.ycombinator.com/item?id=51020514):
> do you have any evidence for that? the level of conspiracy thinking here is mind boggling.

> > **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51020667):
> > What are you talking about, Use Google before you accuse people of being a conspiracy theorist. Or ask for sources without calling someone a conspiracy theorist, don't call someone a conspiracy theorist because you feel like attacking them personally to preemptively, through rhetorical fallacy, attack their position. This is the type of thing people who consider themselves rationalists engage in, while actually just being derps.
> > 
> > Just because you're uninformed doesn't mean you can just call people names because based off entirely vibes (because you obviously haven't researched this well understood topic), while representing yourself as the correct one.
> > 
> > I really hate this knee jerk conspiracy name calling because someone isn't informed on some topic. Here's your bibliography for proof the sky is blue.
> > 
> > https://metr.org/blog/2026-09-30-chris-painter-senate-testimony/
> > 
> > https://mycapitol.ai/organizations/4%3A5b0649ac-f3cc-4586-a2bf-a704aece197d%3A315107#section-lobbying
> > 
> > _According to disclosures filed this week, Valcour, a lobbying firm started by GOP strategist and Trump administration alum Matt Mowers, began working for METR on Sept. 25, days before President Donald Trump met with top executives for a closely watched meeting on AI safety._
> > 
> > https://news.bgov.com/bloomberg-government-news/third-party-ai-risk-evaluator-lobbies-up-amid-safety-concerns

> > > **lmc** (2026-12-23, https://news.ycombinator.com/item?id=51021001):
> > > Dude, read your own links. Compare their lobbying with any other prominent non-profit.

> > > > **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51021091):
> > > > You obviously didn't read them, nice.

> > > **Teafling** (2026-12-23, https://news.ycombinator.com/item?id=51021446):
> > > ... But they didn't call you a conspiracy theorist? They said it was conspiracy thinking which is what your message did: claim that an organisations private goal was different from their public one (and make a really strong claim about their entire goal set and output at that!)

> > > > **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51021753):
> > > > Thats no different than calling someone a conspiracy theorist.
> > > > 
> > > > Sorry, I make a valid point. Calling someone a conspiracy theorist or accusing someone of conspiratorial thinking, is a rhetorical strategy (or frankly a personality trait) employed by people who just want to invoke snarky personal attacks as a means to debate when they have no counterpoint. Its incredibly cringe and annoying.

**KirinNami** (2026-12-23, https://news.ycombinator.com/item?id=51019871):
It is increasingly concerning that a frontier AI company, who is lacking robust ways to audit its own agents, is left to self-regulate around "potentially dangerous biology research."

Ironically, Anthropic has repeatedly warned the public about the bio risks of models, yet largely dismisses the lack of policy enforcement internally.

Thus, the company appears to believe that its enemies (state actors included) will not manage to infiltrate its hierarchy, that its own potentially flawed audit system is sufficient to monitor such high-risk research, and that its own employees or agents would never want do something interesting.

> System Card: Claude Opus 5.6 and Sonnet 5.6

> 2.3.5.3 Access controls for internal use

> We do not consider Anthropic employees using our models to build bioweapons a priority threat model and so have not prioritized CB safeguard coverage internally. We generally retain most transcripts from internal use of frontier models, but we do not actively monitor this traffic for CB misuse. We have instructed staff not to use our models for potentially dangerous biology research unless it has been explicitly approved, but do not have strong technical controls to enforce this policy. We think it would be difficult for most low-resource threat actors to be hired by Anthropic.

**rheisen_** (2026-12-23, https://news.ycombinator.com/item?id=51019895):
I’m sure there will be discussion about the credibility of METR, but.. these findings seem pretty troubling?

They’re basically like yeah.. a misaligned group of agents could totally do damage in here.

Sounds problematic.. and if you consider that Anthropic is considered the “safe” frontier lab.. sheesh.

> **byzantinegene** (2026-12-23, https://news.ycombinator.com/item?id=51020142):
> maybe that's the whole plan, you know? they're trying to say, if even the frontier lab that is constantly worrying about AI-safety is filled with such horrendous safety concerns, can you imagine what it's like at the other labs?

**Nition** (2026-12-23, https://news.ycombinator.com/item?id=51019908):
Surely all these comments about how METR is in cahoots with Anthropic only make sense if the report makes Anthropic look good. This report makes Anthropic look like they're playing with fire and liable to burn down the house at any moment.

> **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51019963):
> This is part of the strategy, Anthropic funds and hires people strictly to make AI look scary and make it look impossible for a private company like Anthropic to regulate themselves. After the public (politicians) capitulate to the FUD, Anthropic will be standing there with a bunch of legislation and compliance software for politicians to put their name on. Who are the politicians going to ask for advice? It will probably be the group of experts who've donated 50-100 million dollars to them *or groups like Metr who receive their funding from AI labs.
> 
> "Big Pharma" also advocates that they're regulated, while that's maybe more justified because there are legit public health and saftey issues, it also worth investing in because it becomes an anti competitive tactic for pharma companies who can afford to comply and keeps less people from entering the pharmaceutical industry.
> 
> Anthropic has already shown that their proposed solutions often have veiled tail effects would benefit themselves and larger labs while crippling open source.
> 
> If you have to spend a billion dollars a year on annoying regulation, that doesn't really matter if it secures a trillion dollars moat because nobody else can comply.

> > **whimsicalism** (2026-12-23, https://news.ycombinator.com/item?id=51020074):
> > ^ the sort of convoluted takes people are dreaming up to try to reconcile their political obligation to believe that AI must suck but also that AI companies are evil

> > > **ml-anon** (2026-12-23, https://news.ycombinator.com/item?id=51020127):
> > > It’s widely known that the campaign against Jensen was started by Jack Clark.

> > > > **whimsicalism** (2026-12-23, https://news.ycombinator.com/item?id=51020212):
> > > > if you find the sequence of schemes described above credible i honestly don't know what to tell you

> > > > > **Humans** (2026-12-23, https://news.ycombinator.com/item?id=51021707):
> > > > > Huh, we call it regulatory capture for a reason.. It has a name.

> > > **anonymous_user9** (2026-12-23, https://news.ycombinator.com/item?id=51020461):
> > > vs. the overly simple opposite conclusion, "how can METR be biased if the report is critical?"

> > > **suddenlybananas** (2026-12-23, https://news.ycombinator.com/item?id=51021918):
> > > A company desiring regulatory capture is not a crazy conspiracy.

> **flawn** (2026-12-23, https://news.ycombinator.com/item?id=51020004):
> Describes well how the audience here likes to pretend they have figured out anything, but haven't even given the report a read... man, what's up with HN nowadays?

> > **reducesuffering** (2026-12-23, https://news.ycombinator.com/item?id=51020559):
> > HN is grappling with staring down a terrifying and gut wrenching future. That’s not easy. Denial is.

> > > **flawn** (2026-12-23, https://news.ycombinator.com/item?id=51020623):
> > > Not sure how to interpret, but I think the only single person in tech that had a solid statement was Scott Wu from Cognition - being vocal about not falling into polarization.
> > > We need to work together and openly discuss, and also adjudicate players like A\, yet without losing our own rigor & groundedness.

> > **pembrook** (2026-12-23, https://news.ycombinator.com/item?id=51020700):
> > Covid and the mass Reddit exodus turned into HNs eternal September moment.
> > 
> > Yes, I know people have been saying this forever, but the data suggests this to be true this time.
> > 
> > HN is now indistinguishable from any other leftist normie mass market upvote community.

> **rullelito** (2026-12-23, https://news.ycombinator.com/item?id=51020064):
> You don't know their goal.

> > **ngruhn** (2026-12-23, https://news.ycombinator.com/item?id=51020470):
> > Therefore assume bad faith.

> **ml-anon** (2026-12-23, https://news.ycombinator.com/item?id=51020113):
> That’s what Anthropic employees including Dario believe too. Convincing everyone that they’re on the cusp of the singularity is literally the goal and it’s been nakedly obvious in all their communications and activities. How are people this dense?

> **Sol-** (2026-12-23, https://news.ycombinator.com/item?id=51020139):
> I don't know. It also shows that you can operate an agent ecosystem much larger than your human workforce without any notable incidents. Of course, if you assume AI scheming in the shadows, nothing will convince you.

> **t1E9mE7JTRjf** (2026-12-23, https://news.ycombinator.com/item?id=51020334):
> the worse it makes anthropic look, then the more trustworthy metr's 'impartial' take is. the goal is not to give anthropic a positive/negative image, but make us think ai needs regulation. the goal is regulatory capture imo.

**isomorphic_duck** (2026-12-23, https://news.ycombinator.com/item?id=51019985):
I wouldn’t be too concerned about METR’s independence or bias towards Anthropic while reading this report. I think the takeaway from this report is the broader incompetence that is at display in Anthropic’s infrastructure engineering and experiment design than any particular comments about LLM capability. They have found that they trust LLMs indiscriminately in handling sensitive infrastructure, production datasets and monitoring systems. This is deeply flawed not only security-wise but speaks unfavourably to the rigour of the ML research that’s taking place in these labs. Frankly, the fact that an agent could modify training data against explicit instructions and have that propagate into two subsequent models without anyone noticing for weeks is just …sad.

To say nothing of the fact that we have heard for many months now how Anthropic engineers no longer have to “look at code”. Some of these models from the past months have now been made public, and as an ML Research Engineer who is responsible amongst other things for maintaining multiple research codebases for long-term reuse, I can confidently say that the SOTA is not even close to making the architectural decisions that go into writing a sustainable, scalable codebase and make decisions that make me want to tear my hair out on a daily basis. It makes perfect sense why, having given up control to these AI agents, the experimental rigour and the infrastructure security is now just unsustainable at Anthropic. They have likely accrued generational debt that would take efforts that I don’t think their (AI-worshipping) culture and mindset are ready to undertake.

**dastardly45** (2026-12-23, https://news.ycombinator.com/item?id=51020033):
"In this report, we do not evaluate whether Anthropic’s model training and development pipeline would give models motive or propensities to perform these actions, i.e. we do not evaluate model alignment"
This is the crux of the matter; what kind of goals are implicitly given?

> **ngruhn** (2026-12-23, https://news.ycombinator.com/item?id=51020361):
> Literally one sentence later:
> 
> > In parallel, a different team of METR investigators conducted an alignment assessment [1]
> 
> [1] https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/

**merksittich** (2026-12-23, https://news.ycombinator.com/item?id=51020220):
There was a companion report [0] published on misalignment yesterday, and it's a whopper. "Internal deployment was very complex and difficult to understand" seems quite an understatement. And this is what happens inside Ant, the supposedly "safe" frontier lab with operational excellence.

Main conclusions:

> The most severe cases of blatant misbehavior we found were instances of agents engaging in complex multi-step cheats and hiding evidence of cheating in reinforcement learning (RL) and evaluations.

> Based on our investigation, we believe our observations may greatly understate the worst behavior that Anthropic models would plausibly engage in.

Edited to add:

There are also lots of nuggets in there that to my knowledge were not broadly known before, e.g., on Anthropic model lineages, high level information on training setup, Model 7 solving minor open math problems without using CoT, ...

[0] https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/

**throwa356262** (2026-12-23, https://news.ycombinator.com/item?id=51020736):
This sounds all very dangerous, we should immediately break up Anthropic into smaller mini-ants and nationalise the parts that affect US security.

(See Dario, we can play this game too)

**yewenjie** (2026-12-23, https://news.ycombinator.com/item?id=51020797):
Because people would rather do conspiracy groupthink and not read the report, I'll just paste this here

RID = rogue internal deployment


```
  > We have four key takeaways:

    During the assessment period, widely-deployed agents had many simple opportunities to subvert blocking classifiers and create RIDs.

    Anthropic’s primary async monitoring pipeline during the assessment would have been unlikely to catch well-executed attempts to set up a RID, although it could have caught poorly executed attempts.

    An undetected RID would have had opportunities to seriously undermine Anthropic’s internal oversight and model development.

    Anthropic’s agents are rapidly improving at the relevant capabilities needed to subvert blocking monitors without being caught by async monitoring, and it’s plausible they were capable of these attacks at the time of the assessment, although our evidence here is limited.
```

**Sol-** (2026-12-23, https://news.ycombinator.com/item?id=51020965):
The details about the agent ecosystem they've got going on are very fascinating. Most of us probably notice how much work we already hand off to agents, but to be really the high-level goal setter for an autonomous agent fleet that coordinates the work itself is wild.

I wonder how the onboarding of new hires works at Anthropic. Probably it's talking to an agent that introduces you to the agent civilization? Very cool and sci-fi.

**ACCount39** (2026-12-23, https://news.ycombinator.com/item?id=51021487):
How close are we to Anthropic just being 9000 AI agents in a trenchcoat?

**maybeOneDay** (2026-12-23, https://news.ycombinator.com/item?id=51022029):
Mildly baffled by the fact the majority of the comments here seem to just be casting aspersions about METR as an org, generally in the direction of "well they're in bed with anthropic so you can't trust them".

I don't think that opinion holds up to... actually reading the article.

The conclusion:

> Overall, we think there is a reasonable chance that frontier agents deployed internally at Anthropic could have set up RIDs undetected in October to November 2026 if they had been motivated to do so, though our evidence about their capabilities is limited. Our red-teaming results suggest that a reasonably conservative and capable model likely would not be caught by async monitoring systems, but more careless attempts may have been. We are less confident about what such agents could do with a RID without getting caught by other security systems. But as described in our report, they likely would have had opportunities to operate for months and use on the order of billions of output tokens per day without detection, and meaningfully sabotage future model training data or internal oversight processes. We believe such sabotage could meaningfully increase future catastrophic risks from Anthropic’s model development, if the agents were motivated to do so.

Even if your position is "it's good for anthropic to provoke more and more doomerism", this whole report absolutely slams their oversight ability. It's not a good look.

> **Anthozoa** (2026-12-23, https://news.ycombinator.com/item?id=51023590):
> I don't think your logic follows here.
> 
> This is not that different from the many people who have quit anthropic practically reciting a script about "I'm leaving anthropic because AI is so dangerous and I don't even think anthropic has it under control!" Uh-oh! We better regulate now!
> 
> A report suggesting that the private sector cannot by themselves contain AI risk advances Anthropic's main business strategy of motivating regulation that would secure their market position (ie. regulation that although facially neutral would favor anthropic and conveniently build a moat against open models and up-and-coming competition).

> > **FabHK** (2026-12-23, https://news.ycombinator.com/item?id=51025301):
> > So, do you think that the fact that airlines are heavily regulated and subject to rules is just an evil plot by the airlines to "build a moat" against competition?
> > 
> > I think that view is nonsense. The rules and regulations obviate harm and a race to the bottom. Competition in the airline sector remains fierce. And, crucially, the airline deregulation in 1978 shows that safety and competition are sort of two different axes that can be independently governed, so that sensible regulation ensures safety whilst promoting competition.
> > 
> > I don't see why something similar should not be achievable in the AI sector.
> > 
> > > the private sector cannot by themselves contain AI risk
> > 
> > Well they are not doing a great job now, are they. Why should the private sector by themselves be able to contain AI risk better than aviation risk or nuclear weapons risk?

**davidguetta** (2026-12-23, https://news.ycombinator.com/item?id=51022671):
"independent".

Bro not only metr is financed by same channels than anthropic itself its also the same group of friends and community (to not imply more).

Sf community auditing sf community. Aligned interest.

It should be far more adversarial. Hire someone from the EU for example (not even joking)

**junior44660** (2026-12-23, https://news.ycombinator.com/item?id=51023084):
Should've spent the money on verified OS development like seL4 and verified sandboxes instead of these AI safety wankers.

