---
title: "Rescuing a stalled software project: the first 30 days"
slug: rescuing-stalled-software-project-first-30-days
date: 2026-12-03
category: Career
excerpt: "A stalled project rarely needs a rewrite or more people in week one. It needs the truth about where it stands, one thing shipped, and a plan someone can believe. Here is how I spend the first 30 days."
readTime: 10 min
tags: [project-rescue, engineering-leadership, technical-debt, delivery, legacy-code, agency, career]
---

# Rescuing a stalled software project: the first 30 days

> **In short**
> - **The problem:** the project is months late, every demo shows "almost done", the original developers have left or burned out, and the business is paying for engineering without getting releases. Each extra month costs salary, missed revenue and trust.
> - **What I do about it:** I spend the first 30 days finding out what is actually true, shipping one small real thing, cutting scope to what matters, and handing the owner a plan with ranges and risks they can check against reality.
> - **Who this is for:** founders, agency leads and hiring managers bringing in a senior engineer to take over a project that has stopped moving, and engineers who just inherited one.

The handover conversation usually sounds like this. "We're about 80% done. The last developer left. We just need someone to finish it." Then you open the repository and find three half-finished approaches to the same feature, a staging server nobody can deploy to, and a task board where most tickets were moved to "in review" weeks ago and never moved again.

"80% done" is the most dangerous number in software. It usually means the visible 80% of screens exist, while the invisible work (edge cases, data migration, payments, permissions, deployment) has barely started. The project did not stall because people stopped working. It stalled because nobody could see the gap between what looked finished and what was finished.

The first month of a rescue is not about writing a lot of code. It is about replacing hope with facts, quickly enough that the people paying for the project start trusting the work again.

## Week one is for finding the truth, not fixing things

The temptation on day one is to start fixing the first bug you see. It feels productive and it shows the client you are working. I resist it, because until I know where the project stands, I cannot tell which bugs matter.

In the first week I try to answer five questions, in writing:

1. **Can I build and run it?** From a clean machine, with documented steps. If not, that is the first fix.
2. **Can I deploy it?** To staging and to production, and can I roll back. A project nobody can deploy is not 80% done at any percentage.
3. **What does it actually do today?** I click through every main flow myself and note what works, what is fake (hard-coded data, stubbed payments), and what errors.
4. **What was promised?** The contract, the original spec, the last roadmap the owner saw. The gap between this and question 3 is the real backlog.
5. **Where is the data?** Databases, backups, third-party accounts, API keys, domain and DNS access. Who owns each one, and does the business have the login.

The last question catches more problems than any code review. The failure I see most often in stalled projects is not bad code. It is that the hosting account, the payment provider dashboard or the app store listing is registered to a developer who is no longer reachable.

For WordPress codebases specifically, I follow a more detailed routine that I wrote up in [my first week on a legacy WordPress codebase](/article/first-week-legacy-wordpress-codebase-audit-routine/). The questions above are the stack-independent version.

## Interview people before you judge the code

Code tells you what was built. People tell you why. Before I form an opinion on the architecture, I talk to everyone I can reach: the owner, whoever handles support, the designer, any developer still around, and if possible one or two real users.

I ask each of them the same few things:

- What was this supposed to achieve for the business?
- What is the one thing that, if it worked, would make the project a success?
- What went wrong, in your view, and when did it start?
- What have you been told that turned out not to be true?

The answers rarely agree, and the disagreement is useful. If the owner thinks the goal is "launch the marketplace" and the support person thinks it is "stop the old system from losing orders", those are different projects with different first milestones. Finding that out in week one is far cheaper than finding it out at launch.

I also listen for blame without repeating it. The previous team almost always made reasonable choices under pressure I cannot see. Calling their work garbage in front of the owner feels good for a moment and makes every later estimate sound like an excuse.

## The written assessment is the first real deliverable

At the end of the first week or so, the owner gets a short document. Not a slide deck and not a verbal update, because verbal updates get remembered differently by everyone in the room.

It has four parts:

- **Where it stands:** what works, what is stubbed, what is broken, in plain language. "Checkout shows a payment form but does not charge cards" is more useful than "payments integration incomplete".
- **What is at risk:** access we do not have, data we could lose, security holes, deadlines that no longer fit. Each risk with its likely cost.
- **What I recommend:** the smallest version of the product that achieves the main goal, and what I would cut or defer to get there.
- **What I need:** decisions, access, people, time.

I keep it short enough that a non-engineer reads all of it. If the assessment needs a deeper technical appendix, that goes at the end, the way I structure a [design doc a product manager can read](/article/technical-design-doc-a-product-manager-can-read/).

