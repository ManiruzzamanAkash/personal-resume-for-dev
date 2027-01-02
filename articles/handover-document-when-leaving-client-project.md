---
title: "Writing a handover document when you leave a client project"
slug: handover-document-when-leaving-client-project
date: 2027-01-02
category: Career
excerpt: "When an engineer leaves a client project, the code stays but the knowledge walks out. Here is the handover document I write: access, how to deploy, what is fragile, what is unfinished, and who to call, tested by someone else before I go."
readTime: 10 min
tags: [handover, documentation, client-communication, agency, freelancing, senior-engineer, engineering-leadership]
---

# Writing a handover document when you leave a client project

> **In short**
> - **The problem:** when the engineer who knows a project leaves, the client keeps the code but loses the knowledge. The next person spends weeks rediscovering how to deploy, what breaks, and which half-finished work is safe to touch, and the client pays for all of it.
> - **What I do about it:** write a short, structured handover document before the last week, covering access, deploys, fragile areas, unfinished work and open decisions, then have someone else follow it while I am still around to answer questions.
> - **Who this is for:** freelancers and agency engineers rolling off a client project, agency leads who want a standard for it, and founders who want to know what a good handover looks like before someone leaves.

The last invoice is paid, the goodbye message is friendly, and the engineer moves on. Three weeks later the client's new developer tries to ship a small fix. The deploy script asks for an SSH key nobody has. The staging site is two months behind production. There is a branch called `new-checkout` with forty commits, and nobody knows whether it is abandoned or nearly done.

None of that is a code problem. The code is all there. What left was the knowledge around it: where things run, how they get there, and which parts bite.

I have written about the other side of this, [taking over a stalled project in the first 30 days](/article/rescuing-stalled-software-project-first-30-days/), where most of the first week goes into rebuilding exactly that missing knowledge. A good handover document turns those weeks into an afternoon. It is also one of the most visible signs of seniority a client ever sees, because it is the one deliverable written entirely for someone else's benefit.

## A handover is for the next person's first bad day, not their first good one

The mistake I see most often is a handover that describes the system as a tour: here is the architecture, here are the main modules, here is the folder structure. That is useful, but it is not what the next person needs first. They can read the folder structure themselves.

What they cannot work out from the code is what to do when something goes wrong. Production is throwing errors on a Friday evening. A payment webhook stopped arriving. The client says "it worked last week." The handover document should be written for that moment: the reader is stressed, the original engineer is gone, and they need to know where to look and what is safe to try.

So I write it in order of urgency, not in order of how the system is built. Access and recovery come first. The architecture tour comes last, and it is short.

## Access comes first, and it must be transferred, not described

The first section lists every account, credential and service the project depends on, and who owns each one. Hosting, domain registrar, DNS, email delivery, payment provider dashboards, error tracking, analytics, the code repository, CI, backups, any paid plugin or library license.

For each one I note three things:

- **Who owns the account.** Ideally the client, with the client's own email. If an account is in my name or my company's name, that is a risk to fix before I leave, not a line to write down.
- **Where the credential lives.** A shared password manager vault the client controls, never the document itself. A handover doc gets forwarded, pasted into tickets and attached to emails. Secrets in it will leak.
- **Whether I still have access after I go.** The answer should usually be no. I list what I am removing myself from and ask the client to confirm it is done.

The test for this section is simple: if I disappeared tomorrow, could the client log into everything without me? If the answer is no for any line, that line gets fixed before the document is finished.

## How to deploy and how to roll back, written as steps someone else has run

The second section is the deploy. Not "we use CI," but the actual steps: what triggers a deploy, where to watch it, how to tell it worked, and how to undo it.

Rollback matters more than deploy. A new engineer will eventually ship something broken, and the fastest way to lose a client's trust in the new person is a long outage while they work out how to go back. So I write the rollback as numbered steps, including the parts that are not code: whether the database needs restoring, whether caches need clearing, whether a payment provider's webhook URL changes between environments.

Then I note everything that is manual. Projects always have a few: a migration someone runs by hand, a cron job configured in a hosting panel rather than in the repository, a setting changed directly on production months ago. These are the things that break a first deploy, because the new person does not know they exist. If I can move them into code before I leave, I do. If I cannot, they go in this section in bold.

## The fragile list is the most valuable page in the document

Every project has parts that break in surprising ways, and the engineer who has been there a while knows them without thinking. This knowledge is the hardest to rebuild and the easiest to forget to write down, because it doesn't feel like documentation. It feels like folklore.

I keep a short list, usually five to ten items, each written as a warning with a reason. Typical entries look like this:

- "Don't update the payment gateway plugin without testing a real subscription renewal on staging. The last major update changed how saved cards are stored."
- "The product import job holds a lock for several minutes. Running it during business hours slows the admin."
- "Search results come from a cache rebuilt nightly. If the client says new products are missing from search, check the rebuild job before anything else."

