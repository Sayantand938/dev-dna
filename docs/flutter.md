# Flutter Architecture Rules

Detailed companion to `AGENTS.md` Section 2. These rules are binding for any
Flutter / Dart project.

---

## Contents

- [1. Navigation](#1-navigation)
- [2. Platform Channels & Native Code](#2-platform-channels--native-code)
- [3. State Management](#3-state-management)
- [4. Performance & Verification](#4-performance--verification)
- [5. Modern APIs & Date Safety](#5-modern-apis--date-safety)
- [6. Recommended Library Stack](#6-recommended-library-stack)
- [7. Layout (Mobile & Desktop), Touch & Accessibility Guardrails](#7-layout-mobile--desktop-touch--accessibility-guardrails)
- [8. Imports & Code Organization](#8-imports--code-organization)

## 1. Navigation

- **Default for simple apps: Navigator 1.0** (`MaterialPageRoute`-style
  pushes) with app-wide behavior (e.g. the transition animation) defined
  in ONE central route class used at every push site. Proven sufficient
  for personal/tools apps — go_router is overkill until you need it.
- Use **go_router** only when you need declarative, URL-based routing:
  deep links, web URLs, redirects/guards (typed routes via `TypedGoRoute`
  if available). Navigator 2.0 (pages API) for complex flows needing
  fine-grained control.
- Define route names as constants in a single file — never scatter raw
  strings across the codebase.
- Pass only serializable primitive params (`String`, `int`, `bool`) via
  route parameters or query parameters. Store complex state in
  Provider/Riverpod.
- **Restore desktop hotkey focus after modal routes.** Key events walk UP
  from `primaryFocus`; root or route-scope focus never reaches descendant
  `CallbackShortcuts`, and `Focus(autofocus: true)` does not guarantee
  focus after modal disposal or an async reload. Let the hotkey wrapper
  own a `FocusNode`; when its route is current and the node's subtree lacks
  focus, request focus in a post-frame callback from
  `didChangeDependencies` / `didUpdateWidget`. Recheck route and focus in
  the callback so child buttons and text fields keep their focus
  (traps.md #14).

## 2. Platform Channels & Native Code

- Prefer pure-Dart packages over platform-channel packages when possible —
  they work on every platform Flutter supports without extra configuration.
- When native code is needed (camera, sensors, platform-specific APIs):
  - Use **Platform Channels** (`MethodChannel`, `EventChannel`) for
    request/response and streaming communication.
  - Use **FFI** (`dart:ffi`) for high-performance C/C++ interop.
  - Use **PNativeView** / platform views only when a native UI component
    must be embedded.
- Never manually edit `android/` or `ios/` directories unless the project
  explicitly manages them (i.e., not using `flutter create` defaults).
- For Flutter plugins with native code, verify they support your target
  platforms (Android, iOS, Linux, Windows, macOS, Web) before installing.
- **Inspect the final APK's ABI directories for ABI-specific releases.**
  `flutter build apk --target-platform android-arm64` filters Flutter's own
  inputs but does not guarantee removal of JNI libraries contributed by AAR
  dependencies. When strict ABI packaging is required, exclude the other
  paths through `androidComponents.onVariants(...).packaging.jniLibs.excludes`
  for the intended build type, then verify with `zipinfo` and
  `aapt2 dump badging` (`native-code`) rather than trusting the build flag
  (trap #22).

## 3. State Management

- **Provider** (`package:provider`) for simple app state — theme, user
  session, feature flags.
- **Riverpod** (`package:flutter_riverpod`) for complex, testable state —
  data fetching, form drafts, multi-step flows. Riverpod's compile-time
  safety and provider composition are worth the learning curve.
- **Never put business logic in widgets.** Use controllers, services, or
  repository classes. Widgets render state; they don't compute it.
- **`setState` is for local, ephemeral widget state only** — animation
  controllers, text field focus, tab indices. Anything shared or persistent
  goes in Provider/Riverpod.

## 4. Performance & Verification

- Use `ListView.builder` or `SliverList` with `SliverChildBuilderDelegate`
  for large lists — never `ListView(children: [...])` which builds all
  children eagerly.
- Use `const` constructors everywhere possible — const widgets are
  canonicalized and skip rebuilds entirely.
- Keep `build()` methods pure — no side effects, no network calls, no heavy
  computation. Move work to `initState`, controllers, or services.
- Create streams/futures for `StreamBuilder`/`FutureBuilder` ONCE in
  `initState` (a `late final` field), never inside `build()` — a fresh
  instance per build resets the builder to its loading state on every
  rebuild (skeleton flash, content pop-in; see `traps.md` #10). For
  frequently-changing data, prefer reactive streams from the data layer
  over one-shot futures so views re-emit on writes instead of refetching.
- Use `RepaintBoundary` around expensive-to-paint subtrees that change
  independently.
- After adding native dependencies, do a real build
  (`flutter build apk` / `flutter build linux` / etc.) — do not assume
  `flutter run` picks up native changes without a full rebuild.
- Run `flutter run` and `flutter build` commands for the same project
  sequentially, especially across build modes. Concurrent debug/release
  commands can overwrite shared ephemeral/build outputs; if the app fails
  with `FlutterEngineCreateAOTData` / `Invalid ELF path`, stop the failed
  run, let the other command exit, then start a fresh run (trap #15).
- Profile with Flutter DevTools before optimizing — measure, don't guess.

## 5. Modern APIs & Date Safety

- **Date & timezone safety:** never extract local calendar dates with
  `DateTime.now().toIso8601String().substring(0, 10)` — it shifts the day
  in non-UTC timezones (e.g. IST, UTC+5:30: local midnight is 18:30 UTC
  the previous day). Use local-date helpers or build `YYYY-MM-DD` from
  local getters (`DateTime.now().year`, `.month`, `.day`).
- For all-day entities (appointments, birthdays, due dates), prefer local
  date-only strings (`YYYY-MM-DD`) over UTC instants — a UTC instant of
  "local midnight" breaks any date-only comparison in positive-offset
  timezones.
- Store timestamps as UTC `DateTime`; store calendar dates as local
  `YYYY-MM-DD` strings. Display formatting (`DateFormat` from `intl`) is
  safe; the danger is only in *deriving* calendar dates from UTC.

## 6. Recommended Library Stack

Battle-tested defaults:

| Need | Default | Caveats |
|---|---|---|
| State management | `provider` (simple) / `flutter_riverpod` (complex) | Avoid setState for shared state |
| Local database | `drift` (SQLite) | Type-safe, reactive, migration support |
| Key-value storage | `shared_preferences` | Simple settings/flags only, never heavy data |
| Navigation | Navigator 1.0 + central route class (default) / `go_router` (deep links, web) | Simple stack navigation needs no routing package |
| HTTP client | `dio` | Interceptors, cancellation, formatting |
| JSON serialization | `json_annotation` + `build_runner` | Code-generated, type-safe |
| Fonts | Bundled TTFs via `pubspec.yaml` | One file per weight; use `fontFamily` not `fontWeight` |
| Icons | `Material Icons` (built-in) | Or bundled SVG via `flutter_svg` |
| Date formatting | `intl` | `DateFormat` for display, local-date helpers for storage |

## 7. Layout (Mobile & Desktop), Touch & Accessibility Guardrails

- **Safe areas:** wrap screen bodies in `SafeArea` so content never overlaps
  status bars, camera cutouts, or gesture navigation bars.
- **Keyboard avoidance:** `Scaffold.resizeToAvoidBottomInset: true` (default)
  handles most cases. For complex forms, wrap in `SingleChildScrollView` with
  bottom padding equal to `MediaQuery.viewInsetsOf(context).bottom`.
- **Flexible layouts:** never hardcode fixed pixel heights on containers
  holding dynamic text. Use `Expanded`, `Flexible`, `IntrinsicHeight`, and
  padding so layouts adapt. Fixed sizes are fine for icons and avatars.
- **Touch targets:** every interactive element gets at least a 48×48dp touch
  area. Use `InkWell` or `GestureDetector` with visual pressed feedback.
- **Semantics:** provide `Semantics` labels for screen readers on icon-only
  buttons and custom widgets.
- **Desktop windows (Linux/Windows/macOS):** Flutter stretches content
  full-width by default — on large monitors this looks broken. Cap content
  in a centered column ONCE via `MaterialApp.builder` (`Center` +
  `ConstrainedBox(maxWidth: …)` around the Navigator) so every screen
  inherits it; cap dialogs narrower inside one central adaptive-modal
  helper. Keep width constants in the layout tokens file (traps.md #11).

## 8. Imports & Code Organization

- **Barrel files for cross-directory imports.** Each multi-file directory
  has a barrel (e.g. `widgets/widgets.dart` full of `export` directives);
  other directories import the barrel instead of 5-10 individual files.
  Adding a new file to the directory = one new export line, zero import
  churn elsewhere.
- **Same-directory imports stay direct.** A file never imports its own
  directory's barrel — that creates an import cycle. Sibling files import
  each other by name.
- **Single-file modules are imported directly** (`domain/models.dart`,
  `providers.dart`) — no barrel needed for one file.
- **App-wide behavior lives in one central place** — page transitions in
  a single route class used at every push site, button metrics in
  `ThemeData` component themes, width limits in a layout tokens file.
  Screens override colors only; a one-line central change restyles or
  re-animates the whole app. (Proven in Recall: a `ui/` layer + barrels
  cut the worst screen from 14 imports to 7, and every UI tweak became a
  one-file change.)
