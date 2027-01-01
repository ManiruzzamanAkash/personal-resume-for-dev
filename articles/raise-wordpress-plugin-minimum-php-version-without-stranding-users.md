---
title: "Raising a WordPress plugin's minimum PHP version without stranding users"
slug: raise-wordpress-plugin-minimum-php-version-without-stranding-users
date: 2027-01-01
category: WordPress
excerpt: "Bumping a plugin's Requires PHP header takes one line. Doing it without white screens, silent update freezes or angry support tickets takes a plan. Here is the sequence I use: measure, announce, ship a bridge release, then bump."
readTime: 11 min
tags: [wordpress, plugin-development, php, backward-compatibility, composer, release-management, agency, saas]
---

# Raising a WordPress plugin's minimum PHP version without stranding users

> **In short**
> - **The problem:** a plugin team wants newer PHP features, so it raises the minimum version. Sites on older PHP then either crash after an update or quietly stop receiving updates, including security fixes, and nobody tells the site owner why.
> - **What I do about it:** treat the bump as a release project, not a header edit. Find out who is affected, warn them inside their own admin first, ship one clean "bridge" release, then raise the minimum with a safe loader, matching Composer settings and CI.
> - **Who this is for:** teams maintaining a widely installed WordPress or WooCommerce plugin, and agencies that ship plugins to many client sites.

The failure I see most often goes like this. A developer wants enums or readonly properties, so they change `Requires PHP: 7.4` to `Requires PHP: 8.1`, update `composer.json`, and tag a release. On WordPress.org, nothing dramatic happens. Sites on PHP 8.1 or newer update as normal. Sites on older PHP simply stop being offered the update.

That sounds safe, and it mostly is, for the plugin. For the site owner it is a trap. Their plugin is now frozen on the last compatible version. If the next release fixes a security hole, they will never get it, and the only hint is a line on the Plugins screen they may not read. Meanwhile, sites that install the plugin by uploading a zip, or through a commercial update server that doesn't check PHP, get the new code anyway and hit a fatal error.

I have maintained plugins that live on a lot of sites for a long time: Dokan and WP ERP at weDevs, the Paysera WooCommerce gateway, and SureCart as it grew past 100K active installs. Requirement bumps on plugins like these are not hard, but they punish anyone who treats them as trivial. This is the sequence I follow.

## WordPress already protects you more than you think, and less than users need

It helps to know exactly what core does with the `Requires PHP` header before planning anything.

- **Activation is blocked.** If a site's PHP is older than the plugin's `Requires PHP`, WordPress refuses to activate it and explains why.
- **Updates are withheld.** On the Plugins screen, the update row changes to an error notice: *"There is a new version of … available, but it doesn't work with your version of PHP,"* with a link to WordPress's page about updating PHP. There is no "update now" link.
- **Automatic updates skip it.** The background updater checks the same requirement before installing a plugin update.

So on the WordPress.org update path, the usual result of a bump is not a crash. It is a freeze. WordPress.org serves one current version of a plugin, so a site that cannot run that version has no way to get a fix from an older branch. The job is to make that freeze visible, short and safe.

The crash risk comes from everywhere core doesn't check: zip uploads, deploys from Git or Composer on agency servers, commercial update channels, and hosts that downgrade PHP during a migration. Those need a guard in the plugin itself, covered below.

## Pick the new minimum from what you need, not from the newest release

The right minimum is rarely "the newest PHP." I look at three things.

**What the platform does.** WordPress 7.0 raised core's own minimum to PHP 7.4 and recommends PHP 8.4 or 8.5 for new installs. A plugin requiring less than core does makes no sense, and one that requires far more than core is accepting that some sites running a fully supported WordPress can't use it.

**What PHP itself still supports.** As of today, PHP 8.2 has just reached end of life, and 8.3 is the oldest branch still getting security fixes. That is a reasonable ceiling for a minimum, not a floor to rush to.

