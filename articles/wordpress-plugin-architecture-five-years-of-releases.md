---
title: "Shaping a WordPress plugin to survive five years of releases"
slug: wordpress-plugin-architecture-five-years-of-releases
date: 2026-12-14
category: Architecture
excerpt: "Most plugins are built for release one, then fight their own past for years. Here is how I shape a WordPress plugin so it can keep shipping: a small public contract, staged deprecations, versioned migrations and isolated dependencies."
readTime: 11 min
tags: [wordpress, plugin-architecture, backward-compatibility, deprecation, database-migrations, software-architecture, agency, saas]
---

# Shaping a WordPress plugin to survive five years of releases

> **In short**
> - **The problem:** a plugin that started small turns into a minefield by year three. Every refactor breaks someone's add-on, theme override or custom snippet, so the team stops refactoring, and releases slow to a crawl while support tickets pile up.
> - **What I do about it:** decide early which parts of the plugin are a public promise and keep that part small. Retire old behavior in steps, version the database, declare requirements honestly, and keep third-party libraries from colliding with other plugins.
> - **Who this is for:** product teams and agencies maintaining a commercial or widely installed WordPress or WooCommerce plugin, and hiring managers judging whether a candidate has maintained one.

The pattern is easy to recognize. A developer renames a filter because the old name was confusing. The change passes review, the tests are green, and the release goes out. The next morning, support has a dozen tickets from sites whose custom pricing silently stopped working, because an add-on or a snippet in someone's `functions.php` hooked into the old name. Nobody on the team knew those sites existed.

After a few of those mornings, teams stop touching anything. Classes grow because splitting them feels risky, and new features get bolted on next to old ones. The plugin starts to feel old, not because the code is old, but because nobody can change it safely.

I have spent most of my career on plugins that live for years: Dokan and WP ERP at weDevs, the Paysera WooCommerce gateway, and SureCart, which I have worked on as it grew from 1K to more than 100K active installs. The shape below is what I aim for from the start. None of it is exotic. It just has to be decided before the plugin is popular, because after that every decision is a compatibility question.

## A long-lived plugin is a contract with code you will never see

A SaaS team knows its API clients. A plugin team does not. Once a plugin is installed on thousands of sites, other code starts depending on it: add-ons, themes that override its templates, agency snippets, integrations from other vendors, and other plugins that read its tables directly.

That code is not in your repository, your tests do not run it, and its authors will not read your changelog. So every part of the plugin that outside code can touch has to be treated as a public API, whether or not you meant it to be one.

The consequence is simple: **the smaller the public surface, the more freely you can change everything else.** Most of the architecture below is a way of keeping that surface small and deliberate.

## Split the code into a small public layer and internals you can rewrite

I organize a long-lived plugin into three rings:

- **The contract.** Hooks and filters you document, REST routes and their response shapes, template files themes may override, public PHP functions and classes, JavaScript events, and database tables or option names that add-ons are allowed to read.
- **The application.** Services, domain objects and controllers that implement features. Other developers can see them, but they are not promised to anyone.
- **The internals.** Query helpers, caches, adapters for payment gateways or external APIs. These change whenever they need to.

The practical rules that come out of this:

- Mark everything outside the contract as internal. An `@internal` docblock tag, a namespace such as `Vendor\Plugin\Internal`, and `final` classes all tell outside developers, and your own team, that this code can change without notice.
- Expose a small facade for what add-ons genuinely need, for example a `myplugin_get_order( $id )` function that returns a stable object, instead of letting them instantiate your repository classes.
- Put real behavior behind interfaces at the edges you expect to swap, such as payment gateways, mailers and storage. I wrote about this in [WordPress plugin dependency injection](/article/wordpress-plugin-dependency-injection-service-containers/).

Writing the contract down is also the best onboarding document a plugin team can have, which is why it is the center of my [two-week onboarding plan](/article/onboarding-engineer-plugin-codebase-two-weeks/).

## Every hook you fire is a promise, so add them on purpose

Hooks are what make WordPress plugins extensible, and they are also the easiest way to freeze a codebase. A `do_action()` placed in the middle of a 300-line method means the method can never be split in a way that changes when, or with what arguments, that action fires.

My rules for hooks in a plugin meant to last:

- **Fire hooks at stable moments, not inside implementation details.** "After an order is created" and "before a subscription renews" will make sense in five years. "Inside the loop that builds line items" will not.
- **Pass data you are willing to support.** Passing a full internal object hands its whole public API to every listener. Often an ID plus a small, documented array or value object is safer.
- **Prefix and document every hook,** with an `@since` version in the docblock. An undocumented hook is still a contract the moment someone finds it, but at least a documented one is a contract you chose.
- **Prefer one well-placed filter over five scattered ones.** Every extra extension point is something you have to support for years.

## Deprecate in steps, never delete in one release

Things in the contract will still need to change. The trick is to make the change in stages so outside code gets a warning before it breaks.

WordPress has had the tools for this since version 4.6: `_deprecated_function()`, `_deprecated_hook()`, `apply_filters_deprecated()` and `do_action_deprecated()`. They keep the old behavior working and raise a deprecation notice when `WP_DEBUG` is on, so developers see it in their own environments rather than in a customer's broken checkout.

Renaming a filter then looks like this:

```php
$total = apply_filters( 'myplugin_cart_total', $total, $cart );

// Keep the old name working, with a notice, until the removal release.
$total = apply_filters_deprecated(
    'myplugin_order_total',
    array( $total, $cart ),
    '4.2.0',
    'myplugin_cart_total'
);
```

The other half is a written policy, because the code alone does not tell anyone when the old name will go away. Mine is usually: deprecated in one major version, mentioned in the changelog and the developer docs, removed no earlier than the next major version. Paid add-ons maintained by your own team get updated before the removal ships, not after.

