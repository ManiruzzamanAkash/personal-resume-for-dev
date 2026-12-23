---
title: Standardizing Docker local dev for a WordPress agency team
slug: standardizing-docker-local-dev-wordpress-agency-team
date: 2026-12-23
category: DevOps & Cloud
excerpt: "When every developer runs client sites differently, onboarding takes days and bugs reach production first. Here is what I standardize in a WordPress agency's Docker setup, how I keep client data safe, and when Docker is the wrong call."
readTime: 10 min
tags: [docker, wordpress, local-development, docker-compose, wp-cli, xdebug, agency, devops]
---

# Standardizing Docker local dev for a WordPress agency team

> **In short**
> - **The problem:** in many agencies every developer runs client sites a different way, so a new hire loses days getting set up, and bugs show up on the live site because nobody's laptop matched it. That is paid time nobody can bill and fixes the client sees first.
> - **What I do about it:** agree on a small contract every project follows (the same PHP and database versions as production, the same few commands, safe data and email handling) and put it in a template each project copies. The tool underneath matters less than the contract.
> - **Who this is for:** WordPress agencies and in-house teams with three or more developers looking after many client sites.

A developer picks up a ticket on a client site they have not touched in six months. The README says "run Local and import the database". Their copy of Local is on a different PHP version, the database dump is from last spring, and the client's custom plugin throws a fatal error on boot. Two hours later they have a working site and have not started the ticket.

The same agency ships a fix that works on every laptop and breaks the live site, because production runs an older PHP version than anyone has installed. Another developer runs a WooCommerce renewal test locally against a copy of the live database, and real customers get emails.

None of this is a Docker problem. It is a missing agreement. Docker is just a good way to write that agreement down so a machine enforces it.

## Standardize the contract, not the perfect stack

Teams that try to standardize local development often start by arguing about tools: Docker Compose versus DDEV versus wp-env versus whatever the loudest developer likes. That argument rarely ends, and it misses what actually causes the pain.

What every project needs is a short contract:

- **Runtime:** which PHP version, web server and database version this project runs, matching production.
- **Commands:** the same handful of verbs on every project: start, stop, run WP-CLI, pull a database, turn debugging on.
- **Data:** where a local database comes from, and what is removed from it first.
- **Side effects:** where email, payments and outbound webhooks go when you are on a laptop.

If a project meets that contract, I do not much care whether the files underneath are plain Compose or a wrapper. If it does not, no tool choice will save it.

## Pin the runtime to what production actually runs

The single most useful line in a project's Docker setup is the PHP version, and it should be copied from the production host, not chosen by preference. The official `wordpress` image on Docker Hub publishes tags per PHP version and web server, such as `php8.3-apache` and `php8.3-fpm`, so pinning is one line.

The database gets the same treatment. If the client's host runs MariaDB, run that MariaDB major version locally, not MySQL "because it's close enough". Differences in SQL modes and defaults between versions are exactly the bugs you want to find on a laptop.

The official image ships without extra PHP extensions, so anything production has that the image does not (Xdebug for local work, or an extension a client plugin depends on) goes in a short Dockerfile that builds on it:

```dockerfile
# docker/wordpress/Dockerfile
FROM wordpress:php8.3-apache

# Xdebug is installed but stays off until XDEBUG_MODE says otherwise.
RUN pecl install xdebug && docker-php-ext-enable xdebug
```

When the client's host upgrades PHP, the project changes one tag, every developer gets the new runtime on their next start, and the upgrade gets tested before it reaches production. That is the whole point.

## Mount only the code you own

A WordPress project has two kinds of files: the ones the agency writes (a custom theme, a client plugin, maybe some must-use plugins) and everything else (core, third-party plugins, uploads). Only the first kind belongs in the repository and in a bind mount.

