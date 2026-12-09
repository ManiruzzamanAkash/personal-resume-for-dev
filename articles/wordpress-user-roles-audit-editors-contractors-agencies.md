---
title: "WordPress user roles audit for sites run by editors and agencies"
slug: wordpress-user-roles-audit-editors-contractors-agencies
date: 2026-12-09
category: WordPress
excerpt: "When editors, contractors and agencies all log in to one WordPress site, admin access spreads and nobody can say who can do what. Here are the signs your roles need an audit, and how I tighten them without blocking work."
readTime: 10 min
tags: [wordpress, user-roles, capabilities, security, woocommerce, agency, audit, permissions]
---

# WordPress user roles audit for sites run by editors and agencies

> **In short**
> - **The problem:** on a site that many people touch, almost everyone ends up as an administrator. One leaked password, one careless plugin install or one former contractor can then take down the site, change prices or export customer data.
> - **What I do about it:** I list who actually logs in and what each person needs to do, map that to a small set of roles with only those capabilities, and remove direct admin access that nobody can justify.
> - **Who this is for:** agencies and in-house teams running a WordPress or WooCommerce site where editors, freelancers, support staff and outside developers all have accounts.

The pattern is familiar. A site launches with two administrators: the owner and the developer who built it. Then a content writer joins and can't upload images as a Contributor, so someone makes them an Editor. An SEO freelancer needs to change a plugin setting, so they become an administrator "for a week". A support agency needs to look at orders. A second developer is added for a migration. Two years later, the users screen lists fourteen administrators, four of whom nobody in the business can name.

Nothing is broken, so nobody looks. Then a plugin appears that no one remembers installing, or a former freelancer's account logs in from a country the business doesn't operate in, or a product price changes overnight and the logs only say "admin". That's when someone asks who can do what on this site, and nobody has an answer.

The fix isn't a security plugin. It's an hour or two of deciding who needs which powers, and then letting WordPress enforce it.

## WordPress gives you the tools: roles are bundles of capabilities

WordPress doesn't check roles when it decides whether someone can do something. It checks **capabilities**: small, named permissions like `edit_posts`, `publish_pages`, `upload_files`, `manage_options` or `install_plugins`. A role is just a named bundle of capabilities. Code calls `current_user_can( 'edit_post', $post_id )` and WordPress works out the answer from the user's role, plus any capabilities granted to that user directly.

The default roles on a single site are Administrator, Editor, Author, Contributor and Subscriber. Multisite adds a Super Admin above all of them. WooCommerce adds Shop Manager and Customer. Other plugins add their own: a multivendor marketplace like Dokan, which I worked on at weDevs, gives each vendor a WordPress account with a role and capabilities of its own.

That model is flexible enough for almost any team. Problems start when nobody uses it and every new need is solved by promoting someone to Administrator.

## Sign 1: more administrators than people who manage the site

Administrator is the role that can install plugins, edit theme files (unless that is disabled), create other administrators and change any setting. Anyone with that role can do everything the owner can, including locking the owner out.

My rule of thumb: the number of administrators should equal the number of people who would be blamed if the site went down. For most businesses that is one to three. Writers, marketers and support staff are almost never on that list.

WP-CLI makes the first look quick:

```bash
wp user list --role=administrator --fields=ID,user_login,user_email,user_registered
```

For every name, I ask the business owner one question: "If this person left today, would anything stop working?" If the answer is no, or nobody knows who they are, the account is downgraded or removed. I keep a written note of why each remaining administrator needs that role.

## Sign 2: shared logins and accounts nobody owns

"admin / the agency password" is still common. A shared login means you can't tell who did what, can't remove one person's access without changing it for everyone, and usually can't turn on two-factor authentication without someone getting locked out.

The fix is boring and effective: one account per human, named after that human, with their work email. Agencies get one account per developer, not one account for the agency. When a contract ends, that person's account is removed the same day, and their content is reassigned to someone else. WordPress asks what to do with their posts when you delete a user, so this is not destructive if done carefully.

Automated access is a separate case. If a service such as a deployment tool or an integration needs to call the REST API, I give it its own user with the narrowest role that works and an Application Password (supported in core since WordPress 5.6). An application password inherits the capabilities of the user it belongs to, so the narrow role is what keeps it safe, not the password. I wrote more about locking down API endpoints in [the REST API routes I trust in production](/article/wordpress-rest-api-routes-i-trust-in-production/).

## Sign 3: editors who can do more than edit

On a single WordPress site, Administrators and Editors have the `unfiltered_html` capability. That lets them save raw HTML, including `<script>` tags, into posts. On multisite, only Super Admins have it.

That's fine for a small, trusted team. It's a real risk when "Editor" is the default role for every freelance writer, because a compromised editor account can then inject JavaScript that runs for every visitor, including logged-in administrators.

For sites with outside writers, I usually do one of these:

- Keep writers as **Authors** (publish and upload their own posts) or **Contributors** (submit for review, no uploads) and keep Editor for staff who review work.
- Create a custom editorial role without `unfiltered_html` for people who need to edit others' content but should not paste scripts.

## Sign 4: everyone who needs one plugin setting is an administrator

This is the most common reason admin access spreads. A plugin hides its settings page behind `manage_options`, the capability that also controls the core settings, so the only way to let the SEO person in is to make them an administrator.

Better options, in order of preference:

