# AI Agent Guardrails — Software Engineering Rules

> **Version:** 2.48 · **Date:** 2027-01-02
> **Purpose:** Binding guardrails for AI coding agents working on this user's
> projects. Point agents at this file (or its hosted URL) at session start.
> If a project's own `AGENTS.md` conflicts with this document, the project
> file wins; otherwise these rules apply.
>
> **Stack focus:** Flutter / Dart. Section 1 applies to any project, any stack.
>
> **Architecture of these docs:** each fact lives in ONE place — this file
> holds condensed binding rules, `docs/` holds the detail, `docs/traps.md`
> holds war stories. Update a rule at its home; never copy it elsewhere.
>
> **Changelog:**
> - 2.48 — Added traps #60–#62 (Web/Ladle: Tailwind v4 emits zero utility classes silently when Vite's root sits inside node_modules — declare `@source` explicitly and verify the served CSS for a real utility, not the banner; Ladle's `viteConfig` must be a path string, an inline object crashes the CLI; `export const meta` in a story file becomes a broken story — meta is a `Story.meta = {}` assignment and only `width` is consumed in v5).
> - 2.47 — Added trap #59 (Shell & Process: renaming/deleting the session cwd breaks every shell tool with Errno 2 pre-exec — never mv the session cwd; leave a symlink at the old path) and rules 1.8–1.9 (enumerate the tree before concluding a feature is absent — summary tables lag the tree; primary sources first for niche tech — hosted web search returns adjacent-popular results).
> - 2.46 — Amended trap #58 with a second verified mechanism: ink features (incl. `Ink` decoration shadows) are clipped to the Material's bounds (`_RenderInkFeatures.paint` clipRect), so an in-Ink shadow with an opaque fill disappears entirely — the shadow must live on a plain Container outside the Material.
> - 2.45 — Added trap #58 (Flutter & UI: hard offset shadow behind a translucent card shows through the whole card — paint the shadow on a container behind an opaque backing; verify with an on-device screenshot, widget tests can't see compositing).
> - 2.44 — Added trap #57 (Web/packaging: PyInstaller onefile for a Python CLI +
>   embedded JS engine + native audio libs — absolute --add-data/--paths (relative
>   resolves against specpath), --hidden-import for function-body/sys.path imports,
>   --collect-all for native packages, sys._MEIPASS for data files, verify with a
>   bogus-PATH run + byte-compare; abcjs in embedded QuickJS is byte-identical to Node).
> - 2.43 — Added traps #53-56 (Web/pedalboard+abcjs pipeline: `load_plugin` waits the full
>   initialization_timeout for plugins with no init handshake — verify with a probe render;
>   headless Decent Sampler preset loading needs raw_state VC2! surgery — `load_preset` takes
>   only .vstpreset, set `_samplePath` for relative sample paths; DS applies raw_state on a
>   background thread — poll + probe or get silence; abcjs runs headless in Node via parseOnly
>   + getMidiFile(tuneObject), one .mid per tune, no DOM needed).
> - 2.42 — Added trap #52 (Web/verification: round-trip checkers compare the
>   artifact against the same converter that produced it, and stubs stand in for
>   real library APIs, so green ≠ correct — hand-check a source↔artifact
>   alignment report and exercise the real implementation; e.g. `.voicing()`
>   comes from `@strudel/tonal`, not `@strudel/core`).
> - 2.41 — Added traps #48-51 (Web/abcjs: `getMidiFile` "encoded" returns an
>   array for string input — normalize, never rely on href coercion; single-output
>   `ABCJS.Editor`/`renderAbc` processes only the first tune of multi-tune ABC —
>   `parseOnly` sees all, multi-tune needs an array of output divs; Editor listens
>   to keyup/change not input — synthetic tests must dispatch keyup; abcjs docs
>   moved to docs.abcjs.net with markdown sources on Codeberg).
> - 2.40 — Added traps #46-47 (Flutter & UI: hardcoded chart-axis
>   `reservedSize` leaves dead space or clips labels — measure the widest
>   label with `TextPainter` including the text scaler; cards in a `Wrap`
>   keep natural heights, so one wrapping caption leaves ragged row bottoms —
>   chunk rows and equalize with `IntrinsicHeight` + `Row(stretch)` +
>   `Expanded`).
> - 2.39 — Added trap #45 (Python/ML environments: newer einops Torch-version
>   checks need `packaging` in minimal environments; install it or pin a
>   contemporary einops, then run the real tensor operation).
> - 2.38 — Added traps #43-44 (Python/ML environments: pair CPU Torch with
>   CPU Torchvision from the same index; pin transitive packages such as
>   PyArrow to versions compatible with the pinned NumPy, then run import
>   smoke tests).
> - 2.37 — Added trap #42 (yellow double underline under Text = missing
>   Material ancestor inheriting MaterialApp's `_errorTextStyle`
>   fallback; per-field TextStyle inheritance keeps decoration /
>   fontFamily / weight even when color/size are overridden — wrap the
>   subtree in `Material(type: transparency)`; verify with a raw
>   compositor capture, not a screenshot tool).
> - 2.36 — Added traps #39-41 (parsers & pipelines: greedy/deterministic
>   generation reproduces failures identically — patch saved intermediates and
>   re-run only the deterministic export stage, never blind re-runs; sanitize
>   identifiers emitted from external data at the single emission point, keyed
>   by the sanitized name; parser guards that exclude valid inputs must fail
>   loudly, not fall back to a default — cross-check against an independent
>   renderer, uniform-offset diffs are the tell).
> - 2.35 — Added traps #37-38 (mDNS: self-filter by instance name, not
>   source address — address filtering silently breaks same-machine
>   discovery; advertise only LAN-reachable A-record addresses, never
>   docker bridges/virtual interfaces).
> - 2.34 — Added trap #36 (material_ui does not export `ImageFilter`;
>   unprefixed `dart:ui` import collides with material_ui types — import
>   `dart:ui as ui` prefixed).
> - 2.33 — Added traps #33-35 (flutter_rust_bridge codegen/runtime version
>   mismatch — pin the runtime via dependency_overrides; Riverpod reading
>   `state` inside `Notifier.build()` — use a static const default, verify
>   via the run gate; Flutter Linux SIGSEGV when a native lib throws —
>   Flutter's bundled unwinder wins symbol interposition, link system
>   libgcc_s FIRST in runner CMakeLists, verify DT_NEEDED order with
>   readelf; upstream fix in Flutter 3.52).
> - 2.32 — Added trap #32 (Vite dev server serves stale transformed modules
>   after rapid successive edits — file watcher misses changes; verify what
>   the server actually serves with `curl` before debugging the app, fix by
>   `touch`ing the file or restarting the server).
> - 2.31 — Added trap #31 (background dev servers started with `nohup … &`
>   inside a single bash tool call are killed when the call returns — use the
>   harness's background-process tool, e.g. `tools.process.start`, and read
>   output via its cursor API).
> - 2.30 — Amended trap #20 with the material_ui API deltas found while
>   porting an app (fontFamily constructor-only, `Semantics(toggled:)`,
>   widget name clashes → prefix app widgets `App*`); added trap #29
>   (browser automation vs Flutter web: semantics placeholder, stale a11y
>   refs → coordinate clicks, `flt-text-editing` input host) and trap #30
>   (widget-test frame sequencing: pump between enterText and tap; flush
>   pending timers before teardown).
> - 2.29 — Added trap #28: hot reload "Member not found" on a just-added
>   member despite valid source — stale incremental kernel; verify with
>   `dart analyze`, then a fresh `flutter run`.
> - 2.28 — Added trap #27: drift `insertOnConflictUpdate` targets only the
>   primary key; upsert on a natural unique key needs select-then-write in
>   a transaction.
> - 2.27 — Added trap #26: package:xml qualified-name matching silently
>   drops prefixed elements.
> - 2.26 — Added traps #24-25 and a mockup-workflow verification rule:
>   CSS gradient angles need angle-derived Flutter alignments, and every
>   ported token must be diffed against the source tokens file with
>   deliberate (WCAG) deviations recorded and pinned by tests.
> - 2.25 — Added trap #23: a stale UIAutomator2 server process blocks
>   Marionette native-lane sessions ("UiAutomation not connected") —
>   force-stop the server and reconnect.
> - 2.24 — Added `docs/mockup-workflow.md`: mockup-first design workflow
>   (Vite+React+Tailwind mockup → design-tokens.json + agent-readable docs →
>   Flutter generation). New apps with custom UI should design in a web
>   mockup first, freeze tokens, then generate Flutter from the spec.
> - 2.22 — Added trap #22 and an APK verification rule: Android
>   `--target-platform` does not necessarily remove third-party AAR JNI
>   libraries for other ABIs; strict releases need packaging exclusions and
>   inspection of the final APK.
> - 2.21 — Added trap #21 and a record-level sync rule: last-write-wins
>   timestamps belong to one mutable record; note/progress writes must not
>   advance a parent deck's metadata timestamp and revert a newer rename.
> - 2.20 — Added trap #20 and a styling-rule clarification: Flutter 3.50
>   deprecated `flutter/material.dart` in favor of the first-party
>   `material_ui` package; it is the framework, not a banned UI kit.
> - 2.19 — Added trap #19: a mic that captures only constant broadband hiss
>   (software unmuted, hardware key toggles silence↔hiss, loud sounds never
>   register) means the mic element is not in the circuit — diagnose with a
>   level meter + mixer check, then BIOS/hardware, not more software.
> - 2.18 — Added traps #16–18 and Drift migration guardrails: client defaults
>   do not apply to raw SQL, generated libraries cannot capture private
>   generators, and non-null unique columns require a table-rebuild migration.
> - 2.17 — Added trap #15 and a verification guardrail: same-project
>   Flutter build/run commands must be sequential; concurrent debug/release
>   commands can race shared outputs and cause `Invalid ELF path`.
> - 2.16 — Added trap #14 and a focus guardrail: modal routes can leave
>   desktop hotkeys outside their focus subtree; restore an owned FocusNode
>   only when the current route's focus is detached.
> - 2.15 — Added trap #13 and a drift guardrail: raw SQL must use generated
>   storage names (usually snake_case), not Dart table/field identifiers.
> - 2.14 — Clarified trap #6 and Marionette guidance: use `hot_restart()` after
>   ThemeData/inherited-theme edits when hot reload leaves old styling visible.
> - 2.13 — Expanded device-automation into a copy-paste Marionette connection
>   guide with current connector arguments, verification steps, and troubleshooting.
> - 2.12 — Added trap #12 (Marionette requires app-side binding initialization)
>   and corrected the device-automation prerequisite and connect argument.
> - 2.11 — Added a task→doc router table inside this file (after the
>   Contents TOC) so agents that read only AGENTS.md know which detailed
>   doc to open; includes the `grep -n "^##"` tip for listing any doc's
>   structure. No rule changes. Navigation work is now complete.
> - 2.10 — Added in-file tables of contents (GitHub anchor links) to all
>   substantial docs: this file, app-architecture.md, flutter.md,
>   ui-styling.md, ux-patterns.md, data-layer.md, traps.md, and
>   templates/project-scaffold.md. Short docs and indexes unchanged.
> - 2.9 — Added navigation indexes: root `INDEX.md` (repo map + reading
>   order), `docs/INDEX.md` (per-topic map with when-to-read), and
>   `templates/INDEX.md`; README links to all three. No rule changes.
> - 2.8 — Fixed navigation guidance to match the proven pattern (Navigator
>   1.0 + central route class as default; go_router only for deep
>   links/web). Added desktop layout rule + trap #11 (screens and dialogs
>   stretch full-width on large monitors — cap via `MaterialApp.builder`
>   + central modal helper). Added missing DO/DON'T rows (barrels,
>   centralized metrics, initState async, desktop widths).
> - 2.7 — Standardized the UI layer for all new Flutter apps: all UI code
>   under `app/lib/ui/` (theme/, screens/, widgets/, utils/ + per-directory
>   barrels), cross-directory imports via barrels (same-directory imports
>   direct), and UI-wide tweaks centralized in token files / one route
>   class (screens override colors only). Updated docs/app-architecture.md,
>   docs/flutter.md §8, docs/ui-styling.md §2, templates/project-scaffold.md.
>   Proven in Recall (worst screen: 14 imports → 7; every UI tweak became
>   a one-file change).
> - 2.6 — Added trap #10 (streams/futures created inside `build()` reset
>   `StreamBuilder`/`FutureBuilder` to loading on every rebuild — create
>   once in `initState`; prefer reactive streams for frequently-changing
>   data). Condensed rule added to Section 2.3, detail in
>   `docs/flutter.md` §4.
> - 2.1 — Added `docs/app-architecture.md`: monorepo MVVM + Riverpod pattern
>   (pure Dart `engine/` + Flutter `app/`, path dependency, facade, Riverpod
>   providers) as the **default architecture for all new Flutter apps**.
>   Updated Section 5 to reference it. Added `templates/project-scaffold.md`.
> - 2.0 — **Breaking:** Removed all Expo/React Native content. Stack focus
>   shifted to Flutter/Dart. Rewrote Sections 2-6 and 8 for Flutter.
>   Replaced `docs/expo-react-native.md` with `docs/flutter.md`. Rewrote
>   `docs/ui-styling.md`, `docs/ux-patterns.md`, `docs/data-layer.md` for
>   Flutter. Cleaned `docs/traps.md` of Expo/RN-specific traps.
> - 1.30 — Added trap #36 (web search inputs can show native and custom clear
>   icons together — disable WebKit search cancel/decoration pseudo-elements
>   when the app owns the clear button).
> - 1.29 — Added trap #35 (custom fonts: `fontWeight` does nothing —
>   weight must come from per-weight font files via `fontFamily`).
> - 1.28 — Added trap #33 (white flash between screens on dark-themed
>   apps — native root view defaults to white) + trap #34 (bottom-sheet
>   libraries fail silently).
> - 1.23 — Added trap #24 (fire-and-forget async mutations race with their
>   inverses — undo/restore can silently lose when both are `void`ed; await
>   or serialize). Added ux-patterns rule: kebab dropdowns must close on
>   outside tap.
> - 1.22 — Trap audit: added #21 (Fast Refresh delivers stale code/state/
>   nothing — full reload after seed or module-init edits), #22 (full-replace
>   repository updates wipe child data managed outside the editor), #23
>   (pkill -f self-match — bracket trick).
> - 1.21 — Added trap #20 (KeyboardAvoidingView double-compensates inside
>   Modal on edge-to-edge Android).
> - 1.20 — Anti-pattern row: native `Alert.alert` confirmations → themed
>   in-app ConfirmDialog.
> - 1.19 — ui-styling.md §5: confirmed `line-through`/`underline` work via
>   className on Text.
> - 1.18 — trap #17 addendum: when mirroring a route into a second
>   navigator, keep the dynamic param name identical.
> - 1.17 — device-automation.md gotcha #8 (server list on relaunch can show
>   multiple dev servers — tap by exact bounds).
> - 1.16 — Added trap #19 (expo-print's output PDF URI is unreadable by
>   other modules on Android) + PDF row in the library stack.
> - 1.15 — Added trap #18 (RN's default `flexShrink` is 0, unlike web).
> - 1.14 — Added trap #17 (a tab filtered out of a custom tabBar is still
>   deep-linkable — bounce role-hidden routes in the root guard).
> - 1.13 — Added `docs/device-automation.md` + trap #16 (custom tabBar
>   doesn't receive `href`).
> - 1.12 — Added trap #15 (gradients impossible via className — RN platform
>   ceiling) + the className boundary mental model.
> - 1.11 — Added trap #5 (Tailwind `shadow-*` utilities silently produce
>   broken shadows).
> - 1.10 — Form Save button inline at end of content, not a sticky footer.
> - 1.9 — Edit/Delete actions live only under the ⋮ kebab menu.
> - 1.8 — Added trap #14 (floating bottom UI sits on top of the keyboard) +
>   ux-patterns rule: hide floating tab bar/FAB while keyboard is open.
> - 1.7 — Added "do not trust training data for SDK APIs" rule.
> - 1.6 — Dedup pass: condensed §§2.6–2.8 to binding rules + pointers.
> - 1.5 — Added `docs/traps.md`: catalog of traps actually encountered.
> - 1.4 — Added mobile layout/touch/accessibility rules, modern SDK API rules,
>   recommended library stack, performance discipline, atomic-commit rule.
> - 1.3 — Added function-style-prop trap rule.
> - 1.2 — Removed UI-kit references; added custom-components rule.
> - 1.1 — Added Section 3 (UI styling rules).
> - 1.0 — Initial release.

