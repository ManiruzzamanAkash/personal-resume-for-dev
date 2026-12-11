---
title: "Onboarding a new engineer onto a plugin codebase in two weeks"
slug: onboarding-engineer-plugin-codebase-two-weeks
date: 2026-12-11
category: Career
excerpt: "New hires on a WordPress plugin team often spend a month reading code before they ship anything. Here is the two-week onboarding path I use: a working local setup on day one, a real merged fix in week one, and a map of the plugin's public contract."
readTime: 11 min
tags: [onboarding, mentoring, engineering-leadership, wordpress-plugins, senior-engineer, team-growth, hiring]
---

# Onboarding a new engineer onto a plugin codebase in two weeks

> **In short**
> - **The problem:** a new engineer joins a plugin team and spends three or four weeks "getting familiar with the code" before shipping anything. The company pays a full salary for a month of reading, and the new hire quietly starts doubting the decision to join.
> - **What I do about it:** give them a working environment on day one, a small real fix merged in the first week, and a guided map of the parts of the plugin other people depend on. Pairing and review do the rest.
> - **Who this is for:** tech leads and engineering managers hiring onto a long-lived WordPress or WooCommerce plugin, and founders wondering why new engineers take so long to become useful.

The version of onboarding I see most often goes like this. The new engineer gets repository access, a link to a wiki page last edited two years ago, and the advice to "look around and ask questions." They spend two days fighting a local setup that only works on one senior engineer's laptop. They read the main plugin file, follow a few `add_action` calls, and get lost somewhere between the REST controllers and a legacy `includes/` folder. By the end of the second week they have opened no pull requests and asked very few questions, because asking feels like admitting they are behind.

Nobody did anything wrong on purpose. The team was busy, and the new hire was trying to be self-sufficient. But "look around" is not a plan, and a plugin codebase is a bad place to wander. It has hooks fired from places that are hard to search for, database tables shared with add-ons, and backwards-compatibility promises that are invisible until you break one.

At weDevs I wrote the onboarding doc and pairing path that ramped more than six junior engineers onto plugins like Dokan and WP ERP, and at Brainstorm Force I have mentored engineers on plugin architecture and code review while working on SureCart. The shape below is what I have settled on. It is deliberately boring.

## Day one should end with the plugin running locally and a test passing

The first goal is not understanding. It is a working loop: change a line, reload, see the change, run a test. Everything else in onboarding depends on that loop, and every hour it takes to get there is an hour of the new hire feeling useless.

So before anyone joins, I make sure the repository can answer one question: "how do I get this running?" In practice that means:

- A single setup command or a short README section that works on a clean machine. For WordPress plugins, a containerized environment such as `wp-env` or a Docker Compose file removes most "works on my machine" problems.
- Seed data that makes the plugin look like a real store or site, not an empty install. A WooCommerce extension with zero orders hides most of its interesting code paths.
- A test command that passes on the main branch. If the suite is red or flaky, a new hire cannot tell whether they broke something.

The test I use for this is simple: the newest person who joined last time tries the setup on a fresh machine and fixes whatever breaks. Setup docs rot quietly, and the person who just suffered through them is the one most motivated to fix them.

## A real fix merged in week one matters more than a tour of the code

The fastest way to learn a codebase is to change it under supervision. I pick a first task before the engineer starts, with three properties:

1. **It is real.** A small bug or a missing edge case from the actual backlog, not a toy exercise. Shipping something users will see builds confidence that reading never does.
2. **It crosses one layer, not five.** A validation bug in a REST endpoint, a wrong label in a block, a missing capability check. Something where the fix touches one or two files and needs one test.
3. **It goes through the full pipeline.** Branch, commit, pull request, CI, review, merge, release notes. The point is to learn how work moves through the team, not just how the code is shaped.

I line up a second and third task of growing size so there is no gap after the first merge.

What I avoid is the "refactor something to learn it" first task. Refactoring code you do not yet understand in a plugin with third-party add-ons is how a new engineer accidentally removes a hook someone else depends on, and their first experience of the team becomes a revert.

## The plugin's public contract is the map a new engineer actually needs

A plugin has two kinds of code. Internal code can be changed freely as long as tests pass. Public contract code is anything other people's code relies on: hooks and filters, REST routes and their response shapes, database tables and option names, template files themes override, JavaScript events and global objects. Changing internal code is a normal day. Changing the contract can break sites you will never see.

New engineers cannot tell these apart by reading. A filter named `myplugin_order_total` looks like any other line, but if add-ons and customer snippets use it, renaming it is a breaking change. So in the first week I walk through the contract explicitly, usually in a one-hour pairing session:

- Where hooks are fired, and which ones are documented for third parties.
- Which REST routes are used by the plugin's own React admin versus external integrations.
- Which tables and options are shared with add-ons or read by other plugins.
- How deprecations work: the team's convention for `_deprecated_function()` or `_deprecated_hook()` notices, and how long old behavior stays around.

