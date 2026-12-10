---
title: "Signs your Laravel app has outgrown its first server setup"
slug: signs-laravel-app-outgrown-first-server-setup
date: 2026-12-10
category: DevOps & Cloud
excerpt: "A Laravel app that launched on one server starts to show strain long before it goes down: slow pages during imports, risky deploys, files that only exist on one disk. Here are the signs, and the order I fix them in."
readTime: 11 min
tags: [laravel, devops, scaling, queues, redis, s3, saas, infrastructure, startup]
---

# Signs your Laravel app has outgrown its first server setup

> **In short**
> - **The problem:** many Laravel products launch on one server that runs everything: the web app, queue workers, the scheduler, MySQL and uploaded files. It works until it doesn't, and the warning signs (slow pages during big jobs, nervous deploys, a disk that keeps filling) are easy to ignore until a launch or a sale turns them into an outage.
> - **What I do about it:** I look for the specific signs below, then move state off the web server in a fixed order (files, sessions and cache, database, background work) so the app can run on more than one machine without a rewrite.
> - **Who this is for:** founders and small teams running a Laravel SaaS or internal tool that has real users and is starting to feel slow or fragile.

The first server is usually a good decision. One VPS, Nginx, PHP-FPM, MySQL, a Supervisor process for `queue:work` and a cron line for the scheduler. It is cheap, easy to reason about, and fast enough for the first few thousand users.

The trouble is that the code quietly starts to depend on the fact that there is only one machine. Uploaded files sit in `storage/app`. Sessions live on the local disk. The scheduler runs from that box's crontab. The day you add a second web server or move the workers out, half of those assumptions break at once, usually under pressure.

The signs below show up months earlier. Caught early, the move is a series of small changes, not a weekend migration.

## The setup is fine; the hidden assumption of "one machine" is the risk

Outgrowing the first setup rarely means the server is too small. What you outgrow is the design where every kind of state lives on the same disk as the code. The goal below is not "more servers"; it's making the app *able* to run on more than one, so adding capacity or replacing a broken machine is a decision rather than a project. Whether you then use two VPSs, a managed platform or containers is a separate question, and I covered why a cluster is usually premature in [Kubernetes for a small PHP team](/article/kubernetes-small-php-team-when-single-vps-is-better/).

## Sign 1: pages slow down whenever a big job runs

The most common early symptom: the app feels fine all day, then a customer runs a CSV import, a nightly report kicks off, or a batch of emails goes out, and every page in the admin gets slow for ten minutes.

That happens because queue workers and PHP-FPM are competing for the same CPU and memory. A worker generating a large PDF or processing an import doesn't care that a paying customer is trying to load a dashboard.

What I check:

- How many `queue:work` processes run, on which queues, and whether slow work is on its own queue so it can't block password-reset emails.
- Whether workers have limits. `--max-time` and `--memory` let a worker exit cleanly so Supervisor starts a fresh one, which stops slow memory growth from long-running processes.
- Whether the database is the real bottleneck. A heavy job often hurts web requests through locked rows or a saturated MySQL, not through PHP.

The first fix is often separating queues and capping worker counts. The real fix is running workers on their own machine, which is only safe once the later signs are dealt with, because that worker must see the same files, cache and database.

## Sign 2: deploys are something you schedule for quiet hours

If the team deploys at night "just in case", the deploy process is telling you something. The typical first-server deploy is `git pull`, `composer install`, `php artisan migrate`, all run in place on the live directory. For a few seconds to a few minutes, users hit a mix of old and new code, a half-installed `vendor/` folder, or a schema the old code doesn't understand.

The pattern I use instead is release directories: each deploy is built into a new folder, dependencies installed and caches warmed there, and then a `current` symlink is switched to it in one step. Rolling back is switching the symlink back. Laravel Forge, Envoyer, Deployer and plain shell scripts all support some version of this.

Two Laravel details matter here:

- **Workers keep running old code** until they restart. A deploy should end with `php artisan queue:restart`, which tells workers to exit after their current job so Supervisor starts them on the new release.
- **Migrations must be backward compatible** for the length of one deploy. Add the column, ship the code that uses it, then remove the old one in a later release. The same discipline matters even more when you serve several API versions, which I wrote about in [Laravel API versioning without breaking clients](/article/laravel-api-versioning-without-breaking-mobile-partner-clients/).

Atomic deploys don't need a second server, so this is a fix I make even when nothing else changes.

## Sign 3: uploaded files only exist on one disk

Ask where user uploads live. If the answer is `storage/app/public` with a symlink into `public/storage`, the app can't run on two web servers: a file uploaded through server A won't exist on server B. It also means your backups have to cover the web server's disk, and losing that server loses customer files.

Laravel makes the fix mostly a configuration change, because the `Storage` facade already abstracts the disk:

```php
// Before: writes to the local disk of whichever server handled the request
$path = $request->file('avatar')->store('avatars');

// After: same code, but the default disk points at S3 or an S3-compatible store
// .env
// FILESYSTEM_DISK=s3
```

The real work is finding code that bypasses `Storage`: raw `file_put_contents(storage_path(...))`, generated PDFs written to `public/`, image libraries that expect a local path. Those are what break after the switch, so I search for them first, then copy existing files across, switch the disk, and keep the old files for a while.

## Sign 4: sessions and cache live on the local file system

The `file` session and cache drivers are fine on one machine. On two, a user logged in on server A looks logged out on server B unless the load balancer pins them, and cache entries cleared on one server stay stale on the other.

Recent Laravel skeletons default sessions, cache and queues to the `database` driver, which is already shared. Older apps, and apps someone tuned by hand, often still use `file`. I check `.env` for `SESSION_DRIVER`, `CACHE_STORE` (`CACHE_DRIVER` on older versions) and `QUEUE_CONNECTION`.

