---
title: "Build or buy an LMS or membership plugin for WordPress?"
slug: build-vs-buy-lms-membership-plugin-wordpress
date: 2026-12-04
category: WordPress
excerpt: "Most WordPress course and membership businesses should buy the plugin and build only the parts that make them different. Here is how I decide what to buy, what to extend, and when a custom build is worth it."
readTime: 9 min
tags: [wordpress, lms, membership, build-vs-buy, subscriptions, elearning, founders, agency]
---

# Build or buy an LMS or membership plugin for WordPress?

> **In short**
> - **The problem:** a course or membership business has to choose between an off-the-shelf plugin and a custom build. Choose wrong and you either spend months rebuilding what a plugin already does, or you hit a wall a year in and pay for a migration while members wait.
> - **What I do about it:** I buy the commodity parts (access rules, lessons, quizzes, recurring billing), build only what makes the business different, and decide based on where the product is going, not on today's feature list.
> - **Who this is for:** founders and agencies planning a paid course, community or content membership on WordPress, before the first line of custom code is written.

The conversation usually starts with a feature list. "We need courses, drip content, quizzes, certificates, a members-only forum, monthly and yearly plans, and a dashboard for corporate clients to see their employees' progress." Someone has already compared five plugins, found that none does all of it exactly the way they want, and concluded that a custom build is the only option.

Six months later, the custom build has courses and logins, but certificates are half done, recurring billing has edge cases nobody planned for, and the launch date has moved twice. Meanwhile, a competitor launched on a stock plugin in three weeks and is already selling.

The opposite failure is just as common. A business installs a membership plugin, an LMS plugin, a forum plugin, a gamification plugin and four add-ons that glue them together. Two years later every update is a gamble, the admin is slow, and nobody can explain which plugin decides whether a member can see a lesson.

Neither outcome is caused by the build-or-buy choice itself. It is caused by making that choice once, for the whole product, instead of part by part.

## Most of an LMS is commodity, and you should not write it

Strip a course or membership site down and most of it looks the same everywhere:

- **Access rules.** Who can see which post, page, lesson or download, and for how long.
- **Content structure.** Courses, sections, lessons, drip schedules, prerequisites.
- **Assessment.** Quizzes, grading, completion tracking, certificates.
- **Billing.** One-time purchases, recurring plans, trials, failed renewals, cancellations.
- **Member accounts.** Profile, purchase history, password resets, "my courses".

WordPress has mature, actively maintained plugins for all of this. On the LMS side there are options like LearnDash (paid), and LifterLMS and Tutor LMS (free cores with paid add-ons). On the membership side there are MemberPress, Paid Memberships Pro, and WooCommerce Memberships, which pairs with WooCommerce Subscriptions for recurring billing. Each of them has already met the edge cases your custom build has not: the member whose card expired mid-course, the refund after a certificate was issued, the lesson that must unlock seven days after enrollment even if the member changes time zones.

Billing deserves its own warning. Recurring payments look simple on a whiteboard and are full of traps in production: proration, retries, dunning, month-end renewal dates. I have worked on subscription billing as part of SureCart's core engineering, and I covered the traps in [subscription billing edge cases](/article/subscription-billing-edge-cases-proration-failed-renewals-dunning/). The short version is that very few course businesses gain anything by owning that code themselves.

## Your differentiator is the only thing worth building

The question I ask a founder is not "what features do you need?" It is "what will members pay you for that they can't get elsewhere?"

The answer is almost never "a quiz engine". It is usually one of these:

- **A specific learning experience.** Cohort-based courses with live sessions, spaced repetition, or practice that adapts to the learner. I worked on this kind of problem with DMWords, a language-learning platform built around roughly 1,000 essential words for people settling in a new country, where the learning flow was the product.
- **A specific buyer.** Companies buying seats for employees, with a manager dashboard, invoices and seat reassignment. That is a B2B product sitting on top of an LMS.
- **A specific content model.** Content that is generated, personalized, or tied to data the member brings in.
- **Integration with a system the business already runs.** A CRM, an HR system, an existing app with its own user accounts.

That part is worth custom code, because it is what the business competes on. Everything around it should come off the shelf, so the custom work stays small enough to finish.

In practice, that usually means a stock plugin plus one custom plugin that owns the differentiator and talks to the stock plugin through its hooks and functions. The custom plugin never edits the vendor's files and never writes directly to the vendor's database tables, so the vendor can ship updates without breaking it.

## Extend a plugin through its public surface, not its internals

"Buy" rarely means "install and walk away". The important decision is how you extend what you bought.

Before choosing a plugin, I read its developer documentation and source the same way I would review a pull request. I look for:

