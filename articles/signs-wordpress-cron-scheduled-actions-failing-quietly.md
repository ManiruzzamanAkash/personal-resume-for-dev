---
title: Signs your WordPress cron and scheduled actions are failing quietly
slug: signs-wordpress-cron-scheduled-actions-failing-quietly
date: 2026-12-22
category: WordPress
excerpt: "When WP-Cron stops running, scheduled posts miss, emails stall and renewals wait, and nothing shows an error. Here are the signs I look for, the commands I run to confirm them, and how I set up cron so it fails loudly."
readTime: 11 min
tags: [wordpress, wp-cron, action-scheduler, woocommerce, wp-cli, monitoring, agency]
---

# Signs your WordPress cron and scheduled actions are failing quietly

> **In short**
> - **The problem:** WordPress runs its background work (scheduled posts, emails, backups, subscription renewals) on a timer that only fires when someone visits the site, and when that timer breaks, nothing shows an error. Work just stops, and the first person to notice is usually a customer.
> - **What I do about it:** check a handful of signs that the timer is broken, move it to a real server cron job, and add one small heartbeat so the site complains when background work stops.
> - **Who this is for:** agencies and in-house teams looking after WordPress or WooCommerce sites they did not build, especially sites behind full-page caching or on hosts nobody has looked at in a while.

The editor scheduled the article for 9:00. At 11:30 it still says "Missed schedule". The same morning, a store's order confirmation emails arrive three hours late, and the nightly backup plugin reports its last run as four days ago. Three different symptoms, three different people raising them, and one cause nobody connects: WordPress's scheduler has not been running.

This is the most common background failure I see on WordPress sites, because it is silent by design. WP-Cron does not log, does not alert and does not throw errors anyone sees. When it stops, it simply stops, and the work it was meant to do piles up until a person notices the effect.

Below are the signs I look for, in roughly the order I check them, and how I set a site up so the next failure is loud instead of quiet.

## WP-Cron is a page-load trigger, not a clock

Most problems on this list come from one design fact, so it is worth stating plainly. WP-Cron is not a real scheduler. On a normal page load, WordPress checks whether any scheduled event is due. If one is, it fires a non-blocking HTTP request back to its own `wp-cron.php` (a "loopback" request) and that request runs the due events.

That design is why WordPress works on cheap shared hosting with no server access. It also means three things have to be true for any scheduled job to run on time:

- Someone, or something, requests a page that reaches PHP.
- The server can make an HTTP request to itself.
- The job finishes before PHP or the host kills the request.

Every sign below is one of those three breaking.

## Scheduled posts show "Missed schedule"

The most visible sign is a post stuck on "Missed schedule". Publishing a scheduled post is itself a cron event (the `publish_future_post` hook), so a missed post is the scheduler telling you it did not run at that time.

On a busy site this rarely happens, because visitors trigger cron constantly. It happens on sites with low traffic overnight, and on sites where visitors do not reach PHP at all, which is the next sign.

## Full-page caching means visitors never trigger cron

