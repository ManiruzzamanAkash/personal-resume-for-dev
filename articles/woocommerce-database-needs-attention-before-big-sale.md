---
title: Signs your WooCommerce database needs attention before a big sale
slug: woocommerce-database-needs-attention-before-big-sale
date: 2026-12-15
category: WooCommerce
excerpt: "A WooCommerce database that copes on a normal Tuesday can fold under a sale's traffic. Here are the signs it needs work before your next big sale, the queries I run to check them, and what is safe to fix with a deadline close."
readTime: 10 min
tags: [woocommerce, mysql, database, performance, black-friday, ecommerce, hpos, action-scheduler]
---

# Signs your WooCommerce database needs attention before a big sale

> **In short**
> - **The problem:** a store database that copes on a normal day can stall when a sale multiplies orders, and the hours it stalls are the hours you paid the most to bring buyers in.
> - **What I do about it:** run a short audit weeks before the sale, fix the cheap and low-risk problems first, and write down the risky ones for after the sale instead of rushing them in.
> - **Who this is for:** WooCommerce store owners and agencies planning a Black Friday, holiday or launch campaign on a store that has been live for a few years.

The sale starts at nine. By ten past, the order list in the admin takes a minute to load, the "Place order" button spins, and someone on the team is asking the host for more CPU. The host adds it. Nothing improves much, because the bottleneck was never the CPU. It was a database that had been quietly getting worse for two years, and the sale was simply the first day it had to work hard.

That is the usual shape of a sale-day failure. The warning signs were visible weeks earlier on an ordinary day, if anyone had looked. A sale does not create database problems. It removes the slack that was hiding them.

Below are the signs I look for, roughly in the order I check them, and what I would and would not touch with a deadline close. I covered the checkout request itself in [why WooCommerce checkout slows down after 50K orders](/article/why-woocommerce-checkout-slows-down-after-50k-orders/); this is the wider pre-sale audit around it.

## The admin is slow on a quiet day, so a busy day will be worse

The cheapest early warning is the order list in wp-admin. Staff open it constantly, it is not page-cached, and it runs the same kind of queries the sale will run thousands of times. If loading the orders screen or filtering by status takes several seconds when the shop is quiet, the database is already working hard for routine reads.

The common cause is a working set (the tables and indexes the store touches regularly) that no longer fits in memory. MySQL's InnoDB engine keeps hot data in a memory area called the buffer pool. MySQL's default for it is 128 MB, and plenty of self-managed servers still run close to that default while the database has grown to several gigabytes. Once hot data does not fit, queries go to disk, and disk is where a busy day turns into a slow one.

What I check: the size of the database against the buffer pool setting, and whether the slow query log is turned on. If nobody can tell you the five slowest queries on the store, that is a sign in itself. Managed database services usually size this for you; a VPS someone configured years ago usually does not.

## Order data still lives in postmeta, or is written twice

Stores that started before WooCommerce turned on High-Performance Order Storage (HPOS) by default often still keep orders as WordPress posts, with every order field as a row in `wp_postmeta`. That table holds product, page and plugin data too, and it is where order lookups get slow as history grows.

HPOS moves orders into dedicated tables (`wc_orders`, `wc_order_addresses`, `wc_order_operational_data`, `wc_orders_meta`) with proper columns and indexes. Two signs here:

- **The store is still on post storage.** Check WooCommerce → Settings → Advanced → Features.
- **The store is on HPOS but compatibility mode is still on,** long after the migration finished. That keeps the old tables in sync, so every order is written twice.

This is the one sign on the list where my advice is usually "not now". More on that below.

## Autoloaded options are larger than WordPress itself recommends

WordPress loads every autoloaded option into memory on every request, checkout and admin included. Plugins that store large settings blobs, caches or logs as autoloaded options make every single request carry that weight.

Since WordPress 6.6, Site Health flags this directly: it warns when autoloaded options total more than 800 KB (the limit is filterable with `site_status_autoloaded_options_size_limit`). WordPress 6.6 also stopped autoloading new large options by default, but that does not fix options that were already saved as autoloaded years ago.

The query I run to find the offenders:

```sql
SELECT option_name, LENGTH(option_value) AS bytes, autoload
FROM wp_options
WHERE autoload IN ('yes', 'on', 'auto-on', 'auto')
ORDER BY bytes DESC
LIMIT 20;
```

The top of that list usually points at a plugin that has been removed, or one that is caching something in the wrong place. Setting a confirmed-unused option to not autoload is a small, reversible change, which makes it a good pre-sale fix.

## The background queue falls behind on an ordinary day

Action Scheduler is the job queue WooCommerce and most serious plugins use for emails, webhooks, analytics syncs and subscription renewals. During a sale, every order adds several jobs. If the queue only just keeps up on a normal day, it will fall behind on sale day, and customers will notice missing confirmation emails before you notice the queue.

The signs I look for under WooCommerce → Status → Scheduled Actions:

- **Pending actions in the thousands, with old due dates.** That is a queue that is not keeping up, not a queue that is busy.
- **One hook dominating the failed list.** A job that fails thousands of times is a bug that will fail faster on sale day.
- **Past-due actions only clear when someone visits the site.** That means WP-Cron is running off visitor traffic instead of a real server cron job.

