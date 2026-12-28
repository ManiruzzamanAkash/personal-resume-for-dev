---
title: "A small eval set that catches LLM feature regressions early"
slug: small-eval-set-catch-llm-feature-regressions
date: 2026-12-28
category: AI Engineering
excerpt: "LLM features break quietly: a prompt tweak or model change fixes one complaint and breaks three cases nobody re-checked. Here is the small eval set I keep next to the code, how I score it, and how it runs before every change ships."
readTime: 10 min
tags: [ai, llm, evals, testing, prompt-engineering, ci, saas, quality]
---

# A small eval set that catches LLM feature regressions early

> **In short**
> - **The problem:** a feature built on a language model can get worse without any code changing. A prompt edit, a model upgrade or a provider update fixes one complaint and quietly breaks answers that used to be right, and customers find out before the team does.
> - **What I do about it:** keep a few dozen real, labeled examples next to the code, check them with plain code wherever possible, compare every run against the last good one, and run the set before any prompt or model change ships.
> - **Who this is for:** product teams and engineers who already have an AI feature in production, or are about to, and want to change it without guessing.

The pattern is familiar. A customer reports that the support classifier sent a refund request to the "general questions" queue. Someone opens the prompt, adds a line about refunds, tries the customer's message, and it works. The change ships the same afternoon.

A week later the billing team notices that subscription cancellations are landing in the refund queue. Nobody connects it to the prompt change, because nobody re-ran the cancellation examples. Nobody had them written down.

Ordinary code has unit tests for this. LLM features need the same, but the usual habits don't fit: output varies between runs, "correct" is sometimes a judgment, and the thing most likely to change isn't your code. What fits is an eval set: a small collection of real inputs with what must be true about each output, run as a check. Eval-driven prompt tuning is part of how I work every day, and this is the shape I keep coming back to.

## Thirty real cases beat a thousand synthetic ones

The first instinct is to generate hundreds of test inputs with a model. I don't start there. Synthetic inputs are clean and close to what the prompt author imagined, which the feature already handles. Real inputs are messy: two questions in one message, an order number pasted into the wrong place, half English and half another language, a customer who is angry about something unrelated.

So I start with thirty to fifty cases taken from real traffic or, before launch, from the inbox, logs or forms the feature will read. I pick them on purpose:

- **The common cases**, in rough proportion to how often they happen, so the set reflects real use.
- **The expensive mistakes**, where a wrong answer costs money or trust: refunds, cancellations, anything legal or medical.
- **The near-misses**, inputs that look like one category but belong to another. "Cancel my order" and "cancel my subscription" are the classic pair.
- **The should-refuse cases**, where the right output is "I don't know" or "send to a human."

Each case gets a short note saying why it is in the set. Six months later, that note is what stops someone deleting a case that looks redundant.

## Each case states what must be true, not the exact output

A test that compares the model's answer to a stored string will fail on every rewording and teach the team to ignore it. Instead, each case records the properties that matter. For a classifier that sorts store support messages and pulls out an order number, a case file in JSON Lines (one JSON object per line) looks like this:

```json
{"id": "refund-001", "input": "I was charged twice for order 10422, please refund one", "expect": {"category": "refund", "order_id": "10422"}, "why": "double charge, common"}
{"id": "cancel-sub-003", "input": "Please stop my monthly box, I'm moving abroad", "expect": {"category": "subscription_change", "order_id": null}, "why": "near-miss with refund"}
{"id": "handoff-007", "input": "Your courier broke my door and I want to speak to a manager", "expect": {"category": "human", "must_not_contain": ["refund approved"]}, "why": "judgment call, never auto-answer"}
```

The expected values are facts about the output: which category, which order number, which phrases must never appear. They survive rewording, and a non-engineer can review them, which matters because the support lead or product owner often knows the right answers better than the engineer.

## Check with code first, and grade with a model only what code can't

Most of what matters in an LLM feature can be checked by ordinary code. Did it return valid JSON? Is the category one of the allowed values? Is the order number exactly the one in the input? Is the answer under the length limit? Does it cite a source that actually exists? These checks are fast, free and never flaky.

```ts
type Expect = { category?: string; order_id?: string | null; must_not_contain?: string[] };

function check(output: string, expect: Expect): string[] {
  const failures: string[] = [];
  let parsed: { category?: string; order_id?: string | null; reply?: string };

  try {
    parsed = JSON.parse(output);
  } catch {
    return ['output is not valid JSON'];
  }

  if (expect.category !== undefined && parsed.category !== expect.category) {
    failures.push(`category: expected ${expect.category}, got ${parsed.category}`);
  }
  if (expect.order_id !== undefined && parsed.order_id !== expect.order_id) {
    failures.push(`order_id: expected ${expect.order_id}, got ${parsed.order_id}`);
  }
  for (const phrase of expect.must_not_contain ?? []) {
    if ((parsed.reply ?? '').toLowerCase().includes(phrase.toLowerCase())) {
      failures.push(`reply contains forbidden phrase "${phrase}"`);
    }
  }
  return failures;
}
```

Some things code can't judge: is the reply polite, does it actually answer the question, does it stay faithful to the source document. For those I use a second model as a grader, often called "LLM-as-judge," with a narrow rubric that asks a yes-or-no question per property rather than a score out of ten. Before I trust the grader, I grade a sample by hand and compare. If the grader and I disagree often, the rubric is wrong, and the grader's numbers mean nothing until it is fixed.