## The database needs versioned migrations, not activation hooks

The most common schema mistake in long-lived plugins is putting table creation and data changes in the activation hook. The activation hook does not run when a plugin is updated, only when it is activated. A site that updates from 3.x to 4.x through the dashboard or auto-updates never gets the new column, and the bug only shows up on real sites.

What works is a stored schema version and an upgrade routine that runs when the code is newer than the database:

```php
add_action( 'admin_init', function () {
    $installed = get_option( 'myplugin_db_version', '0' );

    if ( version_compare( $installed, MYPLUGIN_DB_VERSION, '<' ) ) {
        ( new \MyPlugin\Internal\Migrator() )->run_from( $installed );
    }
} );
```

Inside the migrator, each step is a small, named, idempotent unit, one per schema version, so a site that skipped five releases runs all five in order. Three rules keep this safe:

- **Never block a request with a big data migration.** Adding a column is quick. Rewriting a million rows is not. Large backfills run as batched background jobs, as I described in [Action Scheduler patterns for WooCommerce plugins](/article/action-scheduler-patterns-woocommerce-plugins/), and the code reads both the old and new shape until the backfill finishes.
- **Expand, then contract.** Add the new column or table, write to both, migrate reads, and drop the old structure only in a later release. Dropping in the same release removes your rollback path.
- **Store the version only after a step succeeds.** If step three fails, the next request should retry step three, not skip it.

WooCommerce's move to HPOS order tables is a large public example of the same idea; I covered the plugin side in [HPOS-ready WooCommerce plugins](/article/hpos-ready-woocommerce-plugins-data-access/).

## Declare your requirements, and raise them on a schedule

A plugin that supports every PHP and WordPress version forever cannot use anything modern. A plugin that bumps requirements without warning breaks sites on update. The middle path is to declare requirements honestly and move them on a known schedule.

WordPress gives you real enforcement here. The `Requires at least` and `Requires PHP` headers in the main plugin file are checked when the plugin is activated, and since WordPress 6.5 a `Requires Plugins` header can declare dependencies on other plugins by their WordPress.org slug. WooCommerce extensions add `WC requires at least` and `WC tested up to`.

On top of the headers, I add two things:

- A cheap runtime guard at the top of the main file that checks the PHP version and shows an admin notice instead of loading code that would fatal on older PHP.
- A published support policy, such as supporting the last few WordPress releases and the PHP versions still in active or security support, announced one release before a bump.

## Bundled libraries must be isolated, or they become someone else's bug

Composer makes it easy to pull in a good HTTP client or a PDF library. In a plugin, though, every bundled library is loaded into a PHP process shared with dozens of other plugins. If two plugins ship different major versions of the same library, whichever loads first wins, and the other one fails in ways that are hard to trace back to you.

For a plugin meant to be installed widely, I prefix third-party namespaces at build time with a tool such as Strauss or PHP-Scoper, so the bundled `GuzzleHttp` becomes `MyPlugin\Vendor\GuzzleHttp`. It adds a build step, but it removes a whole category of "only breaks next to plugin X" bugs. The same thinking applies to JavaScript: depend on WordPress's own packages through `@wordpress/scripts` and its dependency extraction instead of bundling a second copy of React.

## Optional features belong behind module boundaries

Long-lived plugins accumulate features. If every feature reaches into every other one, nothing can be removed or rewritten on its own.

On larger plugins I give each optional area its own module, with a single place where it registers hooks, routes and settings, and it talks to core only through the public layer or a small internal interface. Modules can be switched on and off, tested on their own and, when needed, moved into a separate add-on. This is also where [feature flags](/article/feature-flags-wordpress-plugins-laravel-apps-without-vendor/) earn their keep, because a rewritten module can ship dark next to the old one.

## When not to build it this way

All of this costs time, and some plugins should not pay it.

- **Single-site client plugins.** A plugin that runs on one site you control has no invisible consumers. Change it freely, keep it tested, and skip the deprecation machinery.
- **Pre-product-market-fit plugins.** If the product might be rewritten in six months, a heavy contract and migration framework is premature. Keep hooks few, keep the schema simple, and add the structure once installs and add-ons arrive.
- **Over-abstraction.** Interfaces for things that will never be swapped, modules with one class each, and a facade over every function make a plugin harder to read, not easier to maintain. The goal is a small, stable contract, not maximum indirection.
- **Supporting old platforms forever.** Backward compatibility toward add-ons is worth a lot. Backward compatibility toward PHP versions that no longer get security fixes mostly costs you.

## What I check on a plugin like this

1. Is the public contract written down: documented hooks, REST routes and response shapes, overridable templates, shared tables and options?
2. Is everything outside the contract marked internal through namespaces, `final` classes or `@internal` tags?
3. Are hooks fired at stable domain moments, with documented arguments and an `@since` version?
4. Is there a written deprecation policy, and are `apply_filters_deprecated()` and `_deprecated_function()` actually used?
5. Does the plugin store a database version and run ordered, idempotent migrations on update, not only on activation?
6. Do large data changes run as batched background jobs, with expand-then-contract schema changes?
7. Are `Requires at least`, `Requires PHP` and, where relevant, `Requires Plugins` and the WooCommerce headers accurate, with a runtime guard for PHP?
8. Are bundled Composer libraries prefixed, and does the JavaScript use WordPress's shared packages instead of bundling its own copies?

A WordPress plugin survives five years of releases when the team knows exactly what it has promised to the outside world and keeps that promise small. Everything inside it can be refactored, split or rewritten as often as the product needs. Get the contract, deprecations and migrations right early, and the plugin stays changeable long after it becomes popular. Skip them, and the team ends up maintaining the past instead of building the next version.