1. **Check whether the plugin has its own capability.** Many well-built plugins register a specific capability for their screens. WooCommerce, for example, uses `manage_woocommerce` and grants it to Shop Managers, so a store manager can run the shop without being able to install plugins.
2. **Create a custom role** with just the capabilities that person needs.
3. **Change the workflow.** If someone touches a setting twice a year, it may be cleaner for them to ask an administrator than to hold that power permanently.

A custom role should be registered once, on plugin activation, not on every page load. `add_role()` writes to the database (the `wp_user_roles` option), so calling it on every request is wasted work and makes changes harder to reason about:

```php
register_activation_hook( __FILE__, function () {
    add_role(
        'seo_manager',
        'SEO Manager',
        [
            'read'                 => true,
            'edit_posts'           => true,
            'edit_others_posts'    => true,
            'edit_published_posts' => true,
            'edit_pages'           => true,
            'edit_others_pages'    => true,
            'edit_published_pages' => true,
            'manage_categories'    => true,
            'manage_seo_settings'  => true, // a capability your SEO screen checks
        ]
    );
} );
```

The last line is the important part. Your own code, or a plugin that supports it, checks `manage_seo_settings` instead of `manage_options`, so this person gets exactly one settings screen and nothing else. If you inherit code that checks role names (`in_array( 'editor', $user->roles )`) instead of capabilities, that's worth fixing first, because it makes every role change risky.

## Sign 5: custom post types that borrow post permissions

When a plugin registers a custom post type without its own capabilities, WordPress uses the normal post capabilities. Anyone who can edit blog posts can then edit your invoices, job listings or course content too.

If a post type holds anything sensitive, give it its own capability type and let WordPress map the meta capabilities:

```php
register_post_type( 'client_report', [
    'label'           => 'Client reports',
    'public'          => false,
    'show_ui'         => true,
    'capability_type' => [ 'client_report', 'client_reports' ],
    'map_meta_cap'    => true,
] );
```

Now the post type uses capabilities like `edit_client_reports` and `edit_others_client_reports`, and no existing role has them until you grant them. That's the safe default: nobody gets access by accident.

## Sign 6: the store team has keys to the whole site

On WooCommerce sites, support staff often become administrators so they can see orders. Shop Manager exists for exactly this. It can manage products, orders, coupons and WooCommerce settings without installing plugins or managing administrators.

By default, a Shop Manager can only edit users with the Customer role. WooCommerce documents a filter, `woocommerce_shop_manager_editable_roles`, to allow other roles, such as a wholesale customer role. I would rather extend that list than promote store staff to administrator.

If customer support only needs to read orders and add notes, not change prices or settings, a custom role built from WooCommerce's capabilities is narrower still. Test it with a real support task before rolling it out, because some admin screens check more capabilities than you expect.

## Sign 7: anyone with admin can change code on production

Even with a short administrator list, the built-in plugin and theme editors let any administrator edit PHP on the live server. One typo there is a white screen; one compromised account is arbitrary code execution.

Two constants in `wp-config.php` close this off:

- `define( 'DISALLOW_FILE_EDIT', true );` removes the plugin and theme file editors.
- `define( 'DISALLOW_FILE_MODS', true );` also blocks installing, updating and deleting plugins and themes from the dashboard.

I set `DISALLOW_FILE_EDIT` on every site. `DISALLOW_FILE_MODS` only makes sense when updates go through a deployment process instead of the dashboard, because otherwise it blocks security updates too. The audit routine I describe in [my first week on a legacy WordPress codebase](/article/first-week-legacy-wordpress-codebase-audit-routine/) covers how to tell which kind of site you have.

## When not to tighten roles

Permission work can turn into its own bureaucracy. A few cases where I hold back:

- **Very small teams.** Two people who both run the business can both be administrators. Spend the time on two-factor authentication and backups instead.
- **Roles nobody will maintain.** Every custom role is something the next developer has to understand. Five clear roles beat twelve precise ones that drift out of date.
- **Plugins that ignore capabilities.** If a plugin checks `manage_options` everywhere and offers no filter, a custom role cannot help. Changing the workflow, or the plugin, is the honest fix. That is often the same conversation as [a plugin audit](/article/wordpress-site-needs-plugin-audit-not-another-plugin/).
- **Role editor plugins as the only record.** A role editor plugin is fine for exploring, but changes made through it live only in the database. On sites with staging and production, I define roles in code so both environments match.
- **Locking people out on launch day.** Tighten roles during a quiet week, tell people in advance, and keep one tested administrator account aside in case a new role is missing something.

## What I check on a project like this

1. How many administrators exist, and can the owner justify each one by name?
2. Does every account belong to one identifiable person, with no shared logins?
3. Are former staff, freelancers and agency developers removed, with their content reassigned?
4. Do outside writers have Author or Contributor rather than Editor, or a role without `unfiltered_html`?
5. Do custom code and plugins check capabilities, not role names, and do sensitive post types have their own capabilities?
6. Do store staff use Shop Manager or a narrower custom role instead of Administrator?
7. Is `DISALLOW_FILE_EDIT` set, and are integrations using their own low-privilege users with application passwords?
8. Are custom roles defined in code and registered on activation, so staging and production match?

User roles are one of the cheapest security and reliability improvements a WordPress site can get, and one of the most neglected, because nothing visibly breaks while access quietly spreads. The work is mostly a conversation: who logs in, what they need to do, and who is responsible if it goes wrong. Once that's written down, WordPress's capability system can enforce it, admin access goes back to the few people who should have it, and the next contractor gets exactly the access their job needs.