Full-page caching (a CDN, Varnish, or a host's built-in cache) serves pages without running WordPress. That is the point of it, and it is also why WP-Cron goes quiet on well-optimized sites. If nearly every page view is a cache hit, nearly no page view checks the schedule.

The pattern I see most often: a site gets faster after a caching rollout, and a week later someone notices that emails, imports or feed syncs have become irregular. The two changes are never linked in the ticket. If a site is heavily cached and still relies on visitor-triggered cron, I assume background work is late until I have checked.

## Site Health reports late or failed scheduled events

WordPress already checks this for you, and most teams never look. Tools → Site Health has a scheduled events test that reports "A scheduled event is late" or "A scheduled event has failed", naming the event. A separate loopback test reports when the site cannot make a request to itself.

A failing loopback test is the strongest single sign on this list. The usual causes:

- **HTTP basic auth** on a staging or pre-launch site, so the loopback gets a 401.
- **A firewall or security plugin** that blocks requests from the server's own IP.
- **DNS that points the domain somewhere else** from inside the server, common right after a migration or behind certain load balancers.
- **A self-signed or expired certificate** that the loopback request refuses.

## WP-Cron was disabled and nothing replaced it

`define( 'DISABLE_WP_CRON', true );` in `wp-config.php` is good practice, but only if a real server cron job then calls WordPress on a schedule. The failure I see most often is a site copied from a server that had that cron job to a server that does not. The constant came along in `wp-config.php`; the crontab did not.

The quickest check is WP-CLI on the server:

```bash
wp cron test
wp cron event list --fields=hook,next_run_relative,recurrence
```

`wp cron test` checks whether WordPress can spawn cron over HTTP. It reports an error when `DISABLE_WP_CRON` is set, which is expected on a site with a real cron job, so read that result alongside the crontab. The event list is the more useful view: if several events show a next run in the past ("2 days ago"), nothing is running them.

## The Action Scheduler queue only clears when someone opens wp-admin

WooCommerce and many large plugins do their background work through Action Scheduler, a job queue with its own tables. It is more robust than raw WP-Cron, but by default it is still started by WP-Cron: an `action_scheduler_run_queue` event that fires at most once a minute. Action Scheduler's own documentation gives the defaults as batches of 25 actions, at most 30 seconds of processing per request, and one batch at a time.

So when WP-Cron is unreliable, Action Scheduler inherits the problem. The signs under Tools → Scheduled Actions (or WooCommerce → Status → Scheduled Actions):

- **Pending actions with due dates hours or days in the past.**
- **A backlog that drops sharply whenever staff use the admin,** then grows again overnight. Admin page loads keep the queue moving, which hides the problem during office hours.
- **One hook dominating the failed list.** Failed actions are not retried automatically, so each failure is work that did not happen.

I covered queue design inside plugins in [Action Scheduler patterns for WooCommerce plugins](/article/action-scheduler-patterns-woocommerce-plugins/), and the store-wide view of the same tables in [signs your WooCommerce database needs attention before a big sale](/article/woocommerce-database-needs-attention-before-big-sale/). Here the question is narrower: is anything actually running the queue?

## Events pile up for plugins that are long gone

The event list from WP-CLI often shows hooks nobody recognizes. Plugins that schedule recurring events and do not unschedule them on deactivation leave those events behind. WordPress keeps calling a hook that nothing listens to. That is harmless one at a time, but it is a sign the site has never been audited.

The more damaging variant is a plugin scheduling the same recurring event repeatedly, usually because it passes changing arguments (a timestamp, a random ID) so WordPress treats each one as a new event. The whole schedule lives in a single autoloaded option called `cron` in `wp_options`, so a schedule with thousands of duplicate entries is read on every request and rewritten every time an event runs. If `wp cron event list` scrolls for pages, that is the sign.

```bash
wp cron event list --fields=hook --format=csv | sort | uniq -c | sort -rn | head
```

## Long jobs die halfway and run again

WordPress takes a lock when cron starts and treats it as stale after `WP_CRON_LOCK_TIMEOUT`, which defaults to 60 seconds. A job that runs longer than that, or longer than the host's PHP time limit, can be killed partway through or overlap with the next run. The visible signs are half-finished imports, duplicate emails, and sync jobs that "sometimes" work.

The fix is not a longer timeout. It is breaking the job into small, resumable pieces, which is exactly what Action Scheduler is for. If a site has one cron callback that loops over every product or every user, I treat that as the bug.

## On multisite, every site has its own schedule

Multisite networks catch teams out because each site in the network keeps its own cron schedule. A server cron job that calls the main site's `wp-cron.php` runs the main site's events only. Subsites with low traffic, behind a cache, quietly stop. On a network, the cron job has to visit every site:

```bash
wp site list --field=url | xargs -I {} wp cron event run --due-now --url={} --quiet
```

## What I set up instead

Once the signs point at the scheduler, the fix is small and well understood:

1. Set `DISABLE_WP_CRON` to true, so page loads stop triggering cron.
2. Add a server cron job that runs due events on a fixed interval. With WP-CLI available, I prefer running it directly rather than over HTTP, because it skips the loopback, the cache and the web server's time limits:

```bash
* * * * * cd /var/www/site && wp cron event run --due-now --quiet
```

Every minute suits a WooCommerce store, because Action Scheduler's runner is scheduled every minute. A brochure site is fine on five. If WP-CLI is not available, calling `wp-cron.php` with curl from the crontab works too, but then the loopback checks above still matter.

3. For stores with heavy queues, run Action Scheduler directly as well with `wp action-scheduler run`, so the queue does not depend on WP-Cron's single runner.
4. Add a heartbeat. This is the step that turns a silent failure into a loud one. A tiny recurring event pings an external "dead man's switch" monitor (any uptime service with a heartbeat or cron-check feature) every few minutes. If the pings stop, the monitor alerts. The scheduler cannot tell you it is broken, but the absence of a ping can.

Having built subscription billing and payment plugins, the jobs I care most about are the ones that move money or tell a customer something happened: renewals, payment retries, order emails. Those are the ones I would put behind a heartbeat first.

## When not to change it

Not every site needs this, and changing cron has its own risks.

- **A small, busy, uncached site is often fine on default WP-Cron.** Constant traffic keeps it running. If Site Health is green and the event list has nothing overdue, I leave it alone.
- **Managed WordPress hosts often run cron for you** and may override or ignore your constant. Check the host's documentation before adding a crontab, or you can end up with two runners, or none.
- **Do not disable WP-Cron before the replacement exists.** Add the server cron job, confirm events run, then set the constant. Doing it in the other order is how sites end up with no scheduler at all.
- **Do not bulk-delete scheduled events or pending actions to "clean up".** Pending rows are real work, including subscription renewals. Remove orphaned hooks one at a time, once you know which plugin created them.
- **A heartbeat is not monitoring of each job.** It tells you the scheduler is alive, not that a specific import succeeded. Jobs that matter still need their own failure handling and logs.

## What I check on a site like this

1. Site Health's scheduled events and loopback tests, and what each one reports.
2. Whether `DISABLE_WP_CRON` is set, and if so, that a server cron job actually exists and runs.
3. `wp cron event list`: overdue events, hooks from removed plugins, and duplicated hooks.
4. Whether full-page caching or a CDN means most visits never reach PHP.
5. Action Scheduler's pending actions with past due dates, and the most common hook on the failed list.
6. Any cron callback that runs longer than a minute or loops over every record.
7. On multisite, whether every subsite's schedule is run, not just the main site's.
8. Whether anything alerts a human when the scheduler stops.

WP-Cron is a reasonable default for a small site and an unreliable one for anything that sends money, emails or data on a schedule. The fix is rarely clever: a real cron job, small resumable jobs, and a heartbeat that someone will hear. What makes it worth an audit is that the failure is silent, so a site can be broken for weeks while every page still loads. Checking these signs takes less than an hour, and it is usually the cheapest reliability fix on a WordPress site.
