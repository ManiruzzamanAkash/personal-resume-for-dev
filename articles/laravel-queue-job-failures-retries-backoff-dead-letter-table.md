---
title: "Laravel queue failures: retries, backoff and the dead-letter table"
slug: laravel-queue-job-failures-retries-backoff-dead-letter-table
date: 2026-12-25
category: Laravel
excerpt: "Laravel's queue defaults retry too fast, give up too quietly and hide failures in a table nobody reads. Here is how I sort failures by kind, set tries, backoff and timeouts on purpose, and run failed_jobs as a real dead-letter queue."
readTime: 10 min
tags: [laravel, queues, failed-jobs, retries, backoff, php, saas, reliability]
---

# Laravel queue failures: retries, backoff and the dead-letter table

> **In short**
> - **The problem:** background jobs (emails, CRM syncs, invoice exports, payment follow-ups) fail quietly. Some get retried so fast they never had a chance. Others land in a table nobody reads, so customers notice the missing email or the unsynced order before the team does.
> - **What I do about it:** sort every failure into transient, permanent or unknown, and give each kind its own rule: wait and retry, fail at once, or stop after a few crashes. Then treat the `failed_jobs` table as a dead-letter queue with an owner, an alert and a written way to replay jobs safely.
> - **Who this is for:** Laravel teams whose queues matter to revenue or customer trust, and the tech leads who get asked why the job "just didn't run."

The typical version of this bug looks harmless in code review. A job pushes a new order to a CRM. The CRM rate-limits the request and returns a 429. The worker was started with `--tries=3` and the job sets no backoff, so all three attempts happen within a second or two, each one hitting the same limit. The job lands in `failed_jobs`. Nobody gets alerted. A week later sales asks why a batch of customers is missing from the CRM.

The opposite failure is just as common: a job that can never succeed, because the payload fails validation, gets retried for an hour, holding a worker and burying the failures that matter.

Neither is a Laravel bug. The tools are good; the defaults are generic, and generic defaults are wrong for jobs that talk to the outside world. Working on payment integrations at SureCart and gateway plugins at Paysera taught me that a retry policy is a product decision: you are deciding what happens to a customer's order when something breaks. So I write that policy down per job.

## A retry policy starts by sorting failures into three kinds

Before touching `$tries` I ask what can go wrong in the job and put each failure in one bucket:

- **Transient:** the call could succeed if you wait. Timeouts, connection resets, 429 rate limits, 502s and 503s, a lock held by another worker. These should be retried with a delay.
- **Permanent:** the same input will fail again however long you wait. A 422 validation error, a 404 for a record that was deleted, an authorization failure, a bug in your own mapping code. Retrying these only wastes time, so the job should fail on the first attempt with a clear reason.
- **Unknown:** an exception nobody expected. Retry a small, capped number of times, then fail so a human looks at it.

Most queue code treats all three the same, which is how both failures in the opening happen. Once the buckets are written down, the configuration follows from them.

## Defaults retry too fast for anything that calls an external API

Without settings on the job, the number of attempts comes from the worker's `--tries` flag. Leave it out and a job is attempted once. `--tries=0` means retry forever. The delay between attempts defaults to zero, so a failed job goes back on the queue and is picked up again at once.

For a job calling a third-party API, I set the policy on the job class so it travels with the code rather than living in a Supervisor config file:

```php
class SyncOrderToCrm implements ShouldQueue
{
    use Queueable;

    public $tries = 6;

    public $maxExceptions = 3;

    public $timeout = 30;

    public function __construct(public Order $order) {}

    public function backoff(): array
    {
        return [10, 60, 300];
    }
}
```

When the backoff is an array, Laravel waits 10 seconds before the second attempt, 60 before the third, and uses the last value, 300, for every attempt after that. That spreads six attempts over roughly fifteen minutes, long enough to ride out a short outage or a rate-limit window, and short enough that a real problem surfaces the same hour.

Settings on the job take precedence over the worker's command-line flags. That is what you want: the person who wrote the job knows its failure modes better than whoever wrote the process config.

