# Traps — Bugs We've Already Hit (and Their Verified Fixes)

Every trap below was **actually encountered and fixed**, not collected from
theory. Before debugging a silent or bizarre failure, scan this file first —
past-us has already paid for this knowledge. When you hit a new trap, add it
here in the same format so the next project never pays twice.

**Format:** Symptom → what you observe · Root cause → why it happens · Fix → what to do

---

## Styling (NativeWind / css-interop)

### 1. Function-valued `style` props are silently dropped when `className` is present
- **Symptom:** A component with both `className` and `style={({ pressed }) => ...}`
  loses everything the function returned — positions collapse (a floating
  button loses its `bottom` offset and floats to the wrong place), pressed
  feedback dies everywhere. **No build error, no type error.**
- **Root cause:** css-interop replaces the `style` prop with its computed
  className style in the final render (`{ ...props, ...possiblyAnimatedProps }`
  in `render-component.js`); a function's contents are never merged into it.
- **Fix:** pressed feedback → `active:` variant classes; dynamic constants
  (offsets, shadows, per-record colors) → **plain object** `style` props;
  conditional/disabled states → className ternaries. Never mix function
  styles with `className`. (AGENTS.md §3 · ui-styling.md §7)

### 2. `className` is silently ignored on third-party components
- **Symptom:** `SafeAreaView`, `BlurView`, or any non-RN-core component
  renders completely unstyled despite having a `className`. Bundle builds fine.
- **Root cause:** NativeWind v4 only auto-processes React Native **core**
  components; third-party components ignore the prop entirely.
- **Fix:** register once with `cssInterop(Component, { className: 'style' })`
  in a side-effect module imported by the root layout (ui-styling.md §6).
  Standing rule: any new third-party component receiving a `className` gets
  registered in the same PR.

### 3. Types and bundle pass, but the app looks wrong on device
- **Symptom:** `tsc` clean, `expo export` succeeds, app renders broken.
- **Root cause:** traps 1 & 2 fail at **runtime only** — neither gate
  exercises actual rendering.
- **Fix:** styling-system changes require an on-device visual check before
  "done" (verification gates, AGENTS.md §6). This gate exists because of
  traps 1 & 2.

### 4. NativeWind version & syntax traps
- **Symptom:** v5 RC targets a different Expo SDK than the project's;
  rem-string `borderRadius` misbehaves on versions < 4.2.7; `TS2882`
  side-effect CSS import error; duplicate `className` JSX attribute.
- **Fix:** pin **v4 stable ≥ 4.2.7**; add `declare module '*.css';` to
  `nativewind-env.d.ts`; use `contentContainerClassName` for scroll content
  (never a second `className` attribute); never adopt RCs without an
  explicit SDK-compatibility check.

### 5. Tailwind `shadow-*` utilities silently produce broken shadows
- **Symptom:** `shadow-md` / `shadow-lg` classNames compile with no errors
  but render no visible shadow on device (at most a faint color blur);
  there is no `elevation-*` utility at all.
- **Root cause:** css-interop 0.2.x's box-shadow parser only extracts
  `shadowColor` + `shadowRadius` — it drops offset, opacity and spread —
  and Android ignores legacy `shadow*` props without `elevation`.
  `elevation` / `boxShadow` are not in its compilable property list, so
  they cannot be expressed via className either. Verified on
  NativeWind 4.2.7 + css-interop 0.2.7 + RN 0.88.
- **Fix:** shadows go through **plain object style props** — RN's
  `boxShadow` string (New Architecture, RN 0.76+) or `elevation` —
  centralized in the theme (e.g. `theme/elevation.ts` fed by
  `tokens.json`, single source of truth) and applied as
  `style={elevation.card}`. Never reach for `shadow-*` classNames.

### 18. Long text in a flex row overlaps its sibling instead of wrapping
- **Symptom:** a label/value row (`flex-row justify-between`) renders fine
  with short values, but a long value (address, email) renders flush
  against — or on top of — the label, and spills past the card's edge.
  No error anywhere; short rows look perfect.
