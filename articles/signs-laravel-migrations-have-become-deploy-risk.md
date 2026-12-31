---
title: "Signs your Laravel migrations have become a deploy risk"
slug: signs-laravel-migrations-have-become-deploy-risk
date: 2026-12-31
category: Laravel
excerpt: "Migrations start as the safest part of a Laravel deploy and slowly become the scariest. Here are the signs I look for, from edited history and model imports to table locks nobody measured, and the fix for each one."
readTime: 11 min
tags: [laravel, migrations, mysql, deployments, database, php, saas, reliability]
---

# Signs your Laravel migrations have become a deploy risk

> **In short**
> - **The problem:** database migrations are the one part of a deploy that changes shared state, and they usually get the least review. When they go wrong, the site can freeze for minutes, a deploy can stop halfway, or a fresh install can fail on a migration that worked fine a year ago.
> - **What I do about it:** check the migrations folder for a short list of warning signs, such as edited history, app code inside migrations, data backfills and untimed changes to big tables, and fix each one with a small rule the whole team can follow.
> - **Who this is for:** Laravel teams with a production database big enough to matter, and the tech leads who get asked why "a two-line migration" took the site down.

A typical version of this incident looks harmless in the pull request. A migration adds a nullable column to the `orders` table. It runs in a second on a laptop and in staging. In production, the deploy hangs. A reporting query started ten minutes earlier still has the table open, so the `ALTER TABLE` waits for it. While it waits, every new query on `orders` queues up behind the `ALTER`. Checkout stops responding, and nobody connects it to the deploy until the report finishes and everything comes back at once.

The other common failure is slower. A new engineer clones the repo, runs `php artisan migrate` on an empty database, and it crashes on a migration from two years ago. That migration imports a model, and the model has since changed.

Neither is a Laravel bug. Laravel's migration system is simple and good. The risk builds up in how a team uses it, one reasonable shortcut at a time. These are the signs I look for when I audit a Laravel codebase, roughly in the order I find them.

## Edited history means production and new installs run different schemas

The first thing I check is `git log` on `database/migrations`. If old migration files show edits made after they were first merged, the team has two schemas: the one production built from the original file, and the one every fresh database builds from the edited one.

Laravel records which migration files have run in the `migrations` table, by file name. It never looks at a file again once it is recorded. So editing a migration that already ran in production changes nothing there, but every new environment, CI run and test database gets the edited version. The two drift apart quietly, and the gap shows up later as a test that passes in CI and a query that fails in production.

The rule is short: **once a migration has run anywhere shared, it is frozen.** Any change is a new migration. The only exception is a migration that has never left a feature branch.

## Migrations that use models or app code break on fresh installs

The second sign is `use App\Models\...` at the top of a migration file. It is tempting when a migration needs to touch data: `Order::where(...)->update(...)` reads well. But a migration is a snapshot of one moment in the schema's history, and a model is the current state of the code. When the model later gains a global scope, a cast, an observer or a renamed column, the old migration runs the new model against an old schema.

This bites hardest on anything installed fresh. Open-source apps such as Lara Dashboard, the Laravel CMS I maintain, get set up on empty databases all the time, and a migration that depends on today's code is a bug report waiting to happen. Private apps hit the same problem in CI and on every new developer machine.

When a migration genuinely has to touch data, I use the query builder against table names, which stay as they were at that moment:

```php
DB::table('orders')
    ->whereNull('channel')
    ->update(['channel' => 'web']);
```

No models, no services, no config lookups that might not exist later. If it needs more than a few lines of logic, it is not a migration (see the next sign).

## Data backfills inside migrations turn a deploy into a long-running job

A migration that adds a column and then fills it for two million rows is two jobs glued together. The schema change is quick. The backfill can take minutes, holds the deploy open while it runs, and if it fails partway, there is no clean way to resume it.

I split them. The migration adds the column, nullable or with a default. A separate artisan command or queued job fills it in chunks, can be re-run safely, and reports progress. The code reads the new column with a fallback until the backfill is done. That is the same expand-and-contract pattern I describe in [zero-downtime Laravel deploys on a small VPS](/article/zero-downtime-laravel-deploys-small-vps-atomic-releases/), applied to data instead of columns. If the backfill runs on the queue, it gets the retry and failure handling from [Laravel queue failures: retries, backoff and the dead-letter table](/article/laravel-queue-job-failures-retries-backoff-dead-letter-table/).

## A half-finished migration on MySQL leaves a state nobody can describe

On MySQL, schema statements such as `CREATE TABLE` and `ALTER TABLE` commit implicitly. They cannot be rolled back with the rest of a transaction. So a migration with four schema changes that fails on the third leaves the first two applied, and Laravel does not record the migration as run. The next `migrate` tries again from the top and crashes on "column already exists".

The sign is a team that has a habit of fixing this by hand in a database console. Each manual fix is undocumented schema drift.

The fix is boring: **one logical change per migration file.** Adding three columns to one table in a single `Schema::table` call is fine, because it is one statement. Creating a table, altering two others and adding a foreign key belongs in separate files, so a failure leaves the schema at a clean step that the migrations table describes correctly.

## Nobody knows how long a migration takes on production data

This is the sign behind the opening incident, and the one that costs the most. Before an `ALTER TABLE` changes a table, MySQL needs an exclusive metadata lock on it, which means waiting for every open transaction that touched the table to finish. The MySQL manual is plain about the side effect: a pending exclusive metadata lock blocks subsequent transactions on the table. One slow report plus one migration equals a frozen table.

