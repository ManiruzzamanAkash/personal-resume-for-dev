---
title: "Managed or self-hosted WordPress hosting for agency client sites"
slug: managed-vs-self-hosted-wordpress-hosting-agency-client-sites
date: 2026-12-30
category: DevOps & Cloud
excerpt: "Agencies often pick hosting on price per site and then pay for it in support hours, security patching and 2 a.m. outages. Here is how I decide between managed WordPress hosting and servers you run yourself, site by site."
readTime: 10 min
tags: [wordpress, hosting, managed-hosting, vps, devops, agency, woocommerce, server-management]
---

# Managed or self-hosted WordPress hosting for agency client sites

> **In short**
> - **The problem:** agencies choose hosting on the monthly price per site, then lose far more in unbilled hours: patching servers, chasing outages, restoring backups nobody tested, and arguing with clients about whose fault a slow site is.
> - **What I do about it:** decide per site, not per agency. Price in the people-hours, not just the invoice. Default to managed hosting for most brochure and content sites, and self-host only where you have a real reason and someone who owns the servers.
> - **Who this is for:** WordPress agencies and freelancers looking after more than a handful of client sites, and founders deciding where their agency should put them.

An agency has forty client sites spread across three hosting accounts, two VPS boxes one developer set up years ago, and a reseller plan nobody remembers signing up for. A plugin vulnerability is announced on a Friday. Some sites get patched within the hour by the host. Others wait until Monday because the only person with SSH access to the VPS is on leave.

The same agency moved its biggest WooCommerce client onto a cheap shared plan to save money, then spent a month of support hours explaining why checkout was slow during a promotion. The hosting bill went down. The cost of the account went up.

Neither of these is a hosting problem in the narrow sense. Both are a decision that was made on the wrong number.

## The real cost of hosting is people-hours, not the invoice

When agencies compare hosting, they usually compare monthly prices. A $10 server against a $30 managed plan looks like an easy win for the server. That comparison leaves out everything that actually costs money:

- **Server patching:** operating system updates, PHP upgrades, web server and database upgrades. Someone has to schedule them, run them and check nothing broke.
- **Security response:** when a vulnerability lands, who blocks it at the server, and how fast?
- **Backups and restores:** not just taking them, but restoring one every so often to prove they work.
- **Monitoring and on-call:** who gets woken up when the site goes down, and do they know what to do?
- **Support conversations:** time spent explaining to clients why something is slow or broken.

A managed WordPress host folds much of this into the price. A server you run yourself makes all of it your job. If one hour of a senior developer's time costs more than a month of the price difference, a single bad weekend erases a year of savings.

So the first step is to write the comparison properly: monthly price plus an honest estimate of hours per month, at your real internal rate. Most of the time that changes the answer.

## Managed hosting wins for most brochure and content sites

A typical agency client site is a marketing site, a blog, maybe a booking form. It gets steady traffic, has a few editors, and changes through the WordPress admin rather than through deploys. For that kind of site I default to managed hosting, because:

- **The host owns the server.** PHP upgrades, OS patches and web server configuration are their job, not yours.
- **Backups and staging come built in.** Most managed hosts give you daily backups, one-click restores and a staging copy. Building that yourself is real work.
- **Security response is faster than yours.** A host watching thousands of sites will often block a known exploit at their edge before your team has read the advisory.
- **Support is someone else's queue.** When the site is down at night, the first call goes to people who run that server for a living.

The trade is control. Managed hosts restrict what you can run. Both WP Engine and Kinsta publish lists of plugins they don't allow, usually ones that duplicate their caching or backups or put heavy load on shared infrastructure. You often can't change server-level settings, install system packages, or run long background processes. For a brochure site, that almost never matters.

## Self-hosting pays off when you need control the host won't give you

Running your own servers (a VPS or cloud instances you manage, often through a control panel) earns its keep in a few specific situations:

- **Unusual workloads.** Long-running queue workers, heavy imports, custom PHP extensions, or a search service next to WordPress. Managed platforms often limit or forbid these.
- **Large or busy WooCommerce stores.** Stores where you need to tune the database, size the object cache, and control exactly how PHP workers and timeouts behave during a sale.
- **Data or region requirements.** A client who needs their data in a specific country or on infrastructure their own team can audit.
- **Many similar sites at volume.** Once you run enough sites with the same shape, a well-automated server setup can be cheaper per site without being more work, but only after the automation exists.

The condition that matters in every one of these is ownership. Self-hosting works when a named person or team owns the servers: they patch them on a schedule, they get the alerts, and their knowledge is written down. The failure I see most often is a VPS someone set up years ago that nobody else understands. That is not self-hosting. It is a single point of failure with a monthly bill.

