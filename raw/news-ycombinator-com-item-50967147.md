---
title: "Google releases an open-source tool that reduces coding agent token usage"
source: https://news.ycombinator.com/item?id=50967147
author: preethamrangu
date: 2026-12-19
fetched: 2026-12-20
type: forum-thread
status: compiled
compiled_to: [wiki/agent-readiness-preparing-the-codebase.md]
compiled_date: 2026-12-22
source_method: hn_algolia_api
points: 110
linked_url: https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
comments_fetched: 32
---

# Google releases an open-source tool that reduces coding agent token usage

Hacker News story posted by preethamrangu on 2026-12-19 (110 points). Linked URL: https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner

## Comments

32 comments. Comments are their authors' own claims and have not been verified. Nesting is shown as quote depth.

**Atotalnoob** (2026-12-19, https://news.ycombinator.com/item?id=50967469):
Open source tool to connect to their backend, the title is a bit misleading.

> **arccy** (2026-12-19, https://news.ycombinator.com/item?id=50967834):
> maybe it can work with spanner omni dev mode?
> https://docs.cloud.google.com/spanner-omni/develop

> > **devsda** (2026-12-19, https://news.ycombinator.com/item?id=50968263):
> > > For individual developers, you can explore SpannerCG locally using the SpannerOmni Developer edition for 90 days.
> > 
> > Yes, but idk why or what exactly is the limitation. The GitHub repo doesn't mention 90 days limit for local deployment.

> > > **verdverm** (2026-12-19, https://news.ycombinator.com/item?id=50968372):
> > > yeah, that Omni is not open source and limited is a non-starter, I'm not looking to get cut off and locked in

**pigpop** (2026-12-19, https://news.ycombinator.com/item?id=50967784):
Aren't there a bunch of these graph based source code query and navigation tools? I remember seeing a lot of them maybe a year ago.

**siliconc0w** (2026-12-19, https://news.ycombinator.com/item?id=50967979):
ahem there is a sqlite backend https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/src/db/sqlite-store.ts#L25

Just asked Astra to create a fork that uses sqlite + s3 to distribute the indexes to end users.

Edit: https://github.com/s1liconcow/sqlitecg

Even a big project only has a 15Mb index so not really a good reason to use spanner.

> **preethamrangu** (2026-12-20, https://news.ycombinator.com/item?id=50973284):
> probably the most interesting outcome of this thread. would love to see a token usage and latency comparison between the sqlite fork and the original.

**lacoolj** (2026-12-19, https://news.ycombinator.com/item?id=50968003):
This definitely already exists, and it's called sourcegraph, and I can't believe they are publishing this like it's something brand new.

Cody (sourcegraph agent) has been doing this since before agents were even a "thing"

Cody doc snippet:
>  It uses the powerful Sourcegraph's advanced Search API to pull context from both local and remote codebases so that you can use context about APIs, symbols, and usage patterns from across your entire codebase.

Google's thing snippet:
> SpannerCG indexes repository syntax structures, symbol definitions, call paths, and cross-repo dependencies, and builds a queryable graph within Spanner.

One sounds more "advanced" than the other, but I assure you this is the same concept and likely a very similar implementation.

> **blueg3** (2026-12-19, https://news.ycombinator.com/item?id=50968206):
> Sourcegraph is based on the Google internal source-code index and search tools. This is probably a public version of a subset of those tools.
> 
> So, yes, I'm sure that the people behind this know that this concept already existed.

> > **mrchumbastic** (2026-12-19, https://news.ycombinator.com/item?id=50968566):
> > Which is funny since this is based on SCIP, which was created by Sourcegraph to replace LSIF on their platform.

> **rented_mule** (2026-12-19, https://news.ycombinator.com/item?id=50968239):
> Not in the paper, but in the referenced project's README.md, they indicate it's based on codegraph which is local using sqlite.
> 
> https://github.com/colbymchenry/codegraph

> > **ignoramous** (2026-12-19, https://news.ycombinator.com/item?id=50969217):
> > See also:
> > 
> > https://github.com/Graphify-Labs/graphify
> > 
> > https://github.com/DeusData/codebase-memory-mcp
> > 
> > https://github.com/redhat-et/ripwire
> > 
> > https://github.com/xerj-org/xerj
> > 
> > https://github.com/tirth8205/code-review-graph
> > 
> > https://github.com/zzet/gortex
> > 
> > etc

> > > **pdimitar** (2026-12-19, https://news.ycombinator.com/item?id=50971318):
> > > Do you know of others? This area is of interest to me and I regularly store links and evaluate the projects I find.

> > > > **ignoramous** (2026-12-20, https://news.ycombinator.com/item?id=50972209):
> > > > There's likely many more as "code graph" is popular and many initiatives have cropped up that copy (vibe code) existing ones.
> > > > 
> > > > If you're looking for context compaction in general, then some from the top of my head:
> > > > 
> > > > https://github.com/rtk-ai/rtk
> > > > 
> > > > https://github.com/headroomlabs-ai/headroom
> > > > 
> > > > https://github.com/supercompress/supercompress
> > > > 
> > > > etc (same story)
> > > > 
> > > > From the previous list, I use Graphify (for no particular reason but that I once set it up with agy & Copilot and never bothered).

> **emidoots** (2026-12-19, https://news.ycombinator.com/item?id=50971583):
> I work at Sourcegraph on the code intelligence platform and SCIP (which Google highlights in their blog post here.)
> 
> For those who don't know, SCIP[0] is an open-source, language-agnostic protocol for indexing source code. You can think of it like LSP in your editor, but emitted to an index on disk that agents can then consume.
> 
> Without looking too close: what Google is announcing here is similar to what Sourcegraph does, ingesting SCIP indexes to handle cross-repository queries, etc. Sourcegraph has frequently provided Google/Meta-grade developer tooling but in a way that is more digestible to companies that aren't FAANG! Sourcegraph similarly provides a very nice MCP these days, and views itself more as integrating with your agents than trying to replace them (Cody has been sunset, for example)
> 
> I should also say, SCIP started out at Sourcegraph, and we're probably the largest contributor today, but is independently governed! Developers at Workiva recently contributed a Dart indexer, and Meta has been working on SCIP support in Pyrefly (Python) for example!
> 
> There's a lot of momentum behind SCIP and we're committed to it being industry-standard so I'm very happy to see Google's announcement here! :) Giving agents access to precise code intelligence data can be very powerful, both for efficiency and for agents to have accurate data.
> 
> Note: while I work at Sourcegraph, I am speaking my own opinions here.
> 
> [0] https://scip-code.org

**olivierduval** (2026-12-19, https://news.ycombinator.com/item?id=50968080):
Any reason (except greed) to make this run on Google infrastructure (giving them even more datas) than to release a linux/macos/windows app with local execution?

I don't think it's a resource intensive idea needing a datacenter

**vsskanth** (2026-12-19, https://news.ycombinator.com/item?id=50968084):
They need to add an option to add additional grammars to these graph tools instead of supporting only a fixed set of languages. I write Modelica code and if I have to use it I probably need to rebuild it with the language grammar.

**Alexander9** (2026-12-19, https://news.ycombinator.com/item?id=50968156):
This is memory indexing, not token efficiency really

And not particularly new either. I’m not so sure there is one best way to index memories

Bitter lesson is let the agents organize plain files themselves. I think any claim to be better than that is mostly setting up the experiment to favor their new approach

> **preethamrangu** (2026-12-20, https://news.ycombinator.com/item?id=50973285):
> the benchmark i'd like to see is the same agent solving the same tasks with plain files versus graph-assisted retrieval.

**unitedfirmware** (2026-12-19, https://news.ycombinator.com/item?id=50968188):
I've tried a few of these things now (as others in the thread say, Google is hardly doing something new here). I haven't found it to positively impact my outcomes though. Maybe it's even worse. More and more, especially with the new models, I'm going back to the least amount of tooling possible, and I'm getting good results for it.

> **bythreads** (2026-12-19, https://news.ycombinator.com/item?id=50968722):
> Concur people overenginner their harnesses and forget it is a selfmounting llm theyre running - often see 10.000 token context injection stupidity on massive attempts at guardrails and mechanical if trees

**bythreads** (2026-12-19, https://news.ycombinator.com/item?id=50968693):
I did this in several ways for a very large company - and speaking from experience and a ton of benchmarks this only relieves token usage if individual line numbers are linked to domain areas, general file pointers or area pointer do very little.

Largest token usage comes from replacing the default cli tools with things such as stgrep ambr erc

> **pdimitar** (2026-12-19, https://news.ycombinator.com/item?id=50971346):
> Do you have more experience to share? This is super interesting to me.

**xnx** (2026-12-19, https://news.ycombinator.com/item?id=50968705):
Actual page title is: Cut AI coding agent token costs with code graphs on Spanner

or

Reduce your AI spend and accelerate coding agent development with Spanner Graph

**yukIttEft** (2026-12-19, https://news.ycombinator.com/item?id=50969183):
Maybe someone rips the MCP/LLM glue from this and bolts it onto more serious code indexers (e.g. https://github.com/facebookincubator/glean)

**tony_starkling** (2026-12-19, https://news.ycombinator.com/item?id=50969859):
Real win for agents. I thought all these kinds of context tricks were already mined. Then again, model post training makes them very selective about context when using batch (for instance reading only the first 5 instances or filtering unnecessary columns ) so the savings are probably overstated. Isn't spanner complex to manage? Requiring GCP and co when you can just use an embedded local graph like sqlite? Just curious, I'm no expert in data and distributed systems engineering

**zordhalo** (2026-12-19, https://news.ycombinator.com/item?id=50969971):
Google is late to the party but makes it seem like they're first (similar to gemeni and their podcast lm and so many others.) I use ponytail every day and RTK so it's basically useless.

**eithed** (2026-12-19, https://news.ycombinator.com/item?id=50970086):
I try to copy the snippet for antigravity, ctrl+c; it doesn't work. That's strange, I think. Ok, there's always a mouse I think again. Copy the snippet, no option to copy in the context menu. This is insanity.

**smcleod** (2026-12-19, https://news.ycombinator.com/item?id=50970136):
It's not really open source - that's just a client to connect to their closed service.

**vcryan** (2026-12-19, https://news.ycombinator.com/item?id=50970864):
The irony here is that because no agents are trained on this, agents don't want to use it - even if you try to force them to.

**Nezhinsky** (2026-12-20, https://news.ycombinator.com/item?id=50974468):
I would add one task to the benchmark. In the working copy, add another call to a function, leave it uncommitted and ask the agent to change the function signature and update all the call sites. Leave the graph at the last commit, as it would be after a CI sync.

I'm wondering if the agent can tell from the query response which revision it's looking at. If so, you can look for additional calls only in files that have changed since that revision. Then calculate the token savings for the entire task, including fixing the missed call if it comes to that.

**luhgor** (2026-12-20, https://news.ycombinator.com/item?id=50975276):
Good trick to ingest people's private source code for their future training runs.

