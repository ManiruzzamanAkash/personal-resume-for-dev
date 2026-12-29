---
title: "Writing a blameless postmortem a client will actually read"
slug: blameless-postmortem-client-will-read
date: 2026-12-29
category: Career
excerpt: "Most incident write-ups sent to clients are either engineering notes they can't read or vague apologies they can't trust. Here is the shape I use: impact first, plain-language cause, owned fixes with dates, and nothing guessed."
readTime: 11 min
tags: [postmortem, incident-response, client-communication, agency, freelancing, senior-engineer, engineering-leadership]
---

# Writing a blameless postmortem a client will actually read

> **In short**
> - **The problem:** after an outage, the client gets either a page of engineering notes they can't follow or a two-line apology that explains nothing. Either way they stop trusting the team a little, and the next estimate or renewal gets harder.
> - **What I do about it:** send a short holding note the same day, then a one-to-two page write-up that leads with what the client lost, explains the cause in plain words, owns the fix with named actions and dates, and marks clearly what is measured and what is still unknown.
> - **Who this is for:** agencies, freelancers and senior engineers who run sites or products for clients, and founders who want to know what a good incident report looks like.

The checkout was down for part of an afternoon. The team found the cause, rolled back, and the store is selling again. Now the client wants to know what happened, and someone has to write it.

The failure I see most often is not a bad fix. It is a bad write-up. One version is the internal incident notes pasted into an email: stack traces, a deploy hash, "the transient in the object cache wasn't invalidated." The client reads two lines and understands nothing. The other version is the opposite: "We experienced a minor technical issue which has now been resolved. We apologize for any inconvenience." The client knows that is not the whole story, and now wonders what else is being smoothed over.

Both versions cost more than the outage. The write-up decides whether the client still believes the team the next time it says "this is safe to ship."

## A client postmortem is a trust document, not a technical record

An internal incident review and a client postmortem share the same facts, but they have different jobs. The internal one exists so the team stops the same failure happening again. I have written about [running that internal review with a junior engineer](/article/mentoring-junior-engineer-first-production-incident/), and that document should exist first.

The client version exists so the person paying for the work can answer three questions, usually for someone above them:

1. What did this cost us?
2. Do these people understand why it happened?
3. Is it less likely to happen again, and how will I know?

Everything in the client write-up should serve one of those questions. Anything that doesn't, such as the debugging story, the false leads or the internal ticket numbers, stays in the internal review.

## Send a holding note within hours, and the full write-up within days

Silence after an incident reads as either panic or hiding. So the first message goes out the same day, even if the cause isn't fully known yet. It is short:

- what was affected and roughly when, in the client's time zone;
- that it is resolved, or what is still being worked on;
- when they will get the full write-up.

That last line matters most: it turns an anxious client into one waiting for a known thing. Then the write-up has to arrive on that day. Missing a deadline you set yourself, right after an incident, undoes most of the goodwill the holding note bought.

I don't try to explain the cause in the holding note unless it is certain. A guessed cause that later turns out wrong is worse than "we're confirming the cause and will explain it in the write-up."

## Lead with impact in the client's units, not yours

Engineers naturally start with what broke. Clients want to start with what it cost.

So the opening describes impact in the units the client already tracks: orders, customers, sign-ups, hours of support time, revenue where it is actually known. "Checkout failed for card payments between 14:10 and 15:05. Orders paid by bank transfer were not affected" is useful. "The payment service returned 500 errors" is not, even though it is the same fact.

Two rules keep this section honest:

- **Measured and estimated numbers are labeled differently.** "Order logs show 0 card orders in that window; the same hour last week had a typical volume" is a measurement plus a comparison. "We estimate about N lost orders" is an estimate, and should say how it was made. If nobody can measure it, the write-up says that instead of inventing a figure.
- **Nothing is rounded down to sound better.** If the impact was 55 minutes, it is 55 minutes, not "under an hour." Clients often have their own data, and a softened figure costs the whole document its credibility.

Working on a payment gateway used by thousands of EU merchants, as I did at Paysera, makes this very concrete. A merchant reading an incident note doesn't care which service failed. They care whether their customers were charged, whether money is missing, and whether they need to do anything.

## Explain the cause in one plain paragraph, then stop

The cause section is where engineers write too much. A client needs enough to see that the team understands the failure, not enough to debug it.

The test I use is whether a smart non-engineer could explain it to their own manager after reading it once. Something like:

> A plugin update changed how payment settings are saved. Our release checks tested new orders on the staging copy of the store, but not stores where payment settings had been saved before the update, which is every live store. On the live store, the card payment option loaded without its settings and rejected every card payment until we rolled the update back.

That paragraph names the trigger, names the gap in the safety net, and explains why it reached production. It uses no internal names, no code and no jargon that isn't explained in passing. If a technical detail is genuinely needed, I put it in a short appendix the client can forward to their own technical person.

## Blameless means no names, not no ownership

