# AI Agent Guardrails — Software Engineering Rules

> **Version:** 1.30 · **Date:** 2026-12-30
> **Purpose:** Binding guardrails for AI coding agents working on this user's
> projects. Point agents at this file (or its hosted URL) at session start.
> If a project's own `AGENTS.md` conflicts with this document, the project
> file wins; otherwise these rules apply.
>
> **Stack focus:** Expo / React Native / TypeScript. Section 1 applies to
> any project, any stack.
>
> **Architecture of these docs:** each fact lives in ONE place — this file
> holds condensed binding rules, `docs/` holds the detail, `docs/traps.md`
> holds war stories. Update a rule at its home; never copy it elsewhere.
>
> **Changelog:**
> - 1.30 — Added trap #36 (web search inputs can show native and custom clear
>   icons together — disable WebKit search cancel/decoration pseudo-elements
>   when the app owns the clear button).
> - 1.29 — Added trap #35 (custom fonts: `fontWeight` does nothing —
>   weight must come from per-weight font files via `fontFamily`;
>   name Tailwind fontFamily utilities distinctly from the built-in
>   weight utilities to avoid `font-bold` collisions; splash-gate
>   `useFonts` to avoid a system-font flash).
> - 1.28 — Added trap #33 (white flash between screens on dark-themed
>   apps — native root view defaults to white when `app.json` lacks
>   `backgroundColor`; three-layer fix: app.json key +
>   `SystemUI.setBackgroundColorAsync` at module level + background on
>   the root container view) + expo-react-native.md §2 binding rule
>   (dark apps must set `app.json` `backgroundColor`). Added trap #34
>   (bottom-sheet libraries fail silently — @gorhom `BottomSheetModal`
>   never renders with zero errors on RN 0.88 / Reanimated 4 / Fabric /
>   Expo Go SDK 58; timebox debugging and fall back to RN Modal).
>   device-automation.md gotchas #9–11 (stale UIAutomator2 session-drop
>   → force-stop the server before reconnecting; foreground hijack →
>   verify via `dumpsys`; ColorOS blocks `screenrecord`).
> - 1.23 — Added trap #24 (fire-and-forget async mutations race with their
>   inverses — undo/restore can silently lose when both are `void`ed; await
>   or serialize). Added ux-patterns rule: kebab dropdowns must close on
>   outside tap (full-screen backdrop Pressable sibling).
> - 1.22 — Trap audit: added #21 (Fast Refresh delivers stale code/state/
>   nothing — full reload after seed or module-init edits; remount before
>   concluding a fix fails), #22 (full-replace repository updates wipe
>   child data managed outside the editor — drafts must carry them
>   through), #23 (pkill -f self-match — bracket trick).
> - 1.21 — Added trap #20 (RN KeyboardAvoidingView double-compensates
>   inside an RN Modal on edge-to-edge Android — use
>   react-native-keyboard-controller, bundled in Expo Go SDK 54+) +
>   keyboard row in the library stack.
> - 1.20 — Anti-pattern row: native `Alert.alert` confirmations → themed
>   in-app ConfirmDialog (system alerts are light-themed platform UI).
> - 1.19 — ui-styling.md §5: confirmed `line-through`/`underline` work via
>   className on Text (device-verified, css-interop 0.2).
> - 1.18 — trap #17 addendum: when mirroring a route into a second
>   navigator, keep the dynamic param name identical (`[id]`) — screens read
>   `useLocalSearchParams()` by name.
> - 1.17 — device-automation.md gotcha #8 (Expo Go server list on relaunch
>   can show multiple dev servers — tap by exact bounds, never eyeballed
>   coordinates; yield the device when the user takes over).
> - 1.16 — Added trap #19 (expo-print's output PDF URI is unreadable by
>   other modules on Android/Expo Go — base64 round-trip into `Paths.cache`
>   via the new File API, then share) + PDF row in the library stack
>   (expo-print + expo-sharing).
> - 1.15 — Added trap #18 (RN's default `flexShrink` is 0, unlike web —
>   unconstrained long text in a `flex-row justify-between` label/value row
>   overlaps the label and overflows the card; constrain value texts with
>   `flex-1` + `text-right` + `ml-md`).
> - 1.14 — Added trap #17 (a tab filtered out of a custom tabBar is still
>   deep-linkable — bounce role-hidden routes in the root guard; and
>   parameterize internal pushes with a `basePath` prop when one screen is
>   mounted in two navigators).
> - 1.13 — Added `docs/device-automation.md` (wire Marionette MCP's native
>   lane — UIAutomator2 — to drive Expo/RN apps on real devices: cheat
>   sheet + 7 verified gotchas) + trap #16 (custom tabBar doesn't receive
>   `href`; filter routes from your store inside the tabBar).
> - 1.12 — Added trap #15 (gradients impossible via className — RN platform
>   ceiling, not a css-interop bug) + the className boundary mental model
>   (ui-styling.md §5/§7): className for the 95%, plain styles for shadows,
>   native components for gradients.
> - 1.11 — Added trap #5 (Tailwind `shadow-*` utilities silently produce
>   broken shadows — use centralized plain-object `boxShadow`/`elevation`
>   style props instead); renumbered later traps.
> - 1.10 — Form Save button inline at end of content, not a sticky footer
>   (ux-patterns + anti-pattern row).
> - 1.9 — Edit/Delete actions live only under the ⋮ kebab menu
>   (ux-patterns + anti-pattern row).
> - 1.8 — Added trap #14 (floating bottom UI sits on top of the keyboard) +
>   ux-patterns rule: hide floating tab bar/FAB while keyboard is open.
> - 1.7 — Added "do not trust training data for SDK APIs" rule + EAS
>   pointer (generalized from a project AGENTS.md); README now mandates
>   project AGENTS.md files hold project-specific context only.
> - 1.6 — Dedup pass: condensed §§2.6–2.8 to binding rules + pointers,
>   merged duplicate performance section in the detailed doc, trimmed
>   gotchas to one-liners pointing at traps.md.
> - 1.5 — Added `docs/traps.md`: catalog of traps actually encountered with
>   verified fixes (read before debugging); workflow rule pointing to it.
> - 1.4 — Added mobile layout/touch/accessibility rules, modern SDK API rules
>   (incl. date/timezone safety), recommended library stack, expo-doctor gate,
>   performance discipline, atomic-commit rule; widened UI-kit ban list.
> - 1.3 — Added function-style-prop trap rule (css-interop silently drops
>   `style={({ pressed }) => ...}` when className is present; use `active:`
>   variants + plain object styles).
> - 1.2 — Removed UI-kit references; added custom-components rule (no
>   shadcn-port kits — projects own their component library).
> - 1.1 — Added Section 3 (UI styling: Tailwind-classFirst / NativeWind rules).
> - 1.0 — Initial release.