If you are weighing whether to go further than a single server, I have written about [when Kubernetes is worth it for a small PHP team, and when a single VPS is the better call](/article/kubernetes-small-php-team-when-single-vps-is-better/). The short version is that most agency sites never need more than one well-run box.

## Decide site by site, not once for the whole agency

The mistake is treating hosting as one agency-wide decision. "We are a managed-hosting agency" or "we run everything on our own servers" both force the wrong choice onto some clients.

I sort client sites into three rough groups:

| Site type | Default | Why |
| --- | --- | --- |
| Brochure, blog, small lead-gen | Managed | Low change, needs reliability more than control |
| Mid-size WooCommerce, membership, LMS | Managed with a performance-focused plan, or self-hosted if someone owns it | Needs tuning, but outages cost real money |
| Custom workloads, high-traffic stores, data-residency needs | Self-hosted or cloud you manage | Needs control a managed host won't give |

Most agencies end up with a mix: a managed account for the long tail of small sites and a small, well-documented set of servers for the few clients that need more. That mix is fine, as long as each group has clear rules about who owns what.

## Who holds the account matters as much as where it runs

There is a second question that agencies skip: whose name is on the hosting account?

If the agency holds every account, offboarding a client becomes a migration project, and the agency is on the hook for every billing problem and every outage. If the client holds the account and gives the agency access, the client owns the bill and the relationship with the host, and leaving is a matter of removing a user.

My default is that the client owns the hosting account for anything beyond a small bundled maintenance plan, and the agency gets its own named user. That keeps responsibilities clear and makes the handover easy if the relationship ends. Access works the same way it should inside WordPress: named people, least privilege, removed when they leave. I covered that side in [auditing WordPress user roles for sites run by editors and agencies](/article/wordpress-user-roles-audit-editors-contractors-agencies/).

## Trade-offs and when not to follow this

Defaults are a starting point, and each side has real costs.

- **Managed hosting can get expensive at scale.** Plans are often priced by visits, sites or storage. A busy site can push you into a much higher tier, and overage charges can surprise a client. Read the limits before you commit, not after a traffic spike.
- **Managed hosting can hide problems.** Aggressive page caching makes a slow site look fast to anonymous visitors while logged-in users and checkout stay slow. Test the uncached paths, not just the home page.
- **Vendor lock-in is real.** Host-specific features (their staging workflow, their CDN, their backup format) make moving harder. Keep your code in Git and your deploys host-agnostic so you can leave.
- **Self-hosting needs boring discipline.** If your team doesn't patch servers on a calendar, test restores, and keep a runbook, a cheaper server is a liability. Don't self-host to save money if nobody owns it.
- **Don't migrate working sites for ideology.** A small site that has run happily on the same host for years doesn't need moving because you changed your default. Move it when the hosting is causing a real problem.
- **Tiny sites can go even simpler.** For a five-page site with a single editor, a good managed plan may be overkill too. Match the hosting to what the site is worth to the client.

## Treat hosting as a line in your maintenance offer

Hosting decisions get much easier when they are part of how the agency sells maintenance, not something decided project by project at launch.

A clear maintenance offer says which hosting you support, what is included (updates, backups, monitoring, response times), and what costs extra. That lets you price the people-hours honestly. It also gives you a reason to say no when a client wants their site on a bargain host you can't support: you can still help, but outside the standard plan and at a different rate.

If cost is the main pressure on the self-hosted side, it is worth doing a proper review of what you actually pay for. I walked through one in [an AWS cost review for a small Laravel or WordPress setup](/article/aws-cost-review-small-laravel-wordpress-setup/).

## What I check when choosing hosting for a client site

1. What kind of site is it: brochure, content, store, or custom workload?
2. What does an hour of downtime cost the client, roughly, and who notices first?
3. Does the site need anything a managed host restricts: background workers, system packages, custom PHP extensions, or banned plugins?
4. Who will own the server if we self-host, and is their knowledge written down?
5. How are backups taken, and when did someone last restore one?
6. Whose name is on the hosting account, and how would we hand it over if the relationship ended?
7. What are the plan's limits on visits, storage and sites, and what happens when the site exceeds them?
8. Can we deploy and migrate without relying on host-specific tools?

My view is that hosting is a support decision dressed up as an infrastructure one. For most agency client sites, managed hosting is the right default because it moves the patching, backups and night-time outages onto people who do that all day, and that is worth more than the monthly saving of a cheap server. Self-hosting is the right call when a site needs control a managed host won't give and when someone on the team genuinely owns the servers. Decide per site, price in the hours, keep the client's name on the account, and the choice usually makes itself.
