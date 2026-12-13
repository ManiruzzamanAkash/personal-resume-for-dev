---
title: "Livewire or React for a Laravel admin panel: how I choose"
slug: livewire-or-react-laravel-admin-panel-how-i-choose
date: 2026-12-13
category: Laravel
excerpt: "Picking Livewire or React for a Laravel admin decides who you can hire, how fast you ship forms and tables, and how much API you maintain. Here is how I choose, where Inertia fits, and when I mix them."
readTime: 10 min
tags: [laravel, livewire, react, inertia, admin-panel, frontend, saas, architecture]
---

# Livewire or React for a Laravel admin panel: how I choose

> **In short**
> - **The problem:** the frontend choice for a Laravel admin panel quietly decides your hiring pool, how fast the team ships screens, and whether you end up maintaining a second codebase and an API nobody asked for. Choosing on taste costs months.
> - **What I do about it:** I default to Livewire for admin screens that are mostly forms, tables and filters, pick React (usually through Inertia) when the screens behave like an application in the browser, and contain React to the one or two features that need it when the answer is mixed.
> - **Who this is for:** founders and agencies starting a Laravel product with an admin side, and tech leads asked to justify the stack.

The decision usually gets made in the first week, by whoever sets up the repository. One engineer likes React, so the admin becomes a single-page app with a JSON API behind it. Or another engineer likes Livewire, so the admin is Blade components all the way down. Both work on day one.

The bill arrives later. The React team discovers that every settings screen now needs an endpoint, a request type, a response type, validation on both sides, and a loading state, and that a simple "add a field to the customer form" ticket touches four files in two languages. The Livewire team discovers, a year in, that the product manager wants a drag-and-drop schedule builder that works on a flaky connection, and the server round trip on every interaction makes it feel slow.

Neither stack was wrong. The question asked was wrong. "Which do we like?" should have been "what do our admin screens actually do, and who will build them for the next three years?"

## Most admin panels are server problems wearing a UI

Look at a typical admin backlog: list customers with search and filters, edit an order, approve a refund, change settings, invite a user, export a CSV, view an audit log. Every one of those reads or writes database rows, needs an authorization check on every request, and has no meaningful state that lives only in the browser.

That is the shape Livewire was built for. A Livewire component is a PHP class with public properties and methods, rendered by Blade. The browser sends user actions to the server, the component runs them with the same policies, validation and Eloquent models as the rest of the app, and Livewire patches the changed HTML back into the page. There is no separate API to design, version or secure for the admin, because the admin is not a client of the API. It is part of the app.

This is why Lara Dashboard, the open-source admin CMS I founded, is built on the TALL stack (Tailwind, Alpine.js, Laravel, Livewire). I wrote about that decision in [Open-sourcing Lara Dashboard](/article/open-sourcing-lara-dashboard-decisions-behind-laravel-admin-cms/): a Laravel developer can build a full module, from migration to datatable to edit form, without touching a JavaScript build or writing an endpoint. For a CRUD-heavy admin, that is the fastest path I know from idea to merged screen.

Livewire has also closed many of the gaps people remember from earlier versions. Livewire 3 added `wire:navigate` for single-page-style navigation between pages, and Livewire 4 added islands, which let one region of a component update without re-rendering the whole thing, plus single-file components and built-in drag-to-sort with `wire:sort`. Laravel's official Livewire starter kit now ships with the Flux UI component library. The "Livewire is only for toy forms" argument was weak before; it is weaker now.

## React earns its cost when state lives in the browser

Some admin features are not server problems. They are applications that happen to save to a server:

- a visual page, email or form builder with drag and drop
- a scheduling board or calendar where users move many items before saving
- a spreadsheet-like grid with inline editing across hundreds of cells
- anything that must keep working, or at least keep its state, on a bad connection
- dashboards that update many widgets independently on a short interval

In these, the interesting state changes many times a second and only needs the server occasionally. Sending each change over the network and diffing HTML back is the wrong model. You want the state in the browser, a mature component ecosystem (drag and drop, virtualized lists, rich text), and the option of [optimistic updates with clean rollback](/article/react-admin-optimistic-updates-tanstack-query-rollbacks/).

This is the same line Lara Dashboard draws internally: admin screens are Livewire, but the page and email builders are React, because a block editor is a client-side application. On the WordPress side, the 100+ Gutenberg blocks I worked on for SureCart are React and TypeScript for the same reason: the editing experience lives in the browser.

The other case for React is the team. If the company already has strong React engineers, a design system in React, or a customer-facing app in React, then a Livewire admin means two UI stacks and two sets of components to keep visually consistent. That cost is real, and it can outweigh Livewire's speed on CRUD.

## Inertia is the middle path most Laravel teams should consider first

When the answer is React, I rarely mean "a separate single-page app talking to a JSON API". For an admin that only Laravel serves, Inertia is usually the better shape.