---

## 1. Universal engineering guardrails (any project)

### 1.1 Read before you act
- Never edit a file you have not read in the current session.
- Grep for existing conventions, APIs, and patterns before introducing new ones — do not guess.

### 1.2 Minimal, scoped changes
- Change only what the task requires. Match the existing style and conventions.
- Update all call sites cleanly; leave no orphaned or dead code behind.

### 1.3 Audit for hacky patches — standard approaches only
**Banned** unless no alternative exists (and then flag it explicitly to the user):

- `as never` / `as any` casts used to silence the type system
- Stringly-typed identifiers (route names as raw strings, magic keys)
- Passing results back through merged/duplicated navigation params
- Non-serializable values (functions, class instances) in URL or route params
- Stacking UI modal systems (e.g. RN `Modal` layered over navigation modals)
- Copy-pasted logic instead of extracting a shared widget/hook/helper
- Workarounds that couple unrelated modules together

**Standard replacements:** typed params, shared state stores, a single
navigation system per flow, extracted reusable widgets, repository interfaces.

If you encounter existing hacky code: flag it to the user and fix it with the
standard pattern — do not build on top of it.

### 1.4 File & module hygiene
- No file over ~300 lines. Split proactively — extract widgets, hooks, helpers.
- One component per file. Screens compose widgets; never inline reusable UI.
- Centralize configuration, constants, and design tokens (colors, spacing,
  radii, typography). Never hardcode hex values or magic numbers in components.