This is also the moment to explain the history behind the strange parts. Every long-lived plugin has a folder or a class that looks wrong. Usually it is there because of a compatibility promise made years ago. Saying "this looks odd because version two had to keep working for these customers" saves a new hire from spending a day trying to "fix" it.

If you want a deeper version of this audit for yourself, my routine for [the first week on a legacy WordPress codebase](/article/first-week-legacy-wordpress-codebase-audit-routine/) covers the same ground from the senior engineer's side.

## Pairing should be short, scheduled and led by the new engineer

Pairing is the most effective onboarding tool I know and also the easiest to get wrong. Two failure modes come up again and again: the senior engineer drives the whole time while the new hire watches, or pairing is "available whenever" and therefore never happens because the new hire does not want to interrupt.

What works better for me:

- **Scheduled, not on demand.** Two or three short sessions a week in the first two weeks, on the calendar. A fixed slot removes the cost of asking.
- **The new engineer drives.** They type, I navigate. It is slower, and that is the point.
- **Each session has one goal.** "Trace an order from checkout to the database." "Add a test for this endpoint." Open-ended pairing drifts into a lecture.
- **Questions get written down.** Every question a new hire asks that is not answered in the docs becomes a line in the onboarding doc. The next person gets a better start because this one asked.

On a remote team across time zones, I also make sure there is a named person to ask during the new hire's working hours. Async is good, but an engineer blocked for half a day waiting for an answer in another time zone loses more than a day of momentum.

## Code review is where the team's real standards get taught

Documentation explains what the team says it values. Review shows what it actually enforces. For the first few pull requests I review the new engineer's work myself, quickly, and with more explanation than I would give a colleague who has been around for years.

I review in the same order I use for everyone: boundaries first, then correctness, then style. For a new hire I add the reason to every comment that touches a team convention, such as "we always escape on output here because this template can be overridden by themes," so the comment teaches a rule rather than just fixing a line. I also label which comments block the merge and which are suggestions, so a first pull request does not turn into five rounds of feedback. I have written more about that in [code review comments that make a team faster](/article/code-review-comments-that-make-a-team-faster/).

The goal for the first review is a merge within a day or two. A new hire's first pull request sitting for a week sends a message about the team that no welcome email can undo.

## Week two is for ownership of something small

By the second week the new engineer has a working setup, a merged fix, and a rough map of the contract. Week two is about moving from "doing tasks" to "owning something." I give them a small, bounded area: a single integration, a block, a settings screen, a set of related bugs. They become the first person consulted about it, which is also the clearest signal to the team that the new hire is a peer, not a guest.

I end week two with a short conversation, not a performance review. What was confusing? What would they change in the onboarding doc? What do they want to work on next? Their answers feed directly into the next person's onboarding.

## When two weeks is the wrong target

This plan is a default, not a promise, and there are cases where I would not push for it.

- **Very junior engineers.** Someone new to WordPress or PHP needs time to learn the platform, not just the codebase. I keep the same structure but stretch it, and I give them smaller first tasks with more pairing.
- **Security-sensitive or payments code.** A new hire should not be the sole author of changes to payment flows, webhooks, or anything that touches money in their first weeks, however good they are. They can pair on it, but ownership comes later. Mistakes there cost real customers real money.
- **Codebases without tests.** If there is no test suite, a "real fix in week one" is risky, because nobody can tell what else it broke. In that case the first task is often to add tests around the area they will work in, which teaches the code and makes the next change safer. My take on [what to test in a WordPress plugin](/article/testing-wordpress-plugins-unit-integration-what-to-skip/) is a good starting list.
- **A team in the middle of a fire.** If the team is in an incident or a hard deadline, nobody has time to pair, and a new hire left alone will struggle. It is better to delay the start date or be honest that the first weeks will be slower than to pretend the plan is running.

There is also a trade-off on the team's side. Good onboarding costs senior engineers several hours a week for two weeks. That time is not free, and it is tempting to skip. In my experience it is the cheapest investment a team makes, because the alternative is a month of a new hire's salary spent on reading and a real risk that they leave.

## What I check on a project like this

1. Can a new engineer get the plugin running locally, with seed data, from the README on a clean machine?
2. Does the test suite pass on the main branch, and is the test command documented?
3. Are the first three tasks picked before the start date, each real and growing slightly in size?
4. Is the plugin's public contract written down: hooks, REST routes, shared tables and options, template overrides?
5. Are pairing sessions on the calendar for the first two weeks, with a named person available in the new hire's time zone?
6. Will the first pull request be reviewed and merged within a day or two, with labeled comments that explain team conventions?
7. Does the new engineer own a small, bounded area by the end of week two?
8. Is every unanswered question from this onboarding added to the doc for the next person?

Onboarding is not a welcome pack, it is an engineering task with a clear goal: get a new person from "has access" to "has shipped and owns something" as fast as is safe. On a plugin codebase that means a working loop on day one, a real merge in week one, an explicit map of the code other people depend on, and review that teaches the team's actual standards. None of it is clever. It just has to be done before the new engineer's first morning, not after.
