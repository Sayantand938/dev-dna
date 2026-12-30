# UX Patterns & Navigation Flows

Companion to `AGENTS.md` Section 4. Standard, proven flows — reuse them
instead of inventing per-screen navigation. If a flow needs a workaround
(modal over modal, param merging, hidden-route lists), that is a signal the
flow is wrong, not that the workaround is needed.

---

## 1. Standard module flow

Every CRUD module follows the same shape:

```
List screen (search bar + cards + FAB)
   │ tap card
   ▼
Detail screen (back button top-left, ⋮ kebab top-right → Edit / Delete)
   │ Edit / FAB
   ▼
Form screen (root-stack modal, sticky bottom Save, Cancel → back)
```

- **List:** search bar + scrollable cards + floating action button. The list
  is the module's home; everything else is reachable from it.
- **Detail:** back button top-left, kebab menu (⋮) top-right containing
  Edit and Delete **with icons**. Delete always asks for confirmation.
  Edit/Delete **never** appear as standalone icons on the screen itself —
  they live only inside the kebab (same for "Remove" on editable line items).
  The kebab dropdown **must close on outside tap** — render a full-screen
  transparent backdrop `Pressable` as a sibling of the dropdown (both at
  the same hierarchy level so z-index works), not just toggle-on-trigger.
  A dropdown that stays open when tapping elsewhere on the screen is a bug.
- **Form:** one screen for both create and edit (edit = same screen + `id`
  param). The Save button sits **inline at the end of the scrollable form
  content** — never a sticky footer (it clashes with the tab bar, FAB and
  the software keyboard). Cancel returns without saving.

Consistency across modules is a feature — users learn the flow once.

## 2. Forms & pickers live on the root stack

- **Forms:** `presentation: 'modal'` on the **root** stack (the one that
  renders outside the tabs). Root modals cover the tab bar naturally —
  no route-hiding lists, no "hide tab bar on these routes" config.
- **Pickers** (choose-a-record screens): pushed screens that keep the
  **native header** — back button, hardware back, and swipe-back all work.
- Never stack RN `Modal` pickers over navigation screens: they break
  back-button behavior and animation consistency.
- One navigation system per flow; every transition is a native stack
  animation.

## 3. Cross-screen results travel via shared stores

Route params must be URL-serializable primitives — they cannot carry
callbacks, class instances, or whole records. For picker selections,
newly-created records, and multi-step form drafts:

1. The multi-step form renders from a **draft store** (Zustand).
2. Picker screens write the selection into the store, then `router.back()`.
3. A create-form opened from a picker receives a serializable flag
   (e.g. `?select=1`); on save it writes the new record's id into the draft
   store, so a single `back()` lands on the calling form with the new record
   already selected.
4. Initialize the draft **before** navigating to the form; clear it on
   submit/cancel — stale state must never leak into the next session.

Anti-patterns this replaces: callback params, merging results back through
navigation params, global "last selected" singletons.

## 4. "Create new" from a search-with-no-results

When a picker's search returns nothing, offer **"Create new '<query>'"** —
but it must navigate to the **real, full create screen** (with the query
pre-filled via a serializable `prefillName` param), not open a trimmed-down
modal. A crappy half-modal creates a second, inconsistent form and breaks
the flow in §3. The full form + `?select=1` contract gives: pick → not found
→ create → save → back on the parent form with the record selected.

## 5. Tab bar patterns

- A custom floating tab bar is fine — build it on the standard `tabBar` prop
  of `<Tabs>` (derive the props type from `React.ComponentProps<typeof Tabs>['tabBar']`
  so it tracks the installed SDK).
- Export a `TAB_BAR_CLEARANCE`-style constant from the tab bar file; lists,
  detail pages, and FABs use it as bottom padding so content never hides
  behind a floating bar.
- Icon-only tabs with labels that slide in on the active tab are an approved
  pattern — implement with `Animated` timing on `maxWidth`/`opacity`
  (`useNativeDriver: false` for layout properties).
- Whatever the visual design: every tab stays reachable, the active state is
  unmistakable, and content clearance is handled by the shared constant —
  not by per-screen magic numbers.
- **Hide floating bottom UI while the keyboard is open.** A floating tab bar
  or FAB otherwise sits on top of the keyboard (adjustResize keeps
  bottom-anchored overlays above it), and custom tab bars don't inherit the
  navigator's built-in hide-on-keyboard behavior. Track keyboard visibility
  with a shared `useKeyboardVisible()`-style hook and hide the bar/FAB while
  typing. (Story: traps.md #13)

## 6. Anti-patterns (flag and fix, never build on)

| Anti-pattern | Standard replacement |
|---|---|
| RN `Modal` stacked over navigation screens | Root-stack screens (`presentation: 'modal'` or pushed) |
| Tab-bar-hiding route lists | Root-stack modals that cover the bar naturally |
| Callback / non-serializable route params | Draft store + serializable flags |
| Quick-create modals with a subset of fields | Full create screen with pre-filled params |
| Per-screen hardcoded bottom padding | Shared clearance constant exported from the tab bar |
| Merging results back through navigation params | Store write + `router.back()` |
| Bare pencil/trash action icons on screens | Edit/Delete (and Remove) live only under the ⋮ kebab menu |
| Kebab dropdown without outside-tap dismissal | Full-screen backdrop `Pressable` sibling that closes on tap |
| Native `Alert.alert` for confirmations | Themed in-app `ConfirmDialog` (RN `Modal`, transparent, fade) — the system alert is light-themed platform UI that clashes with dark custom themes |
| Sticky footer Save button on forms | Inline Save at the end of the scrollable form content |
