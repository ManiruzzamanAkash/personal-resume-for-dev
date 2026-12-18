---
title: "Hiring your first in-house engineer after years of freelancers"
slug: hiring-first-in-house-engineer-after-freelancers
date: 2026-12-18
category: Career
excerpt: "After years of freelancers, most founders hire their first in-house engineer too late or for the wrong job. Here is how I decide when it is time, who to hire first, and how to hand over a codebase nobody fully owns."
readTime: 11 min
tags: [hiring, founders, freelancers, in-house-engineer, startup, wordpress, laravel, ecommerce]
---

# Hiring your first in-house engineer after years of freelancers

> **In short**
> - **The problem:** after a few years of freelancers, the product works but nobody understands all of it. Every change is slower, riskier and more expensive than it should be, and the business keeps paying for people to re-learn the same code.
> - **What I do about it:** hire when the bottleneck is ownership rather than hours, make the first hire a senior generalist, and prepare the accounts, code and handover before they start so their first months build a map instead of a rewrite.
> - **Who this is for:** founders and owners of WordPress, WooCommerce or Laravel products who have relied on freelancers and are deciding whether, and how, to bring engineering in-house.

The pattern I see most often looks like this. A product was started by one freelancer, extended by a second, and patched by a third when the first two moved on. Each did reasonable work for the brief they were given. The site takes orders, the admin mostly works, and the founder has a folder of invoices and a shared password document.

Then something ordinary goes wrong. A payment plugin update breaks a custom checkout field. The freelancer who wrote that field is unavailable, the current one has never opened that part of the code, and the hosting account is in someone's personal email. A two-hour fix turns into a week of archaeology.

Nothing in that story requires a bad freelancer. It is what happens when a product that keeps changing is built by people who are paid per task. The work gets done; the understanding leaves with each person.

## The time to hire is when ownership is the bottleneck, not hours

Founders usually ask "do we have enough work for a full-time engineer?" That is the wrong first question. Plenty of products have forty hours of work a week and are well served by freelancers, because the work is well-defined and the system is simple.

The better question is: **who is responsible for this system next month, and do they know why it works?** I look for a few signals that the answer has become "nobody":

- **Briefs keep getting longer.** You spend more time explaining context to each new freelancer than they spend on the change.
- **Estimates include re-learning.** Quotes come back with a line for "familiarizing with the codebase", every time, from the same people.
- **Fixes break unrelated things.** A change to shipping rules affects tax, or a new field breaks an export, because no one holds the whole picture.
- **Nobody says no.** Every plugin request is installed and every feature is built, because a freelancer's job is to deliver the ticket, not to question the roadmap.
- **Revenue runs through custom code.** Checkout logic, subscriptions, integrations with an ERP or accounting tool. Bugs here cost orders, not pixels.

If two or three of these are true, you are already paying for ownership. You are just paying for it badly: in delays, duplicate work and incidents instead of in a salary.

I wrote about the agency side of this decision in [hiring a senior WordPress engineer vs an agency](/article/senior-wordpress-engineer-vs-agency/). The argument is the same here. Freelancers and agencies are good at deliveries. A product that changes every week needs an owner.

## Make the first hire a senior generalist, not a junior and not a specialist

The most expensive mistake I see is hiring a junior developer first because the budget is tight. A junior engineer can be excellent, but they need someone to learn from and someone to review their decisions. As the only engineer, they inherit a codebase nobody understands, with nobody to ask. They either freeze or rewrite, and both are costly.

The second mistake is hiring a narrow specialist: a strong React developer for a product whose real complexity is in PHP payment hooks, or a DevOps person for a codebase that needs product decisions.

The first in-house engineer has a strange job description. They need to:

- read unfamiliar code written in several styles and decide what to keep;
- own deploys, hosting, backups and access, at least until there is someone else;
- talk to the founder in business terms ("this change risks checkout for a day") rather than technical ones;
- push back on scope, and explain why;
- eventually help hire and onboard the second engineer.

That is a senior generalist in your main stack. For most of the products I work around, that means someone comfortable across PHP, WordPress or Laravel, enough JavaScript to own the admin and front end, and enough operations to keep production healthy. I have spent my own career in that overlap, owning the Paysera WooCommerce gateway plugin end to end and core SureCart engineering at Brainstorm Force, and the work that mattered most was rarely writing the first version. It was knowing the system well enough to change it safely for years.

Senior does cost more. But one senior engineer who understands the whole system usually replaces a lot of freelance hours spent re-learning, and the gap shows up within months, not years.

## Get the accounts and code under company control before day one

A new hire should not spend their first two weeks asking for passwords. Before anyone starts, I want the business to own, under company accounts rather than personal ones:

- the domain registrar and DNS;
- hosting, servers and any cloud accounts;
- every code repository, ideally consolidated into one organization;
- payment gateway, email delivery and analytics accounts;
- the admin logins for the live site, with named accounts rather than a shared "admin" user.

This is also the moment to find out what you do not have. It is common to discover that one plugin only exists as a zip on the live server, or that a custom theme was edited directly on production and never committed anywhere. Better to learn that now, with the freelancer who did it still reachable, than in the new engineer's third week.

