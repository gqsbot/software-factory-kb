---
title: "What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)"
source: https://www.reddit.com/r/ClaudeCode/comments/1y9852m/what_ive_learned_making_games_with_ai_coding/
date: 2026-12-16
fetched: 2026-12-16
type: forum-thread
subreddit: r/ClaudeCode
status: compiled
fetch_method: agent-browser
compiled_to:
  - wiki/agent-readiness-preparing-the-codebase.md
  - wiki/entropy-model-churn-and-the-bitter-lesson.md
  - wiki/getting-started-playbook.md
  - wiki/human-attention-and-approval-gates.md
  - wiki/multi-agent-coordination-failure-modes.md
  - wiki/verification-and-review.md
compiled_date: 2026-12-15
---

Skip to main content
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004) : r/ClaudeCode
Sign Up
Log In
Expand user menu
Go to ClaudeCode
r/ClaudeCode
•
16d ago
u/Sirramza
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
Tutorial / Guide

Some background first, so you know where this is coming from. I've been making games since 2004, with my own small studio, Ramza Engine (https://ramzaengine.com): online games, engines, events for devs, the usual long road. I still make games both ways, with AI and without it.

For the last many months I've also been building games part time with AI coding agents, on top of my regular work. Several projects, different genres. On those I design, play and decide, and I don't read the code. The AI writes all of it: gameplay, UI, shaders, build scripts, tests, and the tools that test the tests.

I think the twenty years without AI are a big part of why this works for me at all. I already knew what a design doc, a milestone and a playtest are for. The AI changed who types the code. It didn't change what a game needs. Honestly, most of this guide is old studio habits, adapted for a team member who forgets everything overnight.

People always ask what else the AI made, so here it is, no hiding:

The 3D models are built in code by the AI, from shapes and noise, with open CC0 base meshes where it needs one.

Textures and effects are painted by shaders and scripts it wrote.

Animations are partly procedural and partly from a licensed motion library.

Sound effects come from licensed packs. A script the AI wrote cuts and levels them.

A few placeholders were made with AI image, voice or music tools. They're disclosed where the store asks, and I'm replacing them.

I'm not here to sell anyone on AI. It costs real money, it eats a lot of my time in review, and it's confidently wrong often enough that half of this post is about catching it. But it does work, if you treat it like a studio and not like a vending machine.

The short version

You're the director. You decide the design and the taste, it does the engineering, and you judge by playing and looking, never by its report.

Write everything down in files it reads every session. It forgets everything between sessions; the files are its memory.

Keep a list of the ideas you rejected, with the reason. Otherwise you'll be rejecting the same ones forever.

Never accept "done". Ask for proof.

Measure performance. Don't guess, and don't let it guess.

Make the game deterministic from day one.

Every change gets a version, a changelog line and a commit. It commits; it never pushes.

One job per session, and keep sessions short.

Every mistake becomes a written rule, so you only pay for it once.

1. Your job and its job

The big surprise for me was that I don't need to understand the code to direct it well. What I do need is to be very clear about what I want, and very hard to convince that something works.