The snippets use the property style from the Laravel 12 docs. The Laravel 13 docs show the same settings as class attributes, such as `#[Tries(6)]` and `#[Backoff([10, 60, 300])]`; the policy is the same.

## Cap the crashes, not just the attempts, when a job waits on something

`$tries` counts every attempt, including the ones where the job deliberately goes back on the queue. That matters as soon as you use `$this->release()`, rate limiting or the `WithoutOverlapping` middleware. The Laravel docs say plainly that releasing a job still increments its attempt count. A job that politely waits its turn five times can use up `$tries = 5` without ever throwing an error.

That is why the example sets two numbers. `$tries = 6` is the budget for attempts of any kind. `$maxExceptions = 3` is the budget for real crashes: after three unhandled exceptions the job fails, even if attempts are left. Waiting is cheap and allowed; crashing repeatedly is a signal.

For jobs where the wait could be long, a time limit reads better than a count:

```php
public function retryUntil(): DateTime
{
    return now()->addHours(2);
}
```

If both `retryUntil()` and `$tries` are defined, Laravel uses `retryUntil()`. I reach for it when the business rule is about time ("this export is useless if it hasn't run within two hours") rather than about attempts.

## Fail permanent errors on purpose, on the first attempt

The cheapest improvement in most codebases is letting a job say "this will never work" instead of throwing and waiting to be retried. Laravel gives you three ways to do it.

**Inside the job,** handle the response by its meaning:

```php
public function handle(CrmClient $crm): void
{
    $response = $crm->pushOrder($this->order);

    if ($response->status() === 429) {
        $this->release((int) ($response->header('Retry-After') ?: 60));
        return;
    }

    if ($response->status() === 422) {
        $this->fail("CRM rejected order {$this->order->id}: " . $response->body());
        return;
    }

    $response->throw(); // 5xx and other errors: let the retry policy handle them
}
```

The 429 uses the API's own `Retry-After` hint instead of guessing. The 422 fails at once with a message a human can act on. Everything else throws and goes through the normal backoff.

**For whole classes of exception,** the `FailOnException` job middleware fails the job immediately when a listed exception is thrown, for example an `AuthorizationException`. It keeps the rule declarative and out of `handle()`.

**For deleted records,** setting `$deleteWhenMissingModels = true` tells Laravel to discard the job quietly if a model it was serialized with no longer exists. I use it only where a missing record genuinely means "nothing to do," such as a reminder for a cancelled booking. For anything involving money, I want the failure recorded, not discarded.

## The timeout must sit below `retry_after`, or the job runs twice

This one causes duplicate emails and double-applied credits, and it is invisible until it happens.

Each queue connection in `config/queue.php` has a `retry_after` value, 90 seconds in the default config. If a worker has been holding a job for that long, the queue assumes the worker died and hands the job to another worker. Separately, the worker's own timeout (60 seconds by default, or `$timeout` on the job) kills a job that runs too long.

If the timeout is longer than `retry_after`, a slow job can still be running when the queue gives it to a second worker. Both finish. The Laravel docs say the timeout should always be at least several seconds shorter than `retry_after`. I check this for every long-running job class, because one job raising `$timeout` to 300 on a connection with `retry_after` at 90 is enough to cause duplicates.

For jobs where a timeout probably means the work is half-done and unsafe to repeat, `$failOnTimeout = true` stops Laravel from retrying after a timeout and sends the job straight to the failed list for a human to look at.

## `failed_jobs` is a dead-letter queue only if someone owns it

When a job runs out of attempts, Laravel records it in the `failed_jobs` table with its connection, queue, payload, exception and failure time. That is a dead-letter queue: a place where work that could not be processed waits instead of disappearing. It is only useful if three things are in place.

**An alert.** A `Queue::failing` listener in a service provider runs whenever a job fails. I use it to send one structured message (job class, queue, exception message, failed job ID) to wherever the team already looks. If failures only go to a table, the table becomes the place where bugs go to be forgotten.