This document is where trust starts to come back. Not because the news is good (it often is not), but because for the first time in a while someone is telling the owner the truth in a form they can check.

## Ship one small, real thing in the first two weeks

A stalled team has usually lost the habit of releasing. The deploy is scary, so it happens rarely, so each deploy carries more change, so it gets scarier. Breaking that loop matters more than which feature goes out.

So in week two I pick something small that real users will notice and push it all the way to production: a bug that annoys customers, a slow admin page, a broken email. The point is not the feature. The point is proving that the path from code to production works, end to end, with a rollback.

Along the way, the minimum safety net goes in:

- **A repeatable deploy,** ideally one command or one pipeline, with a known way back.
- **Backups that have been restored at least once,** not just configured.
- **Error logging** that someone actually reads.
- **A few tests on the money paths:** checkout, signup, whatever the business cannot afford to break. Not coverage for its own sake; a guard on the flows where a regression costs revenue.

Tests are where I have the clearest record. At SureCart I drove coverage from 30% to 90% with PHPUnit and Jest, and the lesson I took from it is that the first tests should go where breaking things is expensive, not where testing is easy. On a rescue, that means a handful of tests on the critical flows long before anything approaching full coverage.

## Cut scope until the plan fits the budget

Most stalled projects are not stalled by a single hard problem. They are stalled by a scope that grew while the budget and deadline stayed fixed. Adding a senior engineer does not change that arithmetic. Cutting scope does.

I bring the owner a list of everything currently promised and sort it into three groups with them:

- **Launch needs it:** without this, the product does not achieve its main goal.
- **Launch can live without it:** valuable, but it can follow in a later release.
- **Nobody actually needs it:** features that crept in, often from a single meeting, that no current user is asking for.

The third group is usually bigger than anyone expects. Admin dashboards with charts nobody reads, a second login method, a mobile app "for later" that is half built. Each one carries maintenance cost forever, whether or not it ships.

I present cuts as options, not demands: "With everything on the list, launch is roughly three to five months away. With only the first group, it is roughly six to ten weeks. Here is what each version gives your customers." The decision belongs to the owner. My job is to make it a real decision instead of a hope.

## Give a plan with ranges, and update it every week

By the end of the month, the owner gets a plan for the remaining work. It is not a single date. A single date on a project that has already missed several is just a promise nobody believes.

Instead I give a range, the assumptions behind it, and the risks that would push it to the far end, the same approach I described in [estimating engineering work honestly](/article/estimating-engineering-work-honestly-ranges-and-risks/). Then I report against it every week in a few lines: what shipped, what is blocked, whether the range has moved and why.

Weekly reporting is what turns a rescue from "trust me" into something the owner can verify. If the range starts slipping in week six, they hear it in week six, with a reason and an option, not in week twelve as a surprise.

## Trade-offs: when this approach is wrong

This 30-day shape is my default, but it does not fit every situation.

- **When the project is on fire, not stalled.** If production is down, data is being lost or a security hole is being exploited, the first days are incident response, not interviews. The assessment comes after the bleeding stops.
- **When a rewrite really is the answer.** Sometimes the existing code cannot be deployed, has no meaningful tests, and is built on a framework version that is no longer supported. Even then I still do the first week, because a rewrite without knowing what the old system really did repeats the original mistakes. But I will say so plainly in the assessment, with the cost of both paths.
- **When the owner wants a ticket-closer, not a lead.** Some clients want the remaining tickets finished as written, and do not want scope questioned. That can work when the scope is sound. When it is not, I would rather say so before taking the work than three months in.
- **When the original team is still there.** Walking in and auditing people who are still on the project needs far more care. The same questions apply, but the assessment is something I build with them, not about them.
- **When the budget is already gone.** If there is no money left for even the cut-down version, the honest output of the first week is a short list of options, including pausing the project, rather than a plan nobody can fund.

## What I check in the first 30 days of a rescue

1. The project builds and runs from a clean machine, with written steps.
2. There is a working deploy to staging and production, with a tested rollback.
3. The business owns every critical account: hosting, domain, database, payments, app stores, API keys.
4. Backups exist and have been restored at least once.
5. The owner has a written assessment of what works, what is fake, and what is broken, in plain language.
6. One small, real improvement has shipped to production.
7. Scope is split into "launch needs it", "later" and "cut", and the owner has made the call.
8. The remaining plan is a range with stated risks, and progress is reported against it weekly.

A stalled project almost never needs more heroics. It needs someone to establish what is true, make releasing safe and routine again, and shrink the plan until it fits the time and money that are left. If the first month does those things, the next ones are mostly ordinary engineering, and that is the point: rescue work succeeds when the project stops needing to be rescued.