**Which features actually pay for the bump.** Be specific. "Enums and readonly properties would remove our constant classes and half our validation code" justifies 8.1. "We'd like to use property hooks someday" is not a reason to require 8.4 today. I covered what 8.4's features are worth in [PHP 8.4 property hooks and asymmetric visibility](/article/php-84-property-hooks-asymmetric-visibility/).

My default is to require the oldest PHP version that gives you the features you will use in the next year, and to move no more than one or two minor versions at a time.

## Measure who will be stranded before you announce anything

WordPress.org publishes ecosystem-wide PHP version stats, but they describe all WordPress sites, not yours. A plugin with agency and enterprise users often looks very different from the average.

Ways to get a real number, roughly from best to worst:

- **A commercial update or license server.** If your update check already sends the site's PHP version, you have the answer in your logs.
- **Opt-in usage data.** If users have agreed to share environment data, PHP version is usually in it. Don't add tracking just for this.
- **Support tickets.** Ask for Site Health info in your support flow and you will have a rough sample within weeks.

What you want is not a percentage for a slide. It is a decision: is the affected group small enough to warn and move on, or large enough that you need a longer runway or a maintained older branch?

## Warn users inside their own admin, one release ahead

Changelogs don't reach site owners. Their dashboard does. In the release before the bump, I add a notice that only appears on sites that will be affected, only to users who can act on it:

```php
add_action( 'admin_notices', function () {
	if ( version_compare( PHP_VERSION, '8.1', '>=' ) || ! current_user_can( 'update_php' ) ) {
		return;
	}

	printf(
		'<div class="notice notice-warning is-dismissible"><p>%s <a href="%s">%s</a></p></div>',
		esc_html( sprintf(
			/* translators: %s: current PHP version */
			__( 'The next major version of Acme Orders will need PHP 8.1 or newer. This site runs PHP %s, so it will stay on the current version until PHP is updated.', 'acme-orders' ),
			PHP_VERSION
		) ),
		esc_url( wp_get_update_php_url() ),
		esc_html__( 'How to update PHP', 'acme-orders' )
	);
} );
```

A few choices in there are deliberate. `update_php` is the capability core uses for this exact situation, so editors and shop managers aren't shown a message they can't act on. `wp_get_update_php_url()` respects a host's own "how to update PHP" page if they have set one. And the copy says what will actually happen, "it will stay on the current version," instead of a vague warning.

I also register a Site Health check through the `site_status_tests` filter, because that is where agencies and hosts look during audits, and a dismissed notice is easy to forget.

The notice needs time to be seen. I aim for at least one release cycle and, for a plugin with many low-touch installs, a few months.

## Ship a clean bridge release before the bump

The last version that supports the old PHP is the one stranded sites will run for months, maybe years. So I make it worth running:

- Fix every known security issue in it, even low-severity ones. After the bump, they can't be patched for those users on WordPress.org.
- Avoid risky features in it. It should be the most boring, stable release you have shipped in a while.
- Say in the changelog that it is the last release for the old PHP version.

For plugins with their own update server, there is an extra option: keep a maintenance branch and serve security releases to sites below the new minimum. That is real work, with two branches to patch and test, so I only do it when the stranded group is large or paying.

## Make the plugin fail safely, even when WordPress doesn't check

Then the bump itself. The main plugin file has one job on old PHP: parse, notice the problem and stop. If it uses new syntax itself, PHP fails while parsing and the guard never runs. So the main file stays deliberately plain, and everything modern loads only after the check:

```php
<?php
/**
 * Plugin Name:       Acme Orders
 * Version:           3.0.0
 * Requires at least: 6.6
 * Requires PHP:      8.1
 */

defined( 'ABSPATH' ) || exit;

if ( version_compare( PHP_VERSION, '8.1', '<' ) ) {
	add_action( 'admin_notices', 'acme_orders_php_too_old_notice' );
	return;
}

require __DIR__ . '/vendor/autoload.php';
( new \Acme\Orders\Plugin( __FILE__ ) )->boot();

function acme_orders_php_too_old_notice() {
	if ( ! current_user_can( 'update_php' ) ) {
		return;
	}
	// Same markup as the earlier notice, worded as "paused" instead of "will need".
}
```