- **Root cause:** React Native's default `flexShrink` is **0** (web CSS
  defaults to 1). A `<Text>` with no flex constraint keeps its full
  intrinsic single-line width, so `justify-between` cannot fit both
  children — the value overlaps the label group and overflows the
  container.
- **Fix:** always constrain value texts in label/value rows: `flex-1`
  (or `shrink`) + `text-right` + a left margin (`ml-md`). Long values
  then wrap inside their share while short values stay right-aligned.
  (Same reason a `DetailRow`-style component wraps its value in a
  `flex-1` container with a `shrink` Text.)

## Navigation

### 6. Theming and navigation state silently break
- **Symptom:** dark theme not applied, navigation state behaves oddly, no
  errors anywhere.
- **Root cause:** installing `@react-navigation/*` directly alongside
  `expo-router` creates **duplicate React contexts** — components read from
  the wrong context.
- **Fix:** import all navigation primitives (`ThemeProvider`, `DarkTheme`,
  ...) from `expo-router` (its vendored fork); never install the standalone
  package. (AGENTS.md §2.1)

### 7. Content hides behind a floating tab bar; FAB/save button clashes with it
- **Symptom:** list bottoms and FABs overlap the tab bar; form save buttons
  collide with it.
- **Root cause:** floating bars overlay content; per-screen magic padding
  numbers drift out of sync with the bar's actual height.
- **Fix:** export **one clearance constant** from the tab bar file and use it
  everywhere; put forms on the **root stack as modals** so they cover the bar
  naturally — never tab-bar-hiding route lists. (ux-patterns.md §2, §5)

### 8. ScrollView refuses to scroll long content
- **Symptom:** content is cut off at the viewport bottom; scrolling does
  nothing.
- **Root cause:** `flex: 1` on the content container caps it at viewport
  height.
- **Fix:** `flexGrow: 1` (not `flex: 1`) on `contentContainerStyle`.

### 9. Modal-over-modal and param-merging navigation hacks
- **Symptom:** back button misbehaves, animations inconsistent, parent form
  state lost after picking/creating.