A quick count by status and hook tells you most of it:

```sql
SELECT hook, status, COUNT(*) AS total
FROM wp_actionscheduler_actions
GROUP BY hook, status
ORDER BY total DESC
LIMIT 20;
```

Completed actions are purged after 30 days by default, so a huge "complete" count means the cleanup itself is not running. I go deeper on queue design in [Action Scheduler patterns for WooCommerce plugins](/article/action-scheduler-patterns-woocommerce-plugins/).

## Some tables have grown far out of proportion to the business

Healthy stores have tables that grow in line with orders and products. Unhealthy ones have a table nobody recognizes sitting at ten times the size of the orders table. I list every table by size:

```sql
SELECT table_name,
       table_rows,
       ROUND((data_length + index_length) / 1024 / 1024) AS size_mb,
       engine
FROM information_schema.tables
WHERE table_schema = DATABASE()
ORDER BY (data_length + index_length) DESC
LIMIT 25;
```

The failure I see most often is a logging, analytics or security plugin writing a row per visit or per request into its own table, forever. The second is tables left behind by plugins that were uninstalled years ago. Neither is dangerous to leave for a month, but both make backups slower and restores longer, which matters on the day you need one.

That query also shows the storage `engine`. Any table still on MyISAM locks the whole table on every write. If one of those sits in the path of an order, a sale will expose it.

## Nobody knows how long a restore takes

Most stores have backups. Few have timed a restore. A backup that takes four hours to restore is a four-hour outage on the busiest day of the year if something goes wrong: a bad plugin update, a bulk edit that hit the wrong products, a migration that half-ran.

The sign here is simple: ask how long it would take to get the database back to fifteen minutes ago. If the answer is "I'm not sure" or "the host handles it", find out before the sale, on a copy, with a stopwatch. The answer also tells you which tables are worth cleaning, because every gigabyte of abandoned log data is restore time.

## Connections run out before the CPU does

During a spike, each PHP worker holds a database connection while it runs. If the host allows more PHP workers than MySQL allows connections, the store fails with "Too many connections" errors while the CPU graph looks fine. The opposite is also common: a generous database starved by too few PHP workers, so requests queue in the web server.

What I check: PHP worker count, MySQL `max_connections`, and whether any of last year's peak-day logs show connection errors. This is configuration, not code, and it is often the cheapest real fix on the list. If a persistent object cache is in play, I also check it is sized for peak, since a cache that evicts under load sends everything back to MySQL. I wrote about that in [WooCommerce object cache patterns under load](/article/woocommerce-object-cache-patterns-under-load/).

## When not to fix it before the sale

The point of the audit is to decide what to fix now and what to leave. With a sale close, the rule I follow is: change only what is small, measurable and easy to undo.

- **Do not migrate to HPOS in the weeks before a sale.** The migration is safe when done carefully, but plugin incompatibilities only show up when real orders flow. Do it in a quiet month, with compatibility mode on and a rollback plan. Write it down for January.
- **Do not bulk-delete orders or customer data to "slim down" the database.** Orders are financial records that most businesses must keep for years. Archiving is a business decision, not a pre-sale tweak.
- **Do not purge pending scheduled actions.** Pending rows are real work, including subscription renewals. Clean completed and failed history; leave pending alone.
- **Do not add indexes to core tables on production during the sale week** without testing on a copy first. Adding an index to a large table can lock or slow it while it builds, and a missed edge case is hard to roll back mid-campaign.
- **Do not run a cleanup plugin's "optimize everything" button and hope.** If you cannot say what it deleted, you cannot undo it.
- **Sometimes more resources is the right answer.** If the audit shows a well-shaped database that is simply busy, a larger database server for the sale period is cheaper than engineering time. The audit is what tells you which case you are in.

Fixes that usually are safe close to a sale: turning on the slow query log, moving WP-Cron to a real cron job, setting unused autoloaded options to not autoload, clearing completed and failed Action Scheduler history, fixing the one hook that fails thousands of times, and matching PHP workers to database connections.

## What I check on a store before a big sale

1. Whether the slow query log is on, and what the five slowest queries are on an ordinary day.
2. Database size against the InnoDB buffer pool, and whether the admin order list loads quickly on a quiet day.
3. Whether orders are on HPOS, and whether compatibility mode is still on after the migration finished.
4. Total autoloaded options size against Site Health's 800 KB warning, and the largest entries.
5. Pending, failed and completed Action Scheduler counts by hook, and whether WP-Cron runs from a real cron job.
6. Every table by size and engine, looking for tables out of proportion to orders and any remaining MyISAM tables.
7. A timed restore of last night's backup onto a copy.
8. PHP worker count against MySQL `max_connections`, and any connection errors in last year's peak logs.

A WooCommerce database rarely fails on sale day for a new reason. It fails for reasons that were visible on a quiet day weeks earlier: a buffer pool sized for a smaller store, a backlog in the job queue, options and tables that only grow. Run the audit early, fix the small and reversible items before the sale, and put the structural work like HPOS on the calendar for the quiet month after it. That way the busiest day of the year is the database's easiest test, not its first one.