"Blameless" is a rule about people inside the team: the write-up talks about gaps in process, review and testing, not about who typed the change. It is the right rule, because a team that blames individuals learns to report problems late.

But blameless is easy to misread as "nobody is responsible." To a client, the team is one unit, and the team owns the outcome. So the language is "we released an update that…" and "our release checks didn't cover…", not "an update was released" or "a developer missed…". Passive voice in an incident report reads as hiding, and clients notice it.

The same goes for third parties. If the host had a network outage or a payment provider's API changed without notice, say so plainly, but then own the part you control: "the host's outage was outside our control; that our site had no fallback and no alert for it was not." A write-up that blames the vendor and stops there tells the client the team will be helpless the next time too.

## Every follow-up has an owner, a date and a way to verify it

The section clients read most carefully, after impact, is what happens next. This is also the section most write-ups get wrong, with lines like "we will improve our testing."

Each follow-up should be small enough to finish, and written so the client could check it:

| Weak follow-up | Strong follow-up |
| --- | --- |
| Improve testing | Add a release check that runs a test card payment on a copy of the live store's settings, before every plugin update. Owner: lead engineer. Done by 15 January. |
| Better monitoring | Alert the on-call engineer if no card order succeeds for 15 minutes during opening hours. Owner: lead engineer. Done by 8 January. |
| Review processes | Payment plugin updates go out on weekday mornings only, never before a sale. Effective immediately. |

Three to five follow-ups is usually right. More than that, and the list reads like the team is promising everything because it doesn't know what actually matters. Then I send a short note as each one is done. Almost nobody sends that note, and it rebuilds the most trust.

## Say what you need from the client, and what you still don't know

Two short sections finish the document.

**What we need from you.** Sometimes the client has to act: contact affected customers, check a few orders in the payment dashboard, or approve a change to the release schedule. If so, it goes in a clearly labeled section with a specific ask, not buried in the timeline.

**Open questions.** If part of the cause is still unconfirmed, say so and say when it will be confirmed. "We have not yet confirmed whether subscription renewals during that window were retried; we will confirm by Friday" is far better than either guessing or leaving it out. An honest open question is evidence the rest of the document is honest too.

## The shape, on one page

Put together, the client write-up I send looks like this:

1. **Summary:** three sentences covering what happened, the impact and the current status.
2. **Impact:** in the client's units, measured and estimated figures labeled.
3. **Timeline:** five to ten lines, client's time zone, from first sign to all-clear.
4. **Cause:** one plain paragraph, plus an optional technical appendix.
5. **What we've already done:** the immediate fix and anything already shipped since.
6. **Follow-ups:** each with an owner, a date and how it will be verified.
7. **What we need from you** and **open questions**, if there are any.

It should fit on one to two pages. If it runs longer, the extra length is usually the debugging story, which belongs in the internal review. The same plain-language discipline is what makes a [technical design doc a product manager can read](/article/technical-design-doc-a-product-manager-can-read/), and the habit transfers in both directions.

## When not to write a full postmortem

A formal write-up is not always the right response, and sending one for everything devalues it.

- **Small, contained issues.** A broken image on one page or a typo in an email template needs a two-line note that it is fixed, not a seven-section document. I keep the full format for incidents that affected customers, money or data.
- **Security incidents and data exposure.** If personal data may have been exposed, there can be legal notification duties with strict deadlines, and the client's legal or compliance contact should shape what is written and to whom. I write the technical facts, and I don't decide alone what goes out. This is also where careless wording can create liability, so the facts stay exact and the speculation stays out.
- **Contract and SLA disputes.** If the incident touches service credits or contract terms, the write-up should still be factual and honest, but it isn't the place to agree terms. That is a separate conversation with whoever owns the contract.
- **When the client wants a call first.** Some clients would rather hear it on a call. I do the call, then send the write-up anyway, so there is a record both sides agree on.

There is also a real cost: a good client postmortem takes a few hours of senior time, right when the team is tired. It is still the best-spent time of the incident, because it is the only part the client sees.

## What I check on a project like this

1. Did a holding note go out the same day, with a date for the full write-up, and did the write-up arrive by that date?
2. Does the write-up open with impact in the client's units, not with the system that broke?
3. Are measured and estimated figures labeled differently, with nothing rounded to look better?
4. Can a non-engineer read the cause paragraph once and explain it to their manager?
5. Is the language active and owned ("we released…"), with no individual named and no vendor blamed without owning our part?
6. Does every follow-up have an owner, a date and a way to verify it, and are there no more than about five?
7. Are "what we need from you" and open questions stated explicitly, with dates for answers?
8. Did a short note go out as each follow-up was completed?

An outage is the moment a client finds out what working with you is like when things go wrong, and the write-up is most of what they will remember. A page of engineering notes tells them you can't explain your own work. A vague apology tells them you won't. A short, plain, owned document, with impact first, an honest cause, dated follow-ups and the open questions said out loud, tells them the thing they actually need to hear: this team will tell me the truth, fix the system, and show me when it's done. That's the document that keeps the client after the incident.