- **Root cause:** RN `Modal` pickers stacked over navigation screens;
  results merged back through route params (which can't serialize callbacks).
- **Fix:** pickers are real pushed screens with native headers; cross-screen
  results travel via a **draft store + serializable flags** (`?select=1`).
  (ux-patterns.md §2–4)

### 16. Hiding tabs via `href: null` silently fails with a custom tabBar
- **Symptom:** role-based tab hiding (e.g. staff must not see the
  dashboard) — `href: null` on `<Tabs.Screen>` changes nothing; the tab
  still renders. No error anywhere.
- **Root cause:** expo-router consumes `href` for its own linking and
  default tab bar and does NOT forward it to a custom `tabBar`'s
  `descriptors` — so an `options.href === null` filter inside the custom
  tab bar never fires. Verified on device (SDK 58, Expo Go).
- **Fix:** filter routes inside the custom tabBar component from your own
  state (e.g. a session/role store): `if (isStaff && route.name === 'index')
  return null`. Keep access control (deep-link bounces) in a root layout
  guard as defense in depth. (device-automation.md gotcha 7)

### 17. A tab hidden by the custom tabBar is still deep-linkable
- **Symptom:** you filter a route out of a custom tabBar by role (trap #16)
  and the button disappears — but navigating directly to its URL still
  renders the screen. The restriction is only visual.
- **Root cause:** filtering `state.routes` inside the tab bar only stops the
  BUTTON from rendering; the route stays registered in the navigator and in
  the linking config, so deep links (and any hardcoded `router.push`) still
  reach it.
- **Fix:** defense in depth — bounce deep-links to role-hidden routes in the
  root layout guard (`useSegments()` + `router.replace()`), kept as the
  single place for access control. Related pattern: when the same screen
  component is mounted in TWO navigators (e.g. a feature reachable from its
  own tab AND from a menu stack), parameterize its internal pushes (a
  `basePath`-style prop) instead of hardcoding one navigator's absolute
  path — otherwise card taps silently jump the user into the other
  navigator's stack. When mirroring a route file into a second navigator,
  keep the dynamic param name identical (`[id]`, not `[orderId]`) — screens
  read `useLocalSearchParams()` by param name and silently get `undefined`
  otherwise.

## Build & Toolchain

### 10. `npm install` / `npx expo install` fails with ERESOLVE
- **Symptom:** peer-dependency conflict between SDK-pinned versions and
  transitively-pulled packages; installs fail until bypassed.
- **Root cause:** a transitive dependency pulls a version incompatible with
  the SDK's pin.
- **Fix:** add an npm **`overrides`** pin in `package.json` for the
  conflicting transitive package. Do **not** normalize `--legacy-peer-deps` —
  it hides the conflict instead of fixing it. (AGENTS.md §2.2)

### 11. Native build fails: "Unsupported class file major version"
- **Symptom:** `npx expo run:android` fails with a class-file version error
  (e.g. major version 71) — the installed JDK is too new for the Gradle
  wrapper.
- **Fix:** install a supported JDK (e.g. OpenJDK 21) and set `JAVA_HOME`
  accordingly; or stay on Expo Go and verify via `expo export` + on-device
  runs — saying so explicitly, never claiming a native change works without
  a dev-client rebuild. (AGENTS.md §2.5)

### 12. Metro connection issues
- **Symptom:** `--tunnel` demands an Expo account login; the default port is
  already in use; repeated red "No apps connected" lines in the terminal.
- **Fix:** use `--lan` + `adb reverse tcp:<port> tcp:<port>`, then open
  `exp://127.0.0.1:<port>` manually in Expo Go (more reliable than QR).
  "No apps connected" only means no device has opened the project yet —
  it is **not** an app error.

### 19. expo-print's output PDF URI is unreadable by other modules (Android, Expo Go)
- **Symptom:** `Print.printToFileAsync({ html })` succeeds, but passing its
  `uri` to `Sharing.shareAsync` fails ("Not allowed to read file under given
  URL"), and copying it with the new expo-file-system `File` API fails
  ("Missing 'READ' permission for accessing the file"). Verified on
  Android Expo Go, SDK 58.
- **Root cause:** the URI expo-print returns on Android is not readable by
  *other* modules in Expo Go — both the new FS API's permission model and
  expo-sharing's URL validation reject it.
- **Fix:** request `base64: true` from `printToFileAsync`, decode the base64
  yourself (small manual decoder — Hermes has no reliable global `atob`),
  write the bytes into `Paths.cache` via the new `File` API
  (`file.create({ overwrite: true })` + `await file.write(bytes)`), and
  share THAT file. Files you create yourself are readable by every module,
  and you get a human-friendly filename in the share sheet.

### 20. KeyboardAvoidingView inside an RN Modal breaks on edge-to-edge Android
- **Symptom:** a bottom sheet / dialog built on RN `Modal` with a
  `TextInput` — when the keyboard opens, the content flies off-screen,
  fields get clipped, or the layout develops huge gaps. Adding RN's
  `KeyboardAvoidingView` makes it *worse* (content pushed even further).
  `onLayout`-measured height caps inside the Modal also report nonsense
  values. Verified on Android Expo Go, SDK 58 (edge-to-edge enforced).
- **Root cause:** the system applies IME insets to the Modal *window*, and
  RN's `KeyboardAvoidingView` adds its own padding on top — double
  compensation. The Modal's window management also makes `onLayout`
  measurements inside it unreliable.
- **Fix:** use `react-native-keyboard-controller` (bundled in Expo Go
  since SDK 54 — no dev build needed): wrap the app root in its
  `KeyboardProvider` and use *its* `KeyboardAvoidingView`, which reads the
  real keyboard inset and avoids correctly inside Modals. While the
  keyboard is visible, skip `insets.bottom` padding on bottom-anchored
  sheets (the keyboard inset already covers the nav bar — adding it
  double-counts and pushes the header off-screen). Cap scrollable areas
  with window-height-based values, not `onLayout` measurements.

### 21. Fast Refresh delivers stale code, stale state, or nothing at all
- **Symptom:** (a) edits don't appear on device — remounting the screen
  still shows the old code; (b) seed / init-once data never changes no
  matter how many refreshes; (c) a fix "doesn't work" and the layout looks
  half-old/half-new — because `useState` from the *previous* code version
  survived the refresh and is still driving the render.
- **Root cause:** Fast Refresh re-renders mounted components with new code
  but does NOT re-run module-level initialization (repository seed data,
  singletons) and deliberately PRESERVES component state. When the app was
  backgrounded in another app during the edits, the refresh may not be
  delivered at all until a full reload.
- **Fix:** after touching seed data or module-init logic, do a FULL reload
  (press `r` / relaunch) — never trust Fast Refresh for it. When debugging
  a fix that "doesn't work", fully unmount/remount the component (navigate
  away and back, or reload) to flush preserved state before concluding the
  new code is broken. Verify fixes on fresh state, not on a
  refresh-surviving screen.

### 23. `pkill -f` matches its own command line and kills your own shell
- **Symptom:** a compound shell command containing `pkill -f <pattern>`
  suddenly dies mid-run — the pattern string appears literally in the
  shell's own command line, so pkill matches and kills the executing shell
  (or the agent process) itself.
- **Root cause:** `pkill -f` matches against the full command line of every
  process, including the one running the pkill.
- **Fix:** use the bracket trick so the pattern doesn't match itself:
  `pkill -f '819[9]'` instead of `pkill -f 8199`, or match by exact process
  name / use a PID file.

### 24. Fire-and-forget async mutations race with their inverses (undo/restore)
- **Symptom:** user triggers a mutation (e.g. grade a flashcard), then
  immediately triggers its inverse (e.g. undo). The UI reflects the undo,
  but on next app launch the original mutation is back — the inverse
  silently lost. No error anywhere.
- **Root cause:** both operations are `void`ed (fire-and-forget:
  `void repo.update(...).catch(() => {})`). Async storage operations have
  no ordering guarantee — the inverse can execute *before* the original
  completes, then the original finishes and overwrites the inverse's work.
  The UI has already moved on, so the failure is invisible.
- **Fix:** never fire-and-forget two mutually-exclusive writes to the same
  record. Either `await` the first mutation before enabling the inverse
  (disable the undo button while a write is in flight), or serialize them
  through a single queue/mutex so ordering is guaranteed.

### 36. Web search inputs show two clear icons
- **Symptom:** a web `<input type="search">` with a custom clear button shows
  two X icons when text is entered — often one native blue icon and one custom
  icon.
- **Root cause:** WebKit/Blink renders its native
  `::-webkit-search-cancel-button` in addition to the app's own button. The
  native decoration is separate from the input's ordinary appearance.
- **Fix:** keep one accessible custom clear button and disable the native search
  decorations in global CSS:
  ```css
  input[type='search']::-webkit-search-cancel-button,
  input[type='search']::-webkit-search-decoration {
    -webkit-appearance: none;
    appearance: none;
  }
  ```
  Verify with a non-empty query in Chromium and WebKit. Keep the custom
  button's accessible label and keyboard focus behavior.

## Data & Dates

### 13. Dates shift by one day in non-UTC timezones
- **Symptom:** a date that displayed correctly becomes "yesterday" the moment
  date-only comparisons appear (search, filters, backend queries). In IST
  (UTC+5:30), local midnight is 18:30 UTC of the **previous** day.
- **Root cause:** deriving calendar dates from UTC
  (`new Date().toISOString().slice(0, 10)`), or storing all-day entities as
  UTC instants of local midnight — display round-trips fine, but any
  date-only comparison (`slice(0,10)`, `WHERE date = ?`) reads the wrong day.
- **Fix:** local-date helpers (`date-fns` / `Intl`) for display; store
  all-day entities (appointments, birthdays, due dates) as local `YYYY-MM-DD`
  date-only strings — especially **before** wiring a backend that filters by
  date. (AGENTS.md §2.6)

### 14. Floating bottom UI sits on top of the keyboard
- **Symptom:** with a floating tab bar or FAB (absolute, bottom-anchored),
  opening the software keyboard (e.g. typing in a search bar) leaves the bar
  floating **on top of the keyboard**, covering content.
- **Root cause:** Android's default `adjustResize` shrinks the window, and
  bottom-anchored absolute overlays follow the shrunken window's bottom
  edge — which is now the **top** of the keyboard. Custom tab bars also
  don't inherit the navigator's built-in hide-on-keyboard behavior (that
  logic lives in the *default* tab bar component, which a custom `tabBar`
  prop replaces).
- **Fix:** track keyboard visibility in a shared hook
  (`Keyboard.addListener('keyboardDidShow'/'keyboardDidHide')`) and hide
  floating bottom UI (tab bar, FAB) while the keyboard is open.
  (ux-patterns.md §5)

### 22. Full-replace updates wipe data managed outside the editor
- **Symptom:** a record silently loses child data after being edited
  through a form/wizard — e.g. installment payments added from the order
  preview disappear the moment the order is edited and re-saved.
- **Root cause:** repository `update(id, input)` semantics are
  full-replace, and edit screens construct the ENTIRE input from their
  draft — any field or collection the editor doesn't know about is
  dropped on save.
- **Fix:** make field ownership explicit. Either the draft carries the
  externally-managed collection through (init copies it, save writes it
  back), or the repository update patches only the fields the editor owns.
  Document which fields each editor owns; never let an editor silently
  own the whole record by default.

## Platform Ceilings — cannot be solved via className (not bugs)

These look like css-interop limitations but are **React Native platform
limits**: RN's style system has no prop to compile them into, so no
styling engine (NativeWind, Uniwind, anything) can ever express them as
classes. Don't burn time trying — use the escape hatch.

### 15. Gradients via className are impossible
- **Symptom:** `bg-gradient-to-r` and every other gradient class compile
  silently to nothing — the view renders flat, no error anywhere.
- **Root cause:** RN style props have no gradient concept; there is no
  target for the className → style-prop compiler. A native view must draw
  the gradient. The same ceiling applies to other CSS-only visuals
  (`filter: blur()`, real CSS box-shadow semantics, `mix-blend-mode`).
- **Fix:** `expo-linear-gradient` wrapped in a shared component (e.g.
  `CardGradient`), colors centralized in `tokens.json`. If the gradient
  overlays a pressable card, keep it **translucent** so the base color and
  the `active:` pressed state show through — press feedback keeps working.
  (Boundary rule: ui-styling.md §5)

### 25. @expo/ui BottomSheet: single snapPoint renders full-height on Android
- **Symptom:** a bottom sheet with `snapPoints={[400]}` opens at full
  screen height on Android instead of a partial sheet. iOS behaves
  correctly (partial height).
- **Root cause:** the Android implementation (Material3 ModalBottomSheet)
  maps a single snap point to `skipPartiallyExpanded=true`, which is the
  full-height state. Two or more snap points are needed to get the
  partial/expanded distinction.
- **Fix:** always pass at least two snap points, e.g.
  `snapPoints={['50%', '90%']}`. The first is the initial presentation
  height. For content-sized sheets, omit `snapPoints` entirely.

### 26. @expo/ui community components have subpath exports, not a barrel
- **Symptom:** `import { BottomSheet } from '@expo/ui/community'` fails
  with "module not found" — the package has no `community` export.
- **Root cause:** @expo/ui uses subpath exports. Each community component
  is its own entry point: `@expo/ui/community/bottom-sheet`,
  `@expo/ui/community/datetime-picker`, `@expo/ui/community/slider`, etc.
  Check `package.json` → `exports` for the full list.
- **Fix:** import from the specific subpath:
  `import { BottomSheet } from '@expo/ui/community/bottom-sheet'`.

### 27. @expo/ui components don't take className — use style props
- **Symptom:** passing `className` to `BottomSheetView` or other @expo/ui
  components silently does nothing — no styling is applied.
- **Root cause:** @expo/ui components are native (SwiftUI/Jetpack
  Compose) and don't go through the NativeWind cssInterop registry.
  They accept plain RN `style` props only.
- **Fix:** use `style={{ ... }}` with colors from `src/theme/colors.ts`.
  If you need className, register the component in `src/theme/interop.ts`
  first (but native components often can't be cssInterop'd — use style).

### 28. Adding a required column breaks old sync changesets silently
- **Symptom:** after adding a `NOT NULL` column (e.g. `subject`), sync
  imports from older app versions silently skip every note row. No error,
  no warning — the rows just don't appear.
- **Root cause:** the sync `isFullRow` check requires every column to be
  present in the incoming changeset data. Old changesets lack the new
  column, so rows are classified as "malformed" and skipped.
- **Fix:** add a `columnDefaults` map to the table's sync spec. Before
  the `isFullRow` check, fill in any missing columns from the defaults:
  `columnDefaults: { subject: 'STATIC GK' }`. This lets old changesets
  import cleanly while new ones carry the full data.

### 29. CLI schema drifts from app schema when migrations are added
- **Symptom:** the CLI refuses to open the app's database ("schema X is
  newer than this app supports") or produces wrong results (missing
  columns in exports, csum=0 on migrated rows).
- **Root cause:** the CLI has its own copy of the schema and migration
  chain. When the app adds a migration, the CLI's copy isn't automatically
  updated. The two schemas diverge silently.
- **Fix:** treat the CLI schema as a mirror of the app schema. When
  bumping the app's `SCHEMA_VERSION`, bump the CLI's in the same commit.
  Better: extract the schema SQL and migrations into a shared module
  both import. At minimum, add a test that asserts both versions match.

### 30. uuid package crashes React Native — 'Property crypto doesn't exist'
- **Symptom:** app shows spinner then Expo Go's "Something went wrong"
  screen at launch. Logcat shows:
  `ReactNativeJS: ReferenceError: Property 'crypto' doesn't exist`.
- **Root cause:** `uuid` v9+ calls `crypto.getRandomValues()` which does
  not exist in Hermes/React Native. Node.js has it; mobile JS runtimes
  don't. Any import chain that reaches `uuid` at launch crashes the app.
- **Fix:** polyfill `crypto.getRandomValues` using `expo-crypto` (bundled
  in Expo Go, no dev build needed). Create a `src/polyfills/crypto.ts`
  that sets `globalThis.crypto.getRandomValues` from
  `expoCrypto.getRandomBytes()`, and import it as the FIRST import in the
  root layout — before any module that transitively imports `uuid`.
  Do NOT use `react-native-get-random-values` — it ships native code
  and requires a dev build (not available in Expo Go).

### 31. KeyboardAvoidingView must NOT wrap the root Stack navigator
- **Symptom:** app crashes at launch (spinner → Expo Go error screen)
  after adding `KeyboardAvoidingView` from
  `react-native-keyboard-controller` around the `<Stack>` in the root
  layout. No JS error in logcat — the native view hierarchy fails.
- **Root cause:** `KeyboardAvoidingView` (both RN's and
  keyboard-controller's) is designed to wrap individual screens or
  input groups, not the entire navigation container. Wrapping `<Stack>`
  interferes with the navigator's own view management and safe-area
  handling.
- **Fix:** put `KeyboardProvider` at the root (it's just a context
  provider, safe there), but use `KeyboardAvoidingView` only inside
  individual screens around form content — never around `<Stack>`.
  For bottom sheets with inputs, let the native sheet handle keyboard
  avoidance (Material3/SwiftUI sheets do this natively).

### 32. `expo export` passing does NOT catch native module runtime crashes
- **Symptom:** `expo export` and `typecheck` both pass, but the app
  crashes on launch on a real device.
- **Root cause:** bundling only resolves JS imports. Native module
  availability (is `crypto` polyfilled? is the native module version
  compatible with Expo Go?) is only verified at runtime on a device.
  `expo install --check` validates npm version ranges, not whether the
  user's Expo Go build actually carries the module.
- **Fix:** after adding any native module, launch on a real device via
  `adb` and check `logcat | grep ReactNativeJS` for errors. The
  verification gate "run on device" exists for exactly this reason —
  never skip it for native dependency changes.

### 33. White flash between screens on a dark-themed app — native root view defaults to white
- **Symptom:** a brief white flash during native-stack screen transitions
  (push/pop, modal open/close) on an otherwise fully dark-themed app —
  even with `contentStyle: { backgroundColor }` on the `<Stack>` and a
  dark `ThemeProvider`. Also fires on keyboard open/close.
- **Root cause:** the **native root view background** (behind all React
  views) defaults to **white `#ffffff`** when `app.json` has no
  `backgroundColor` key (Expo config docs: "Default is white").
  `contentStyle` and the navigation theme only color the React layers;
  during transitions the native window underneath peeks through.
  `userInterfaceStyle: "dark"` does not change this default.
- **Fix:** black out all three layers (verified via a
  `SystemUI.getBackgroundColorAsync()` logcat probe reading `#000000`):
  1. `app.json` → `"backgroundColor": "<theme bg>"` — applied at
     startup, works in Expo Go on Android.
  2. Root layout, **module level** (outside the component):
     `SystemUI.setBackgroundColorAsync(themeBackground)` from
     `expo-system-ui` — runtime belt-and-braces, covers Expo Go and
     later theme changes.
  3. `backgroundColor` on the root container view (e.g.
     `GestureHandlerRootView`) — it is transparent by default.
  (Binding rule: expo-react-native.md §2)

### 34. Bottom-sheet libraries fail silently — sheet never renders, zero errors
- **Symptom:** `@gorhom/bottom-sheet` `BottomSheetModal`: `present()` is
  called, the ref is valid, state updates, **no error in logcat** — and
  the sheet never appears. Stripping to minimal props does not help.
  Separately, `@expo/ui` community `BottomSheet` accepts
  `keyboardBehavior` / `keyboardBlurBehavior` props that its docs say
  are "accepted for API compatibility but do not change behavior" — the
  sheet slides behind the keyboard.
- **Root cause:** unverified for @gorhom — suspected Reanimated 4 /
  Fabric / RN 0.88 / Expo Go SDK 58 interaction. Ruled out while
  debugging: missing babel plugin (`babel-preset-expo` auto-applies
  `react-native-worklets/plugin` when the package is installed),
  React Compiler (disabling changed nothing), provider placement (the
  internal context hook throws when the provider is missing — it
  didn't), peer dependencies (satisfied).
- **Fix:** **timebox library debugging.** When a sheet library fails
  silently after the obvious causes are ruled out, fall back to plain
  RN `Modal` + `KeyboardAvoidingView` — verified working on device
  (centered dialog, input stays fully above the keyboard). Caveat:
  trap #20 documents KAV-inside-Modal breaking on edge-to-edge
  SDK 58 for bottom-anchored sheets; a centered dialog with
  `behavior="height"` verified OK on device, but prefer
  `react-native-keyboard-controller` for any bottom-anchored input
  sheet.

### 35. Custom fonts: fontWeight does nothing — weight must come from per-weight font files
- **Symptom:** a bundled custom font renders every weight identically
  (bold text looks regular), or Android falls back to the system font
  for bold spans. No error anywhere.
- **Root cause:** `fontWeight` asks the OS to synthesize or select a
  weight of the *current* font family. Bundled custom fonts register
  each weight as a **separate family name** (e.g.
  `JetBrainsMono_400Regular` vs `JetBrainsMono_700Bold`) — there is no
  weight axis for the OS to synthesize on Android, and iOS falls back
  or synthesizes unpredictably.
- **Fix:** load one file per weight (`useFonts` from
  `@expo-google-fonts/<family>` or local TTFs) and set weight via
  `fontFamily`, never `fontWeight`. Two supporting rules:
  1. **Name the utilities distinctly.** In Tailwind/NativeWind,
     `font-{key}` resolves against BOTH `theme.fontWeight` and
     `theme.fontFamily` — naming a fontFamily token `bold` collides
     with the built-in `font-bold` weight utility. Prefix custom
     families (e.g. tokens `jbBold` → utility `font-jb-bold`) and
     replace every `font-bold`/`font-semibold` usage.
  2. **Splash-gate the load.** Hold `expo-splash-screen` until
     `useFonts` resolves (`preventAutoHideAsync` at module level,
     `hideAsync` when loaded) — otherwise the app renders in the
     system font first, then visibly swaps.

---

*Add new traps here the moment they're fixed — symptom, root cause, fix.
A trap documented is a trap never paid for twice.*