Each item names the symptom a non-expert will see, not only the cause. The next engineer will meet these as client complaints, so that is how they should be indexed.

Working on payment integrations, such as the WooCommerce gateway plugin I owned end-to-end at Paysera, taught me that the fragile list is where money lives. The parts of a system that touch payments, renewals and refunds deserve a line each, even when they seem stable, because a mistake there is expensive and hard to undo.

## Unfinished work needs a status, not a branch name

A repository full of old branches is a guessing game. The handover lists every piece of work in progress and gives each one a clear status:

- **Done, not released:** merged or ready, with what is blocking release.
- **Half done, worth finishing:** what is left, roughly how big, and where the notes are.
- **Abandoned:** why, so nobody revives it by accident. I delete these branches myself, or tag them, rather than leaving them for the next person to judge.

The same goes for open decisions. If the client and I were halfway through choosing between two approaches, the document says what the options were, what I recommended and why, and what is still undecided. The next engineer should not reopen a settled question, and should not mistake an open one for settled.

This is also where I write down promises. If I told the client "I'll look into the slow order export next month," that promise doesn't disappear when I leave. It goes in the document so the client knows what they were expecting, and the next person knows what they are inheriting.

## Keep the architecture section to one page and point to the code

Only after all of that comes the tour. One page is usually enough: what the main parts are, where they run, how they talk to each other, and which external services they depend on. A simple diagram helps more than paragraphs.

I don't try to document every module. Code that is readable and tested documents itself better than prose that will go out of date within a month. Instead, I point to the places that explain themselves: the test suite, the main service classes, any existing design docs. When I wrote the onboarding doc and pairing path for new engineers at weDevs, the lesson was the same one I wrote up in [onboarding an engineer to a plugin codebase in two weeks](/article/onboarding-engineer-plugin-codebase-two-weeks/): people learn a codebase by doing small real tasks with a guide, not by reading a long description of it.

## A handover isn't finished until someone else has followed it

A document I have only checked myself is a draft. I know the system, so I fill gaps without noticing them. The only real test is someone else following it.

Ideally that is the incoming engineer. If one is already chosen, we spend a session where they run a deploy and a rollback on staging from the document alone, while I watch and say nothing unless they are stuck. Every time they ask a question, the answer goes into the document. If nobody has been hired yet, I ask someone at the client, or a colleague, to try the access section at least: log into each service with the credentials from the vault.

Timing matters. I start writing in the last two or three weeks, not the last two days, because the test session always reveals work: an account to move, a manual step to automate, a branch to clean up. Leaving it to the final day turns the handover into a list of problems instead of a set of fixes.

## Trade-offs and when not to do this

A handover document has costs, and it is not always the right tool.

- **It takes time the client may not want to pay for.** A thorough handover on a large project can take a few days. I raise it early, ideally when the engagement starts, so it is expected work and not a surprise at the end. If the client declines, I still do the access section anyway, because leaving a client locked out of their own services is not acceptable.
- **It goes stale.** The document is accurate on the day I leave and drifts from then on. I date it and say so at the top. The parts that age slowest, the fragile list and the decisions, are worth the most.
- **It is a poor substitute for overlap.** If the client can afford a week or two where the old and new engineers work together, that beats any document. The document then becomes the agenda for the overlap, not the replacement for it.
- **Small projects need less.** A brochure site with no custom code needs one page: accounts, hosting, how to update. Writing ten pages for it is a way of looking thorough, not being useful.
- **It cannot fix a project in bad shape.** If there are no backups, no staging site and no tests, the honest handover says that plainly, as risks, with the order I would fix them in. It doesn't dress up the state of things. I use the same rule as in a [client postmortem](/article/blameless-postmortem-client-will-read/): say what is measured, say what is unknown, and don't soften either.

## What I check before I leave a client project

1. Every account the project depends on is listed, owned by the client, and reachable from a vault the client controls.
2. My own access is removed, or there is a dated list of what I am removing and the client has confirmed it.
3. Deploy and rollback are written as numbered steps, and someone other than me has run both on staging.
4. Every manual step (hand-run migrations, panel-configured cron jobs, settings changed on production) is either moved into code or listed in bold.
5. The fragile list names five to ten areas, each with the symptom the client will report and the first place to look.
6. Every open branch and piece of work has a status: done, worth finishing, or abandoned and cleaned up.
7. Open decisions and promises to the client are written down with my recommendation and what remains undecided.
8. The document is dated, has a one-page architecture summary, and points to the code and tests rather than repeating them.

A handover document is the last piece of work I do on a project, and it is the one the client remembers longest. The code shows what I could build. The handover shows whether I cared what happened after I stopped being paid to care. I write it for the next engineer's worst day, have someone test it while I can still answer questions, and put access and recovery ahead of everything else. If the next person can deploy, roll back and find the fragile parts without calling me, the project was handed over. Otherwise it was only left.
