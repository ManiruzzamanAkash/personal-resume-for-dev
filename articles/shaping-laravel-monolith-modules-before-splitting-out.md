---
title: "Shaping a Laravel monolith's modules before you split anything out"
slug: shaping-laravel-monolith-modules-before-splitting-out
date: 2026-12-20
category: Architecture
excerpt: "Most Laravel teams that reach for microservices actually need firmer module boundaries inside the monolith. Here is how I give each module its own data, a small public contract and enforced rules, so a later split is a choice, not a rescue."
readTime: 10 min
tags: [laravel, modular-monolith, microservices, architecture, php, saas, code-structure, team-scaling]
---

# Shaping a Laravel monolith's modules before you split anything out

> **In short**
> - **The problem:** a Laravel app that has grown for a few years starts to feel slow to change. Releases break unrelated features, and someone proposes microservices. Split a tangled app into services and you get the same tangle, now with network calls, slower debugging and several deploys to coordinate.
> - **What I do about it:** first make the monolith modular for real. Each module owns its tables, exposes a small public contract, talks to other modules only through that contract or through events, and CI enforces the rules. Then the decision to split is based on evidence, one module at a time.
> - **Who this is for:** CTOs, tech leads and hiring managers of Laravel products with several engineers, a codebase a few years old, and a "should we go microservices?" conversation on the calendar.

The meeting usually starts with a real complaint. A change to how invoices are numbered broke the customer export. A deploy for the reporting team had to wait for the billing team's fix. A new engineer took three weeks to make a change they expected to take three days. Someone says the app is too big and should be broken into services.

The diagnosis is usually right and the prescription is usually early. The app is not too big. It is too connected. Billing queries the users table directly. Reporting joins across six areas of the product in one SQL statement. An Eloquent relationship from `Order` to `Invoice` lets any part of the code walk from one area's data into another's. Move those pieces into separate services and every one of those connections becomes an HTTP call that can time out.

The cheaper move, and the one I make first, is to make the boundaries real inside the monolith. If that goes well, many teams find they no longer want to split. If they still do, the split is now a mechanical job instead of a rewrite.

## Folders are not modules until the data has an owner

An earlier post, [structuring a Laravel SaaS codebase for its first three engineers](/article/structuring-laravel-saas-codebase-first-three-engineers/), covers grouping code by business area. That is the right start, and many teams stop there. The folders say `Billing/` and `Accounts/`, but the database says everything belongs to everyone.

A module is a business area that owns its data. That means:

- **Every table has exactly one owning module.** I write the list down: `subscriptions`, `invoices` and `payments` belong to Billing; `users`, `teams` and `memberships` belong to Accounts.
- **Only the owner writes to its tables.** Other modules ask the owner to make changes.
- **Only the owner reads its tables directly,** with one deliberate exception for reporting, covered below.

The first audit I do is mechanical: list every query and Eloquent relationship that crosses from one module's code into another module's tables. On a codebase that grew without this rule, the list is long, and that list is the real size of the problem. It is also the work a microservices split would have to do anyway, only with less tooling and more risk.

## Each module gets a small public contract

If other modules cannot reach into Billing's tables, they need a way to ask Billing questions. I give every module one public surface, usually a single interface plus a few plain data objects:

```php
namespace App\Modules\Billing\Contracts;

use App\Modules\Billing\Contracts\Data\PlanSummary;
use App\Modules\Billing\Contracts\Data\TrialStarted;

interface BillingApi
{
    public function activePlanFor(int $teamId): ?PlanSummary;

    public function hasPaidInvoiceFor(int $teamId, string $period): bool;

    public function startTrial(int $teamId, string $planCode): TrialStarted;
}
```

```php
namespace App\Modules\Billing\Contracts\Data;

final readonly class PlanSummary
{
    public function __construct(
        public string $code,
        public int $seatLimit,
        public bool $isTrial,
    ) {}
}
```

The module's service provider binds the interface to its internal implementation, and the provider is registered in `bootstrap/providers.php` like any other. Everything else under `App\Modules\Billing` is private by convention, and, as shown below, by test.

Three rules make the contract useful rather than ceremonial:

1. **Return data objects, not Eloquent models.** If `activePlanFor()` returns a `Subscription` model, the caller can lazy-load relationships, call `save()`, or read any column. The boundary is gone. A small readonly object carries what the caller needs and nothing else.
2. **Pass IDs across the boundary, not models.** The Reporting module should hold a `team_id`, not an `Accounts\Models\Team`.
3. **Keep the contract small and shaped by callers.** I add a method when another module needs it, named after the question being asked, not after the table it reads.

The contract is the seam a future service would sit behind. If Billing is ever extracted, the interface stays and only the implementation changes from a local class to an HTTP client. Callers do not notice.

## Cross-module Eloquent relationships are the coupling to remove first

Eloquent makes coupling feel free. `$order->invoice->payments->first()->gateway` reads nicely and crosses two module boundaries without anyone deciding to. In code review it looks like normal Laravel.

I remove relationships that cross module lines and keep the foreign key column. The Orders module still stores `invoice_id`. When it needs invoice data, it asks the Billing contract:

```php
// Before: Orders reaches into Billing's models
$status = $order->invoice->status;

// After: Orders asks Billing a question it owns the answer to
$status = $this->billing->invoiceStatus($order->invoice_id);
```

That is one more line, and it has a cost: you lose eager loading across the boundary, so a list of 50 orders can turn into 50 calls. The fix is the same one a service would need, a batch method on the contract (`invoiceStatuses(array $invoiceIds)`), and adding it makes the module's real access pattern visible.

Foreign key constraints between modules' tables are a separate choice. I usually keep them while everything is one database, because they still prevent orphaned rows. I drop them only when a module is actually about to move to its own database.

