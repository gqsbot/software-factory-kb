---
title: "Approval Is Still a Manual Queue in the Software Factory"
source: https://dev.to/thejoud1997/approval-is-still-a-manual-queue-in-the-software-factory-3oi3
author: Joud Awad (@thejoud1997)
date: 2026-12-08
fetched: 2026-12-16
type: article
status: compiled
source_method: devto_api
tags: [ai, codereview, devops, github]
reactions: 14
comments: 0
compiled_to:
  - wiki/human-attention-and-approval-gates.md
compiled_date: 2026-12-15
---

# Approval Is Still a Manual Queue in the Software Factory

*This post is sponsored by [Qodo](https://www.qodo.ai/blog/introducing-auto-approval-workflows-and-agent-session-review?utm_source=devto&utm_medium=partner&utm_campaign=launch-november18&utm_content=thejoud1997). #ad*

Coding agents now take a ticket, write the code and open the pull request (PR). **PR approval** is one of the last steps that still waits on a person. That's true for a one-line fix and for a big feature an agent split across many PRs. So teams want to auto-approve PRs without losing control of what ships.

We'll use one example the whole way through: `invoices-api`, a small TypeScript service where a coding agent opens PRs every day. Some PRs fix a log message. Others touch how invoices are stored and paid.

This post covers why approval became a queue, how to auto-approve PRs safely, and how Qodo's latest release builds each part.

## 1. The approval queue in the software factory

The **software factory** is the chain of stages that turns a ticket into merged code. In a team that uses coding agents, most of those stages now run without a person.

Let's follow one small ticket through `invoices-api`: "Fix the typo in the overdue-invoice log message." Below is the path it takes from the backlog to production.

![A ticket moves through tracker, coding agent, CI and review bot on its own, then waits in a queue of PRs for a person to approve it and a person to merge it](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/pipeline.png)
*Steps 1 to 4 run on their own. Step 5 is where PRs wait.*

1. **Tracker:** assigns the ticket to a coding agent.
2. **Coding agent:** changes one line in the logger call and opens a PR.
3. **CI:** builds the service and runs the tests. Both pass.
4. **Review bot:** reads the diff and posts its findings on the PR.
5. **Approval:** the PR waits for a person to approve it.
6. **Merge:** a person merges the PR, and the fix ships.

Here, steps 1 to 4 run on their own, one right after the other. Steps 5 and 6 wait on people, and step 5 is where PRs pile up.

That matters because the rest of the factory got fast. When every stage before approval finishes in minutes, the stage that waits for a person sets the pace. Every PR the agent opens joins the same queue.

So approval is no longer one step among many. It's the stage that decides how fast the whole factory ships.

## 2. Why approval became the bottleneck

A **bottleneck** is the slowest stage in a pipeline, the one that limits how much work gets through. In `invoices-api`, approval is slow for two different reasons, and each one needs its own fix.

Below, the two problems sit side by side.

![Left: small PRs (log fix, typo, patch bump) wait in a queue for one reviewer. Right: the late-fee feature arrives as five PRs in invoices-api and the shared client library, and the reviewer has to find and connect them](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/two-bottlenecks.png)
*Approval is slow in two different ways: waiting, and finding the pieces.*

Here, the left side is a waiting problem, and the right side is a finding-the-pieces problem.

### Small PRs wait in a queue

The agent opens the log-message fix in the morning. A reviewer gets to it after lunch. By then, the developer who owned the ticket has moved on to other work.

If the reviewer asks a question, that developer has to load the context back in: what the ticket asked, what the agent changed and why. A one-line change now costs two context switches and a wait.

The PR also looks slow in the team's numbers. The code was ready within minutes, but the ticket stayed open for hours. So shipped work looks slower than it really was.

### Big agent work arrives in pieces

Now take a bigger ticket: "Add late fees to overdue invoices." The agent splits it into five PRs. Four are in `invoices-api`: a database migration, a fee calculator, an API change and a scheduled job. The fifth updates the shared client library.

Before the reviewer can judge any of it, they have to find all five PRs. Then they work out the order they merge in and where they touch each other. That's review time that produces no review.

So approval has two problems. Small, routine PRs shouldn't wait for a person at all, and big agent work should reach a person as one piece.

## 3. How do you auto-approve PRs safely?

**Auto-approval** means a system, not a person, approves a PR when it meets rules the team set in advance. We'll call that system the **approver**. A person can still read the PR, ask for changes or decide not to merge it.

### The naive rule: green CI and a quiet bot

The simplest rule is to approve a PR when CI passes and the review bot left no comments. For the log-message fix in `invoices-api`, that works. CI is green, the bot has nothing to say, and the PR is approved right away.

But the same rule breaks in three ways:

1. **A later commit adds risk:** The rule approves the first commit. The agent then pushes a second commit that builds a SQL query from user input, and the approval still stands.
2. **All code counts the same:** A quiet change to the payment code gets the same approval as a typo fix. A bot with no comments doesn't mean the change is low-risk.
3. **Nobody can say why:** Two weeks later, someone asks why a PR was approved. There's no record of which rule matched or what the bot found.

Each failure points to a part the naive rule is missing.

### The improved design, in six parts

1. **A trusted review signal:** The bot reports **findings**, and each finding has a **severity** (low, medium or high) and a **category** (security, correctness, maintainability and so on). A comment count can't tell a typo from an injection bug.
2. **Rules the team owns:** The team writes down what "low-risk" means for its code. For `invoices-api`, any security finding blocks approval, and a correctness finding only qualifies if it's low.
3. **Guards:** A guard is a list of repos, paths or authors that always go to a person, no matter what the findings say. Our guards hold `src/payments/**` and `migrations/**`. A guard can also work the other way round, as an allow-list: only the authors on it can be auto-approved.
4. **A re-check on every commit:** An approval is true for one version of the code. Every new commit runs the rules again.
5. **A record of each decision:** Every approval or hold is saved with its reason: the rule that matched, or the guard that held it back.
6. **Approving is not merging:** The approver adds one approval. The repo's own rules still decide who else must approve, and a person merges.

Below, the first three parts and the record work on the log-message fix.

![Auto-approval flow: the review bot's findings go through the team-owned rules, then the guards; the log-message fix is approved with a recorded reason and a person merges it, while a PR that fails a rule or matches a guard is held for a person](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/decision-flow.png)
*Rules first, guards second, and every decision leaves a reason.*

1. **Review bot:** reviews the PR and reports one low maintainability finding.
2. **Rules:** check the findings. There's no security finding and nothing above low, so the PR qualifies.
3. **Guards:** check the paths and the author. The PR only touches `src/logging/`, so no guard matches.
4. **Approver:** approves the PR and records "matched the low-risk rule, no guard".
5. **Person:** merges the PR when they're ready.

Here, the PR passes the rules first and the guards second, and both checks leave a reason behind. A PR that touched `src/payments/` would stop at step 3, and the record would name that guard. The order doesn't change the result: a PR must pass both. Guards are also the safety net when the review misses something, because critical code goes to a person even when the findings are quiet.

### Why an approval goes stale

An approval works like a cached value. It was right for the code it was computed from, and when that code changes, it's stale until someone computes it again.

Below, the refactor PR from the naive rule gets a risky second commit.

![Sequence: an approved refactor PR gets a second commit that builds a SQL string from a request parameter, the review runs again and finds a high security issue, and the approver pulls its approval and sends the PR back to a person](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/stale-approval.png)
*A new commit makes the old approval stale, so the rules run again.*

1. **Agent:** opens a small refactor PR. It qualifies and is approved.
2. **Agent:** pushes a second commit that builds a SQL string from a request parameter.
3. **Review bot:** reviews the new commit and reports a high security finding.
4. **Rules:** run again on the whole PR. A security finding never qualifies.
5. **Approver:** pulls its approval and records why. The PR goes back to a person.

Here, the approval from step 1 doesn't survive step 4. Without the re-check, the risky commit would keep an approval that was given to safer code.

People's approvals have the same problem, and GitHub already handles it. With stale-approval dismissal turned on in branch protection, a new commit dismisses the approving review, and the PR can't merge until someone approves it again [1].

The sixth part leans on branch protection too. Branch protection can require a set number of approving reviews before a PR merges [1]. An automatic approval fills one of those slots [2], and the merge itself stays a person's call.

So safe auto-approval isn't one check. It's a signal, rules, guards, a re-check, a record, and a clear line between approving and merging.

## 4. How Qodo's latest release builds this

**Qodo** is the AI Code Quality and Governance Platform: it reviews each PR and reports findings by severity and category [2]. Qodo's latest release adds two features [2]:

- **Approval workflows with Guards (Beta):** rules the team writes for when Qodo approves a PR, and guards that keep chosen PRs with a person.
- **Agent Session Review (research preview):** one view of every PR an agent opened in one coding session [3].

Each approval decision shows up in **PR Triage**, Qodo's shared queue of open PRs across repos [4].

The idea behind the release is that a team decides which findings need a person and which PRs can be approved without one [5]. That's the design from the last section, so each part maps to one feature.

| Design part | How Qodo builds it |
|---|---|
| A trusted review signal | Qodo's review findings, each with a severity and a category, plus a merge risk rating [2][6] |
| Rules the team owns | Approval workflows (Beta): start from a template such as Low-risk PRs, or build your own from findings, merge risk and the team's Qodo rules [2] |
| Guards | Repos, paths such as `auth/**` and authors that Qodo never approves, or a set list of authors it may approve [2] |
| A re-check on every commit | On each new commit, Qodo checks the PR again and withdraws its approval if the PR no longer qualifies [2] |
| A record of each decision | PR Triage shows workflow results, approval activity and which guard held a PR back [2][4] |
| Approving is not merging | Qodo's approval counts as one approval; required reviewers and code owners still apply, and Qodo doesn't merge: the team's own merge process stays in charge [2] |

Let's look at the parts of the table that need a closer read.

**Merge risk:** Besides its findings, Qodo rates each PR's merge risk, and the rating includes how widely a change could break things [6]. The workflow in section 5 uses it as one of its two conditions.

**Guards:** The author list can name bots and coding agents too, so the team chooses which agents' PRs always go to a person [2].

**Workflow actions:** A workflow can do one of two things with a PR that qualifies. It can approve the PR through Qodo's review bot (in our repo it showed up as `qodo-code-review`), or it can add a "Qodo approved" label, which marks the PR without approving or merging it [2]. The label is a softer first step: people see Qodo's verdict, and the approval stays theirs.

**Scope:** Each workflow applies to a whole workspace, one Git organization or a single repository [2]. That lets a team start with `invoices-api` alone.

**The re-check:** Besides running again on every commit, the workflow ignores an author's own dismissals. If the PR's author dismisses a finding on their own PR, that finding still blocks approval [2].

**Merging:** Qodo approves, and it never merges. The team's merge process and branch protection settings, such as required reviewers and code owners, stay in force [2].

The full story behind the release is in [Qodo's launch post](https://www.qodo.ai/blog/introducing-auto-approval-workflows-and-agent-session-review?utm_source=devto&utm_medium=partner&utm_campaign=launch-november18&utm_content=thejoud1997) [2].

So each of the six parts has a matching feature, and the team still writes every rule and guard.

## 5. Walkthrough: one routine PR, one risky commit

Let's run the design from section 3 on a real repo. `invoices-api` is a small TypeScript service with Qodo installed on GitHub. It has two workflows, one that auto-approves and one that adds the "Qodo approved" label. It has no guards yet: this test touches only the invoice list, and section 7 adds guards before a real rollout.

Below are both in the Qodo portal.

![The Qodo Workflows page with two active workflows. "Auto-approve low-risk PRs": when Qodo finishes reviewing a PR, if there are no findings of medium severity or higher and merge risk is at most low, auto approve the PR. "Label clean PRs": if there are no findings, add the "Qodo approved" label](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/shot-workflow.png)
*The team's two workflows: one approves low-risk PRs, and one labels PRs with no findings.*

Here, the whole rule reads as one line: when Qodo finishes a review, if nothing is medium or worse and merge risk is low, approve. The conditions use the first two parts of our design: Qodo's findings and merge risk are the review signal, and the limits, "medium or worse" and "at most low", are the team's rule. It checks severity, not category, so it's a simpler form of the section 3 rule.

### The routine PR

The PR adds a `?status=` filter to the invoice list. Let's follow it from the first review to the approval.

1. **Qodo:** reviews the PR and reports one medium finding: invalid filters return every invoice.
2. **Workflow:** checks the review. A medium finding doesn't meet the rule, so the PR waits for a person.
3. **Author:** pushes a fix that rejects unknown values with a 400 error.
4. **Qodo:** reviews the new commit and finds nothing medium or worse. The workflow approves the PR and posts which workflow matched.
5. **Person:** still owns the merge. The approval counts as one review, and the merge button stays with the team.

Below, the approval on GitHub.

![GitHub PR timeline: Qodo's review bot approved the changes and commented "PR approved by Qodo, matched workflow Auto-approve low-risk PRs", then added the Qodo approved label; GitHub shows 1 approving review and the merge left to a person](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/shot-approved.png)
*The approval names the workflow that matched and the rule behind it.*

Here, the approval and its reason sit together, so nobody has to guess why the PR went through. The comment uses Qodo's own name for medium severity, "Remediation recommended", so "Remediation recommended or higher" is the same limit as "medium or higher" on the workflow card.

### The risky commit

Next, the same PR gets a follow-up commit that lets callers sort the results. The commit appends the `sort` query parameter straight into the SQL `ORDER BY` clause.

1. **Qodo:** reviews the new commit and reports two high findings. The first: callers can inject SQL through sorting.
2. **Workflow:** checks the PR again. A high finding doesn't meet the rule, and merge risk rises to medium.
3. **Qodo:** removes its label and withdraws its approval on the PR.
4. **Person:** reviews the PR, and the author replaces the raw string with an allow-list of sort columns.

Below, the finding Qodo reported on the new commit.

![Qodo's code review on the PR after the follow-up commit: a High group with "Callers can inject SQL through sorting" and "An empty sort can crash the service", both new bugs](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/shot-finding.png)
*The follow-up commit produced two high findings, so the PR no longer met the rule.*

Here, the finding names the exact risk the commit added. And below, what happened to the approval.

![GitHub PR timeline: Qodo's review bot previously approved the changes and added the Qodo approved label; after the commit "Let callers sort filtered invoices" it removed the label and dismissed its review with the message "Qodo merge automation withdrew its approval"](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/shot-pulled.png)
*The approval was withdrawn as soon as the new commit stopped qualifying.*

Here, the approval and its withdrawal appear on the same PR, one commit apart.

I ran this on my own [`invoices-api` repo](https://github.com/JoudAwad97/invoices-api) before writing this post. The code and both PRs are public, so you can see every step. The filter PR was held on its first review, approved about three minutes after the fix, and the approval named the workflow that matched. When I pushed the unsafe sort, the approval was withdrawn about three minutes later, before I had even opened the PR again.

So the routine PR never waited on a person once it was clean, and the risky commit went straight back to one.

## 6. Reviewing agent work as a whole

Auto-approval fixes the first problem from section 2, the small PRs that wait. The second problem, big work scattered across PRs, still lands on a person.

**Agent Session Review** is a research preview that gathers every PR an agent created in one coding session, across repos, into one guided view [2]. It runs from Qodo's Agentic Toolbox, a command-line tool that coding agents use for code quality [7]. At the end of a session, you run `/qodo-agent-session-review` to open it [2].

Suppose the agent built a late-fee feature for `invoices-api` in one session. Below, its five PRs come together in one view.

![Five PRs from one agent session, four in invoices-api and one in the shared client library, gathered into one Agent Session Review view (research preview) with decisions, merge order and risks with evidence for one reviewer](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/session-review.png)
*One view for the whole session instead of five PRs in two repos.*

1. **Agent:** finishes the session with five PRs in two repos.
2. **Agent Session Review:** gathers the PRs and the decisions and actions behind them [2].
3. **The view:** explains how the PRs fit together, their merge order and where changes interact [2].
4. **The view:** gives a verdict and ties each risk to the affected parts and the evidence behind it [2].
5. **Person:** reviews the late-fee feature as one piece.

Here, the reviewer starts from one view instead of five tabs.

Below is the real view from our `invoices-api` run. It gathers the status-filter PR from section 5 and a small log-typo fix into one work package.

![Agent Session Review overview for the invoices-api work package "Filter invoices by status": a product summary of what callers can do today, the change and why, and a merge status showing not ready to merge, 0 of 4 Qodo findings open and both PRs awaiting human review](https://raw.githubusercontent.com/JoudAwad97/invoices-api/5ec062f8c1e6a43261664d1220f8c0d3c62e1a4b/article/images/shot-session.png)
*The real view on our demo repo: two PRs, one story, and what still blocks the merge.*

Here, the page starts with what changes for callers and what still blocks the merge, before any file diff. Both PRs still wait for a person, because Agent Session Review explains the work and leaves the approval to the reviewer.

The view also shows the implementation choices behind the code, including where the agent's work departed from its plan [2]. That matters most for agent work: an agent can drift from the plan, and a single PR won't show it. The session view puts the plan and the result side by side.

Because it's a research preview, Qodo's docs ask teams to review and validate its output before relying on it [3]. It doesn't approve anything [8]. It gives the person responsible one view to check the work before it ships [2].

So Agent Session Review turns many PRs back into one feature, and a person still makes the call.

## 7. Where should auto-approval stop?

Auto-approval should stop where a mistake is expensive or hard to undo. The test for each kind of change is simple: if a wrong approval got through, how much damage would it do before someone noticed?

Below, that test runs on the kinds of change `invoices-api` sees.

| Change in `invoices-api` | Auto-approve? | Why |
|---|---|---|
| Docs, typos, log message text | Yes | Small blast radius, and a mistake is easy to spot and revert |
| Dependency patch bump with no finding above low | Yes | Tests and review cover it, and the rules hold it if a finding appears |
| Small refactor inside one module | Yes, if no finding is above low | The re-check catches a risky follow-up commit |
| Auth and sessions (`src/auth/**`) | No, guard it | A quiet bug can give someone access they shouldn't have |
| Payments (`src/payments/**`) | No, guard it | A mistake moves real money |
| Database migrations (`migrations/**`) | No, guard it | Hard to undo once it runs on production data |
| Infrastructure config | No, guard it | One change can reach every service at once |

Here, the top rows are routine, and the bottom rows are the code a person should always see.

**Quick check:** The team has added the guards from the table above. An agent's PR bumps a logging library to a new patch version and also edits `src/auth/session.ts`. All its findings are low. Work out whether the workflow approves it.

**Answer:** No. The guard on `src/auth/**` holds the PR for a person, whatever the findings say. Guards take precedence over the rules, so matching one guard is enough to stop an approval.

### How to start

The safest start is small, with guards in place before the first approval:

1. **Start with one repo:** Turn on the Low-risk PRs template for `invoices-api` only.
2. **Guard critical code first:** Add guards for auth, payments, migrations and infrastructure before any PR is approved.
3. **Read the record:** Check in PR Triage which PRs were approved, which were held and why.
4. **Widen slowly:** Add more repos once the record shows the rules approve only what a person would have approved.

So auto-approval stops at critical code, and its scope grows only as fast as the record earns trust.

## Summary

Approval is one of the last manual steps in the software factory. It slows routine PRs and scattered agent work alike. The rule that fixes it: automate the routine under rules the team owns, keep critical code with a person, and keep every decision on record.

| Design part | What it does | In Qodo |
|---|---|---|
| A trusted review signal | Findings with a severity and a category | Qodo's review findings and merge risk |
| Rules the team owns | Defines what "low-risk" means | Approval workflows (Beta), such as the Low-risk PRs template |
| Guards | Keeps critical repos, paths and authors with a person | Guards |
| A re-check on every commit | Pulls an approval that went stale | Re-check on every new commit |
| A record of each decision | Says why a PR was approved or held | PR Triage |
| Approving is not merging | A person still merges | Qodo's approval counts as one review |

For big agent work split across PRs, Agent Session Review, a research preview, gives a person one view of the whole session.

I publish a breakdown like this every week. Follow me on YouTube: [System Design Lab on YouTube](https://www.youtube.com/@system-design-lab)