### 1.5 Frontend / backend decoupling
- UI code never imports storage or network implementations directly.
- All persistence sits behind **async repository-style interfaces** whose
  method shapes mirror real DB calls (so UI code already `await`s everything).
- Swapping backends must mean changing **one wiring line**, zero screen changes.
- Domain types are storage-agnostic; backend-owned fields (`id`, counters,
  status, timestamps) are assigned by the backend, never the UI.
- Create methods return the created entity so callers can use it immediately.

### 1.6 Prove it worked
- Type check, lint, and tests must pass before declaring a task done.
- For routing, entry-point, or dependency changes: produce a real bundle
  build, not just a type check.
- "It looks right" is not verification. Run the gates.

### 1.6b Use library internals for optimization — don't reimplement
When a library exposes a state machine, scoring function, or simulation
(e.g. FSRS scheduling, a game engine, a physics model), implement
optimization/tuning **on top of** those APIs — replay inputs through the
library's own functions and measure outputs. Do NOT reimplement the
algorithm's internals to make them optimizable; you will drift from the
library's behavior and your optimizer will tune a different model than
the one actually running. Example: FSRS weight optimization replays
review histories through `fsrs({ w }).next()` and measures
`retrievability()` — not a re-derived forgetting curve formula.

### 1.7 Honest communication
- State tradeoffs, risks, and uncertainty plainly. No sycophancy.
- Give opinions when asked — including "this is a hacky patch."
- Ask before destructive actions (deleting data, force-pushes) or changes to
  shared/production systems.

---

## 2. Expo & React Native guardrails

- **Do not trust training data for SDK APIs.** Fast-moving SDKs (Expo
  especially) ship breaking changes every release — check versioned
  official docs before writing SDK-touching code; never answer from memory.

### 2.1 Navigation — Expo Router only
- Use **file-based routing** (`app/` or `src/app/`); `_layout.tsx` files
  define navigators (`<Stack>`, `<Tabs>`).
- **Never install `@react-navigation/*` directly** (exception: wrapping a
  custom layout primitive). Import navigation
  primitives (`ThemeProvider`, `DarkTheme`, etc.) from `expo-router` — it
  vendors its own react-navigation fork. Mixing in the standalone package
  creates duplicate React contexts and **silently breaks theming and
  navigation state**.
- Route params must be **URL-serializable primitives** (`string | number`),
  read via `useLocalSearchParams()`.
- Complex or cross-screen state lives in **Zustand/Jotai or SQLite** — never
  in callback params.
- Enable **typed routes**; navigate with `router.push()` / `<Link href="..." />`.

### 2.2 CNG — Continuous Native Generation
- **Never create or edit files inside `android/` or `ios/`.** They are
  ephemeral build artifacts regenerated by `npx expo prebuild`.
- All native configuration (permissions, icons, splash, SDK settings) lives
  in `app.json` / `app.config.ts` via Expo Config Plugins.
