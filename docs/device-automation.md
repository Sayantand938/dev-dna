# Device Automation — Driving a Running Flutter App

Use Marionette to see a running Flutter app's widget tree, tap controls, enter
text, and capture screenshots from an AI agent session. The Flutter lane works
on **debug builds** on Android, iOS, and desktop (verified on real Android and
Linux).

## Contents

- [Quick start — from zero to connected](#quick-start--from-zero-to-connected)
- [Flutter lane cheat sheet](#flutter-lane-cheat-sheet)
- [Troubleshooting connection failures](#troubleshooting-connection-failures)
- [Driving gotchas](#driving-gotchas)
- [When to use the native lane](#when-to-use-the-native-lane)

## Quick start — from zero to connected

### 1. Add the app-side packages

```bash
flutter pub add marionette_flutter
```

Apps using `material_ui` also need its widget integration:

```bash
flutter pub add marionette_material
```

**Done when:** dependency resolution succeeds. Keep the MCP server/CLI out of
the app's own dependencies; only the binding and UI integration belong here.

### 2. Initialize the binding before `runApp`

For standard Flutter widgets:

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/widgets.dart';
import 'package:marionette_flutter/marionette_flutter.dart';

void main() {
  if (kDebugMode) {
    MarionetteBinding.ensureInitialized(
      const MarionetteConfiguration(enableSessionReports: true),
    );
  } else {
    WidgetsFlutterBinding.ensureInitialized();
  }

  runApp(const MyApp());
}
```

For `material_ui`, add this import:

```dart
import 'package:marionette_material/marionette_material.dart';
```

and use this configuration instead:

```dart
MarionetteBinding.ensureInitialized(
  const MarionetteConfiguration(enableSessionReports: true).withMaterialUi(),
);
```

Call `ensureInitialized` only once, before any other plugin can install a
binding. If the app's UI library already exports `WidgetsFlutterBinding`, omit
the direct `flutter/widgets.dart` import when the analyzer flags it as
unnecessary. `enableSessionReports: true` is optional; it enables saved
screenshots and step logs.

**Done when:** the debug app starts without binding exceptions. After changing
dependencies or binding setup, fully stop and restart `flutter run` — hot
reload does not install a new binding.

### 3. Start the debug app and copy its VM service URI

```bash
flutter run
# Desktop example:
flutter run -d linux
```

Copy the complete URI from the line beginning `A Dart VM Service ... is
available at:`, including its trailing `=/`.

**Done when:** the app is running and you have the current URI. Every process
restart prints a new URI; never reuse an old one.

### 4. Connect from the agent sandbox

```ts
const result = await tools.mcp_marionette.connect({
  uri: 'http://127.0.0.1:54321/abc123=', // paste the current URI
  session_title: 'my-flow',
  required_ui_libraries: ['material_ui'],
  session_dir: '/tmp/my-app-automation', // optional
});
```

For standard Flutter widgets, use `required_ui_libraries: []` after checking
the app's imports. Omit that argument only when you have not checked them.
The current connector argument is **`uri`**; older examples may incorrectly
show `vmServiceUri`.

**Done when:** `connect` returns without an exception and `uiIntegrations`
reports every required library as configured.

### 5. Verify the connection before driving the app

```ts
const tree = await tools.mcp_marionette.get_interactive_elements({
  compaction: 'compact',
});

const screenshots = await tools.mcp_marionette.take_screenshots({
  inline: false,
});
```

**Done when:** the tree contains the expected screen's controls and the
screenshot call returns usable image data or PNG paths. `inline: false`
requires session reports; otherwise call `take_screenshots()` with its default
`inline: true`.

## Flutter lane cheat sheet

| Goal | Current call |
|---|---|
| See the screen | `get_interactive_elements({ compaction: 'compact' })` |
| Tap | `tap({ text: 'Browse' })`, `tap({ key: 'save' })`, or `tap({ coordinates: { x: 100, y: 200 } })` |
| Replace field text | `enter_text({ key: 'query', input: 'Japan' })`, or tap the field then `enter_text({ focused_element: true, input: 'Japan' })` |
| Press a key | `press_key({ key: 'enter' })` or `press_key({ key: 'a', modifiers: 'control' })` |
| Scroll to an element | `scroll_to({ text: 'Delete' })` |
| Swipe | `swipe({ text: 'Card', direction: 'left' })` |
| Screenshot | `take_screenshots({ inline: false })` with session reports, or `take_screenshots()` for inline data |
| Reload / restart | `hot_reload()` / `hot_restart()` |
| Disconnect | `disconnect()` |

After navigation or asynchronous work, re-read `get_interactive_elements` and
confirm the expected state before the next action. The current Flutter
connector has no `wait_for` function; `native_wait_for` belongs to the native
lane.

## Troubleshooting connection failures

| Symptom | Fix |
|---|---|
| `No isolate found with ext.flutter.marionette.getLogs extension` | The app-side binding is missing or the process predates it. Complete steps 1–3, fully restart, then copy the new URI. |
| Connection succeeds but custom buttons/fields are missing | Add the UI library's integration. For `material_ui`, install `marionette_material`, use `.withMaterialUi()`, restart, and pass `required_ui_libraries: ['material_ui']`. |
| Connector rejects `vmServiceUri` | Use the current argument name, `uri`. |
| A previously working connection fails after restart | The VM service URI changed. Copy the new URI from the latest `flutter run` output and call `connect` again. |
| Marionette is unavailable in a release build | Run a debug build; the documented initialization is inside `if (kDebugMode)`. |
| `take_screenshots({ inline: false })` fails | Enable `enableSessionReports: true` and reconnect, or use the default inline screenshot mode. |

## Driving gotchas

1. **Tree visibility ≠ unobstructed.** Floating overlays can cover an element
   that the tree reports as visible. Scroll until it clears the overlay.
2. **Re-read bounds after scrolling** before using coordinate taps; old
   coordinates may hit a different widget.
3. **Hot reload preserves state.** Use `hot_restart()` after changes to
   `main()`, bootstrap, global singletons, state shape, or `ThemeData` /
   inherited themes. If a source-verified theme edit still shows old styling
   after `hot_reload()`, restart before debugging the theme itself. Use a full
   process restart after dependency or binding changes.
4. **Session paths:** reports land in
   `.marionette/sessions/<title>-<timestamp>/` under `session_dir` (or the
   working directory by default). Add `.marionette/` to `.gitignore` when that
   directory is inside the repo.

## When to use the native lane

Use `native_connect` for system UI outside the Flutter widget tree — permission
dialogs, settings pages, deep links, or embedded platform views. The native
lane supports **Android and iOS**, with tools such as `native_get_elements`,
`native_wait_for`, `native_tap`, `native_enter_text`, and
`native_take_screenshot`. Ordinary Flutter widgets and Linux desktop automation
should use the Flutter lane above.

Official Marionette documentation: https://marionette.leancode.co/docs/