```yaml
# compose.yaml (trimmed)
services:
  wordpress:
    build: ./docker/wordpress
    ports: ["8080:80"]
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wp
      WORDPRESS_DB_PASSWORD: wp
      WORDPRESS_DB_NAME: wp
      WORDPRESS_CONFIG_EXTRA: |
        define( 'WP_ENVIRONMENT_TYPE', 'local' );
        define( 'WP_DEBUG', true );
        define( 'WP_DEBUG_LOG', true );
      XDEBUG_MODE: ${XDEBUG_MODE:-off}
      XDEBUG_CONFIG: client_host=host.docker.internal
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - wp_core:/var/www/html
      - ./wp-content/themes/client-theme:/var/www/html/wp-content/themes/client-theme
      - ./wp-content/plugins/client-plugin:/var/www/html/wp-content/plugins/client-plugin
      - ./wp-content/mu-plugins:/var/www/html/wp-content/mu-plugins

  db:
    image: mariadb:11.4   # match the production host's major version
    environment:
      MARIADB_DATABASE: wp
      MARIADB_USER: wp
      MARIADB_PASSWORD: wp
      MARIADB_RANDOM_ROOT_PASSWORD: "1"
    volumes:
      - db_data:/var/lib/mysql

  mailpit:
    image: axllent/mailpit
    ports: ["8025:8025"]

volumes:
  wp_core:
  db_data:
```

Two reasons for this shape. First, it keeps the bind-mounted tree small, and file sharing between the host and containers is noticeably slower on macOS and Windows than on Linux, so mounting all of WordPress is the usual cause of "Docker is slow". Second, it keeps the repository honest: if a third-party plugin is needed, it is installed by a command or Composer, with a version, not committed as a folder someone copied from production years ago.

The credentials in this file are throwaway local values. Anything real, such as a licensed plugin key or a staging API token, goes in an untracked `.env` file, never in the Compose file. I wrote more about secrets and healthchecks in Compose in [Docker Compose healthchecks and secrets](/article/docker-compose-healthchecks-secrets-parity-i-trust/).

## The same commands on every project

The part of a standard that saves the most time is the boring part: the same verbs everywhere. A developer moving between ten client sites should not need to read ten READMEs.

I keep these as small scripts in `bin/`, so they work the same in a terminal, in an editor task and in CI:

```bash
#!/usr/bin/env bash
# bin/wp — run WP-CLI against this project's site
exec docker compose run --rm cli wp "$@"
```

The `cli` service uses the official `wordpress:cli` image with the same volumes and database settings as the site. One detail catches people: the CLI image runs as a different user (UID 82) than the Debian-based Apache image's `www-data` (UID 33), so commands that write files can fail on permissions. Setting `user: "33:33"` on the CLI service avoids that.

The full set I expect on every project:

| Command | Does |
| --- | --- |
| `bin/up` / `bin/down` | Start and stop the stack |
| `bin/wp …` | WP-CLI against the local site |
| `bin/db-pull` | Fetch a sanitized database and import it |
| `bin/debug on` / `off` | Restart with `XDEBUG_MODE=debug` or `off` |

Xdebug stays off by default because it slows every request. Xdebug 3 connects to the editor on port 9003. On Linux, `host.docker.internal` only resolves because of the `host-gateway` line in the Compose file, which is the most common reason step debugging "works on Mac, not on Linux".

## Production data never comes down raw

Pulling a live database to a laptop is normal and often necessary. Pulling it unmodified is how customer data ends up on a stolen laptop, and how a local test emails real people.

`bin/db-pull` should do three things, in this order:

1. Export from **staging**, or from production through a read-only path, with `wp db export`.
2. Sanitize before it touches a laptop: replace user and customer email addresses with generated ones, clear session tokens and API keys stored in options, and blank payment gateway credentials. On WooCommerce stores, that includes order addresses and any plugin tables that hold customer details.
3. Import locally and rewrite URLs with `wp search-replace 'https://client.example' 'http://localhost:8080' --all-tables --skip-columns=guid`.

Where possible the sanitizing runs on the server, so the raw dump never leaves it. If a team cannot do that yet, a seeded database with realistic fake content is a better default than a raw copy.

## Email and payments go nowhere real

Every local stack should make it impossible to email a real customer by accident. Mailpit catches mail over SMTP on port 1025 and shows it in a web inbox on port 8025. It replaces MailHog, which is no longer maintained. The official WordPress image does not route mail anywhere useful by itself, so a small must-use plugin points WordPress at Mailpit, and only on local:

