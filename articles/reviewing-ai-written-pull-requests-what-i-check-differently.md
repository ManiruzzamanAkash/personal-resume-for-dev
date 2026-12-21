---
title: "Reviewing AI-written pull requests: what I check differently"
slug: reviewing-ai-written-pull-requests-what-i-check-differently
date: 2026-12-21
category: AI Engineering
excerpt: "AI coding assistants write pull requests that look finished and pass CI, which is exactly why they slip bugs past review. Here is what I check differently on AI-written code, and how a team keeps a human accountable for every merge."
readTime: 10 min
tags: [ai-coding-assistant, code-review, ai-engineering, pull-requests, engineering-leadership, software-quality, claude-code]
---

# Reviewing AI-written pull requests: what I check differently

> **In short**
> - **The problem:** AI coding assistants produce pull requests that read cleanly, follow the house style and pass the tests. Reviewers relax, approve faster, and the bugs that get through are the expensive kind: wrong business rules, missing permission checks, and tests that prove nothing.
> - **What I do about it:** review the intent before the code, treat the tests as the first thing to check rather than the last, look for a short list of failure patterns AI-written code is prone to, and keep one named human responsible for every merge.
> - **Who this is for:** engineering managers and tech leads whose teams now ship assistant-written code, and founders deciding how much to trust it.

The pull request looks better than most. It has a tidy description, consistent naming, docblocks on every method and a green CI badge. It adds a "pause subscription" action to a billing admin. The reviewer reads it top to bottom, finds nothing to object to, and approves it in ten minutes.

Two weeks later support notices that paused subscriptions are still being charged. The new code set a `paused` status correctly, but the renewal job only skips subscriptions marked `cancelled`. The tests covered the admin action and asserted that the status changed. Nothing tested what happens on the next renewal, because nobody, human or machine, had asked that question.

This is the failure I see most often with AI-written pull requests. Not obviously broken code, but plausible code that solves the problem as literally described and misses the part of the system that was never in the prompt. I work with an AI coding assistant every day, and I have spent years mentoring engineers on code review at Brainstorm Force. The review habits that work for human-written code need adjusting for this. Here is how I adjust them.

## Polish is no longer evidence of care

With human authors, surface quality used to be a reasonable signal. An engineer who wrote clear names, a careful description and thorough docblocks usually also thought hard about edge cases. Reviewers learned, often without noticing, to trust tidy pull requests a little more.

That signal is gone. An assistant produces the same polish whether the logic is right or wrong. A confident description can describe what the code was meant to do rather than what it does. So the first thing I change is my own posture: a clean-looking AI-written pull request gets the same scrutiny as a messy one, and on business logic it gets more.

This is not distrust of the tool. It is recognizing that the reviewer is now the first person to think about the change in the context of the whole system. Often the author, if they prompted the change and skimmed the output, has not done that.

## Review the intent before you read the diff

On a human-written pull request I often start with the code. On an AI-written one I start with the question: what was this supposed to do, and what else in the system depends on that?

Before I open the diff, I want three things written down in the description, in the author's own words:

1. **The behavior change**, stated as a rule. "Paused subscriptions are not charged until resumed", not "added pause button."
2. **Where else this rule matters.** Renewal jobs, webhooks, reports, emails, the customer portal, the API.
3. **What the author verified themselves**, beyond CI passing.

If the author cannot write point two, the change is not ready for review, no matter how good the code looks. That list is where the paused-subscription bug would have been caught. Assistants are good at changing the code you point them at. They are much less reliable at finding the code you did not point them at, because it often is not in their context.

This is the same idea as writing a short [design doc a product manager can read](/article/technical-design-doc-a-product-manager-can-read/), scaled down to one pull request. Stating the rule in plain words exposes the gaps.

## Read the tests first, and assume they agree with the code

When the same assistant writes the code and its tests in one pass, the tests tend to encode the implementation rather than the requirement. If the code has a wrong assumption, the tests usually share it. Green CI then tells you the code is consistent with itself, which is not the same as correct.

So I read the tests before the implementation and ask:

- **Does a test fail if the business rule is broken?** If I mentally flip the key condition, would anything go red?
- **Are the assertions meaningful?** A test that asserts a response has status 200, or that a mocked method was called, often proves very little.
- **Is the important thing mocked away?** I see many AI-written tests that mock the exact collaborator the bug lives in, such as the payment gateway client, the database query or the permission check.
- **Is there an edge case test that was not in the prompt?** Empty input, a second call, a concurrent request, a currency with no minor unit, a user without the capability.

A useful habit, on changes that matter, is to break the code on purpose and run the tests. If removing the core condition leaves everything green, the tests are decoration. That takes two minutes and catches more than a long read of the implementation does.

## The failure patterns I look for in AI-written code

Human authors have their own recurring mistakes. AI-written code has a different set, and reviewing for them on purpose is faster than reading every line with equal attention.