---

## Contents

- [1. Universal engineering guardrails (any project)](#1-universal-engineering-guardrails-any-project)
  - [1.1 Read before you act](#11-read-before-you-act)
  - [1.2 Minimal, scoped changes](#12-minimal-scoped-changes)
  - [1.3 Audit for hacky patches — standard approaches only](#13-audit-for-hacky-patches--standard-approaches-only)
  - [1.4 File & module hygiene](#14-file--module-hygiene)
  - [1.5 Frontend / backend decoupling](#15-frontend--backend-decoupling)
  - [1.6 Prove it worked](#16-prove-it-worked)
  - [1.6b Use library internals for optimization — don't reimplement](#16b-use-library-internals-for-optimization--dont-reimplement)
  - [1.7 Honest communication](#17-honest-communication)
  - [1.8 Enumerate before you conclude](#18-enumerate-before-you-conclude)
  - [1.9 Primary sources first for niche tech](#19-primary-sources-first-for-niche-tech)
- [2. Flutter guardrails](#2-flutter-guardrails)
  - [2.1 Navigation](#21-navigation)
  - [2.2 Platform channels & native code](#22-platform-channels--native-code)
  - [2.3 State management](#23-state-management)
  - [2.4 Performance & verification](#24-performance--verification)
  - [2.5 Modern APIs & date safety](#25-modern-apis--date-safety)
  - [2.6 Mobile layout, touch & accessibility](#26-mobile-layout-touch--accessibility)
  - [2.7 Recommended library stack](#27-recommended-library-stack)
- [3. UI styling — Flutter native](#3-ui-styling--flutter-native)
- [4. Navigation & state patterns (proven patterns — reuse them)](#4-navigation--state-patterns-proven-patterns--reuse-them)
  - [4.1 Cross-screen results travel via shared state](#41-cross-screen-results-travel-via-shared-state)
  - [4.2 Forms & pickers are full screens](#42-forms--pickers-are-full-screens)
  - [4.3 Standard UX flow per module](#43-standard-ux-flow-per-module)
- [5. App architecture (DEFAULT for all new Flutter apps)](#5-app-architecture-default-for-all-new-flutter-apps)
- [6. Verification gates (run before declaring done)](#6-verification-gates-run-before-declaring-done)
- [7. Agent workflow rules](#7-agent-workflow-rules)
- [8. Quick reference — DO / DON'T](#8-quick-reference--do--dont)

**Task router — which doc to open:**

| Your task | Open this |
|---|---|
| Scaffolding a new Flutter app | [templates/project-scaffold.md](templates/project-scaffold.md), then [docs/app-architecture.md](docs/app-architecture.md) |
| Designing a new app or custom UI | [docs/mockup-workflow.md](docs/mockup-workflow.md) — build a web mockup first, freeze design tokens, then generate Flutter |
| Any Flutter coding task | [docs/flutter.md](docs/flutter.md) |
| Styling, theming, design tokens | [docs/ui-styling.md](docs/ui-styling.md) |
| Designing screens & flows | [docs/ux-patterns.md](docs/ux-patterns.md) |
| Simpler app, no engine split | [docs/data-layer.md](docs/data-layer.md) |
| Driving a running app on a device | [docs/device-automation.md](docs/device-automation.md) |
| Debugging anything silent or bizarre | [docs/traps.md](docs/traps.md) — scan BEFORE debugging |
| Writing project docs or specs | [templates/INDEX.md](templates/INDEX.md) |
| Full repo map | [INDEX.md](INDEX.md) |

*Agent tip: `grep -n "^##" <file>` lists any doc's section structure
instantly — use it instead of reading whole files when you only need
the map.*

## 1. Universal engineering guardrails (any project)

### 1.1 Read before you act
- Never edit a file you have not read in the current session.
- Grep for existing conventions, APIs, and patterns before introducing new ones — do not guess.

### 1.2 Minimal, scoped changes
- Change only what the task requires. Match the existing style and conventions.
- Update all call sites cleanly; leave no orphaned or dead code behind.

### 1.3 Audit for hacky patches — standard approaches only
**Banned** unless no alternative exists (and then flag it explicitly to the user):

- `as never` / `as any` / `as dynamic` casts used to silence the type system
- Stringly-typed identifiers (route names as raw strings, magic keys)
- Passing results back through merged/duplicated navigation params
- Non-serializable values (functions, class instances) in URL or route params
- Stacking UI modal systems (e.g. nesting `showModalBottomSheet` over navigation modals)
- Copy-pasted logic instead of extracting a shared widget/helper
- Workarounds that couple unrelated modules together

**Standard replacements:** typed params, shared state (Provider/Riverpod), a single
navigation system per flow, extracted reusable widgets, repository interfaces.

If you encounter existing hacky code: flag it to the user and fix it with the
standard pattern — do not build on top of it.

### 1.4 File & module hygiene
- No file over ~300 lines. Split proactively — extract widgets, helpers, services.
- One widget per file. Screens compose widgets; never inline reusable UI.
- Centralize configuration, constants, and design tokens (colors, spacing,
  radii, typography). Never hardcode hex values or magic numbers in widgets.

### 1.5 Frontend / backend decoupling
- UI code never imports storage or network implementations directly.
- All persistence sits behind **async repository-style interfaces** whose
  method shapes mirror real DB calls (so UI code already `await`s everything).
- Swapping backends must mean changing **one wiring line**, zero screen changes.
- Domain types are storage-agnostic; backend-owned fields (`id`, counters,
  status, timestamps) are assigned by the backend, never the UI.
- Create methods return the created entity so callers can use it immediately.

### 1.6 Prove it worked
- Type check (`dart analyze` / `flutter analyze`), lint, and tests must pass before declaring a task done.
- For routing, entry-point, or dependency changes: produce a real build
  (`flutter build apk` / `flutter build linux`), not just a type check.
- Run same-project Flutter build/run commands sequentially, especially
  across build modes; concurrent commands can race shared outputs (trap #15).
- "It looks right" is not verification. Run the gates.

### 1.6b Use library internals for optimization — don't reimplement
When a library exposes a state machine, scoring function, or simulation
(e.g. FSRS scheduling, a game engine, a physics model), implement
optimization/tuning **on top of** those APIs — replay inputs through the
library's own functions and measure outputs. Do NOT reimplement the
algorithm's internals to make them optimizable; you will drift from the
library's behavior and your optimizer will tune a different model than
the one actually running. Example: FSRS weight optimization replays
review histories through the library's `reviewCard()` and measures
retrievability — not a re-derived forgetting curve formula.

### 1.7 Honest communication
- State tradeoffs, risks, and uncertainty plainly. No sycophancy.
- Give opinions when asked — including "this is a hacky patch."
- Ask before destructive actions (deleting data, force-pushes) or changes to
  shared/production systems.

### 1.8 Enumerate before you conclude
- Before claiming a feature, file, or capability does NOT exist in a repo or
  product, enumerate the actual tree (one listing or API call) and grep for
  keywords. Never conclude from a single README's summary table — summary
  tables lag the tree. (Found when `pkg/ui/README.md` listed desktop-only
  platforms while `pkg/ui/android/`, `pkg/ui/ios/` and `pkg/ui/web/` backends
  existed one level deeper.)

### 1.9 Primary sources first for niche tech
- Hosted web search is weak for long-tail/niche topics — it returns
  adjacent-popular results (esolangs, Wikipedia) instead of the actual
  project. Go to primary sources directly: the official repo's raw files,
  release/tag APIs, and `/llms.txt`.
- For an unknown site, try `/llms.txt` or the raw README before fetching full
  HTML; pipe large fetches through `head`/`grep` instead of pulling whole
  pages into context.

---

## 2. Flutter guardrails

- **Do not trust training data for SDK APIs.** Flutter ships breaking changes
  — check versioned official docs before writing SDK-touching code; never
  answer from memory.

### 2.1 Navigation
- **Default for simple apps: Navigator 1.0** with app-wide behavior (e.g.
  the transition animation) in ONE central route class used at every push
  site — never per screen. go_router is overkill until you need it.
- Use **go_router** only for declarative URL-based routing (deep links,
  web, guards); Navigator 2.0 for complex flows needing fine control.
- Route params must be **serializable primitives** (`String`, `int`). Complex
  state lives in Provider/Riverpod — never in route params.
- Use typed route names as constants, never raw strings scattered across files.
- **Desktop hotkeys need explicit post-modal focus restoration.** Root or
  route-scope primary focus never reaches descendant `CallbackShortcuts`.
  Own a `FocusNode` and restore it post-frame only when the current route's
  focus is outside its subtree; never steal focus from child controls
  (trap #14).

### 2.2 Platform channels & native code
- Prefer pure-Dart packages over platform-channel packages when possible.
- When native code is needed, use **Platform Channels** or **FFI** — never
  edit `android/` or `ios/` manually unless the project explicitly uses them.
- For Flutter plugins with native code, verify they support your target
  platforms before installing.
- **Verify the final APK for strict ABI releases.** `--target-platform` does
  not necessarily remove third-party AAR libraries for other ABIs. Use
  variant-level `packaging.jniLibs.excludes` when required, then inspect the
  APK with `zipinfo` and `aapt2 dump badging` (trap #22).

### 2.3 State management
- **Riverpod** (`flutter_riverpod`) is the **default** for all new apps.
  Use `Provider` + `StreamBuilder` for reactive data from repository streams.
  Create the stream/future ONCE in `initState`, never in `build()` — a new
  instance per build resets the builder to loading (trap #10).
  Use `NotifierProvider` + immutable state classes with `copyWith` only when
  you need client-side mutable state (form drafts, UI state).
- **Provider** (`provider` package) only for legacy apps already using it.
- Never put business logic in widgets — use AppState/providers/repositories.
- Keep `setState` for local, ephemeral widget state only.
- Full pattern: [app-architecture.md](docs/app-architecture.md).

### 2.4 Performance & verification
- Use `ListView.builder` / `SliverList` for large lists, never `ListView` with
  an explicit children array.
- Use `const` constructors everywhere possible — they skip rebuilds.
- Keep `build()` methods pure — no side effects, no heavy computation.
- After adding native dependencies, do a real build
  (`flutter build apk` / `flutter build linux`) — do not assume `flutter run`
  picks up native changes.

### 2.5 Modern APIs & date safety
- Never derive local calendar dates via `DateTime.now().toIso8601String().substring(0, 10)`
  — shifts the day in non-UTC timezones (IST). Store all-day entities as local
  `YYYY-MM-DD` strings.
- Use `DateTime` in UTC for timestamps, local date-only strings for calendar dates.

### 2.6 Mobile layout, touch & accessibility
- Use `SafeArea` widget for notched devices; handle keyboard with
  `SingleChildScrollView` + `Padding` or `Scaffold.resizeToAvoidBottomInset`.
- No fixed heights on dynamic-text containers; ≥ 48×48dp touch targets.
- Never render raw strings/numbers outside `Text` widgets.
- **Desktop windows:** cap content in a centered max-width column ONCE via
  `MaterialApp.builder`; cap dialogs narrower in a central modal helper —
  never let screens stretch full-width on large monitors (trap #11).
- Full detail: [flutter.md](docs/flutter.md).

### 2.7 Recommended library stack
- State: `flutter_riverpod` (default) · `provider` (legacy only)
- Local DB: `drift` (SQLite) · `shared_preferences` (simple key-value)
- Navigation: Navigator 1.0 + central route class (default) · `go_router` (deep links/web only)
- HTTP: `dio` or `http`
- Backend: `supabase_flutter` (remote)
- Full detail: [flutter.md §7](docs/flutter.md).

---

## 3. UI styling — Flutter native

Full detail: [`docs/ui-styling.md`](docs/ui-styling.md). The binding rules:

- **Use Flutter's built-in styling** — `ThemeData`, `BoxDecoration`, `TextStyle`.
  No CSS-className system; Flutter's widget composition is the styling system.
- **Design tokens have a single source of truth** — a `AppColors` /
  `AppTheme` / `AppSpacing` constants file. Never hardcode hex values in widgets.
- **Interactive metrics are tokens too** — button padding/radius in `AppTheme`
  component themes, width limits in a layout tokens file. Screens override
  colors only, never layout metrics — one-line central change restyles the app.
- **Extract reusable styled widgets** — `AppButton`, `AppCard`, `AppInput` —
  instead of repeating long decoration chains across screens.
- **Dark mode via `ThemeData.brightness`** — never hardcode light/dark colors
  in widgets; read from `Theme.of(context)`.
- **Build custom components** — do not adopt pre-styled UI kits; the project
  owns its component library and design language. Exception: `material_ui`
  (the first-party Material library, required since Flutter 3.50 deprecated
  `flutter/material.dart` — trap #20) is the framework, not a UI kit.
- **Read the design language doc and tokens before creating UI** — every
  project keeps a design doc covering theme, shape language, and token usage.

---

## 4. Navigation & state patterns (proven patterns — reuse them)

Full detail: [`docs/ux-patterns.md`](docs/ux-patterns.md).

### 4.1 Cross-screen results travel via shared state
Picker selections, newly created records, and multi-step form drafts must not
travel through route params. Pattern:

- The multi-step form renders from a **draft state** (Provider/Riverpod).
- Picker screens write selections into the state, then `Navigator.pop()`.
- Create-forms opened from a picker receive a serializable flag; on save they
  write the new record's id into the state.
- Initialize the draft **before** navigating; clear on submit/cancel.

### 4.2 Forms & pickers are full screens
- **Forms:** full-screen pages (or `showModalBottomSheet` for simple forms).
  Never nested modals over navigation.
- **Pickers:** pushed screens with app bar (back button works natively).
- One navigation system per flow.

### 4.3 Standard UX flow per module
```
List screen (search bar + cards + FAB)
   │ tap card
   ▼
Detail screen (back button top-left, ⋮ menu top-right → Edit / Delete)
   │ Edit / FAB
   ▼
Form screen (full page, Save at bottom, Cancel → back)
```
- Delete always asks for confirmation.
- Every flow has a clear way back and preserves parent state.

---

## 5. App architecture (DEFAULT for all new Flutter apps)

Full detail: [`docs/app-architecture.md`](docs/app-architecture.md).

**Monorepo: pure Dart `engine/` + Flutter `app/`, connected by path dependency.**

```
UI (ConsumerWidget) ──▶ AppState ──▶ Repository (interface) ──▶ RepositoryImpl ──▶ Engine ──▶ Database
                        (app/lib/state/)   (app/lib/data/)        (maps types)      (pure Dart)
```

- **`engine/`** — pure Dart **toolbox**: drift tables, `AppDatabase` (CRUD),
  algorithm services (e.g. `FsrsService`). Zero Flutter, **zero domain
  knowledge**. Tested with `dart test`.
- **`app/lib/domain/models.dart`** — pure Dart domain types (`DeckInfo`,
  `NoteContent`, `CardInfo`…). Starts with `library;`, **zero imports**.
  These are the ONLY types the UI and state layers see.
- **`app/lib/data/<name>_repository.dart`** — repository **interface**
  (domain types only) + **impl** (maps engine↔domain). One of only 2 files
  that imports the engine.
- **`app/lib/state/app_state.dart`** — thin passthrough. Holds a repository
  ref, exposes methods. Screens call `AppState`, never the repository directly.
- **`app/lib/db_provider.dart`** — **THE SWAP POINT**. Constructs engine +
  repository, overrides `recallRepositoryProvider` in `ProviderScope`.
  The other file that imports the engine.
- **`app/lib/providers.dart`** — Riverpod provider definitions
  (`recallRepositoryProvider` + `appStateProvider`).
- **`app/lib/ui/` — ALL UI code**: `theme/` (tokens + button metrics + width
  limits), `screens/`, `widgets/`, `utils/`, plus `app_page_route.dart`
  (central page transition). Each multi-file directory has a barrel;
  cross-directory imports go through barrels, same-directory imports stay
  direct (a file never imports its own directory's barrel).
- **Reactivity is an explicit choice** — default: `watch*` methods return
  `Stream<T>`, UI uses `StreamBuilder` (fits data that changes without
  user action: time-based due cards, multi-device sync, background
  pushes). Acceptable alternative for single-user CRUD where every
  mutation is user-initiated: `Future` methods + re-fetch after each
  mutation — document the choice in the project AGENTS.md (proven in
  Optika).
- **Record-level LWW sync uses independent record timestamps.** Note,
  tag, card, and review writes must not advance the parent deck's metadata
  timestamp; otherwise an older deck name can beat a newer rename during
  sync. Touch each timestamp only for edits to the record it versions, and
  give deletions their own tombstone timestamps (trap #21).
- **Only 2 files import the engine:** `db_provider.dart` + repository impl.
  Verify: `grep -rln "package:engine\|package:drift" app/lib/`
- **Raw drift SQL uses generated storage names**, usually snake_case — never
  assume Dart table/field identifiers are valid SQLite identifiers. Check the
  generated schema and cover custom migration SQL with a migration test
  (trap #13).
- **Drift `clientDefault` is Dart-side only** — raw SQL inserts must supply
  required values explicitly (trap #16). Define client-default closures so
  generated libraries can resolve them; do not capture private generators or
  hand-edit generated files (trap #17).
- **Adding a non-null unique column requires a table rebuild**, not SQLite
  `ADD COLUMN`; backfill distinct values in `alterTable(TableMigration(...))`
  and test the previous-schema upgrade (trap #18).
- Simpler single-package alternative for trivial apps:
  [`docs/data-layer.md`](docs/data-layer.md).

---

## 6. Verification gates (run before declaring done)

| Change type | Required gate |
|---|---|
| Any code change | `flutter analyze` clean + tests pass |
| Routing / entry-point / dependency change | `flutter build apk` (or target platform) proving all routes resolve |
| Native dependency added | Real device build + run, or explicit note |
| Any dependency added/updated | `flutter pub outdated` check + resolve conflicts |
| Styling-system change | Build + visual check on device/emulator |
| Feature complete | Run the app and exercise the flow on a device/emulator |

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
| Use monorepo: pure Dart `engine/` + Flutter `app/` | Put business logic in the Flutter app |
| Put domain models in `app/lib/domain/` with zero imports | Put domain models in the engine package |
| Define repository interface in `app/lib/data/` against domain types | Define repository interface in the engine |
| Let only `db_provider.dart` + repository impl import the engine | Import engine/drift in UI widgets or screens |
| Use generated storage names in raw drift SQL | Assume Dart getters are SQLite identifiers (trap #13) |
| Use `AppState` as thin passthrough between UI and repository | Call repository directly from UI widgets |
| Streams + `StreamBuilder` when data changes without user action; Future + re-fetch is fine for single-user CRUD | Use `setState` for app-wide state |
| Use `path: ../engine` dependency | Copy-paste code between engine and app |
| Swap backend via `db_provider.dart` only | Scatter backend calls across the app |
| Navigator 1.0 + one central route class for simple apps; go_router only for deep links/web | Scatter raw route name strings across files |
| Cross-directory imports via directory barrels; siblings import direct | Import 10 individual files across directories |
| Centralize UI-wide tweaks (button metrics, widths, transitions) in token files / one route class | Scatter styles and transitions across screens |
| Create streams/futures once in `initState` | Create them in `build()` — resets builders to loading (trap #10) |
| Cap desktop content in a centered max-width column; cap dialogs narrower | Let screens/dialogs stretch full-width on large monitors (trap #11) |
| Keep route params serializable primitives | Pass callbacks/objects in route params |
| Put cross-screen state in Riverpod | Merge results back through navigation params |
| Use `const` constructors everywhere possible | Skip `const` on immutable widgets |
| Style via `ThemeData` + token constants | Hardcode hex colors in widgets |
| Extract reusable styled widgets | Repeat long decoration chains inline |
| Use async repository interfaces for persistence | Let screens import storage implementations |
| Extract widgets to their own files, cap ~300 lines/file | Inline reusable UI in screens, grow 600-line files |
| Run `flutter analyze` + build before "done" | Declare success because it "looks right" |
| Flag hacky code and fix it the standard way | Build workarounds on top of hacks |
| Forms = full screens or bottom sheets | Nested modals over navigation |
| State tradeoffs and risks honestly | Sycophancy; hide uncertainty |
| Use `SafeArea` for notched devices | Ignore system UI overlays |
| Local-date helpers for calendar dates | `toIso8601String().substring(0,10)` for local dates |
| `ListView.builder` for large lists | `ListView(children: [...])` for large lists |

---

*Maintained by the project owner. Bump the version when rules change; agents
should re-read this document at the start of each session.*