For most products past the first stage, I move all three to Redis. It is fast, it gives the cache real atomic locks, and it is what Laravel Horizon needs if you want a dashboard for queues. The database driver is a reasonable middle step when you don't want another service yet, but it puts more load on MySQL, which is often the thing already under pressure.

## Sign 5: the scheduler only works because there is one crontab

The scheduler runs from one cron entry calling `php artisan schedule:run` every minute. With one server, every scheduled task runs once. Copy that cron line to a second server and every task runs twice: two invoices sent, two reports generated, two cleanup jobs fighting over the same rows.

Laravel has a direct answer. Mark the tasks that must run once with `onOneServer()`:

```php
// routes/console.php (Laravel 11+); app/Console/Kernel.php on older apps
use Illuminate\Support\Facades\Schedule;

Schedule::command('billing:send-invoices')
    ->dailyAt('02:00')
    ->onOneServer()
    ->withoutOverlapping();
```

`onOneServer()` works by taking a lock in the cache, so every server must use the same cache store, such as Redis, Memcached, DynamoDB or the database. With the `file` or `array` store, each server has its own lock and every server runs the task. This is why Sign 4 comes before Sign 5.

The simpler alternative, which I often prefer, is running the scheduler on exactly one machine, usually the worker box, and not on web servers at all.

## Sign 6: MySQL shares memory with everything else

On the first server, MySQL competes with PHP-FPM and workers for RAM. Under load, the operating system starts swapping or killing processes, and the database is usually the most expensive thing to lose.

Signs I look for: memory graphs that sit near the limit, the InnoDB buffer pool sized far smaller than the working data because there's no room for more, slow queries that only appear when jobs run, and backups taken with `mysqldump` on the same disk as the database.

Moving the database to its own machine or a managed service (RDS, DigitalOcean Managed Databases and similar) is usually the single biggest stability gain. It also gives you point-in-time recovery and tested backups with less effort. The cost side of that move is worth reviewing early; I went through the usual surprises in [an AWS cost review for a small Laravel setup](/article/aws-cost-review-small-laravel-wordpress-setup/).

## Sign 7: nobody could rebuild the server from scratch

The last sign is about people, not load. If the server was configured by hand over two years, losing it means a stressful day of guessing.

I want one of: a provisioning tool (Forge, Ploi, Ansible, a documented shell script), or a container image built in CI. It doesn't matter which, as long as a second server can be created from it and come up identical to the first. That's also the moment to check that logs rotate. The `daily` log channel rotates files and deletes old ones, while the default `single` channel writes to one file that grows until the disk fills.

## The order I fix things in

Order matters because each step depends on the one before. The sequence I follow:

1. **Atomic deploys and worker restarts.** No new infrastructure needed, and it lowers the risk of every change after it.
2. **Files to object storage.** Removes the biggest blocker to a second web server and protects customer data.
3. **Sessions, cache and queues to a shared store.** Redis for most apps.
4. **Scheduler on one machine, or `onOneServer()` on tasks that must run once.**
5. **Database off the app server.**
6. **Workers on their own machine.** Now safe, because they see the same files, cache and database as the web app.
7. **A second web server behind a load balancer**, only if traffic or uptime needs it.

Many apps stop at step 5 or 6 for a long time. Steps 1 to 4 make every later option cheap.

## Trade-offs: when the single server is still the right call

None of this is free. Each step adds a service to pay for, monitor and understand, and a small team has limited attention.

- **If the app is an internal tool** with predictable, modest traffic and tolerable downtime, a single, well-backed-up server with atomic deploys may be all it ever needs.
- **Scaling up is legitimately cheaper** than scaling out for a while. A bigger instance for a few more dollars a month can be a better use of the next quarter than a migration, as long as you know it's a delay, not a fix.
- **Redis is another thing that can fail.** If nobody will look after it, the database driver for cache and queues is a sensible intermediate step.
- **Managed databases limit some control**, such as certain MySQL settings and plugins. Check what you rely on before moving.
- **Splitting too early hides bugs in network latency.** An N+1 query that cost 20 queries on localhost costs 20 network round trips against a remote database. Fix the obvious query problems before moving MySQL away, or the move will look like it made things slower.

What I avoid is the big-bang version: a new platform, containers and a new database all at once. Small, reversible steps have a much better record.

## What I check on a project like this

1. **Deploy process:** releases are built in a separate directory, switched atomically, and end with `queue:restart`.
2. **File storage:** every upload and generated file goes through the `Storage` facade to a disk that isn't the web server's local drive.
3. **Drivers:** `SESSION_DRIVER`, `CACHE_STORE` and `QUEUE_CONNECTION` point to a shared store, not `file` or `sync`.
4. **Scheduler:** it runs on exactly one machine, or tasks that must not repeat use `onOneServer()` with a shared cache.
5. **Queues:** slow work is on its own queue, workers have `--max-time` or `--memory` limits, and failed jobs are visible to someone.
6. **Database:** it has headroom for memory, backups live off the server, and a restore has been tested.
7. **Rebuildability:** a new server can be created from a script, a panel recipe or an image, and logs rotate.
8. **Timing:** the team knows which step comes next and what signal (load, uptime target, a planned launch) will trigger it.

My verdict: a Laravel app outgrows its first server long before it outgrows its first server's CPU. The signs are slow pages during jobs, nervous deploys, files and sessions tied to one disk, and a server nobody could rebuild. Fix them in order, starting with deploys and file storage, and you can stay on modest infrastructure for a long time while keeping every larger option open.
