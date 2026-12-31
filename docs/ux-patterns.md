# UX Patterns & Navigation Flows

Companion to `AGENTS.md` Section 4. Standard, proven flows — reuse them
instead of inventing per-screen navigation. If a flow needs a workaround
(nested modals, param merging, hidden-route lists), that is a signal the
flow is wrong, not that the workaround is needed.

---

## Contents

- [1. Standard module flow](#1-standard-module-flow)
- [2. Forms & pickers are full screens](#2-forms--pickers-are-full-screens)
- [3. Cross-screen results travel via shared state](#3-cross-screen-results-travel-via-shared-state)
- [4. "Create new" from a search-with-no-results](#4-create-new-from-a-search-with-no-results)
- [5. Bottom navigation & FAB patterns](#5-bottom-navigation--fab-patterns)
- [6. Anti-patterns (flag and fix, never build on)](#6-anti-patterns-flag-and-fix-never-build-on)

## 1. Standard module flow

Every CRUD module follows the same shape:

```
List screen (search bar + cards + FAB)
   │ tap card
   ▼
Detail screen (back button top-left, ⋮ menu top-right → Edit / Delete)
   │ Edit / FAB
   ▼
Form screen (full page, Save at bottom, Cancel → back)
```

- **List:** search bar + scrollable cards + floating action button. The list
  is the module's home; everything else is reachable from it.
- **Detail:** back button top-left, popup menu (⋮) top-right containing
  Edit and Delete **with icons**. Delete always asks for confirmation.
  Edit/Delete **never** appear as standalone icons on the screen itself —
  they live only inside the menu.
- **Form:** one screen for both create and edit (edit = same screen + `id`
  param). The Save button sits **inline at the end of the scrollable form
  content** — never a sticky footer (it clashes with the FAB and the
  software keyboard). Cancel returns without saving.

Consistency across modules is a feature — users learn the flow once.

## 2. Forms & pickers are full screens

- **Forms:** full-screen pages pushed onto the navigation stack. For simple
  forms (single field, quick capture), `showModalBottomSheet` is acceptable.
  Never nest modals over navigation screens.
- **Pickers** (choose-a-record screens): pushed screens with an `AppBar` —
  back button works natively.
- One navigation system per flow; every transition is a native push/pop
  animation.

## 3. Cross-screen results travel via shared state

Route params must be serializable primitives — they cannot carry callbacks,
class instances, or whole records. For picker selections, newly-created
records, and multi-step form drafts:

1. The multi-step form renders from a **draft state** (Provider/Riverpod).
2. Picker screens write the selection into the state, then
   `Navigator.pop()`.
3. A create-form opened from a picker receives a serializable flag; on save
   it writes the new record's id into the draft state, so a single `pop()`
   lands on the calling form with the new record already selected.
4. Initialize the draft **before** navigating to the form; clear it on
   submit/cancel — stale state must never leak into the next session.

Anti-patterns this replaces: callback params, merging results back through
navigation params, global "last selected" singletons.

## 4. "Create new" from a search-with-no-results

When a picker's search returns nothing, offer **"Create new '<query>'"** —
but it must navigate to the **real, full create screen** (with the query
pre-filled via a serializable param), not open a trimmed-down modal. A
half-modal creates a second, inconsistent form and breaks the flow in §3.

## 5. Bottom navigation & FAB patterns

- Use `BottomNavigationBar` or `NavigationBar` (M3) for top-level tabs.
- Export a `kFabClearance`-style constant if using a floating tab bar;
  lists and FABs use it as bottom padding so content never hides behind
  the bar.
- **Hide FAB while the keyboard is open.** Track keyboard visibility via
  `MediaQuery.viewInsetsOf(context).bottom > 0` and conditionally hide
  the FAB while typing.

## 6. Anti-patterns (flag and fix, never build on)

| Anti-pattern | Standard replacement |
|---|---|
| Nested `showModalBottomSheet` over navigation | Full-screen pushed routes |
| Callback / non-serializable route params | Draft state (Provider/Riverpod) + serializable flags |
| Quick-create dialogs with a subset of fields | Full create screen with pre-filled params |
| Per-screen hardcoded bottom padding | Shared clearance constant |
| Merging results back through navigation params | State write + `Navigator.pop()` |
| Bare pencil/trash action icons on screens | Edit/Delete live only under the ⋮ menu |
| `AlertDialog` for all confirmations | Themed in-app dialog matching the app's design language |
| Sticky footer Save button on forms | Inline Save at the end of the scrollable form content |
| `setState` for shared/app-wide state | Provider/Riverpod |