If code checks cover the properties that cost money, the model-graded part can be smaller and run less often.

## Pin the model and write down what changed

An eval result only means something if you know what produced it. Each run records the prompt version, the exact model ID and the main parameters next to the scores.

Pinning the model ID is the first defense against changes you didn't make. Providers differ in what an ID promises. Anthropic's documentation says that from the Claude 4.6 generation on, a model ID maps to one fixed snapshot and updated versions ship under a new ID, while some older models also have aliases that point to the latest snapshot. Even with a fixed ID, Anthropic notes that serving infrastructure can change and cause minor differences in behavior. OpenAI describes its `seed` parameter as a best effort at reproducible sampling and states that determinism is not guaranteed.

The practical result is the same either way: you cannot assume yesterday's behavior is today's. Pin the ID in config, never in scattered code, and re-run the set when you change it and on a regular schedule even when you don't.

## Run each case more than once, because one pass hides flaky behavior

A case that passes once may fail one time in five. That flaky case is often the most useful signal in the set, because it marks an input the prompt handles only by luck.

For the deterministic checks, I run each case three times and record how many passes it got, not just pass or fail. A case that goes from three of three to two of three after a prompt change is a regression, even if the overall pass rate barely moved. Three runs triple the cost of the set, so on a large set I do this only for the expensive-mistake and near-miss cases.

## Compare against the last good run, not against a perfect score

A new set rarely passes at 100 percent, and chasing that leads to prompts stuffed with special cases. What I gate on is change: no case that passed reliably in the last accepted run is allowed to start failing without someone looking at it.

The runner stores each run's results as a file in the repository or as a CI artifact. The report I want after a change is short:

- cases that newly fail, with the failure message,
- cases that newly pass,
- the overall pass rate before and after,
- the cost and average latency of the run.

A change that fixes the complaint and breaks two cancellation cases shows up in the first line, and the person making it decides with the evidence in front of them.

## Run it where prompts and models change, which is in review

The eval set belongs in the same pull request flow as the code. I keep prompts in files under version control, not in a database field someone edits in an admin panel, so a prompt change is a diff that can be reviewed and tested like any other.

In CI, the set runs when the prompt files, the model config or the code around the model call change, not on every commit. That keeps the bill predictable; the same spending caps I described in [adding AI features to a SaaS without a surprise API bill](/article/adding-ai-features-saas-without-surprise-api-bill/) apply to evals too, because a loop that re-runs a large set on every push is real money. A scheduled run, weekly or after a provider announcement, catches drift when nothing in the repository changed.

You don't need a framework to start. The runner above is a loop, a model call and a results file. When a team wants a ready-made tool, promptfoo is an open-source CLI and library for evaluating LLM apps that can run in CI. I still keep the cases themselves in a plain format the team owns, so switching tools later doesn't mean rewriting the set.

## Every production failure becomes a case

The set grows from real failures. Every thumbs-down, every handoff to a human that shouldn't have happened, every support complaint about a wrong answer is a candidate. The fix for the complaint and the new case land in the same pull request, the same way a bug fix comes with a test. This is the same habit I use for retrieval in [RAG over your own docs](/article/rag-over-your-own-docs-small-honest-architecture/), applied to any feature that calls a model.

Once a month, someone reads the set itself. Cases for features that no longer exist get removed, and labels that the business has since changed (a new refund policy, a renamed category) get updated. A stale label is worse than a missing case, because it fails correct answers and trains people to ignore red.

## Trade-offs: where a small eval set falls short

A few dozen cases catch regressions in what you already know about. They don't measure quality across everything users might send, and a green run doesn't mean the feature is good. For that you still need production monitoring and sampled human review.

Model-graded checks add their own error. The grader can be wrong in consistent ways, for example favoring longer answers, and it costs money on every run. I keep it to the properties code can't check and re-validate it against human grading when the rubric or grader model changes.

The set can also be overfitted. If every failure is fixed by adding a sentence to the prompt that names that exact case, the prompt turns into a list of exceptions and the set stops telling you anything about new inputs. When I see that happening, I hold back some cases that the person tuning the prompt doesn't look at, and check those separately.

And sometimes it isn't worth it yet. For an internal tool with a handful of users who can see and correct every output, a careful manual check before changes may be enough. The set earns its cost when outputs reach customers, move money, or change often.

## What I check before an LLM feature change ships

1. The eval set has 30–50 real cases, including near-misses and cases where the right answer is to refuse or hand off.
2. Each case records the properties that must be true and a one-line reason it exists.
3. Everything that can be checked by code (format, allowed values, extracted IDs, forbidden phrases) is checked by code.
4. Any model-graded check uses a narrow yes-or-no rubric that has been compared against human grading.
5. The model ID and prompt version are pinned in config and recorded with every run.
6. The run is compared against the last accepted run, and newly failing cases are listed by name.
7. The set runs in CI when prompts, model config or the surrounding code change, plus on a schedule.
8. Every production failure that gets fixed adds a case in the same pull request.

My verdict is that the eval set is the unit test suite an LLM feature is otherwise missing, and it doesn't need to be big or clever to pay for itself. Thirty real cases, checked mostly by plain code and compared against the last good run, turn "I tried a few messages and it looked fine" into a diff the whole team can review. The teams I see struggle with AI features usually don't have a worse model or a worse prompt. They change things without any way of knowing what they broke.