**Missing authorization and validation.** A new WordPress REST route with `permission_callback` returning `true`, or a Laravel controller action that validates the request shape but never checks the user can act on that record. The code works perfectly for an admin, which is who tested it.

**Invented or outdated APIs.** A function, hook, config key or package method that looks right and does not exist in the version the project uses. Sometimes it existed in an older major version. Static analysis catches some of this; a quick check against the real docs or the vendor source catches the rest.

**Reimplemented helpers.** The assistant writes a new date formatter, money formatter or query builder because it did not see the one already in the codebase. Each copy is a future inconsistency. This is the most common DRY violation I see, and it is easy to spot if you know the codebase.

**Silent error handling.** A broad `try/catch` that logs and returns `null`, or a fallback default that hides a failure. It makes the happy-path demo work and turns real failures into wrong data.

**Over-engineering.** An interface, a factory and three classes for something a single function would do. Assistants often reach for patterns because they are common in the code they learned from, not because this problem needs them. Simple is easier to review, test and delete.

**Plausible but wrong domain logic.** Rounding before summing instead of after, treating a refund as a negative order, comparing dates in the server's timezone. These read fine and only fail on real data. I have written more about [the billing edge cases](/article/subscription-billing-edge-cases-proration-failed-renewals-dunning/) where this tends to show up.

**Unrelated changes.** Reformatted files, renamed variables or "improvements" outside the scope of the task. They bloat the diff and hide the real change. I ask for them to be removed or split out.

## Keep the pull requests small enough to actually review

Assistants make large changes cheap to produce. They do not make them cheap to review. A 1,500-line pull request generated in an afternoon still takes a human hours to understand properly, and in practice it gets skimmed.

I keep the same size limits for AI-written changes as for human ones, and ask for big work to be split into reviewable steps: the migration, then the service, then the UI. The rule is simple. If the author cannot explain every part of the diff in a short conversation, it is too big to merge, regardless of who or what typed it.

## One named human owns every merge

The most important rule is not technical. Every pull request has a human author who is accountable for it, and "the AI wrote that part" is never an answer in review or in an incident.

In practice that means:

- The author has read and can explain every line, including the parts they did not type.
- The author ran the change themselves, not just the test suite.
- The reviewer reviews it as that person's work, with the same expectations.

This keeps the incentives right. If authorship is shared with a tool, ownership quietly goes nowhere, and nobody feels responsible for the renewal job that kept charging paused subscriptions. The same principle sits behind how I think about [guardrails for AI agents that write to production data](/article/guardrails-ai-agents-write-production-data/): the tool can do the work, but a person signs for the result.

## Use the assistant on review too, but not as the approver

Assistants are genuinely useful on the reviewer's side. I use one to summarize a large diff, list every place a changed function is called, suggest edge cases to test, or explain an unfamiliar part of the codebase. That makes my review faster and more thorough.

What I do not do is let an automated review replace the human approval. An AI reviewer reading AI-written code tends to share its blind spots: neither knows about the renewal job that was never in context. Automated review comments are input for the human reviewer, not a substitute for one.

## Trade-offs and when to relax

All of this costs review time, and not every change deserves it.

**Low-risk code can move faster.** Internal scripts, test fixtures, copy changes, simple UI layout and throwaway prototypes do not need the full intent-first process. I review those the way I always have.

**High-risk code gets the full treatment.** Payments, refunds, authentication, permissions, data migrations, anything that deletes or bulk-updates records, and public APIs. On a SureCart-style billing codebase, that is a large share of the changes, which is fine. That is where the cost of a miss is highest.

**Review discipline can slow adoption.** If a team feels that AI-written code is punished with harsher review, people stop saying when they used the tool. That is worse than any single bug. The fix is to apply these checks by risk level, not by author, and to say so openly.

**Strong tests change the math.** On a codebase with good integration tests around the business rules, a reviewer can lean on CI more, whoever wrote the code. Investing in those tests is often a better use of time than more review effort, and it pays off for human-written code too.

## What I check on a project like this

1. Does the pull request state the behavior change as a rule, in the author's own words?
2. Has the author listed the other places in the system that depend on that rule, and checked them?
3. Do the tests fail if the core business condition is broken, and is the important collaborator really tested rather than mocked away?
4. Are permission checks and input validation present on every new route, action or endpoint?
5. Does every function, hook and config key used actually exist in the version the project runs?
6. Is there duplicated logic that already exists as a helper elsewhere in the codebase?
7. Is the diff small and scoped enough that the author can explain all of it in a short conversation?
8. Is one named human accountable for the merge, and did they run the change themselves?

AI coding assistants have made writing code cheaper, but they have not made understanding code cheaper, and review is where that understanding has to happen. The teams that get real value from these tools keep pull requests small, read tests before implementation, review by risk rather than by author, and make sure a person owns every merge. The code may be faster to produce, but the judgment about whether it belongs in production is still the reviewer's job.
