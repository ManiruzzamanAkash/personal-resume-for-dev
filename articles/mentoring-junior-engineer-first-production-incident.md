---
title: "Mentoring a junior engineer through their first production incident"
slug: mentoring-junior-engineer-first-production-incident
date: 2026-12-16
category: Career
excerpt: "A junior engineer's first production incident either teaches them to debug calmly under pressure or teaches them to hide mistakes. Here is how I mentor someone through it: roles, the first hour, the fix and the review afterwards."
readTime: 11 min
tags: [mentoring, incident-response, engineering-leadership, junior-engineers, postmortem, senior-engineer, team-growth]
---

# Mentoring a junior engineer through their first production incident

> **In short**
> - **The problem:** the first time a junior engineer's change breaks production, the team usually rushes past them to fix it. Customers get their orders back, but the engineer learns that incidents are something seniors handle and mistakes are something you keep quiet about. The next incident gets reported later, and costs more.
> - **What I do about it:** keep the junior engineer in the incident with a clear, real role, take the decisions that carry risk myself, and run a blameless review afterwards where they lead the write-up.
> - **Who this is for:** tech leads and engineering managers growing junior engineers on live products, and founders who want a team that reports problems early instead of hiding them.

The pattern I see most often goes like this. A junior engineer merges a change on a Thursday afternoon. An hour later support reports that checkout is failing for some customers. A senior engineer notices the timing, opens the diff, reverts it, and posts "fixed" in the channel. Total time to recovery is good. The junior engineer watched the whole thing from the side, found out from a chat message that their code was the cause, and went home feeling like the person who broke checkout.

Nothing about that response was technically wrong. The revert was the right call. But the team spent its best teaching moment of the quarter on speed alone, and the lesson the junior engineer took away was not "this is how we debug production." It was "don't be the one whose name is on the diff."

Over the years I have mentored engineers on plugin architecture and code review at Brainstorm Force, and built the onboarding and pairing path for junior engineers at weDevs. A first incident is where much of that mentoring either sticks or falls apart. This is the approach I use.

## The goal is recovery first and a calmer engineer second

I want to be clear about the order. Customers come first. If teaching would slow the recovery in any way that matters, the teaching waits. Nobody should be learning on a live payment outage at the cost of merchants' revenue.

But in most incidents the two goals do not compete. There is a window of a few minutes to an hour where the cause is being found, the fix is being chosen, and someone needs to watch the logs, talk to support and write down what happened. Those are real jobs. A junior engineer can do several of them well, and doing them is how they learn what an incident actually looks like from the inside.

The question I ask at the start is not "should the junior be involved?" It is "which part of this can they own without putting customers at more risk?"

## Give them a real role, not a seat in the audience

Watching a senior engineer type is not participation. In the first few minutes I give the junior engineer one specific job, out loud, in the incident channel so everyone knows who is doing what. The ones that work best for a first incident:

- **Timeline keeper.** Write down every observation and action with a timestamp: "14:05 support reports failed checkouts", "14:12 error rate in logs rising since 13:40 deploy." This sounds small. It is the single most useful document after the incident, and it forces them to follow the whole response.
- **Log and metrics reader.** Watch the error logs, the payment gateway dashboard or the queue, and report what changes. "Errors stopped at 14:20 after the revert" is exactly what the person making decisions needs to hear.
- **Reproducer.** Try to reproduce the bug on staging or locally while someone else handles the live system. This is often how the root cause gets found, and it is safe because it never touches production.
- **Support liaison.** Relay what customers are seeing and confirm when it is fixed from their side.

What I do not hand over in a first incident: the decision to roll back, anything that writes to production data, and anything touching payments, refunds or webhooks directly. Those stay with the most experienced person on the call. That is not a statement about the junior engineer's ability. It is the same rule I would follow for a senior engineer who joined last month.

## Say the blameless part out loud, early

The junior engineer will usually figure out quickly that their change is involved. That is the moment their attention splits between fixing the problem and worrying about what people think. If nobody says anything, the worry wins.

So I say it directly, early, and in the channel rather than in a private message: "Looks like the 13:40 deploy. That's a process gap, not a person problem. Let's get it rolled back and then figure out why review and tests didn't catch it."

Three things are happening in that sentence. It names the likely cause without naming a person. It moves straight to action. And it frames the real question as "why did our safety nets miss this?", which is the correct question anyway. A change that breaks checkout went through code review, CI and a deploy. If all of those passed it, the system had at least three chances to catch it, and the author was only one of them.

This only works if it is true for everyone. If the team is blameless with juniors but sharp with seniors, or the other way round, people notice. It has to be the default for every incident.

## Narrate your reasoning while you decide

The most valuable thing a junior engineer can get from an incident is not the fix. It is watching how an experienced engineer decides under pressure. That reasoning is invisible unless you say it.

So while I work I think out loud, briefly:

