# Device Automation — Driving a Running App (Marionette MCP native lane)

Verified setup for driving an **Expo / React Native app on a real Android
device** from an AI agent session — see the UI, tap it, type into it,
screenshot it — with **zero app-code changes**. Battle-tested by driving a
full auth flow (owner sign-in → sign out → staff sign-up → role
restrictions → owner sign-in) on a physical phone running Expo Go.

## Why the native lane (not the Flutter lane)

Marionette MCP has two independent lanes:

| Lane | Tools | Works for Expo/RN? |
|---|---|---|
| Flutter | `connect` (VM service URI), `tap`, `get_interactive_elements`, `hot_reload`… | **No** — needs Flutter's VM service + widget tree |
| **Native** | `native_connect`, `native_tap`, `native_enter_text`, `native_get_elements`, `native_take_screenshot`, `native_scroll`, `native_wait_for`, `native_hide_keyboard`, `native_press_key`, `native_swipe`… | **Yes** — UIAutomator2 (Android) / WebDriverAgent (iOS simulator); app-agnostic, drives any app including Expo Go |

## Wiring (Android, real device)

1. Device on USB with debugging enabled; confirm with `adb devices`
   (note the serial, e.g. `f1f54242`).
2. The agent environment exposes the connector as `mcp_marionette.*`
   (called as `tools.mcp_marionette.*` from the code sandbox).
3. Connect the native lane:

   ```ts
   await tools.mcp_marionette.native_connect({
     platform: 'android',
     serial: 'f1f54242',        // omit to use the default adb device
     session_title: 'my-flow',  // logs steps + screenshots to .marionette/sessions/
   });
   ```

   Sessions land in `.marionette/sessions/<title>-<timestamp>/` under the
   cwd — add `.marionette/` to `.gitignore` when driving from a repo root.
4. Drive + verify in a loop: `native_get_elements` → act →
   `native_wait_for` (never fixed sleeps) → `native_take_screenshot` →
   read the PNG to visually confirm.

## Cheat sheet

| Goal | Call |
|---|---|
| See the screen | `native_get_elements({ clickableOnly: true })` — tree JSON: text, type, bounds (screen px), clickable, selected, `enabled: false` |
| Tap | `native_tap({ text })` / `{ textContains }` / `{ id }` / `{ x, y }` (screen px; re-read bounds first) |
| Type | tap the field, then `native_enter_text({ text })` (types into the focused field); `clear: true` replaces content |
| Wait | `native_wait_for({ textContains, timeoutMs })` — polls the tree; use instead of sleeps |
| Scroll | `native_scroll({ direction: 'up', distance })`, or with a target `textContains` to scroll-until-found |
| Keyboard | `native_hide_keyboard({})` after typing so bottom UI is reachable |
| Screenshot | `native_take_screenshot({ inline: false })` → PNG path; downscaled (reported factor — multiply image coords by it for native x/y) |
| Keys | `native_press_key({ key: 'back' \| 'home' \| 'enter' })` |

## Gotchas (all verified on device)

1. **Tree visibility ≠ unobstructed.** Floating overlays (tab bar, FAB)
   cover elements the tree reports as visible. Scroll until the element's
   bottom edge clears the overlay (compare bounds), or tap its upper part.
2. **RN TextInput tree text shows the placeholder, not the content.**
   Trust screenshots for what is actually typed.
3. **Tab stacks preserve state.** Tapping a tab restores its last screen,
   not the tab root — navigate back explicitly when a flow expects the root.
4. **No fixed sleeps in the agent sandbox** (`setTimeout` unsupported;
   busy-wait loops on `Date.now()` blow the operation budget). Use
   `native_wait_for`.
5. **`enabled` is absent on enabled buttons** (only `enabled: false`
   appears) — never truthiness-check it; tap and verify the outcome.
6. **Re-read bounds after any scroll/fling** before coordinate taps —
   stale coordinates hit whatever moved underneath (e.g. the tab bar).
7. **expo-router custom tabBar:** `href` is not forwarded to descriptors —
   hide tabs by filtering routes from your state store inside the tabBar
   component (traps.md #16).
8. **Expo Go's server list appears on app relaunch — and may list MULTIPLE
   dev servers** (e.g. two Expo projects on ports 8081/8082). Never tap
   eyeballed coordinates there: re-read the tree and tap the target card by
   its exact bounds or unique text, or you open the wrong project. Related:
   if the user takes the phone over mid-drive (another app in foreground),
   stop driving and hand control back — blind taps can land in their app.
9. **"The native session is gone (connection lost)" on every call after a
   successful `native_connect`** — the device-side UIAutomator2 server is
   stale. Retrying `native_connect` alone does NOT help. Fix:
   `adb -s <serial> shell am force-stop io.appium.uiautomator2.server
   io.appium.settings io.appium.uiautomator2.server.test`, then
   `native_connect` fresh. Verified working.
10. **Taps silently miss because another app stole the foreground** (e.g. a
    desktop-mode app activating itself mid-drive). Before concluding the
    coordinates are wrong, verify:
    `adb shell dumpsys activity activities | grep topResumedActivity` —
    it must show the target app (e.g. `host.exp.exponent` for Expo Go).
11. **ColorOS/Oppo devices block `adb shell screenrecord`** — permission
    denied writing to `/sdcard` *and* `/data/local/tmp`, so transition
    videos cannot be captured. Verify visual fixes (e.g. white-flash
    removal) with logcat probes (e.g. `SystemUI.getBackgroundColorAsync()`)
    plus screenshots instead.

## When to use something else

- Deep debugging (React Fiber tree, store-state inspection, network
  mocking): `@ohah/react-native-mcp` (local, WebSocket + adb).
- Official Expo workflows, testID tapping, Router sitemap: Expo MCP Server
  (hosted, Expo account, SDK 54+, `EXPO_UNSTABLE_MCP_SERVER=1`).
- Reusable E2E test suites: Maestro / metro-mcp export.