What stays with me: the design (what goes in, what doesn't), the taste (how it looks and feels), the difficulty philosophy, the story and the tone, picking between the options it shows me, and playing. Playing finds things no test ever will.

What I hand over: all the engineering, including the choices I don't care about (data structures, caching, where code lives), proving its own work, telling me plainly what it couldn't check, and asking me only when a decision is really mine.

Write that split down for it, literally. Mine says: "Ask when a design decision is theirs (looks, balance philosophy, lore, what goes in). Do the obvious engineering yourself." Before I had that line, I got one of two things: questions about variable names, or a quiet redesign of my difficulty curve. Neither is fun.

Also tell it how you want to be talked to. I'm a designer first, so my file says explain in plain language, tell me what changed in the game and not which functions you touched, answer first, keep it short. That one rule saved me more reading than I can count.

2. Planning the game

With AI, adding things is cheap. That sounds great until you notice the danger flipped: the question stops being "can we build this?" and becomes "why did we build forty shallow systems and none of them is fun?". Plan against that.

Before any code, I want three things:

A one-page pitch. What the player does minute to minute, over hours, and what makes it different. The AI goes back to it whenever it has to make a call.

A few pillars, and what they rule out. Something like "no grinding: every upgrade is found, never bought". One sentence like that kills dozens of suggestions before they happen.

A short design doc per system, before it's built. I usually ask for a draft with the open questions at the end, answer them, and only then say "build it". The decisions are what matter: numbers, edge cases, what happens when it fails.

Pick a structure the AI is good with. This matters more than the engine.

All balance numbers in one tuning file. Never inline. You can tweak them, it can find them, and a debug panel can show them live.

Data separate from code: items, enemies, levels and dialogue in data files.

One file per system, talking through events ("enemy_hit", and audio, effects and the UI listen). Agents are much better with small focused files than with spaghetti.

Every player action as a validated command, in one place. Replays, undo or networking get much easier later.

Seeded randomness from the start (more on why in section 8).

A versioned save format from day one. Once real players have saves you can't break them, and bolting this on later hurts.

Grow it in rings. One tiny loop working end to end first (move, act, win or lose), then make it deeper, then add the next system. My rule now is deepen before adding. "Lots of shallow systems" is the complaint I fear most from players, and the AI will happily give you lots of shallow systems.

Your first version's assumptions will come back to bite you. Code written when there was only one of something (one level, one player, one currency) keeps assuming it long after there are several, and you get small wrong things everywhere. What fixed it for me: the linter now fails if anyone uses the first one's name as a default. Tell the AI early which "only one" won't stay that way.

3. Starting a new game: prototype the scary part, then hand it off

This is how my newer projects start. I learned it the hard way on the first one.

Mash up a concept, then turn it into rules. One of them started with "what were the best things in a few old games I loved, and what could you build with that today?". I had the AI research what players loved about the genre and what they kept complaining about, in reviews and forums. The complaints turned into design rules that no stage is allowed to break. From a survival prototype:

"Any way of surviving is valid. Never build something whose only purpose is to beat a clever defence."

"Loot depends on the place and the container, never on the player's level."

"Nothing pops into existence in front of a player."

"Every survival detail (thirst, heat, cold) can be turned off."

Prototype the question that scares you, before any features. For that survival game it was "can a browser engine actually run a real horde?". A throwaway tech prototype answered it: hundreds to thousands of enemies, measured, way more than the genre usually manages. For a space combat idea, phase 0 is a grey-box dogfight and absolutely nothing else.

Give every phase an exit test that you can check, not the AI. The space one reads: "I play three 10-minute dogfights with the mouse and three with a gamepad, and say the flying is fun. The benchmark holds 60 fps with about 150 AI ships. No console errors in a 30-minute session." Plus an out-of-scope list (no missions, menus, story or final art in phase 0), so it doesn't wander off and build a main menu.

Hand it off as a package. When an idea turns into a real project it gets its own folder: a design doc, a phased plan with a "decisions already made, don't reopen" section, a kickoff prompt to paste into a fresh session, and a short handover file. My kickoff prompt ends with "Before writing any code, confirm three things with me in one message: the project layout, the exact files you'll copy from my other game, and the version scheme." One cheap question up front beats finding a wrong layout a week later. And "copy only the listed pieces, never fork it, never touch the old project" keeps the old game safe.

Long plans go in numbered stages. Each stage is its own version, commit and short report with pictures. After each one there's a new entry at the top of a "try this" file: what to press, what to look for, and what question it helps me answer. Some stages are stop-and-play points, and nothing after them starts until I've actually played.

Tell it your priorities, in order. For the survival game: features first, then looks, then performance (already answered by the prototype), balance last. Without that it'll burn stages tuning numbers you're going to change anyway.

Put the hard requirements in from line one. Co-op decided on the host from the very first system. Every system saved, with a save-then-load test. Every new system can be switched off, so old benchmarks still run the same. Adding any of these later costs far more.

4. The handover file (if you only do one thing, do this)

The AI starts every session knowing nothing. It doesn't remember yesterday's argument, the bug you fixed twice, or that you hate glossy icons. The files it reads at the start are the only memory it has. Mine has become the most valuable thing in the whole project, more than any piece of code.

Most tools read a file at the root of the project automatically (CLAUDE.md, AGENTS.md, .cursorrules, whatever yours uses). I'd put these in it:

What the game is, in one screen.

Who you are and how you work: how you want reports, what you decide, what it decides.

Hard rules, short and absolute. Mine include never push, never commit my private design folder, never delete old builds, permissive licences only, saves from version X must keep loading. Every one of those is there because something went wrong once.

How to run, build and test, with the exact commands, and which tests go with which kind of change.

How the code is organised, and the rules of the code.

Links to the routines (next section).

Setting and voices, if there's lore: names, history, how each character or group talks, words to never use.

Decisions and rejections.

Traps and lessons.

Keep a separate status file for what changes week to week: what was just done, what's waiting on you, open threads, commits waiting to push. Keep it short. Mine once grew to 155 KB and the agents started choking on it. Now it holds the last ten or so items, and the oldest drops off when a new one goes in. The rule I give it: update it with every commit, and delete what's no longer true.

The decision log, rejections included. People skip this part, and it's the one that saves me the most time. Each entry has the decision, the date, my own words when I have them, and why. They look something like this (made-up examples, not my real list):

Rejected: an auto-play button. "I want every decision made by hand."

Rejected: daily login rewards. "Nothing that exists only to bring people back."

Rejected: a glossy icon set. "It looks like AI." Icons stay flat and muted.

Decided: levels are hand-made, never randomly generated.

Decided: the tutorial stays one screen long. Don't propose a longer one.

Without that list, every new session cheerfully asks "have you considered adding an auto-play button?". With it, the AI checks before suggesting anything. I also have it write its own new ideas into a separate ideas file for me to pick from, instead of just building them.

Traps and lessons. Every time something costs a round of fixes, one or two lines go in: what happened, and the rule that stops it happening again. Mine has dozens by now. A few that apply to anyone:

A release check "passed" for nine versions while the build couldn't even start. It exited with success but never printed its verdict: the packaged program died silently before it got there, because a file was missing from the build list. Since then: read a check's last line, not just its exit code.

A benchmark said a new hair system cost nothing. Turned out only 2 of the 16 test characters were actually wearing it (helmets, distance). Now every bench has to prove it measured the thing, by counting what it exercised.

All tests passed, and the game froze on its loading screen. Some code had been removed, but the startup file (which the test page doesn't load) still called it. Now, after removing code, it starts the real game and searches for every removed name.

A fix for dragging windows worked, and five other panels kept following the mouse. They each had their own copy of the drag code. When fixing one copy of a behaviour, look for the others.

A function started answering "no" for a new reason (a sound too far away to play), and one caller took "no" to mean "play the fallback sound". So every distant death played the wrong sound. When a call can say "no" for a new reason, read what every caller does with that "no".

An asset pack listed as CC0 on its website had AGPL licence lines inside several of its files. Read the licence in each file, not the site's summary.

Keep it honest and current. Mine ends with "If something here contradicts what the owner tells you now, the owner wins. Update this file when a rule changes." Rules go stale; one place holds them, and the AI fixes that place.

But only you make rules. An agent that saves rules on its own will turn "let's go with the blue button" into "the owner hates red" and quietly apply it everywhere. A rule goes in when you say so, in your words, with what it covers. Narrow is fine. You can always widen it later.

The downside is that it gets long, and that costs more than it looks. The whole file is read at the start of every session, so mine (about 40,000 tokens by then) had every agent reading decisions about icons before touching combat. Keep the always-read file small: what the game is, how you work, the hard rules. Put the decisions and lessons in a folder with an index, one line each, and have the agent read only the ones its work touches. And never tell a helper agent to "read the whole handover file first". Two of mine ran out of room within minutes and came back with nothing.

5. Routines: checklists for repeated jobs

Anything I do more than twice gets a written routine the AI follows step by step. They're plain Markdown files it reads before that kind of work. A few of mine: finishing a change (changelog, version bump, the right tests, commit, report); a visual check after any character change (every pose, close-ups of hands and faces, low angles, mid-animation, the far version); trying a graphics change behind a switch with before/after sheets and a frame-cost measurement; making a new enemy from data to model to test bench. Plus marketing screenshots, store art, trailers and update posts.

Two things make them work. When it learns a lesson doing that job, it updates the routine, so they get better on their own. And "done" is defined inside the routine. For visual work, done means the full picture set, no shortcuts, because I will spot exactly what the skipped angle was hiding.

6. How I prompt

My best prompts all have the same five parts: what's wrong (or what I want), where I saw it, what done looks like, what not to touch, and how to prove it. Some real-life-style pairs:

A bug

❌ "Combat feels off, fix it."

✅ "In the third level, the ranged enemies keep walking into melee range instead of shooting (screenshot attached, about 2 minutes in). Find out why before changing anything. Done means a test that plays that fight out, shows they keep their distance, and fails on the current code. Don't touch the melee enemies."

That "find out why before changing anything" matters a lot. Left alone, it patches the first plausible cause it finds.

Performance

❌ "The game lags when a new level loads, optimise it."

✅ "Walking into the second area stutters for maybe half a second. Measure it first: which frame, and what that frame spent its time on. Name the cause before choosing a fix. Give me the worst frames before and after, on the real graphics card, not just the average."

Looks

❌ "Make the trees look better."

✅ "The trees look like plastic. I want them dry and dusty (duller leaves, rough bark). Build it behind a switch that's off by default and show me three options on one sheet: same camera, day and dusk, close and far. I'll pick. Tell me what each costs per frame."

Design

❌ "Add crafting."

✅ "I want crafting to matter. Draft a design doc: what you can make, where materials come from, what it replaces. Use systems we already have where you can, no new mechanic if an existing hook works. Put the open questions at the end for me. Don't build anything yet."

When I come back from a play session I usually hand over a numbered list of ten things. The standing instruction is do all of it, one item at a time, and report on each one by its number. Otherwise item 7 just quietly vanishes.

Lines I end up adding to almost everything:

"Say which tests ran and what they gave."

"Say what you couldn't check."

"If it didn't reproduce on your machine, say so. Don't guess at a fix."

"If it's my decision, ask me."

"Change only that part." (I once asked for a shorter handle on a model and got a whole different model.)

And please don't hand it your theory as a fact. "The lag is the shadows, fix the shadows" gets you a shadow change and a very confident report. "I think it might be the shadows, measure it" gets you the truth, which in my experience is often something else.

Screenshots help a lot, by the way. Most agents can read images, and a screenshot with an arrow on it beats a paragraph.

7. Ask for proof, not "done"

This is the core of the whole thing. The AI isn't lying to you. It reports what it believes happened, and it believes its own code works. So I treat every "done" as a claim that still needs evidence.

What counts as evidence in my projects:

A bug fix comes with a test that reproduces the bug and fails on the old code, then passes. If it can't make the old code fail, it hasn't found the bug.

A refactor that should change nothing comes with fingerprints: run every test, hash each one's final world state, do the same after, and every hash must match. Drawing code has the same thing for characters, every body in every pose.

Anything visual comes with before/after pictures the AI made and looked at before sending them to me. I look too. I've caught floating parts, seams, mirrored hands and clipping at low angles that no report mentioned.

Performance comes with numbers before and after, measured the same way, worst frames included.

Tools and checks: the final verdict line, every time. (Remember the check that "passed" for nine versions.)

"It works in the game": first check it tested the game that's actually on disk. My tool's built-in browser once served scripts twelve versions old, so "I checked it in the game" would have meant checking old code. Now it reads the version number first.

A test that fakes the outcome can't see what the outcome causes. One of mine tested a one-on-one fight by just setting the opponent's health to zero. It passed. In the real game, the first hit pulled every enemy nearby into the fight, because enemies help their allies. Now fights get played out in the tests, and the test counts who did what.

Tests can also check the wrong thing. When a deliberate change broke one, the right move was rewriting it to check what the player actually experiences, and saying so in the report, not deleting it. And when a test fails outside what was changed, my rule is: stop and tell me. Don't change the test, and don't "fix" unrelated code in passing. It could be a real bug, or a test guarding a decision the AI doesn't know about.

Be suspicious when it agrees with you. Ask a helper agent to check a theory and it tends to come back confirming it. A code review once said our character meshes had "5 to 6 times the points they need". Once measured, that was only true comparing the close-up body with the far one. The real gain would have been small, and in the end the AI itself recommended not doing it. Ask for the measurement, not the opinion.

8. Determinism and tests

Make the simulation deterministic. All gameplay randomness goes through seeded generators; rendering can use plain random numbers, gameplay never. Once you have that, every test starts from the same world and ends the same way, a failing test is a real failure and not "flaky", you can fingerprint a run and compare, and you can replay a bug.

Traps the AI walked straight into:

A new random roll in the middle of an existing sequence changes everything generated after it. Suddenly every character is different. New rolls go at the end, or get their own generator.

State that survives "new game". A module's own timer kept its value, so a new game started with the last game's weather still running. Now each module has a reset hook, and one test plays a busy game, starts two new games, and fails if they differ.

Copies of the game loop in tests and tools. The test harness had its own copy of some game code, so a change passed the tests on the old rule. Now there's one step function, and tests and tools call that.

Second lists kept by hand. Every saved field, setting and network event goes in one table the code reads, and a test fails if something's missing. Hand-kept lists always drift.

Run the right tests, not all of them every time. My full suite has hundreds of tests and takes a while. Rendering-only changes get none, gameplay changes get the tests that cover them, and everything runs once at the end of the session, in parallel windows (four windows did it in about a quarter of the time, once every test was made independent).

To prove a test fails on the old code while other agents are working in the same folder, never git stash: it takes their work too. Copy the fixed file aside, restore the old one, run the test, put the fix back, check the diff.

For saves: keep real save files from every save format in the repo, plus a test that loads them all. Never delete an old format's saves, they're your proof that old saves still load. A change that would load an old save wrong gets a migration step, not a refusal.

And if you can, build a bot. Mine plays the game on its own for hours (main loop, saving and loading, menus) and writes a journal. It found things no unit test could, like numbers slowly drifting out of balance over a long game.

9. Performance: measure, never guess

I don't have a frame-rate target. Instead, every change that adds geometry, draw calls or shader work reports its cost before and after, plus its worst frames, and the expensive stuff gets made cheaper or optional. 120 fps on my PC says nothing about a modest one.

Measure first, then pick the fix. My favourite example: a 350 ms stutter every time the camera arrived somewhere new. There were plenty of plausible suspects (too many characters, too many shaders, textures). A frame trace showed the game's own code was idle during the slow frame, and the graphics driver was busy compiling shaders. The cause turned out to be bone indices stored as 16-bit integers while the shader expected floats, so the driver built an extra shader version the first time each body was drawn, with every frame waiting on it. One type change fixed it. No amount of guessing would have found that one.

How to measure so the numbers actually mean something:

Alternate A and B, old and new interleaved, at a fixed resolution. Not "old this morning, new this afternoon".

Use the real GPU. My AI's preview browser runs on the integrated chip and its numbers jump all over the place. Real measurements come from a bench that runs the game's own window on the dedicated card.

Look at the worst frames, not just the average. Players feel the 200 ms hitch, not the 2 ms average.

First-time costs need a fresh profile. The browser caches compiled shaders between runs, so one stutter showed up in 2 runs out of 24. With a fresh profile per run, it showed up in 12 out of 12.

Arriving somewhere and staying there are two different measurements. "This area costs 33 ms a frame" came from the frames right after arriving, while 50 models were still being built. Once they were built it was 1.7 ms.

Pace benches by the clock, not by frame counts. One counted "60 frames = 1 second" on a 240 Hz monitor, so its "100 seconds of the test route" was a quarter of the route, and "no stutter in 7 runs" was about the wrong distance.

Frames pushed by hand can outrun the GPU. A bench that ticked frames as fast as it could showed four times the stutters that real, screen-paced frames had.

Don't trust one number, and don't trust the PC while something else is running on it. Ask first.

Simulations vary by chance much more than you'd think. Two runs of a long simulation, same code, different seeds, came out more than twice apart. Two runs before and two after can't show anything smaller than that. So now runs can be repeated with a seed, and to see how big "chance" is, we add one single extra random roll at a set moment and nothing else. If a difference is smaller than that nudge, it isn't the change's doing.

Also write down what didn't help: simplifying meshes, an upscaler, a newer GPU API (slower on both my test cards). The next session would happily spend a day rediscovering each of those.

10. Graphics and looks

Every look change goes in behind a switch, off by default and switchable live. I see before/after sheets, I pick, and only then does it become the default or a setting. Sheets of options beat a single guess: "here are three" gets a decision in one round, "here's my version" takes five. Once a look has been kept for a release, the switch goes away (the old branch is archived as a patch), or you end up with a hundred switches nobody tests.

The AI can't see the screen unless you make it look. Give it tools to render and save pictures, and a routine that says which angles. Close up, from below and mid-animation is where the problems hide.

Compare like with like: same GPU, same camera, same moment, same settings. A picture tool once saved a 130% UI scale into its own profile, and I approved a window "at 100%" that was really at 130%. Check the picture's settings before you judge it.

And muted beats bright. Bright, saturated, glossy art reads as "cartoon" or "AI", to me and to players. Something people keep saying about AI-made games is that they look like a kitbash: pieces from different asset packs that don't belong together. What fixed it for me was a short art-direction doc (a few rules everything has to follow) and a ranked list of changes, done one at a time, each with its own before/after and my go.

11. Code health

AI writes code fast, and big files rot fast. My rules, enforced by the linter where possible:

A file over 3,000 lines or a function over 300 fails the lint. A file within 100 lines of the limit gets split before new features go in, not after.

Exact search-and-replace edits, never whole-file rewrites. Rewrites quietly drop things. For lots of edits across files, a small tool that applies all of them or none, and refuses if an "old" text isn't found exactly once.

Lint for real bugs only (unknown names, duplicate keys, unreachable code), zero errors before a commit. Style rules are just noise for an agent.

One check per rule. A rule that applies on several paths lives in one function, and every path calls it.

Escape player text (names, chat) wherever it goes into the page. Always.

Hot loops go in small functions. In JavaScript, a hot loop inside a huge function ran about 10× slower than the same loop in a small helper.

Watch what closures keep alive. A function stored on each character kept its whole creation scope: 2.8 MB per character, invisible to the GPU leak checker.

Small but nasty: a // comment in the middle of a one-line data entry swallows every field after it, and duplicate keys in data objects silently override each other.

12. Version control and shipping

Every change to the game is a version: a changelog entry for players, a version bump and a commit. Tool-only changes get a commit without the changelog. The AI commits but never pushes; I push myself, after looking. Write that down as a hard rule.

Stage files by name. git add -A swept another session's half-finished work into a commit, twice. No skipping hooks, no amending commits that might already be pushed.

Keep two logs: the commit message is the technical record, and the changelog is for players, in plain sentences with no file names. Use a script that adds the changelog entry and bumps the version everywhere at once, because bumping by hand drifts. Builds only when I ask, and I never delete old ones. Keep every version's zip; you'll want to compare.

13. Many agents at once

Sooner or later you'll want several agents working in parallel. It works, with some rules:

One session per job. "The stutter, round 2" gets its own session, kept while I adjust that one thing and closed once it's committed. Every reply re-reads the whole conversation, so a session kept for days costs more each reply, and it drifts.

Before closing, "save what matters". New preferences and decisions go into the handover file or memory, new lessons into the routines. The next session only knows what was written down.

Never two agents on the same files at once. And expect one agent's half-done edit to break another's test run: the game once wouldn't boot for one agent because another was halfway through an animation file. Check what others are editing before a run, and ask that session instead of "fixing" its files.

Version numbers collide. Two sessions shipping in the same hour took the same number twice. Re-read the version right before bumping it.

Helpers for small, low-risk jobs: long test runs, searches, audits, screenshots. The important work (features, models, rendering, real bug fixes) stays with the main session on the strongest model, and anything a helper produces gets reviewed (diff, proofs, pictures) before it reaches me.

A helper's brief has to carry what it needs: the rules and facts, plus "keep a notes file as you go, print little, report even if you didn't finish". "Go read the big files first" doesn't work.

Review sessions. When a build session runs out of room, a fresh one reviews it instead of carrying on: reads the handover and status files, checks the git log and the code, runs lint, tests and a screenshot, reports what's good and what's wrong, and writes a better next prompt with the bugs folded in. It changes nothing in the repo.

A second model for a second opinion. Sometimes I have a different AI model do a comparison or a review. Its read isn't anchored on the first one's. Its work gets reviewed like everyone else's.

Pausing means the next safe point, never mid-edit: finish and commit the stage, or commit just a short work-in-progress note (what works, what's half-done, what to do first). And a message to a busy agent waits until its current command ends. A long check once held my "please pause" for over an hour.

Unattended runs need a budget. "Keep going until the plan is done or until X% of the weekly usage, whichever comes first", and "if something needs my input, save it for the morning and carry on with what you can".

Tools shouldn't jump onto your screen. I work on the same PC the agents run on, so test and benchmark windows start minimized. A script that fails to load mustn't throw an error box in my face, so every script gets a syntax check right before it's launched.

14. Things I'd tell you not to do

Don't let it push, publish, post or send anything. It commits locally, you ship.

Don't let two agents edit the same file at the same time.

Don't trust one benchmark run, or a benchmark that never proved it measured the thing.

Don't accept "it works" without seeing it. Play it, or look at the pictures yourself.

Don't let it bring back rejected ideas. Keep the rejection list in the file it reads.

Don't let it soften your design to be helpful. Mine kept reporting a hard early section as a "balance problem". It was the design. It's in the file now.

Don't let it fix things "in passing". Unrelated fixes hide in big diffs and break stuff.

Don't let it change a test just to make it pass.

Don't build the features it suggests unasked. Have it put them on an ideas list for you.

Don't keep one session going for days.

Don't skip the handover file because "it'll remember". It won't.

Don't let it get around download protections or bot checks to grab assets. When a site blocks it, it should give you the link and you download it yourself.

Don't commit every check picture. 56 commits of full-size screenshots made a 4 GB push that GitHub refused, and the history had to be rewritten. Only the small pictures a report shows go into git, as JPEGs.

Don't let it pass long code inline on the command line (node -e "..." and friends). Windows Defender flagged two of those as a trojan and blocked them. Checks live in script files.

Don't assume the AI's own version beats a good free asset. It turned a set of animals into stiff parts. A CC0 animated pack looked far better, moved smoothly and was cheaper to draw: 0.23 ms against 0.76 ms for 200 moving animals. Compare, and measure.

Don't take a licence on faith. Read each file's own licence line. For a game you'll sell, permissive licences only (CC0, CC-BY with credit, MIT, BSD, Apache, zlib, OFL), no GPL or non-commercial assets. GPL tools for making assets are fine. A private game for friends that will never be sold can be looser; just write down which is which, in case that changes.

Don't hide AI use where a platform asks. Steam's content survey asks. Answer it honestly and keep it true as assets change.

15. What it really costs

Money. Big tasks on the strongest model add up fast. Short sessions, helpers for the grunt work, and not running the whole test suite after every change all help.

Your time. Review is the real price. I spend way more time looking at pictures, playing and reading reports than I expected, and you can't skip it, because its mistakes come back in exactly the same confident tone as its successes.

It's confidently wrong. It names a cause, fixes it, reports success, and the cause was something else. Every proof rule above exists because of that.

It agrees with you too easily. Give it a theory and it'll often confirm it. Ask it to measure.

It forgets. Whatever isn't written down is gone next session. Keeping the handover file is a job in itself.

It can't see or feel the game unless you build it eyes (screenshot tools, bots, benches). And the "is this fun?" question stays yours, always.

Regressions sneak in through code it doesn't know is connected. Tests, fingerprints and the lessons list catch them, and none of those is free to build.

It needs your taste. Left alone it makes generic, bright, safe stuff. The good parts of my games came from me saying no.

16. A starter handover file

If you take one thing from all this, take this. A skeleton to start from:

# <Game>: handover for AI agents
Read first, always: Who I am, Hard rules, Decisions. The rest when the work touches it.


## What the game is
(Genre, setting, platforms, status, where the long technical docs live.)


## Who you're working for
- I design and play; I don't read the code. Explain in plain words, answer first.
- Show, don't claim: pictures for anything visual, tests and numbers for the rest.
- Ask when it's my decision (looks, balance, lore, what goes in). Do the obvious engineering.
- Say which tests ran, what you couldn't check, and when something didn't reproduce.


## Hard rules
- Never push. Stage files by name. Never commit <private folder>.
- Every game change: changelog entry + version bump + commit.
- Only permissive licences. Read each file's own licence line.
- Saves from version X on must keep loading.


## Running and testing
(Exact commands. Which tests for which change. How to run benches.)


## How the code is built
(Folders, key objects, the rules of the code: one game loop, tuning in one file, size limits...)


## Decisions and rejections (don't re-propose)
- <date> Rejected: <idea>. "<my words>". Why.


## Traps and lessons (each one cost a round of fixes)
- <what happened>. Lesson: <the rule>.

Add a short status file (what was just done, what's waiting on me, commits waiting to push) and a routines folder with a "finish a change" checklist as its first file, and you're off.

That's it. It got long, sorry. Happy to answer questions in the comments.

Read more
Share
Sort by:
Comments Section
AutoModerator
•
16d ago
Accujack
•
15d ago

Outstanding post.

I've been looking forward to seeing more stuff like this here. Posts not about making claude do X,Y, or Z, or how to efficiently spawn a horde of agent helpers, but rather about how to work with the LLM, how and when to tell it "no", and how to (essentially) herd a cat.

I'll bet a lot of this could be generalized into developer patterns for just about anything an LLM could make.

Thank you for writing this!

Reply
Share
Sirramza
•
15d ago

happy to help

Reply
Share
Funkytadualexhaust
•
16d ago

Great write up. Which models?

Edit: I think one major opportunity for failure is being tempted by how fast things are going and not enforcing your own rules.

Sirramza
•
16d ago

Mostly Opus 5.5 and Fable 5.2, but i use Gemini Neon and Astra for some stuff. Claude seem to be 20% better than Gemini and like 40% better than Astra for coding in my opinion

GrumpyDay
•
15d ago

Probably a better fit in the game dev forum. Indies would love some form of guide.

Nothing is too big for solo game dev anymore.

Ps. Been a game dev since 2008.

Sirramza
•
15d ago

already shared it in game dev subs, the ones related to AI loved it, the ones related just to game dev were a bunch of.... nice humans

Time_Cat_5212
•
15d ago
 Top 1% Commenter

r/aigamedev is the only sanctuary left that hasn't been infested by the Ludd. head there, Arbiter... 

1 more reply
Salutotektur
•
14d ago
•
Edited 14d ago

Very interesting since this is exactly what I was looking for the past week but stumbled upon the first 5 minutes in this sub what claude code can do. at the end I have a few questions for you, maybe a little context for them though nobody asked:

I have no experience with coding, I just built fun maps in wc3 as a teen, however intensely. Always wanted to but never thought I will make a game. I tried gamemaker from a humblebundle a decade ago and followed a tutorial but it was basically the same problem as usual that I didn't know the vocabulary to create something. Even if I would understand the "grammar" I think I would still have to google every command I needed. I guess that's just how learning to code works but that was just to frustrating for me.
Then I saw blueprint and learned about playmaker for unity and thought maybe it's like wc3 world edit. then I wrote with an AI back and forth about my game idea and was intrigued by its guess from the start that my question sounded like a videogame although nothing about my request let suggest that since I didn't want to indicate my intention. In my opinion it was looking like something a child would look up at wikipedia for a school report about craftsmanship. Anyways since then I came to somewhat the same idea to feed it my design decisions and reject their answers if I didn't like them, to see if my idea makes sense or sounds fun. All over the place from gameplay, graphics, story and even financing by the state (theoretically) but when I asked it how many hours my game idea would take, it dropped 13k. When I asked how much time AI could deduct form that It said around 20%. That was rather depressing since I don't think of my singleplayer game idea as especially complex other than maybe a little bit more elaborate character maker like from Spore with a twist. I know how long it takes to build in 3D from work, but my game literally plays just inside a single home. So for physics and engine I'm still scratching my head how it thinks it takes 2k hours of supervised coding by claude and an additional 11k for "the rest"

so here are my questions for you. I would really appreciate it, if you answered them if they are ok to ask.

How many hours did you spend so far for your Ai game? It's driftworn, right?

How expensive is your claude usage? I guess you don't use Pro but something higher? is that important?

this is your full time job right? How feasible would you think it is to get somewhere with your work routine if someone else already works fulltime and can build it only in their freetime?

pardon me if you already wrote this, but I don't understand much about this topic, I already had to look up what you mean by hooks, commit, lint and push. you are running additional programms for your lint and hook tasks? or to take screenshots and analyze them for claude? so you made claude code programs to check your game? or is this another prompt you write in claude to check itself? I guess I have to look more into this kind of automation loop.

Sirramza
•
14d ago
•
Edited 14d ago

dude! i build maps with WC3 (and starcraft) as a teen too!

Driftworn its not my AI game lol, thats my """"real"""" game, doing a game like 7 Days to Die with AI just for fun to play with friends

You can make a game with AI in one week or in 6 months it depends of the kind of game you want to do and how like a "real game" you want it to feel

You can make a game with the 20usd claude account or the 200 one, again, it depends on the game and how fast you want to advance, i would recommend to start with the 20 claude account or gemini with neon

Mostly my claude usage goes to work realted stuff, not games

No is not my full time job, i own 3 business, making Driftworn its just my passion project, and the other games with AI are just for fun

My work rutine its just a "organization" framework, but it doesnt really tech you how to really make games. Yep you can build games in your free time

Dont worry too much about most of the "words" realted to AI, if you describe what you want to do and how your game should look like that its mostly enough.

Yep i use claude to make programs to help me with my game dev projects and for my work, i still like to do games in the old fashioned way

1 more reply
00G_WAY
•
16d ago

TL:DR—if it isn’t written down, it didn’t happen. If it isn’t proven, it isn’t done. If you didn’t say it, it’s probably glossy.

3 more replies
Independent-Sir3234
•
15d ago

A rejected-ideas log saves a ton of wasted back-and-forth. Without a short file that records why a mechanic or design was ruled out, a fresh session reliably pitches the exact same idea again because it looks sensible from the codebase alone.

Linter checks for old single-item defaults also hold up better than prose notes. Once a repo grows past a few dozen files, markdown rules slip out of context, while a failing lint check catches the bad default at edit time.

WhatNoRobot
•
16d ago

Do you not make this more complicated by the tendency to change your mind and make unrealistic and conflicting demands since it does all the coding and you don't care what the code is becoming and perhaps huge chunks are being re-written many times.
Human coders would have just quit or done their own thing or made everything slow in protest. It would be a needed wake up call that you are wielding too much power - a slave driver no less - and rhis is actually not good for the project. There is no AI equivalent to tell you that you are wrong

Sirramza
•
16d ago

Fair worry, but it's not quite how it works for me. Changing my mind is part of designing a game, with or without AI, and I've done it with human teams for 20 years too. The difference is I write every decision down, so when I ask for something that contradicts an old one, the agent points it out and I have to choose. The code has its own guard rails too: size limits, a lint check, tests, and proof that a refactor changed nothing. And it does push back. It tells me when something is a bad idea or will be slow. I still read what it says. I just don't read every line of code.

1 more reply
Optimal_Yesterday435
•
16d ago

This is gold, thank you so much!

Sirramza
•
16d ago

happy to help

bb0110
•
16d ago

Where do you get your visual models and actual visuals from?

Sirramza
•
16d ago

it depends of what kind of visuals you want, there is a LOT of free assets on the internet

Leonature26
•
16d ago

I understand

Upstairs-Inside3888
•
16d ago

I don't even remember how I discovered handover instructions, but it is definitely helping a lot on any task

burningc0w
•
15d ago

Love the insight, thank you for sharing!

bUrdeN555
•
15d ago

You are basically designing a mini game studio and formally forcing best practices. Right now we are testing out which workflows are good for agents and in a few months I wouldn’t be surprised if this becomes more standard including bug tracking system integrations and more tooling / workflows living inside a models context. This is the alpha version of the endgame.

puts_on_rddt
•
15d ago
 Top 1% Commenter

This. Linting and hooks wherever and whenever.

obake84
•
15d ago

It’s all about the plan.

AdCommon2138
•
15d ago

Holy yap

People also ask about section
People also ask about
Best AI tools for game development
How AI is used in game coding
Examples of games developed with AI
Innovative projects using Claude code
Best practices for coding with Claude
More posts you may like
Related posts
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
r/aigamedev
•
17d ago
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
467 upvotes · 59 comments
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
r/ClaudeGameDev
•
17d ago
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
597 upvotes · 72 comments
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
r/aigamerdevs
•
17d ago
What I've learned making games with AI coding agents (a long, practical guide from a game dev since 2004)
121 upvotes · 30 comments
Any examples of well-made ai-coded games?
r/aigamedev
•
6d ago
Any examples of well-made ai-coded games?
32 upvotes · 79 comments
"Turn Claude Code into a full game dev studio — 48 AI agents, 36 workflow skills, and a complete coordination system mirroring real studio hierarchy." ➡️ Do you create games? Is this helpful?
r/LovingOpenSourceAI
•
8mo ago
"Turn Claude Code into a full game dev studio — 48 AI agents, 36 workflow skills, and a complete coordination system mirroring real studio hierarchy." ➡️ Do you create games? Is this helpful?
129 upvotes · 12 comments
What is your actual workflow for making a complete game with AI?
r/aigamedev
•
4mo ago
What is your actual workflow for making a complete game with AI?
31 upvotes · 45 comments
How to make games with AI in 2026 - A beginner's guide
r/generativeAI
•
7mo ago
How to make games with AI in 2026 - A beginner's guide
317 upvotes · 18 comments
I built 20 reusable skills to make AI coding agents better at actual game development (3D, animation, VFX, debugging)
r/aigamedev
•
2mo ago
I built 20 reusable skills to make AI coding agents better at actual game development (3D, animation, VFX, debugging)
74 upvotes · 17 comments
Tips for Anyone Using AI to Make Games 🎮 — Things I Wish More People Knew
r/aigamedev
•
2mo ago
Tips for Anyone Using AI to Make Games 🎮 — Things I Wish More People Knew
147 upvotes · 42 comments
I spent 4,500+ hours coding with AI. This is the Claude Code setup I ended up with.
r/ClaudeCode
•
1mo ago
I spent 4,500+ hours coding with AI. This is the Claude Code setup I ended up with.
520 upvotes · 286 comments
Cheapest way for a student to use Claude for coding?
r/ClaudeAI
•
9mo ago
Cheapest way for a student to use Claude for coding?
59 upvotes · 78 comments
Any Claude Code skills you’d recommend for building a 3D game from scratch?
r/aigamedev
•
2mo ago
Any Claude Code skills you’d recommend for building a 3D game from scratch?
42 upvotes · 52 comments
I’ve wanted to make a game for years. Claude helped me finally do it
r/ClaudeAI
•
2mo ago
I’ve wanted to make a game for years. Claude helped me finally do it
122 upvotes · 76 comments
Best starting point for making a playable game with AI, Claude?
r/ClaudeGameDev
•
1mo ago
Best starting point for making a playable game with AI, Claude?
29 upvotes · 28 comments
I made a game and wanted players, so I made a the ultimate platform AI-made games!
r/ClaudeGameDev
•
2mo ago
I made a game and wanted players, so I made a the ultimate platform AI-made games!
23 upvotes · 12 comments
Claude's self invented technical jargon, complex metaphors and imaginary composite words is driving me insane. How to stop it?
r/ClaudeAI
•
5mo ago
Claude's self invented technical jargon, complex metaphors and imaginary composite words is driving me insane. How to stop it?
780 upvotes · 394 comments
I didn't think Claude could make images. Then it gave me this beauty
r/ClaudeAI
•
6mo ago
I didn't think Claude could make images. Then it gave me this beauty
372 upvotes · 55 comments
One game without AI ($50k, a studio) and one with Claude Code ($700). It’s been… fun :)
r/ClaudeAI
•
1mo ago
One game without AI ($50k, a studio) and one with Claude Code ($700). It’s been… fun :)
57 upvotes · 51 comments
Claude is helping me build a game. Sharing my workflow.
r/ClaudeAI
•
11d ago
Claude is helping me build a game. Sharing my workflow.
5.1K upvotes · 612 comments
I have zero coding experience, and Claude is allowing me to make the game I've dreamed of for years
r/aigamedev
•
6d ago
I have zero coding experience, and Claude is allowing me to make the game I've dreamed of for years
86 upvotes · 25 comments
We built an AI game development studio with a crew of 5 specialized agents. Here’s what it can do!
r/SideProject
•
2mo ago
We built an AI game development studio with a crew of 5 specialized agents. Here’s what it can do!
1 upvote
How big is the difference between paid and free ClaudeAI, creatively?
r/WritingWithAI
•
7mo ago
How big is the difference between paid and free ClaudeAI, creatively?
12 upvotes · 22 comments
Do you guys use AI to code your games?
r/gamedev
•
6mo ago
Do you guys use AI to code your games?
31 comments
Been making this game for 3 months using only AI
r/ClaudeCode
•
1mo ago
Been making this game for 3 months using only AI
175 upvotes · 39 comments
Claude vs ChatGPT in 2026 - Which one are you using and why?
r/ArtificialInteligence
•
1y ago
Claude vs ChatGPT in 2026 - Which one are you using and why?
31 upvotes · 68 comments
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