**A `failed()` method on jobs with customer impact.** It runs once, when the job finally fails, and receives the exception:

```php
public function failed(?Throwable $exception): void
{
    $this->order->markSyncFailed($exception?->getMessage());
}
```

This is where the failure becomes visible in the product: a flag on the order, a status in the admin, a note for support. One detail from the docs to remember: Laravel builds a new job instance before calling `failed()`, so any properties changed inside `handle()` are gone. Read state from the database, not from the job object.

**A retention decision.** `php artisan queue:prune-failed` deletes failed records older than 24 hours by default, and `--hours` changes that. If you schedule pruning with the default, a failure that happens on a Friday evening can be gone before anyone looks on Monday. I keep at least a week, and longer for queues that touch payments.

The existing post on [Laravel Horizon production patterns](/article/laravel-horizon-production-patterns-i-trust/) covers the dashboard and supervisor side. This section is about the data and who owns it, which Horizon does not decide for you.

## Replaying failed jobs is a small deploy, not a button

`php artisan queue:retry all` is the most dangerous command in this area, because it is so easy. It pushes every failed job back onto the queue, including ones that failed for reasons nobody has fixed, and ones whose first attempt partly succeeded before it crashed.

My replay routine:

1. **Group failures by job class and exception** with `queue:failed` before touching anything.
2. **Fix the cause first,** whether that is a code change, a config change or the third party coming back.
3. **Confirm the job is idempotent,** meaning safe to run twice. If it sends an email or charges a card, it must check whether that already happened. The post on [idempotent WooCommerce payment webhooks](/article/idempotent-woocommerce-payment-webhooks/) covers the same idea for incoming events.
4. **Replay narrowly:** by job ID, or by queue with `queue:retry --queue=crm-sync`, not `all`.
5. **Delete what should never run** with `queue:forget <id>`, and write down why.

Teams skip the idempotency step most. A job that crashed after sending a receipt but before saving "receipt sent" sends a second one on replay.

## Trade-offs, and when not to build all of this

Every custom backoff and `failed()` method is more code to read and test, so some places get less:

- **Low-stakes, self-healing jobs,** such as warming a cache or recalculating a counter that the next run will fix, get a small `$tries`, no `failed()` method and no alert. Alerting on them trains people to ignore alerts.
- **Business retries are not queue retries.** A subscription renewal that fails because a card was declined needs dunning: a schedule of reminders over days, with state the customer can see. Stretching `retryUntil()` across a week to fake that hides business logic inside queue config. That belongs in the domain model, as the post on [subscription billing edge cases](/article/subscription-billing-edge-cases-proration-failed-renewals-dunning/) describes.
- **Unlimited retries** (`--tries=0`) are tempting for "important" jobs and almost always wrong. A job that can never succeed will hold a worker forever. A time limit with `retryUntil()` gives the same persistence with an end.
- **Very high failure volume** can outgrow a database table. If a queue fails thousands of jobs an hour, the problem is upstream, and your queue backend's own dead-letter features may be a better fit than `failed_jobs`.

## What I check on a project like this

1. Every job that calls an external service sets its own `$tries`, `backoff()` and `$timeout` instead of relying on worker flags.
2. Permanent errors (validation, not found, unauthorized) fail on the first attempt with a readable message.
3. Jobs that release themselves or use rate limiting set `$maxExceptions` or `retryUntil()`, so waiting does not use up the retry budget.
4. Each job's timeout is several seconds below its connection's `retry_after`.
5. A `Queue::failing` listener sends failures somewhere a person reads them.
6. Jobs with customer impact have a `failed()` method that records the failure in the product, not just the logs.
7. Failed-job retention is set on purpose, at least a week, and longer for payment queues.
8. There is a written replay routine, and the jobs it replays are idempotent.

Laravel's queue does the hard part: retries, delays, timeouts and a place to put failed work. What it cannot do is know which failures are worth waiting for and which are final. Sorting them into transient, permanent and unknown, and making `failed_jobs` somebody's job, turns background work from something the team hopes is running into something they can vouch for.