Inertia lets Laravel controllers return page components instead of Blade views. Routing, middleware, authorization, validation and redirects stay in Laravel. The controller passes props to a React (or Vue, or Svelte) page, and Inertia handles navigation without full page reloads. You write React components, but you do not build or document an API for your own admin.

Inertia 2 removed several reasons teams used to reach for a full SPA. It added asynchronous requests, deferred props (load the slow data after the page renders), prefetching links on hover, and polling. Laravel's official React, Vue and Svelte starter kits are built on Inertia 2 with shadcn-style component libraries, so this is no longer an unusual setup.

The time I skip Inertia and build a real API is when the API has another consumer anyway: a mobile app, partner integrations, or a public developer platform. When I built Laravel APIs with React apps for the HR, POS and ERP suite at Akij Group, the API served mobile clients too, so it had to exist regardless, and React talking to it directly was the honest shape. If you are in that situation, invest in [typed API clients](/article/typed-rest-clients-typescript-wordpress-laravel-apis/) so the two sides cannot drift.

## The team you can hire matters more than the benchmark

Performance arguments in this debate are mostly noise for admin panels. An internal admin with a few hundred users will not be limited by Livewire's round trips or React's bundle size if either is used sensibly. What does limit you is who can work on it.

A Livewire admin can be built and maintained by Laravel developers. That is a large, affordable hiring pool, and it means a backend engineer fixing a bug in the order model can also fix the order screen in the same pull request. The failure I see most often with Livewire is the opposite of a skills gap: teams treat components as a place to put business logic, and a year later the refund rules live in a component method instead of an action class that the API and queue jobs can share.

A React admin needs people who are good at React specifically: state management, effects, accessibility of custom widgets, build tooling. Those engineers exist, but they are a different hire, and on a small team the admin often becomes the place where the one frontend specialist is a bottleneck. The failure I see most often there is a React admin that reimplements validation and permission checks in the browser, slightly differently from the server.

So I ask the founder two questions early. Who will build screens in month six? Who will maintain them in year three? The stack should match those people.

## Mixing is fine if the boundary is deliberate

The best answer for many products is both, with a clear line:

- **Default:** Livewire for lists, forms, settings, approvals, logs and reports.
- **Exception:** a React island for the one feature that behaves like an application, mounted in a Blade page and talking to a small, purpose-built endpoint.
- **Shared:** business rules live in PHP action or service classes that the Livewire component, the React feature's endpoint and any queue job all call.

The rule that keeps this healthy is that React is an exception with a written reason, not a preference that spreads. Each new React feature needs the same justification as the first: state that lives in the browser, an interaction Livewire cannot make feel right, or a component ecosystem that would take months to rebuild.

## Trade-offs and when not to follow this

- **Livewire ties the admin to the server.** Every interaction that touches component state is a network request. On high-latency connections, or for interactions that fire constantly, that shows. Alpine.js and Livewire 4's client-side directives help, but if the core of your admin is heavy client interaction, start with React.
- **Livewire components are easy to make too large.** One component with fifteen public properties and three modals becomes hard to test and slow to update. Split early, and keep domain logic out of components.
- **React adds a second toolchain forever.** Node versions, bundler upgrades, dependency audits and a second test runner are ongoing costs, not setup costs. A two-person Laravel team should feel that before choosing it.
- **Inertia is not an API.** If you later need a mobile app, Inertia controllers will not serve it. You will build the API then. That is usually fine; building it early "just in case" is the more expensive mistake.
- **Admin builders change the question.** If your admin is mostly standard CRUD and you are happy to consume a package, a Livewire-based admin builder such as Filament can remove most of the work. The choice then is less Livewire versus React and more build versus adopt.
- **Do not split stacks by personality.** Two engineers who each prefer a different tool is not a reason to run both. The boundary has to come from what the features need.

## What I check before choosing a frontend for a Laravel admin

1. What share of the planned screens are lists, forms, filters and settings, versus builders, boards and live grids?
2. Does any feature need to keep working, or keep unsaved state, on a poor connection?
3. Is there another consumer (mobile app, partners, public API) that forces a JSON API to exist anyway?
4. Who will build screens in six months, and are they Laravel developers or React developers?
5. Is there an existing design system or customer app whose components the admin should share?
6. Where will business rules live so that components, endpoints and jobs all call the same code?
7. If we mix stacks, what is the written rule for when a feature is allowed to be React?
8. Would an existing admin builder cover most of this, making the frontend choice smaller than it looks?

My default for a Laravel admin is Livewire, because most admin work is reading and writing rows under authorization, and keeping that in one language with no extra API is the fastest and cheapest way to ship it well. I choose React, almost always through Inertia, when the screens are genuinely client-side applications or the team is already a React team, and I build a separate API only when something other than the admin needs it. When a product needs both, I keep React as a deliberate exception with a written reason and keep the business rules in PHP, so the frontend choice stays a decision about interaction, not about where the product's logic lives.