## Side effects between modules travel as events after commit

Direct calls through contracts cover questions and commands. For "this happened, others may care," I use events, owned and named by the module where the fact happened: `Billing\Events\InvoicePaid`, `Accounts\Events\MemberRemoved`.

Two rules from [event-driven Laravel: events, listeners and when they hurt](/article/event-driven-laravel-events-listeners-when-they-hurt/) matter even more at module boundaries:

- **Events crossing modules dispatch after the transaction commits.** Implementing `ShouldDispatchAfterCommit` on the event means a listener in another module never acts on a row that was rolled back.
- **The event payload is a contract too.** Put IDs and a few stable fields in it, never an Eloquent model. A listener in another module that receives a model can reach straight back into the owner's data.

Events should carry side effects, not the main operation. If paying an invoice must also activate seats, and the data is wrong without it, that is a direct call through the Accounts contract inside the same flow, not a listener someone can forget to register.

## Reporting gets a read model, not a license to join everything

The hardest module boundary to hold is reporting. Finance wants one query that joins orders, invoices, refunds and teams, and it is the reason most monoliths end up with every table read from everywhere.

I give reporting its own space instead of an exception:

- **Small apps:** a dedicated `Reporting` module that is explicitly allowed to read other modules' tables, read-only, and nothing else is. One allowed exception is easy to review. Many unwritten exceptions are not.
- **Larger apps:** reporting tables owned by the Reporting module and filled by listeners on other modules' events, or by a scheduled job. The queries get simpler and the source modules stay free to change their schema.

The first option is usually right for a long time. The point is that the exception is named, located in one place and tested, not that reporting has to be event-sourced.

## CI enforces the boundaries, or they decay by the next sprint

Written boundaries last until the first deadline. Pest's architecture tests turn them into failing builds:

```php
// tests/Architecture/ModulesTest.php

arch('billing internals are private to billing')
    ->expect('App\Modules\Billing\Models')
    ->toOnlyBeUsedIn('App\Modules\Billing');

arch('orders depends on billing only through its contract')
    ->expect('App\Modules\Orders')
    ->not->toUse([
        'App\Modules\Billing\Models',
        'App\Modules\Billing\Actions',
    ]);

arch('contract data objects are readonly')
    ->expect('App\Modules\Billing\Contracts\Data')
    ->toBeReadonly();
```

On a codebase that already has crossings, these tests fail on day one. That is fine. I add them with the known violations excluded through Pest's `ignoring()` modifier, one entry per line, so the build stays green, and the rule is that the list only shrinks. That list is now the migration plan, visible in every pull request, and nobody can quietly add to it.

I also look at what Larastan catches on the module contracts, since a typed interface with typed data objects gives static analysis something real to check across the boundary.

## Split a module only when the evidence says so

Once boundaries hold, the microservices question becomes concrete. I look for a module where at least one of these is true and measurable:

- **It needs to scale differently.** A PDF or media-processing module that eats CPU while the rest of the app is idle.
- **It needs a different runtime or failure boundary.** Work that must keep running when the main app is down, or that should not take the main app down when it fails.
- **It has a team that is blocked by shared releases,** and the module's contract has been stable for months.
- **It has different compliance or security requirements,** such as payment data that should live on separate infrastructure.

I have built core Symfony microservices at Paysera, in a payments setting where separate services made sense. The lesson I took from that work is that a service boundary only helps when the contract behind it is already clear. Services do not create clear boundaries. They make unclear ones expensive.

If no module meets these tests, the modular monolith is the answer, not a step toward something else. Queue workers with their own scaling, covered in [signs your Laravel app has outgrown its first server setup](/article/signs-laravel-app-outgrown-first-server-setup/), handle a lot of "this part needs more resources" without a network boundary.

## Trade-offs, and when not to do this

- **Small, young apps should not bother.** Under a handful of engineers, or before the product's shape has settled, contracts and data objects slow you down. Group by area and move on.
- **Contracts add indirection.** Every new question another module asks needs a method, a data object and a test. On a module that changes daily, that friction is real. Start with the modules that cause the most cross-team breakage, not all of them.
- **You lose some Eloquent convenience.** Cross-module eager loading goes away, and some queries that were one join become two calls. Batch methods fix most of it. A few reports get harder to write.
- **Wrong boundaries are expensive.** If the modules do not match how the business works, you will keep moving code between them. Draw boundaries from how the business talks and from the history of which changes break what.
- **Module packages are optional.** Packages such as `nwidart/laravel-modules` give you scaffolding and per-module folders. They do not enforce data ownership or contracts. I prefer plain namespaces, service providers and architecture tests, so the rules live in the codebase rather than in a dependency.
- **Shared database, shared risk.** A modular monolith still has one database and one deploy. A slow migration or a bad query in one module can still hurt the rest. That is the main thing a real split buys, and sometimes it is worth it.

## What I check on a project like this

1. Is there a written list that assigns every table to exactly one module?
2. How many queries and Eloquent relationships cross module lines today, and is that number going down?
3. Does each module expose one public contract that returns data objects, not models?
4. Do cross-module events dispatch after commit and carry IDs rather than models?
5. Is reporting's access to other modules' data a named, single exception?
6. Do architecture tests in CI block new boundary crossings?
7. For any proposed service, which measurable reason (scaling, failure isolation, team blocking, compliance) applies?
8. Has that module's contract been stable long enough to put a network behind it?

A Laravel monolith that feels too big is almost always too connected, and splitting it into services moves those connections onto the network without removing them. Give every table an owner, give every module a small contract, send side effects as events after commit, and let CI hold the line. Most teams that do this find the pressure to split goes away. The ones that still need a service end up extracting one well-understood module with a stable contract, which is a project they can plan, not a rewrite they have to survive.
