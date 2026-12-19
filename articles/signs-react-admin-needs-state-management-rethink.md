---
title: "Signs your React admin needs a state management rethink"
slug: signs-react-admin-needs-state-management-rethink
date: 2026-12-19
category: React & Frontend
excerpt: "When a React admin shows stale data, loses filters on refresh and needs four files changed for one field, the state layer is the cause. Here are the signs I look for, how I sort state into kinds, and how to fix it without a rewrite."
readTime: 11 min
tags: [react, state-management, tanstack-query, zustand, typescript, admin-ui, frontend, saas, agency]
---

# Signs your React admin needs a state management rethink

> **In short**
> - **The problem:** a React admin panel starts showing old data after a save, forgets filters when someone refreshes, and turns small tickets into week-long changes. Staff stop trusting the screens and the team slows down, and the cause is usually where the app keeps its data, not any single bug.
> - **What I do about it:** I sort every piece of state into one of five kinds (server data, URL, form, local UI, and the small part that is truly shared), give each kind one home, and move the app over one screen at a time instead of rewriting it.
> - **Who this is for:** agencies and product teams maintaining a React admin or SaaS dashboard that has grown past its first year, and leads deciding whether it needs a rebuild.

The ticket looks harmless: "After editing a customer, the list still shows the old email until you reload." Someone fixes it by dispatching a second action after the save. A month later the same bug appears on orders, then on products. Each fix adds another line that keeps two copies of the same data in step by hand.

Meanwhile, a different ticket says the order filters reset whenever someone opens an order and comes back. Another says typing in the search box makes the whole page stutter. They look like three unrelated bugs, filed by three different people.

They are usually one problem. The admin has no clear rule for where each kind of state lives, so data ends up in whichever place was closest when the feature was built. It fails a little on every screen, and the cost shows up as slower tickets and staff who keep a spreadsheet "just to be sure."

## Sign one: server data is copied into a global store

The most common version: the app fetches orders, then saves them into Redux, Zustand or a React context, and every screen reads from there. Now there are two copies of the truth, the database and the store, and the code has to keep them in step manually after every save, delete and background change.

That is where "the list shows the old value" comes from, and why every mutation ends with a handful of dispatches to patch the store, one of which is always missing.

Server data is a different kind of thing from UI state. It is owned by someone else, it goes stale, other people change it, and it needs loading, error, caching and refetch behavior. A server-state library such as TanStack Query exists for exactly this. Its default `staleTime` is `0`, meaning cached data is treated as stale immediately and refetched when a component mounts or the window regains focus. That is a deliberately cautious default, and you raise it per query when you know how fresh the data needs to be. I covered keys, freshness and mutations in [React data-fetching patterns I trust before a dashboard lies](/article/react-data-fetching-patterns-i-trust-before-dashboard-lies/).

If your store has slices named after database tables (`orders`, `customers`, `products`), this sign applies to you.

## Sign two: every keystroke re-renders the whole screen

A single `AppContext` holding the current user, the theme, the open modal, the filter text and the selected rows is easy to start with. The catch is that when a context value changes, every component that reads that context re-renders, whether or not it uses the part that changed.

So typing in a search box that writes to the shared context re-renders the sidebar, the header and a 500-row table on every keystroke. Teams then wrap everything in `memo`, which treats the symptom.

Context is a good tool for values that rarely change: the signed-in user, the locale, feature flags. It is a poor tool for values that change many times a second. When the profiler shows a whole page lighting up for one input, the fix is usually moving state closer to where it is used, not more memoization.

## Sign three: filters and pagination vanish on refresh

If a support lead can't send a colleague a link to "open refunds over $100, page 3, sorted by date," the filter state lives in memory instead of the URL. Refresh, back button, or opening an order and returning all reset it.

This one costs real time in an admin, because back-office work is repetitive: people run the same filtered views all day. Putting filters, sort order, the current page and the selected tab into the query string makes views shareable, bookmarkable and survivable. It also gives server-state queries a natural key: the URL parameters become part of the query key, so each filtered view caches separately.

## Sign four: `useEffect` chains keep state in step with other state

A pattern that shows up in almost every struggling admin I've looked at:

```tsx
const [items, setItems] = useState<LineItem[]>([]);
const [total, setTotal] = useState(0);

useEffect(() => {
  setTotal(items.reduce((sum, i) => sum + i.price * i.qty, 0));
}, [items]);
```

`total` isn't state. It is a calculation from `items`. Storing it means an extra render on every change, a moment where the two disagree, and a place for bugs when someone updates one without the other. Multiply that by a dozen effects that watch each other and nobody can predict the order things happen in.

The rule I hold to: if a value can be computed from other state during render, compute it. Use `useMemo` only if the calculation is measurably expensive.

```tsx
const [items, setItems] = useState<LineItem[]>([]);
const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);
```

When a code review shows effects whose only job is to call another setter, the state model has drifted.

## Sign five: one form field means editing four files

Adding a "VAT number" field to a customer form should touch the form and the API type. In an over-centralized app it also touches an action type, a reducer, a selector and an initial state file, because the form's in-progress values live in the global store.

Draft form values belong to the form. Nobody else on the page needs to know what someone has typed but not yet saved. A form library or plain local state keeps them where they are used, and the store stays for things that really are shared. I wrote about the form side in [React form state and TypeScript validation I trust in admin UIs](/article/react-form-state-typescript-validation-i-trust-in-admin-uis/).

