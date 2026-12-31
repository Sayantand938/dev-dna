# Device Automation — Driving a Running Flutter App

Verified setup for driving a **Flutter app on a real Android device or Linux
desktop** from an AI agent session — see the UI, tap it, type into it,
screenshot it — with a **one-time debug binding setup** in the app.

## Prerequisite — initialize the app

A VM service alone is not enough. Add `marionette_flutter` and initialize
`MarionetteBinding` before `runApp` in debug builds. Custom UI libraries need
their integration too; for `material_ui`, add `marionette_material` and pass
`const MarionetteConfiguration().withMaterialUi()` to
`MarionetteBinding.ensureInitialized`. Enable `enableSessionReports` if you
want saved screenshots and step logs. Full documentation:
https://marionette.leancode.co/docs/

After changing dependencies or binding setup, fully restart `flutter run`;
hot reload does not install a new binding.

## Marionette MCP lanes

Marionette MCP has two independent lanes:

| Lane | Tools | Works for Flutter? |
|---|---|---|
| **Flutter** | `connect` (VM service URI), `tap`, `get_interactive_elements`, `hot_reload`… | **Yes** — needs Flutter's VM service + widget tree |
| Native | `native_connect`, `native_tap`, `native_enter_text`, `native_get_elements`, `native_take_screenshot`… | Also works — UIAutomator2, app-agnostic |

**Prefer the Flutter lane** for Flutter apps — it understands the widget
tree, supports hot reload, and can inspect widget properties directly.

## Wiring (Android, real device)

1. Device on USB with debugging enabled; confirm with `adb devices`.
2. Run the app with `flutter run` — note the VM service URI printed at
   startup (e.g. `http://127.0.0.1:54321/abc123=`).
3. The agent environment exposes the connector as `mcp_marionette.*`
   (called as `tools.mcp_marionette.*` from the code sandbox).
4. Connect the Flutter lane:

   ```ts
   await tools.mcp_marionette.connect({
     uri: 'http://127.0.0.1:54321/abc123=',
     session_title: 'my-flow',
   });
   ```

   Sessions land in `.marionette/sessions/<title>-<timestamp>/` under the
   cwd — add `.marionette/` to `.gitignore` when driving from a repo root.
5. Drive + verify in a loop: `get_interactive_elements` → act →
   `wait_for` (never fixed sleeps) → `take_screenshot` →
   read the PNG to visually confirm.

## Cheat sheet (Flutter lane)

| Goal | Call |
|---|---|
| See the screen | `get_interactive_elements()` — widget tree JSON with text, type, bounds, keys |
| Tap | `tap({ text })` / `{ key }` / `{ x, y }` |
| Type | tap the field, then `enter_text({ text })` |
| Wait | `wait_for({ textContains, timeoutMs })` — polls the tree |
| Scroll | `scroll({ direction, distance })` |
| Screenshot | `take_screenshot({ inline: false })` → PNG path |
| Hot reload | `hot_reload()` — pushes code changes without restart |

## Gotchas

1. **Tree visibility ≠ unobstructed.** Floating overlays (FAB, bottom bar)
   cover elements the tree reports as visible. Scroll until the element
   clears the overlay, or tap its upper part.
2. **No fixed sleeps in the agent sandbox.** Use `wait_for`.
3. **Re-read bounds after any scroll** before coordinate taps — stale
   coordinates hit whatever moved underneath.
4. **Hot reload preserves state.** After touching seed data or init-once
   logic, do a full restart (`flutter run` again), not just hot reload.
5. **VM service URI changes on every `flutter run`.** Re-read it from the
   terminal output each time you restart the app.

## When to use the native lane instead

- The Flutter VM service is unavailable (release build, connected device
  issues).
- You need to drive system UI outside the Flutter app (permission dialogs,
  settings pages).
- Cross-app flows (deep links from another app into yours).