If you can, ask the current freelancers to put whatever they have into a repository, even if it is untidy. A messy repository with history is worth far more than a clean description of code that only exists on a server.

## Interview on your real system, not on puzzles

Generic coding tests tell you whether someone can write code. You need to know whether they can take over yours.

The interview I recommend for this role has three parts:

1. **A walkthrough of a real piece of your product.** Share a part of the codebase (under an NDA if needed) and ask the candidate to explain what it does and what worries them. Good candidates find the fragile parts quickly and describe them calmly. Weak ones either praise everything or want to rewrite everything.
2. **A business-framed trade-off.** "We want to add a second currency before the holiday season. What do you need to know before giving me an estimate?" Listen for questions about the payment gateway, tax, refunds and testing, not just the code.
3. **A small paid task.** A real, bounded change from your backlog, paid at their rate. You learn how they communicate, how they test, and how they leave the code, which tells you more than any whiteboard.

Throughout, I listen for whether they say "I don't know yet" and "I'd want to check before changing that". In a codebase built by several people over years, that caution is a skill, not a weakness.

## Pay your best freelancer to hand over, not to disappear

Founders sometimes end every freelance relationship the week the new engineer starts, partly to save money and partly out of awkwardness. That throws away the only people who know why things are the way they are.

A better approach is to keep the most knowledgeable freelancer on a short, paid handover arrangement:

- a few recorded walkthrough calls on the areas they built;
- answers to the new engineer's questions for an agreed period;
- one or two changes made as a pair, with the new engineer driving.

This is a small cost against the alternative, which is the new hire reverse-engineering the same decisions alone. Be explicit that the handover is paid and time-boxed. Freelancers are generally happy to do it when it is treated as real work rather than a favor.

## The first 90 days should produce a map, not a rewrite

Almost every senior engineer who joins a freelancer-built product wants to rewrite it. Sometimes they are right eventually. In the first three months they are almost always wrong, because they do not yet know which odd-looking code exists for a good reason.

What I expect from the first in-house engineer early on:

- **A written map of the system.** What runs where, which plugins or packages matter, where the custom code lives, how deploys happen, what is backed up. My [first-week audit routine for a legacy WordPress codebase](/article/first-week-legacy-wordpress-codebase-audit-routine/) is roughly the shape of it.
- **A safe path to production.** Version control for everything, a staging environment that resembles live, and a deploy that does not involve uploading files by hand.
- **A short risk list, ranked by business cost.** Not "the code is messy", but "the checkout customization has no tests and runs on every order".
- **Small, visible improvements.** Fixing the export that has annoyed support for a year buys more trust than a refactor nobody can see.

At the end of that period, the founder and the engineer should be able to have a sensible conversation about whether anything needs rebuilding, with evidence on the table.

## When to keep freelancers instead

Hiring in-house is not always the right move, and I would rather a founder wait than hire for the wrong reason.

- **The product is stable.** If the site changes a few times a year and revenue does not depend on custom logic, a reliable freelancer on a small retainer is often the better deal.
- **There is no steady work after the backlog.** A big burst of work followed by quiet months fits an agency or a freelance team, not a salary.
- **You cannot give the role authority.** If every technical decision will still be made by the founder, a senior engineer will be frustrated and leave. Hire when you are ready to let someone own the system.
- **The money only covers a junior.** In that case a part-time or fractional senior engineer who owns architecture and review, with freelancers doing the work, is often safer than a solo junior hire.

There is also a real cost to going in-house: one person is one person. Holidays, illness and resignation all become risks to the business. The answer is not to avoid hiring; it is to make documentation, access and handover part of the role from the start, so the knowledge you are finally collecting does not just move into a different head. I wrote about that side in [onboarding an engineer onto a plugin codebase in two weeks](/article/onboarding-engineer-plugin-codebase-two-weeks/).

## What I check on a project like this

1. Can you name, today, the person who is responsible for the system next month and knows why it works?
2. Are the domain, hosting, repositories and payment accounts owned by the company, not by an individual?
3. Does every piece of custom code exist in a repository with history, not only on the live server?
4. Is the first hire a senior generalist in your main stack, with the authority to say no?
5. Did the interview use a real part of your codebase and a small paid task, not generic puzzles?
6. Is the most knowledgeable freelancer paid for a time-boxed handover with recorded walkthroughs?
7. Are the first 90 days scoped to a system map, a safe deploy path and a ranked risk list, with no rewrite planned yet?
8. Is documentation part of the new engineer's job from week one, so the knowledge does not leave with them later?

Freelancers are a sensible way to start a product, and many businesses should never move beyond them. But once revenue runs through custom code and every change starts with someone re-learning the system, you are already paying for ownership, just in the most expensive form. The first in-house hire fixes that only if it is the right person, a senior generalist with real authority, walking into a codebase and set of accounts the business actually controls, with time to understand before they rebuild. Get those three things right and the second hire, and every one after it, becomes much easier.