- "I'm going to revert rather than patch forward, because the revert is one known-safe step and a patch is new code nobody has reviewed."
- "Before I revert, I'm checking whether this release ran a database migration. If it did, rolling back the code alone could leave the schema and the code out of step."
- "Error rate is back to normal, but I'm waiting ten more minutes before calling it, because the failing path only runs on some payment methods."

Each of these teaches a rule the junior engineer will use for years: prefer the smallest safe step, check what a rollback actually undoes, and do not declare victory on the first good graph. None of it slows the response down. It just makes the thinking visible.

## Let them write the fix, with you reviewing

Once the immediate damage is stopped, there is usually a second, calmer phase: the proper fix that replaces the revert. This is where I hand more over.

If the root cause sits in code the junior engineer wrote, I usually ask them to write the real fix, with a test that fails before the fix and passes after it. I pair on it if they want, and I review it carefully, but they type it. Two things come out of that. The fix is written by the person who best understands the original intent of the change. And the engineer's last memory of the incident is "I fixed it and added the test that would have caught it", not "someone else cleaned up after me."

The review on that pull request matters. I keep comments specific and explain the reasoning behind any convention, the same way I would on a new hire's first pull request. I have written about [how I phrase review comments](/article/code-review-comments-that-make-a-team-faster/) so they teach rather than just correct.

## The review afterwards is where the real learning happens

Within a few days I run a short incident review. For a first incident I ask the junior engineer to draft the write-up from their timeline, and I edit it with them. The structure I use is simple:

1. **What happened**, in plain words a support lead or founder could read.
2. **Timeline**, from the notes they kept during the incident.
3. **Impact**: who was affected, for how long, and what it cost where that is known. No guessing at numbers that nobody measured.
4. **Why our safety nets missed it**: review, tests, staging, monitoring, deploy process. One honest line each.
5. **Follow-ups**, each with an owner and a date. Usually small: a missing test, an alert on the error rate, a checklist line for migrations.

Writing this teaches something code cannot: how to explain a technical failure to people who are not engineers, without hiding behind jargon or blaming anyone. That skill is a large part of what separates a mid-level engineer from a senior one, and I cover more of it in [what a senior engineer owns beyond writing code](/article/what-a-senior-engineer-owns-beyond-writing-code/).

The follow-ups are the part teams most often skip. An incident review with no owned actions is a meeting, not a fix. I track them like any other ticket and close the review only when they are done.

## Check in a week later, privately

Incidents leave a mark that does not show up in the review. A week later I have a short private conversation. Not about the bug, about the experience. How did it feel? What would they want to know next time? Is there part of the system they now feel nervous changing?

That last question is the important one. A common and quiet result of a first incident is that the engineer starts avoiding the area that broke, or starts over-asking for permission on every change. Both slow them down. If I see it, the fix is usually to give them a deliberate, well-supported change in that same area soon, so their confidence comes back with evidence behind it.

## When not to run it this way

This approach has limits, and I adjust it in a few cases.

- **Severe or security incidents.** A data leak, a compromised account or a payment double-charge is not a teaching exercise. The experienced people run it, the junior engineer may keep notes if it helps, and the mentoring happens entirely in the review afterwards.
- **When the team is already stretched.** If I am the only senior engineer awake and the incident needs my full attention, I give the junior engineer one simple job, usually the timeline, and skip the narration. Teaching that distracts the decision-maker is a bad trade.
- **When it is not really their change.** Sometimes the junior engineer's commit is the trigger but the cause is older: a missing index, a race condition, a third-party API change. Telling them "your change exposed an existing problem" is both kinder and more accurate, and the follow-ups should target the real cause.
- **Repeated incidents from the same gap.** Blameless does not mean consequence-free for the process. If the same kind of change keeps breaking production, the fix is structural: better tests, a required reviewer for that area, a staging step that actually mirrors production. It is not a talk with one engineer.

There is also a cost on the senior side. Running an incident this way takes more attention than reverting and moving on. For the first one or two incidents a person sees, I think that attention is well spent. After that, they should be taking more of the work themselves.

## What I check on a project like this

1. Does every incident start with named roles in the channel, including one for the most junior person present?
2. Are rollbacks, production data changes and payment actions reserved for the most experienced person on the call?
3. Is the "process gap, not a person problem" framing said early and applied the same way to everyone?
4. Does someone keep a timestamped timeline during the incident, not reconstructed from memory afterwards?
5. Is the proper fix shipped with a test that would have caught the original bug?
6. Does the incident review ask why review, tests, staging and monitoring missed it, one line each?
7. Does every follow-up have an owner and a date, and is the review closed only when they are done?
8. Has the engineer whose change was involved had a private check-in, and a supported chance to work in that area again?

A first production incident is one of the few moments when a junior engineer is paying full attention to how the team really works. If they spend it on the sidelines, they learn that incidents belong to seniors and that their name on a diff is a liability. If they spend it with a real job, a clear decision-maker narrating the trade-offs, and a review they help write, they learn to report problems early, debug calmly and fix the system rather than hide the mistake. The recovery time is about the same either way. The engineer you get afterwards is not.