Keep `Requires PHP` identical in the main file header and in `readme.txt`, and test the guard by actually loading the plugin on the old PHP version in CI. Reading the code is not enough, because one modern expression in the main file defeats it.

## Composer has to agree with the header

Composer is where mismatches hide. Three settings matter:

```json
{
  "require": {
    "php": ">=8.1"
  },
  "config": {
    "platform": {
      "php": "8.1.0"
    },
    "platform-check": false
  }
}
```

- **`require.php`** documents the real minimum for anyone installing the package with Composer.
- **`config.platform.php`** makes Composer resolve dependencies as if it were running on your minimum version. Without it, a developer on PHP 8.4 can lock a library release that needs 8.2 or newer, and the plugin breaks on sites that WordPress considers compatible.
- **`platform-check: false`** turns off the check Composer adds to its autoloader. That check ends the request with a fatal error when PHP is too old, which is reasonable for an app but takes down a whole WordPress site when it fires inside a plugin. Your own guard in the main file does the same job politely.

If you prefix bundled libraries with Strauss or PHP-Scoper, as I recommend in [shaping a plugin for five years of releases](/article/wordpress-plugin-architecture-five-years-of-releases/), run that step against the same locked versions.

## CI should test the floor and the ceiling

A minimum version is a promise, so it needs a test. My CI matrix runs the suite on the declared minimum PHP and on the newest release, at minimum. I also run PHP_CodeSniffer with the PHPCompatibilityWP ruleset, with `testVersion` set to match the header:

```xml
<config name="testVersion" value="8.1-"/>
<rule ref="PHPCompatibilityWP"/>
```

That catches a newer function or syntax that slipped in before any site does. More on what I test in plugins in [testing WordPress plugins](/article/testing-wordpress-plugins-unit-integration-what-to-skip/).

## Trade-offs, and when not to bother

- **Small or internal plugins don't need the ceremony.** If you control every site, as with a client's custom plugin, upgrade the servers first and bump the header the same day.
- **A maintenance branch doubles patch work.** Every security fix has to be written, tested and released twice. Set an end date for it when you start.
- **Waiting too long has a cost too.** Supporting end-of-life PHP means your team can't use modern language features, and your CI keeps testing a runtime nobody should be running. The warning period should be real, but it should end.
- **A notice is not consent.** Some site owners will never see or act on it. Plan for the freeze to be permanent for part of your user base, and make the bridge release good enough to live with.
- **Don't bump PHP and break APIs in the same release.** If something goes wrong, you want one cause, not two.

## What I check on a project like this

1. The new minimum is justified by specific features the team will use, and it is not newer than it needs to be.
2. We have a real estimate of affected sites from our own data, not ecosystem averages.
3. A capability-checked admin notice and a Site Health check shipped at least one release before the bump.
4. The last compatible release has every known security fix and is labeled as the final release for the old PHP version.
5. `Requires PHP` matches in the main file header, `readme.txt` and Composer's `require.php` and `config.platform.php`.
6. Composer's platform check is off, and the main file parses on old PHP and exits with a notice instead of a fatal error.
7. CI runs on the minimum and latest PHP, with PHPCompatibilityWP set to the same minimum.
8. The PHP bump ships on its own, without unrelated breaking changes.

Raising a minimum PHP version is a one-line diff with a long tail. WordPress already stops most crashes, so the real risk is quieter: sites frozen on an old release without knowing it, and the odd site that gets new code anyway and goes down. Warn people where they will see it, make the last compatible release a good one, and make the plugin refuse to load politely on old PHP. Then the bump becomes what it should be, a routine release that lets the team write better code.