What makes it worse is the default. MySQL's `lock_wait_timeout`, which controls how long that wait can last, defaults to 31,536,000 seconds, which is one year. A blocked migration will not give up on its own.

So for migrations on large or busy tables I do three things:

1. **Read the SQL first** with `php artisan migrate --pretend`, which prints the statements without running them. Surprises such as a full table rebuild show up here.
2. **Time it on a copy** of production-size data, not on staging with a thousand rows.
3. **Cap the wait** so a blocked migration fails fast instead of freezing the table:

```php
public function up(): void
{
    // MySQL only: give up after 5 seconds instead of queueing traffic for a year.
    DB::statement('SET SESSION lock_wait_timeout = 5');

    Schema::table('orders', function (Blueprint $table) {
        $table->string('channel')->nullable()->after('status');
    });
}
```

The setting lasts for the rest of that database session, which for an artisan run is the rest of the migrations, and that is the behavior I want. A migration that fails after five seconds is an annoying deploy. A migration that waits behind a report is an outage. When a change can only run with a long lock, I schedule it for a quiet hour on purpose, rather than discovering that in the middle of the day.

## Pre-Laravel 11 `change()` calls drop column settings silently

Since Laravel 11, modifying a column with `->change()` replaces its whole definition. The docs say it directly: you must include every modifier you want to keep, and any missing attribute is dropped. A column that was nullable with a default and a comment becomes `NOT NULL` with no default if the new definition only mentions the type and length.

```php
// Original column: $table->string('note', 255)->nullable()->comment('Internal');

// Wrong since Laravel 11: drops nullable and the comment.
$table->string('note', 500)->change();

// Right: restate everything you mean to keep.
$table->string('note', 500)->nullable()->comment('Internal')->change();
```

The sign to look for is a team that upgraded across that boundary and still writes `change()` migrations the old way. The `--pretend` output shows the full new definition, so it is easy to catch in review.

## `down()` methods that nobody runs are a false safety net

Most migration folders have a `down()` method in every file. Very few teams have ever run them against real data. A `down()` that drops a column the new code has already filled with data does not roll back a deploy; it deletes customer data.

My view is that `down()` is a development convenience. It helps when iterating on a branch. In production I roll forward: a bad migration gets a new migration that fixes it, and code rollbacks stay safe because migrations are backward compatible with the previous release. I keep `down()` methods where they are cheap and correct, and I do not let anyone treat them as the rollback plan. If a migration cannot be undone safely, I would rather its `down()` throw an exception with a clear message than pretend.

## Destructive commands can reach the production database

`migrate:fresh` drops every table. In production, Laravel asks for confirmation, but deploy scripts pass `--force` to skip prompts, and a script copied from a local setup can carry a `fresh` with it.

Since Laravel 11.9 there is a one-line guard. In a service provider's `boot()` method:

```php
DB::prohibitDestructiveCommands($this->app->isProduction());
```

That blocks `db:wipe`, `migrate:fresh`, `migrate:refresh` and `migrate:reset` when the app runs in production. It costs nothing and removes a whole class of very bad days.

## A migrations folder nobody can read slows every test run

The last sign is size. Hundreds of migration files mean CI replays years of history, including columns added and dropped again, and nobody can tell a table's current shape from the folder.

`php artisan schema:dump --prune` writes the current schema to a file in `database/schema` and deletes the old migrations. New databases load the dump first, then run any migrations newer than it. Commit the dump to source control. If your tests use a different connection, dump that one too, for example with `--database=testing`.

## Trade-offs, and when not to do all of this

None of these rules are free, so I scale them to the project:

- **Small tables don't need lock ceremony.** An app with ten thousand rows in its biggest table can run most `ALTER TABLE` statements in well under a second. Lock timeouts and timing runs are for tables that are big or busy enough to matter.
- **Squashing loses history.** After `schema:dump --prune`, you can no longer read why a column exists from its migration. I squash at clear milestones, such as a major release, not every month. For packages and open-source apps that users upgrade from old versions, squashing needs care, because an upgrade from an old release may still need the old files.
- **A short lock timeout means more failed deploys.** That is the point, but the team has to accept that a migration failing at 2 p.m. with "lock wait timeout exceeded" is the system working, and plan a retry for a quieter time.
- **Separate backfill commands add process.** For a few hundred rows, a query-builder update inside the migration is fine. The split pays off once the backfill takes longer than you'd want a deploy to hang.

## What I check on a project like this

1. No migration that has run on a shared environment has been edited since. Changes come as new files.
2. No migration imports models, services or app config. Data changes use the query builder against table names.
3. Backfills over more than a few hundred rows live in a re-runnable command or queued job, not in the migration.
4. Each migration file holds one logical change, so a failure leaves the schema at a clean step.
5. Migrations on large or busy tables are read with `--pretend`, timed on production-size data, and cap their lock wait.
6. Every `change()` call restates all the modifiers the column should keep.
7. Production rollback means rolling forward with a new migration, and the team knows `down()` is not the plan.
8. `DB::prohibitDestructiveCommands()` is enabled for production, and the migrations folder is squashed with `schema:dump` at sensible milestones.

Laravel migrations rarely fail because the tool is weak. They fail because a migration is treated as a small code change when it is really a change to shared, live state that cannot be redeployed. Freezing history, keeping app code and long backfills out, and measuring how a change behaves on real data turns the scariest step of a deploy back into the boring one it should be.