- **Hooks around the events I care about.** Enrollment, completion, access granted, access revoked, payment failed. If I need to run code when a member finishes a course and there is no action for it, I will end up polling or patching.
- **Functions or a REST API for checking access.** "Can user X see lesson Y right now?" should be one call I trust, not a query I write against the plugin's tables.
- **Data stored in a predictable place.** Custom post types and documented tables are fine. Serialized blobs in a single option that grows with every member are a warning sign for performance later.
- **A changelog that respects compatibility.** Frequent breaking changes to hooks mean every update becomes a project.

A custom extension built on that public surface survives updates. One built on copied templates, private methods and direct SQL against the plugin's tables becomes a fork, and a fork is the worst of both options: you pay for the vendor and maintain the code anyway.

## Count plugins by responsibility, not by number

Stacking plugins is how "buy" goes wrong. The rule I use: one plugin owns each responsibility, and I can name it.

| Responsibility | Owned by |
| --- | --- |
| Who can see what | One membership or LMS plugin, never two |
| Taking money | One commerce or billing system |
| Course structure and progress | The LMS |
| The business-specific feature | Your custom plugin |

The failure I see most often is two plugins that both think they control access, for example an LMS with its own enrollment rules and a membership plugin restricting the same lessons. When a paying member gets locked out, nobody can tell which one said no. If two plugins overlap like that, pick one and switch the other's feature off, even if it means losing a nice-to-have.

The same applies to glue plugins whose only job is connecting two other plugins. Each one is another update to test and another place where data can fall out of sync. If you need three of them, the stack is telling you something. My [plugin audit checklist](/article/wordpress-site-needs-plugin-audit-not-another-plugin/) goes deeper on spotting that.

## A full custom build makes sense in a few specific cases

There are times I recommend building the whole thing, sometimes outside WordPress entirely:

- **Learning is the product, not the content.** If the business is an adaptive learning app, the "LMS" is the core engine and a plugin's data model will fight you at every step.
- **The audience is not website visitors.** If most learners will use a mobile app, an API-first backend (I would usually reach for Laravel) with WordPress as the marketing site is often cleaner than forcing an app onto a plugin's data.
- **Scale or compliance is unusual.** Very large concurrent cohorts, strict data residency, or audit requirements that a plugin cannot meet without heavy patching.
- **The membership is part of a larger platform.** If accounts, permissions and billing are shared with other products, the LMS should plug into that system, not own its own copy of the users.

In those cases, the honest estimate includes everything the plugin would have given you for free: admin screens for staff, refunds, reporting, email notifications, accessibility, and the edge cases above. That list is longer than most initial quotes assume.

## Trade-offs: what buying costs you

Buying is my default, but it is not free, and pretending otherwise leads to the plugin pile described earlier.

- **You inherit the vendor's data model.** Migrating from one LMS to another later means mapping courses, progress and enrollments between two different shapes. Plan for it to be painful, and keep your own records of anything critical, like who bought what.
- **You inherit their roadmap.** If the vendor is acquired, changes pricing, or deprioritizes the feature you rely on, you adapt on their schedule.
- **Performance is their design, not yours.** Some plugins run heavy queries on every page load to check access. That is fine at a few hundred members and can hurt at tens of thousands. Test with realistic data before launch, not after.
- **Licensing adds up.** An LMS, a membership plugin, add-ons and a theme each have their own renewal. Compare total yearly cost against the engineering time to build and maintain the same features, which is almost always larger.
- **Don't buy when the fit is under half.** If the core workflow your members use every day needs heavy customization, you are building anyway, just with extra constraints. That is a signal to revisit the custom option honestly.

## What I check on a project like this

1. Can the founder name, in one sentence, what members pay for that a stock plugin cannot provide?
2. Is each responsibility (access, billing, course progress, the differentiator) owned by exactly one plugin or module?
3. Does the chosen plugin expose hooks and an access-check function for every event the custom code needs?
4. Does any custom code edit vendor files, override vendor templates heavily, or query vendor tables directly?
5. Is recurring billing handled by a mature system with retries and dunning, not custom code?
6. Has the stack been tested with a realistic number of members, courses and enrollments?
7. Is there an exportable record of purchases and enrollments outside the LMS's own tables?
8. Is there a written plan for what happens if the main plugin has to be replaced?

The build-or-buy question for an LMS or membership site is really dozens of smaller questions, and almost all of them have the same answer: buy the parts that every course business needs, and spend engineering time only on the part that makes yours different. Choose plugins by how well they can be extended, keep one owner per responsibility, and save the full custom build for the cases where learning itself is the product. That way the business launches in weeks, not quarters, and still has room to become something a plugin could never be on its own.