## Sign six: nobody can say where a value lives

Ask three engineers on the team "where does the selected warehouse live?" If you get three answers (a context, a Zustand store, `localStorage`), the app has accumulated tools without a rule for them. Each was a reasonable choice when added; together they mean every feature starts with archaeology.

This is the sign that matters most to a hiring manager or agency owner, because it shows up in estimates. A team that can't answer quickly pads every ticket, and it's right to.

## The fix: five kinds of state, one home each

The rethink is not "replace Redux with the library of the year." It is a sorting exercise. I go through the app and put every piece of state into one of five kinds:

| Kind | Examples | Home |
| --- | --- | --- |
| **Server data** | orders, customers, settings, counts | A server-state library (TanStack Query, or RTK Query if the app is already on Redux Toolkit) |
| **URL state** | filters, sort, page, active tab, selected record ID | The query string or route params |
| **Form state** | unsaved field values, validation errors, dirty flags | The form component or a form library |
| **Local UI state** | is this dropdown open, which row is hovered | `useState` in the component that owns it |
| **Shared client state** | sidebar collapsed, bulk-selection across panels, an unsaved draft spanning steps | A small store, or context for rarely-changing values |

The last row is always the smallest. In most admins I've seen, once server data, URL state and forms move out, very little remains that needs a global store at all. That's the point: a global store becomes a short list of values with a clear reason to be shared, instead of the place everything ends up.

When something does need a store, I keep it small and read it with selectors so components only re-render for the slice they use. With Zustand v5, a component that picks several values returns a new object each time, so it needs `useShallow` to avoid re-rendering on every store change:

```tsx
import { create } from 'zustand';
import { useShallow } from 'zustand/react/shallow';

type BulkSelection = {
  selectedIds: number[];
  toggle: (id: number) => void;
  clear: () => void;
};

export const useBulkSelection = create<BulkSelection>()((set) => ({
  selectedIds: [],
  toggle: (id) =>
    set((s) => ({
      selectedIds: s.selectedIds.includes(id)
        ? s.selectedIds.filter((x) => x !== id)
        : [...s.selectedIds, id],
    })),
  clear: () => set({ selectedIds: [] }),
}));

// In a component that needs two values:
const { selectedIds, clear } = useBulkSelection(
  useShallow((s) => ({ selectedIds: s.selectedIds, clear: s.clear })),
);
```

Notice what is not in that store: the orders themselves. The selection holds IDs, and the rows come from the server-state cache. If an order changes on the server, the table shows the change and the selection is still valid.

## Migrate one screen at a time

The rewrite is almost never worth it. A state rethink can be done screen by screen, because each kind of state can move independently:

1. **Pick the screen with the most bug tickets.** Usually a list with filters and a detail panel.
2. **Move its server data first.** Replace the store slice and its fetch actions with queries and mutations. Delete the manual "patch the store after save" dispatches. This alone closes most stale-data bugs.
3. **Move its filters into the URL.** Read them from the query string and include them in the query key.
4. **Push form and UI state down** into the components that own them.
5. **Delete the dead slice.** If nothing else reads it, remove it in the same pull request, so the old and new paths don't live side by side for months.

Each step ships on its own. After two or three screens the team has a pattern to copy. It is the same incremental approach I describe in [Rescuing a stalled software project: the first 30 days](/article/rescuing-stalled-software-project-first-30-days/).

## Trade-offs, and when not to do this

- **A working Redux Toolkit app doesn't need replacing.** If the team knows it well, RTK Query handles server data inside the same toolkit. The rethink is about where each kind of state lives, not which library's name is on it.
- **Small admins don't need a store at all.** For a handful of screens, `useState`, URL parameters and a fetch helper are enough. Adding a library early adds a concept every new engineer has to learn.
- **The URL isn't for everything.** Sensitive values, huge selections and transient UI flags make ugly, fragile URLs. Put in the query string what someone would reasonably want to bookmark or share.
- **Raising `staleTime` trades freshness for fewer requests.** For stock levels, payment status or anything staff act on immediately, keep data fresh and refetch after mutations. Caching aggressively there brings the stale-data bug back in a different form.
- **The transition has a cost.** For a few weeks, screens use two patterns. That is acceptable only if each moved screen deletes its old code and new features use the new pattern from day one.
- **Some admins should not be React-heavy at all.** If most screens are forms and tables, a server-rendered approach may serve better, which I compared in [Livewire or React for a Laravel admin panel](/article/livewire-or-react-laravel-admin-panel-how-i-choose/).

## What I check on a React admin like this

1. Is any server data (records, lists, counts) copied into a global store or context? If yes, that's the first thing to move.
2. Can a filtered, sorted, paginated view be shared as a link and survive a refresh?
3. Does typing in an input re-render components that don't use it? I check with the React DevTools profiler, not by guessing.
4. Are there effects whose only job is to set state derived from other state?
5. Do unsaved form values live in the form, or in a shared store?
6. Can the team answer "where does this value live?" for any piece of state in one sentence?
7. After a save, does every screen showing that record update without a manual dispatch or a reload?
8. Is there one documented rule (even a short README section) for which kind of state goes where?

A React admin rarely needs a new state library. It needs a rule: server data in a server cache, shareable state in the URL, form drafts in forms, UI details in components, and a small, deliberate store for whatever is left. Sort the state, move one screen at a time, and delete the old path as you go. The stale lists and lost filters tend to disappear together, because they were never separate bugs in the first place.