- **Dark-themed apps: set `backgroundColor` in `app.json`** to the theme
  background — the native root view defaults to white and flashes through
  screen transitions (traps.md #33).
- Install native packages with **`npx expo install <package>`** so SDK-compatible
  versions resolve automatically.
- Keep the dependency tree resolvable: when SDK-pinned versions conflict with
  transitively-pulled packages, add an npm `overrides` pin rather than
  bypassing resolution with `--legacy-peer-deps` on every install.

### 2.3 Native modules & SDK preference
- Prefer official **`expo-*`** packages (`expo-sqlite`, `expo-file-system`,
  `expo-secure-store`, `expo-image`, `expo-camera`, `expo-haptics`,
  `expo-crypto`) over community `react-native-*` packages.
- **Expo Go compatibility check:** before installing any `react-native-*`
  package with native code, verify it's bundled in Expo Go for your SDK
  version. Packages that ship `.podspec`/android native code but aren't in
  Expo Go require a dev build — flag this to the user before installing.
  `expo-crypto` works in Expo Go; `react-native-get-random-values` does not.
- Custom native functionality → generate a **local Expo Module**
  (`npx create-expo-module --local`) with modern Kotlin/Swift — never legacy
  Java/Objective-C NativeModules or manual bridge files.

### 2.4 Hybrid web & desktop (`'use dom'`)
- Keep core UI cross-platform (`View`, `Text`, `Pressable`, or NativeWind classes).
- Isolate browser-only libraries (rich-text editors, D3 charts, canvas tools)
  in dedicated components with the `'use dom'` directive, passing typed async
  native actions via props.

### 2.5 Performance & verification
- Use **FlashList** (`@shopify/flash-list`) instead of `FlatList` for large lists.
- Use **`expo-image`** instead of React Native's built-in `<Image>`.
- After installing native dependencies, **rebuild the Dev Client**
  (`npx expo run:android`) — do not assume Expo Go picks up native changes.
  If the machine cannot run native builds (e.g. JDK/Gradle mismatch), say so
  explicitly and verify via bundle export + Expo Go instead.
- **Keep render loops clean:** no synchronous storage queries, heavy JSON
  parsing, or large array sorts inside component bodies — move them into
  store actions or async hooks.
- **Memoize list rows:** extract list `renderItem` rows into `React.memo`
  components with stable (`useCallback`) callbacks.
- **Prefer `react-native-reanimated` + `react-native-gesture-handler`** for
  new animations/gestures (UI-thread worklets) over RN's built-in `Animated`.

### 2.6 Modern SDK APIs & date safety
- Class-based `expo-file-system` (`File`, `Directory`, `Paths`); `expo-audio`/`expo-video`, never deprecated `expo-av`.
- Never derive local calendar dates via `new Date().toISOString().slice(0, 10)` — shifts the day in non-UTC timezones (IST); store all-day entities as local `YYYY-MM-DD` strings.
- Full detail: [expo-react-native.md §6](docs/expo-react-native.md) · story: [traps.md #12](docs/traps.md).

### 2.7 Mobile layout, touch & accessibility
- `SafeAreaView` from `react-native-safe-area-context` only (RN's built-in is iOS-only); keyboard avoidance on every `TextInput` screen.
- No fixed heights on dynamic-text containers; ≥ 44×44pt touch targets with `active:` pressed feedback; `Pressable`, never `TouchableOpacity`.
- Never render raw strings/numbers outside `<Text>`; `{count && <Text>...}` crashes Android at `0` — use `{count > 0 ? ... : null}`.
- Full detail: [expo-react-native.md §8](docs/expo-react-native.md).

### 2.8 Recommended library stack
- Defaults: `zustand` · `expo-sqlite` (+ optional drizzle) · `expo-secure-store` (secrets only) · `expo-image` · `@expo/vector-icons` · `expo-haptics` · FlashList for large lists.
- Caveats: `react-native-mmkv` requires a Dev Client (not Expo Go); add `react-query` / `react-hook-form`+`zod` only when needs grow.
- Full detail incl. per-library caveats: [expo-react-native.md §7](docs/expo-react-native.md).

---

## 3. UI styling — Tailwind-classFirst (NativeWind)

Full detail: [`docs/ui-styling.md`](docs/ui-styling.md). The binding rules:

- **Use Tailwind-style `className` utilities (NativeWind v4 stable), not raw
  `StyleSheet.create` objects**, for component styling. AI agents write
  className strings faster and with fewer layout mistakes; design systems
  copy-paste from web Tailwind prototypes.
- **Static utilities → classes. Dynamic values → inline `style`.** Pressed
  states, animated values, per-record colors, and layout constants stay in
  JS via the typed token module; everything static is a class.
- **Design tokens have a single source of truth** (e.g. `tokens.json`)
  shared by the Tailwind config (build-time classes) and a typed runtime
  module (inline styles) — the two can never drift apart.
- **Register third-party components with `cssInterop`** before giving them a
  `className` — NativeWind v4 only auto-processes RN core components;
  unregistered components silently ignore `className`.
- Pin **NativeWind v4 stable**; do not adopt v5 RCs without explicit user
  approval and an SDK-compatibility check.
- **Prefer bottom sheets over RN Modal** for dialogs, confirmations, and
  info panels. RN Modal + KeyboardAvoidingView breaks on edge-to-edge
  Android (trap #20). Use `@expo/ui/community/bottom-sheet` (native
  SwiftUI/Material3) or an animated bottom-anchored View. `KeyboardProvider`
  goes at the root; `KeyboardAvoidingView` only inside individual screens,
  never around `<Stack>` (trap #31).
- **Integrate new rendering into existing components, don't create parallel
  ones.** When adding a capability (e.g. LaTeX math) to content that already
  has a renderer (e.g. MarkdownText), upgrade the existing component's
  internals rather than creating a new parallel component. Parallel
  components fragment the codebase — every screen must choose which one to
  use, and features diverge. One component, all capabilities.
- **Build custom components** on NativeWind primitives — do not adopt
  pre-styled UI kits (`react-native-reusables`, `react-native-paper`,
  `gluestack`, `native-base`, ...); the project owns its component library
  and design language (see `docs/ui-styling.md` §8).
- **Never use function-valued `style` props** (e.g.
  `style={({ pressed }) => ...}`) on components with `className` — css-interop
  silently drops them, breaking positions and pressed states with no build
  error. Pressed feedback → `active:` variant classes; dynamic constants →
  plain object styles (see `docs/ui-styling.md` §7).
- **Read the design language doc and tokens before creating UI** — every
  project keeps a design doc (e.g. `DESIGN.md`) covering theme, shape
  language, and token usage.
- **Primitives get clean `variant`/`size` props** and live in
  `components/ui/`; never repeat long class strings across screens —
  extract a bespoke primitive instead (`AppButton`, `AppCard`, ...).
- **Colors only via token classes** — never raw hex, including inside
  arbitrary values (`bg-[#4CA77A]` is banned; `bg-primary` is correct).
  One-off non-color arbitrary values (`rounded-[25%]`) are acceptable.
- Dark mode and theme colors come from tokens, never hardcoded values.

---

## 4. Navigation & state patterns (proven patterns — reuse them)

Full detail: [`docs/ux-patterns.md`](docs/ux-patterns.md).

### 4.1 Cross-screen results travel via shared stores
Picker selections, newly created records, and multi-step form drafts must not
travel through route params (they can't be serialized). Pattern:

- The multi-step form renders from a **draft store** (Zustand).
- Picker screens write selections into the store, then `router.back()`.
- Create-forms opened from a picker receive a serializable flag
  (e.g. `?select=1`); on save they write the new record's id into the store,
  so a single `back()` lands on the calling form with the record selected.
- Initialize the draft **before** navigating to the form; clear on
  submit/cancel — stale state never leaks into the next session.

### 4.2 Forms & pickers are root-stack screens
- **Forms:** `presentation: 'modal'` on the **root** stack — they cover tab
  bars naturally. Never build tab-bar-hiding route lists.
- **Pickers:** pushed screens with **native headers** (back button, hardware
  back, and swipe-back all work). Never RN `Modal` pickers stacked over
  navigation — they break back-button behavior and animation consistency.
- One navigation system per flow; every transition is a native stack animation.

### 4.3 Standard UX flow per module
```
List screen (search bar + cards + FAB)
   │ tap card
   ▼
Detail screen (back button top-left, ⋮ kebab top-right → Edit / Delete)
   │ Edit / FAB
   ▼
Form screen (root modal, sticky bottom Save, Cancel → back)
```
- Delete always asks for confirmation.
- Detail pages keep the tab bar visible; forms and pickers cover it.
- Every flow has a clear way back and preserves parent form state.

---

## 5. Data layer pattern (frontend/backend decoupling)

Full detail: [`docs/data-layer.md`](docs/data-layer.md).

```
Screens ──▶ store/hooks (Zustand) ──▶ repository interfaces ──▶ implementation
                                            ├── InMemory (dev)
                                            ├── Supabase      (planned)
                                            └── SQLite        (planned)
```

- Screens call store hooks only; **one store file per data domain** may import
  the repository (e.g. `appData.ts` + `session.ts`, or per-domain stores like
  `note-store.ts` / `review-store.ts`). Screens never import repository instances.
- All repository methods are **async** and return domain entities.
- Backend swap = implement the interface + edit the wiring line in each store.
- Errors are thrown by implementations; UI surfaces them consistently.
- Seed/demo data lives apart from the implementation so it can become a
  migration script when a real backend arrives.

---

## 6. Verification gates (run before declaring done)

| Change type | Required gate |
|---|---|
| Any code change | Type check + lint clean (`tsc --noEmit` or project equivalent) |
| Routing / entry-point / dependency change | Full bundle build (`expo export`) proving all routes resolve |
| Native dependency added | Dev-client rebuild, or explicit note + Expo Go verification |
| Any dependency added/updated | `npx expo-doctor` clean (SDK compatibility, New Architecture) |
| Styling-system change | Bundle build + visual check on a device/emulator — className on unregistered third-party components fails silently at runtime, not at build time |
| Feature complete | Run the app and exercise the flow on a device/emulator — drive it with Marionette's native lane and screenshot-verify each step (docs/device-automation.md) |

---

## 7. Agent workflow rules

- **Plan first** for non-trivial work: post a numbered breakdown (exact files,
  exact changes, exact verification) and track it in a todo list.
- **Batch independent operations** in parallel; keep sequential/dependent legs
  in the main session — do not delegate them away and idle-wait.
- **Delegate only to overlap or isolate** (long test runs, independent reviews).
- **Keep durable state in project files** (plans, status docs), not only in
  conversation context.
- **Respect project gates** — where a project's AGENTS.md requires user
  approval, stop and ask.
- **Atomic git checkpoints:** commit after each working feature or
  dependency change — clean, logical commits, never one giant dump at the end.
- **Check `docs/traps.md` before debugging silent or bizarre failures** — it
  catalogs traps already encountered, with verified fixes. When you fix a
  new trap, document it there in the same format.
- Trivial work (typo, single command, one obvious edit): do it directly, no ceremony.

---

## 8. Quick reference — DO / DON'T

| DO | DON'T |
|---|---|
| Import navigation primitives from `expo-router` | Install `@react-navigation/*` directly |
| Keep params URL-serializable primitives | Pass callbacks/functions in route params |
| Put cross-screen state in Zustand/Jotai/SQLite | Merge results back through navigation params |
| Configure native behavior in `app.json` | Edit `android/` or `ios/` by hand |
| Install native packages via `npx expo install` | Use npm/yarn directly for native modules |
| Style with Tailwind `className` (NativeWind) | Write raw `StyleSheet.create` style objects |
| Keep one token source shared by Tailwind config + runtime | Maintain two copies of colors/spacing |
| `cssInterop`-register third-party components before `className` | Assume `className` works on any component |
| Use async repository interfaces for all persistence | Let screens import storage implementations |
| Extract widgets to their own files, cap ~300 lines/file | Inline reusable UI in screens, grow 600-line files |
| Run type check + bundle build before "done" | Declare success because it "looks right" |
| Flag hacky code and fix it the standard way | Build workarounds on top of hacks |
| Pickers = real screens with native headers | RN `Modal` pickers stacked over navigation |
| Forms = root-stack modals covering the tab bar | Tab-bar-hiding route lists |
| State tradeoffs and risks honestly | Sycophancy; hide uncertainty |
| `SafeAreaView` from `react-native-safe-area-context` | RN's built-in `SafeAreaView` (iOS-only) |
| Local-date helpers for calendar dates | `new Date().toISOString().slice(0,10)` for local dates (IST shift bug) |
| `{count > 0 ? <Text>{count}</Text> : null}` | `{count && <Text>...}` (raw `0` crashes Android) |
| `npx expo-doctor` after dependency changes | Assuming SDK compatibility without checking |

---

*Maintained by the project owner. Bump the version when rules change; agents
should re-read this document at the start of each session.*