```php
<?php
// wp-content/mu-plugins/local-mail.php
add_action( 'phpmailer_init', function ( $mailer ) {
    if ( 'local' !== wp_get_environment_type() ) {
        return;
    }
    $mailer->isSMTP();
    $mailer->Host        = 'mailpit';
    $mailer->Port        = 1025;
    $mailer->SMTPAuth    = false;
    $mailer->SMTPAutoTLS = false;
} );
```

`WP_ENVIRONMENT_TYPE` is what makes this safe. WordPress accepts `local`, `development`, `staging` and `production`, and falls back to `production` when the value is missing or invalid. Setting `local` in the Compose file gives every plugin a reliable way to ask "am I on a laptop?", and the agency's own code should check it before calling anything that costs money or reaches a person.

Payments follow the same rule. Having built payment gateway integrations and subscription billing, the setting I care most about locally is the one that guarantees test mode. Live keys should not exist in a local `.env` at all, and gateway plugins should be switched to sandbox credentials as part of `bin/db-pull`, not by a developer remembering to.

## One template, copied on purpose

The standard lives in one starter repository: Dockerfile, Compose file, `bin/` scripts, the Mailpit mu-plugin and a README that fits on one screen. New projects copy it. Old projects adopt it when someone next works on them, not in a big migration week.

I prefer copying over a shared base that every project pulls from. A shared base sounds DRY, but one change to it can break forty client sites at once, including ones nobody has budget to fix this month. A versioned template, with a note in each project saying which version it started from, keeps changes deliberate.

This also makes onboarding measurable. A new developer should be able to clone any project and reach a working site with `bin/up` and `bin/db-pull`. If they cannot, the template has a bug. I covered the rest of that first fortnight in [onboarding an engineer onto a plugin codebase](/article/onboarding-engineer-plugin-codebase-two-weeks/).

## Where wp-env and DDEV fit

Writing your own Compose setup is not always the right call.

- **wp-env** (`@wordpress/env`) is the WordPress project's own tool, configured with a `.wp-env.json` file. It is very good for developing and testing a single plugin or theme against several WordPress and PHP versions. It runs on Docker by default, and in 2026 it gained an experimental Playground runtime (`--runtime=playground`) that uses SQLite instead of MySQL and does not support `wp-env run`. That makes it handy for quick plugin checks and a poor match for reproducing a client's production database.
- **DDEV** wraps Docker with WordPress-aware defaults (`ddev config --project-type=wordpress`), built-in Mailpit and Xdebug toggles. For an agency without someone who wants to own a Docker template, adopting DDEV is often the better decision, as long as each project still pins the PHP and database versions in its config and follows the same data rules.

Whichever one a team picks, the contract above still applies. A wrapper gives you the commands. It does not decide what data is safe to pull.

## When not to standardize on Docker

- **A one-developer agency with a few brochure sites.** A desktop tool like Local, kept on the right PHP version, may be enough. Standardization pays back with team size and project count.
- **Machines that cannot run it well.** Docker on an older laptop with limited memory is a daily tax. If half the team is on such hardware, fix that first or pick lighter tooling.
- **Projects with production quirks you cannot reproduce.** Some managed hosts add object caching, a custom PHP build or a CDN layer you cannot run locally. Docker narrows the gap; a staging site on the real host is still needed for the last mile.
- **Do not convert every project at once.** Migrating forty dormant client sites is unbillable work with little return. Adopt the template when a project is next touched.

## What I check in an agency's local setup

1. Each project's PHP and database versions match what its production host actually runs.
2. Only agency-owned code is in the repository and bind-mounted; core and third-party plugins come from images or Composer.
3. The same start, stop, WP-CLI, database and debug commands work on every project.
4. Databases are sanitized before they reach a laptop, including WooCommerce customer and order data.
5. Local email goes to Mailpit, and nothing local holds live payment keys.
6. `WP_ENVIRONMENT_TYPE` is set to `local`, and custom code checks it before any side effect.
7. A new developer can reach a working site from a clean clone without asking anyone.
8. The template is versioned, and each project records which version it uses.

A good local setup for a WordPress agency is less about Docker than about agreeing what "running the site" means, and then making the agreement the default. Pin the runtime to production, mount only your own code, give every project the same commands, and make it impossible for a laptop to email a customer or charge a card. Do that, and onboarding gets much shorter, and "it worked on my machine" stops being a phrase anyone needs.
