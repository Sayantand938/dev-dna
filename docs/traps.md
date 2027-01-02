# Traps — Bugs We've Already Hit (and Their Verified Fixes)

Every trap below was **actually encountered and fixed**, not collected from
theory. Before debugging a silent or bizarre failure, scan this file first —
past-us has already paid for this knowledge. When you hit a new trap, add it
here in the same format so the next project never pays twice.

**Format:** Symptom → what you observe · Root cause → why it happens · Fix → what to do

> **Note:** This file was cleaned of Expo/React Native-specific traps in v2.0.
> Flutter/Dart traps will be added here as they are encountered.

---

## Contents

- [Shell & Process](#shell--process)
  - [1. `pkill -f` matches its own command line and kills your own shell](#1-pkill--f-matches-its-own-command-line-and-kills-your-own-shell)
  - [15. Concurrent Flutter build modes corrupt shared outputs](#15-concurrent-flutter-build-modes-corrupt-shared-outputs)
  - [22. Android target-platform leaves third-party AAR libraries from other ABIs](#22-android-target-platform-leaves-third-party-aar-libraries-from-other-abis)
  - [31. Background dev servers started with `nohup … &` die when the bash tool call ends](#31-background-dev-servers-started-with-nohup--die-when-the-bash-tool-call-ends)
  - [32. Vite dev server serves stale transformed modules after rapid edits](#32-vite-dev-server-serves-stale-transformed-modules-after-rapid-edits)
  - [59. Renaming or deleting the session's working directory breaks every shell tool](#59-renaming-or-deleting-the-sessions-working-directory-breaks-every-shell-tool-errno-2-before-the-command-runs)
- [Async & Data](#async--data)
  - [2. Fire-and-forget async mutations race with their inverses (undo/restore)](#2-fire-and-forget-async-mutations-race-with-their-inverses-undorestore)
  - [3. Full-replace updates wipe data managed outside the editor](#3-full-replace-updates-wipe-data-managed-outside-the-editor)
  - [7. Async gap leaves a submitting/loading flag stuck true](#7-async-gap-leaves-a-submittingloading-flag-stuck-true)
  - [26. package:xml name queries match qualified names — prefixed elements silently parse as empty](#26-packagexml-name-queries-match-qualified-names--prefixed-elements-silently-parse-as-empty)
- [Data & Dates](#data--dates)
  - [4. Dates shift by one day in non-UTC timezones](#4-dates-shift-by-one-day-in-non-utc-timezones)
  - [13. Drift raw SQL uses Dart identifiers instead of generated SQL names](#13-drift-raw-sql-uses-dart-identifiers-instead-of-generated-sql-names)
  - [16. Drift client defaults do not run for raw SQL inserts](#16-drift-client-defaults-do-not-run-for-raw-sql-inserts)
  - [17. Generated Drift libraries cannot see captured private generators](#17-generated-drift-libraries-cannot-see-captured-private-generators)
  - [18. SQLite cannot ADD COLUMN a non-null unique value](#18-sqlite-cannot-add-column-a-non-null-unique-value)
  - [21. Shared parent timestamps let note sync revert newer deck edits](#21-shared-parent-timestamps-let-note-sync-revert-newer-deck-edits)
  - [27. drift `insertOnConflictUpdate` targets only the primary key — upserts on a natural unique key fail](#27-drift-insertonconflictupdate-targets-only-the-primary-key--upserts-on-a-natural-unique-key-fail)
- [Web](#web)
  - [5. Web search inputs show two clear icons](#5-web-search-inputs-show-two-clear-icons)
  - [48. abcjs `getMidiFile` "encoded" returns an array for string input — never rely on href coercion](#48-abcjs-getmidifile-encoded-returns-an-array-for-string-input--never-rely-on-href-coercion)
  - [49. ABCJS.Editor and renderAbc with one output element process only the first tune of multi-tune ABC](#49-abcjseditor-and-renderabc-with-one-output-element-process-only-the-first-tune-of-multi-tune-abc)
  - [50. ABCJS.Editor listens to keyup/change, not input — synthetic-event tests must dispatch keyup](#50-abcjseditor-listens-to-keyupchange-not-input--synthetic-event-tests-must-dispatch-keyup)
  - [51. abcjs docs URLs from training data are dead — docs moved to docs.abcjs.net, sources on Codeberg](#51-abcjs-docs-urls-from-training-data-are-dead--docs-moved-to-docsabcjsnet-sources-on-codeberg)
  - [53. pedalboard `load_plugin` waits the full initialization_timeout — verify readiness with a probe render](#53-pedalboard-load_plugin-waits-the-full-initialization_timeout--verify-readiness-with-a-probe-render)
  - [54. Headless Decent Sampler preset loading needs `raw_state` surgery — `load_preset` only takes .vstpreset](#54-headless-decent-sampler-preset-loading-needs-raw_state-surgery--load_preset-only-takes-vstpreset)
  - [55. Decent Sampler applies `raw_state` on a background thread — rendering too early returns silence](#55-decent-sampler-applies-raw_state-on-a-background-thread--rendering-too-early-returns-silence)
  - [56. abcjs runs headless in Node — `parseOnly` + `getMidiFile(tuneObject)` needs no DOM](#56-abcjs-runs-headless-in-node--parseonly--getmidifiletuneobject-needs-no-dom)
  - [57. Packaging a Python CLI with an embedded JS engine and native audio libs into a PyInstaller onefile](#57-packaging-a-python-cli-with-an-embedded-js-engine-and-native-audio-libs-into-a-pyinstaller-onefile)
  - [60. Ladle + Tailwind v4 generates zero utility classes silently — Vite root sits inside node_modules](#60-ladle--tailwind-v4-generates-zero-utility-classes-silently--vite-root-sits-inside-node_modules)
  - [61. Ladle's `viteConfig` option must be a path string — an inline object crashes the CLI](#61-ladles-viteconfig-option-must-be-a-path-string--an-inline-object-crashes-the-cli)
  - [62. Ladle v5 story files: `export const meta` becomes a broken story — meta is an assignment](#62-ladle-v5-story-files-export-const-meta-becomes-a-broken-story--meta-is-an-assignment)
- [52. Self-referential verification: round-trip checkers and stubs pass while the real target rejects the output](#52-self-referential-verification-round-trip-checkers-and-stubs-pass-while-the-real-target-rejects-the-output)
- [Hot Reload (Flutter)](#hot-reload-flutter)
  - [6. Hot reload delivers stale code, stale state, or nothing at all](#6-hot-reload-delivers-stale-code-stale-state-or-nothing-at-all)
  - [28. Hot reload fails with "Member not found" on a just-added member, though the source is valid](#28-hot-reload-fails-with-member-not-found-on-a-just-added-member-though-the-source-is-valid)
- [Device Automation](#device-automation)
  - [12. Marionette connect fails until the app initializes its binding](#12-marionette-connect-fails-until-the-app-initializes-its-binding)
  - [23. Marionette native lane: "UiAutomation not connected" from a stale UIAutomator2 server](#23-marionette-native-lane-uiautomation-not-connected-from-a-stale-uiautomator2-server)
- [Flutter & UI](#flutter--ui)
  - [8. Column inside a bottom sheet overflows ("RenderFlex overflowed by N pixels on the bottom")](#8-column-inside-a-bottom-sheet-overflows-renderflex-overflowed-by-n-pixels-on-the-bottom)
  - [9. Multi-write operations without a transaction corrupt state on crash](#9-multi-write-operations-without-a-transaction-corrupt-state-on-crash)
  - [10. Streams/futures created inside `build()` reset builders to loading on every rebuild](#10-streamsfutures-created-inside-build-reset-builders-to-loading-on-every-rebuild)
  - [11. Flutter desktop apps stretch content full-width on large monitors](#11-flutter-desktop-apps-stretch-content-full-width-on-large-monitors)
  - [14. Modal routes can strand desktop hotkeys outside their focus subtree](#14-modal-routes-can-strand-desktop-hotkeys-outside-their-focus-subtree)
  - [19. Mic captures only constant broadband hiss — software unmuted, but no voice ever registers](#19-mic-captures-only-constant-broadband-hiss--software-unmuted-but-no-voice-ever-registers)
  - [20. Flutter 3.50 deprecates `package:flutter/material.dart` — Material moved to the first-party `material_ui` package](#20-flutter-350-deprecates-packagefluttermaterialdart--material-moved-to-the-first-party-material_ui-package)
  - [21. Automated paste/keystroke tests type into the wrong window when focus is assumed](#21-automated-pastekeystroke-tests-type-into-the-wrong-window-when-focus-is-assumed)
  - [22. Hyprland 0.57 `hyprctl dispatch exec` breaks on commands with spaces (Lua parsing)](#22-hyprland-057-hyprctl-dispatch-exec-breaks-on-commands-with-spaces-lua-parsing)
  - [24. CSS gradient angle ported as corner alignments renders wrong on non-square boxes](#24-css-gradient-angle-ported-as-corner-alignments-renders-wrong-on-non-square-boxes)
  - [25. Mockup→Flutter token port drifts silently from the source tokens file](#25-mockupflutter-token-port-drifts-silently-from-the-source-tokens-file)
  - [29. Browser automation against a Flutter web build sees a blank page, dead clicks, or unreachable text fields](#29-browser-automation-against-a-flutter-web-build-sees-a-blank-page-dead-clicks-or-unreachable-text-fields)
  - [30. Widget tests: enterText-then-tap in one frame taps the stale render; pending timers fail teardown](#30-widget-tests-entertext-then-tap-in-one-frame-taps-the-stale-render-pending-timers-fail-teardown)
  - [33. flutter_rust_bridge codegen/runtime version mismatch crashes the app at startup](#33-flutter_rust_bridge-codegenruntime-version-mismatch-crashes-the-app-at-startup)
  - [34. Riverpod: reading `state` inside `Notifier.build()` throws "uninitialized provider"](#34-riverpod-reading-state-inside-notifierbuild-throws-uninitialized-provider)
  - [35. Flutter Linux app SIGSEGVs when a native library throws — Flutter's bundled unwinder wins symbol interposition](#35-flutter-linux-app-sigsegvs-when-a-native-library-throws-flutters-bundled-unwinder-wins-symbol-interposition)
  - [36. material_ui does not export `ImageFilter` — unprefixed `dart:ui` import collides with material_ui types](#36-material_ui-does-not-export-imagefilter--unprefixed-dartui-import-collides-with-material_ui-types)
  - [37. mDNS self-filtering by source address silently breaks same-machine discovery](#37-mdns-self-filtering-by-source-address-silently-breaks-same-machine-discovery)
  - [38. mDNS A records advertising every interface address (docker bridges) make peers dial unreachable IPs](#38-mdns-a-records-advertising-every-interface-address-docker-bridges-make-peers-dial-unreachable-ips)
  - [42. Yellow double underlines under Text — missing Material ancestor inherits MaterialApp's fallback style](#42-yellow-double-underlines-under-text--missing-material-ancestor-inherits-materialapps-fallback-style)
  - [46. Hardcoded chart-axis `reservedSize` leaves dead space — measure the widest label instead](#46-hardcoded-chart-axis-reservedsize-leaves-dead-space--measure-the-widest-label-instead)
  - [47. Cards in a `Wrap` keep natural heights — one wrapping caption leaves ragged row bottoms](#47-cards-in-a-wrap-keep-natural-heights--one-wrapping-caption-leaves-ragged-row-bottoms)
  - [58. Hard offset shadows on `Ink` decorations are clipped to the Material's bounds, and show through translucent fills](#58-hard-offset-shadows-on-ink-decorations-are-clipped-to-the-materials-bounds-and-show-through-translucent-fills)
- [Parsers & Pipelines](#parsers--pipelines)
  - [39. Greedy (deterministic) generation reproduces failures identically — patch saved intermediates instead of re-running](#39-greedy-deterministic-generation-reproduces-failures-identically--patch-saved-intermediates-instead-of-re-running)
  - [40. Identifiers emitted from external data can be invalid in the target language — sanitize at emission](#40-identifiers-emitted-from-external-data-can-be-invalid-in-the-target-language--sanitize-at-emission)
  - [41. Parser guards that exclude valid inputs silently fall back to a default — cross-check against an independent renderer](#41-parser-guards-that-exclude-valid-inputs-silently-fall-back-to-a-default--cross-check-against-an-independent-renderer)
- [Python & ML Environments](#python--ml-environments)
  - [43. CPU Torch with CUDA Torchvision fails with a misleading circular import](#43-cpu-torch-with-cuda-torchvision-fails-with-a-misleading-circular-import)
  - [44. Latest PyArrow can require a newer NumPy than the pinned ML stack](#44-latest-pyarrow-can-require-a-newer-numpy-than-the-pinned-ml-stack)
  - [45. Latest einops can break older Torch when packaging is missing](#45-latest-einops-can-break-older-torch-when-packaging-is-missing)

## Shell & Process

### 1. `pkill -f` matches its own command line and kills your own shell
- **Symptom:** a compound shell command containing `pkill -f <pattern>`
  suddenly dies mid-run — the pattern string appears literally in the
  shell's own command line, so pkill matches and kills the executing shell
  (or the agent process) itself.
- **Root cause:** `pkill -f` matches against the full command line of every
  process, including the one running the pkill.
- **Fix:** use the bracket trick so the pattern doesn't match itself:
  `pkill -f '819[9]'` instead of `pkill -f 8199`, or match by exact process
  name / use a PID file.

### 15. Concurrent Flutter build modes corrupt shared outputs
- **Symptom:** `flutter run --debug` builds successfully but the Linux app
  never reaches its VM service and reports `FlutterEngineCreateAOTData`
  returned `kInvalidArguments` / `Invalid ELF path specified` while a
  `flutter build linux --release` is running in the same project.
- **Root cause:** different Flutter build modes invoked concurrently in one
  project can race over shared `.dart_tool` and platform ephemeral outputs.
  The debug executable can therefore try to load an output while the release
  build is replacing it. The flutter startup lock does not serialize the
  whole build.
- **Fix:** run same-project Flutter build/run commands sequentially,
  especially debug versus release. Stop the failed debug attempt, wait for
  the release command's actual exit code, then start a fresh debug process
  and copy its new VM service URI. A fresh sequential run is the check that
  distinguishes this output race from a source-code failure.

### 22. Android `target-platform` leaves third-party AAR libraries from other ABIs
- **Symptom:** `flutter build apk --release --target-platform android-arm64`
  succeeds, but `zipinfo` shows `lib/arm64-v8a`, `lib/armeabi-v7a`, and
  `lib/x86_64`. Flutter's `libapp.so` and `libflutter.so` are ARM64-only,
  while camera/ML Kit or other AAR dependencies still contribute their own
  ABIs. Adding an NDK `abiFilters` block to the release build type did not
  remove those AAR inputs.
- **Root cause:** the target-platform flag controls Flutter's compilation
  inputs, not every native library packaged from third-party AARs. NDK
  filtering and final package contents are separate concerns; a successful
  Gradle build therefore does not prove the APK is single-ABI.
- **Fix:** for a strict build-type-specific package, use
  `androidComponents.onVariants(selector().withBuildType("release"))` and add
  patterns such as `lib/armeabi-v7a/**`, `lib/x86/**`, and `lib/x86_64/**`
  to `variant.packaging.jniLibs.excludes`. Rebuild, then inspect the actual
  APK with `zipinfo -1` and `aapt2 dump badging` (`native-code`). In the
  verified Recall build this reduced the release APK from 42.4 MB to 29.8 MB
  and left only `arm64-v8a`.

### 31. Background dev servers started with `nohup … &` die when the bash tool call ends
- **Symptom:** a dev server (Vite, `flutter run`, etc.) started with
  `nohup <cmd> &` (or `(… &)`) inside one bash tool call appears to start
  fine — the log shows "ready" and `curl` returns 200 — but every later
  tool call gets `ERR_CONNECTION_REFUSED`; the process is gone. Browser
  automation then lands on `about:blank` or an error page.
- **Root cause:** each bash tool call runs in a fresh subprocess whose
  process group is torn down when the call returns; `nohup`/`&` detaches
  from the terminal but not from the harness's process-group cleanup, so
  the backgrounded server is killed along with the call.
- **Fix:** start long-running commands with the harness's background-process
  tool instead — in Vibe, `tools.process.start({ command, description, cwd })`
  via `run_typescript`, then read output with `tools.process.output`
  (cursor-based, `waitMs` up to 30000). Keep the returned `processId`;
  stop with `tools.process.stop` when done. Verify with `curl` in a
  SEPARATE later call before driving a browser at it. (Found while running
  a Vite mockup dev server for the Thunder project.)

### 32. Vite dev server serves stale transformed modules after rapid edits
- **Symptom:** source edits are saved and correct on disk (`grep` confirms
  the new code), HMR even logs "hot updated", but the browser renders the
  OLD UI — new buttons/elements simply missing, no console errors. The
  dev server keeps serving the previous transform of the module.
- **Root cause:** Vite's file watcher (chokidar/inotify) can miss rapid
  successive writes to the same file — e.g. multiple edit tool calls
  landing within the same watch interval, or an event-queue overflow — so
  the module-graph invalidation never fires and the transform cache stays
  stale. The disk file and the served module diverge silently.
- **Fix:** verify what the SERVER serves, not just the disk:
  `curl -s http://localhost:<port>/src/<file> | grep <newMarker>` — if the
  marker is missing while disk has it, the cache is stale. Invalidate by
  `touch <file>` (re-triggers the watcher) or restart the dev server.
  When making several rapid edits to one file, prefer one write over many
  small ones. (Found while adding a header button to the Thunder mockup:
  disk had the button, served module didn't; `touch` fixed it instantly.)

### 59. Renaming or deleting the session's working directory breaks every shell tool (Errno 2 before the command runs)
- **Symptom:** after `mv <cwd> <new-name>` (or deleting the cwd), EVERY subsequent shell tool call — the `bash` tool, and `run_typescript` sandboxes invoking `tools.file_system.bash` — fails instantly with `[Errno 2] No such file or directory: '<old cwd>'`. Even commands that begin with `cd /valid/path` never execute; the error names the old path, not the command.
- **Root cause:** the agent harness resolves and validates the session working directory BEFORE executing each command and caches it for the session. Renaming or removing that directory poisons every later call — the failure is pre-exec, so no command text can work around it.
- **Fix:** never `mv`/`rmdir` the session's cwd. Do the rename in a call whose cwd is still intact (e.g. `cd /home/user/Coding && mv old new`), and immediately leave a symlink at the old path (`ln -s new old`) so the cached cwd keeps resolving. If it already broke: recreate the old path with a file-WRITE tool (write tools don't resolve the shell cwd), then replace it with a symlink to the new directory — all shell tools work again after that. (Found when renaming `test-blood` → `blood-recall` mid-session in Vibe: four failed calls before recovery.)

## Async & Data

### 2. Fire-and-forget async mutations race with their inverses (undo/restore)
- **Symptom:** user triggers a mutation (e.g. grade a flashcard), then
  immediately triggers its inverse (e.g. undo). The UI reflects the undo,
  but on next app launch the original mutation is back — the inverse
  silently lost. No error anywhere.
- **Root cause:** both operations are fire-and-forget (not awaited). Async
  storage operations have no ordering guarantee — the inverse can execute
  *before* the original completes, then the original finishes and overwrites
  the inverse's work. The UI has already moved on, so the failure is invisible.
- **Fix:** never fire-and-forget two mutually-exclusive writes to the same
  record. Either `await` the first mutation before enabling the inverse
  (disable the undo button while a write is in flight), or serialize them
  through a single queue/mutex so ordering is guaranteed.

### 3. Full-replace updates wipe data managed outside the editor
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

### 7. Async gap leaves a submitting/loading flag stuck true
- **Symptom:** an awaited call (save, review, delete) throws once — and
  from then on every button on the screen is dead. All handlers
  early-return, swipes/keys do nothing, the screen looks frozen. No
  visible error unless you read the console.
- **Root cause:** the pattern `setState(flag = true)` → `await` →
  reset the flag only on the success path. The exception skips the
  reset, so the flag stays true forever and every guard
  (`if (flag) return;`) blocks all further input.
- **Fix:** always reset the flag in `finally`, and surface the error
  (SnackBar) in `catch`. Better: extract a reusable guard — a State
  mixin that owns the flag and wraps actions in try/catch/finally
  (`runGuarded(action, errorLabel)`), so no screen can reintroduce
  the trap.

### 26. package:xml name queries match qualified names — prefixed elements silently parse as empty
- **Symptom:** parsing namespaced XML (e.g. YouTube's Atom RSS) with
  package:xml: default-namespace fields (`<title>`, `<published>`) parse
  fine, but prefixed fields (`<yt:videoId>`, `<yt:channelId>`,
  `<media:thumbnail>`) come back empty/null. No error, no exception —
  just silently missing data.
- **Root cause:** `findElements('name')` / `findAllElements('name')`
  match the **qualified** name (`prefix:local`). A default-namespace
  element's qualified name is just `title`, so it matches; a prefixed
  element's qualified name is `yt:videoId`, which never equals the
  plain query `videoId`.
- **Fix:** match by local name explicitly:
  `node.descendants.whereType<XmlElement>().where((e) => e.name.local == 'videoId')`
  (or query the full qualified name including the prefix). After
  parsing, assert every load-bearing field is non-empty — a spike that
  prints the parsed records catches this class of bug immediately.

## Data & Dates

### 4. Dates shift by one day in non-UTC timezones
- **Symptom:** a date that displayed correctly becomes "yesterday" the moment
  date-only comparisons appear (search, filters, backend queries). In IST
  (UTC+5:30), local midnight is 18:30 UTC of the **previous** day.
- **Root cause:** deriving calendar dates from UTC
  (`DateTime.now().toIso8601String().substring(0, 10)`), or storing all-day
  entities as UTC instants of local midnight — display round-trips fine, but
  any date-only comparison reads the wrong day.
- **Fix:** local-date helpers for display; store all-day entities
  (appointments, birthdays, due dates) as local `YYYY-MM-DD` date-only
  strings — especially **before** wiring a backend that filters by date.
  Build the string from local getters: `"${d.year}-${d.month.toString().padLeft(2,'0')}-${d.day.toString().padLeft(2,'0')}"`.

### 13. Drift raw SQL uses Dart identifiers instead of generated SQL names
- **Symptom:** a migration or `customStatement` fails with `no such table` or
  `no such column` even though the drift table/getter exists and the migration
  created it. Names in the error look like `appSettings` or `fsrsParameters`.
- **Root cause:** drift's Dart API identifiers are not necessarily its SQL
  identifiers. Default generated table and column names are snake_case, while
  raw SQL bypasses the query builder and receives no automatic renaming.
- **Fix:** inspect `database.g.dart` (table `$name` and column metadata),
  `sqlite_master`, or `pragma_table_info(...)` and use the actual storage names
  (for example `app_settings` and `fsrs_parameters`). Prefer drift companions /
  the query builder when they express the operation, and add a migration test
  starting at the previous schema version whenever custom SQL is unavoidable.

### 16. Drift client defaults do not run for raw SQL inserts
- **Symptom:** inserts through the Drift query builder succeed, but a test
  fixture or migration using `customStatement` / raw SQL fails with
  `NOT NULL constraint failed` on a column that has a `clientDefault`.
- **Root cause:** `clientDefault` is Dart-side query-builder behavior. Raw
  SQL bypasses it, so SQLite receives no value and no database default exists.
- **Fix:** supply the value explicitly in every raw SQL insert, or define a
  real SQL default when the database itself must generate it. Keep raw SQL
  fixtures aligned with the current schema and run the full test suite after
  adding a required column.

### 17. Generated Drift libraries cannot see captured private generators
- **Symptom:** build_runner succeeds, but compiling the app fails inside
  `database.g.dart` with `Undefined name '_someGenerator'` for a table's
  `clientDefault` closure.
- **Root cause:** Drift moves the closure into the generated library. A
  private top-level variable captured from the table library is not visible
  there, even though the closure type-checks in its original location.
- **Fix:** construct the generator inside the closure itself, for example
  `.clientDefault(() => const Uuid().v4())`, or use a public generator that
  the generated library imports. Regenerate with build_runner; never
  hand-edit `database.g.dart`.

### 18. SQLite cannot ADD COLUMN a non-null unique value
- **Symptom:** migration fails with `Cannot add a NOT NULL column with
  default value NULL` or `Cannot add a UNIQUE column` while adding a permanent
  public identifier to an existing populated table.
- **Root cause:** SQLite restricts `ALTER TABLE ... ADD COLUMN`; it cannot
  add a unique column directly, and a non-null column needs a valid non-null
  default that SQLite cannot express for per-row random UUIDs.
- **Fix:** rebuild the table with Drift's `migrator.alterTable(TableMigration(...))`.
  Add the column in the new schema, backfill each existing row with a distinct
  valid value, copy all relationships, and test the upgrade from the previous
  schema version. Guard the rebuild so branches that already recreate the
  table do not attempt to add the column twice.

### 21. Shared parent timestamps let note sync revert newer deck edits
- **Symptom:** after last-write-wins sync, a deck rename on one device is
  replaced by an older name from the other device, even though the rename
  was newer. The opposing device had only edited a note or reviewed a card.
- **Root cause:** note/progress writes also advanced the parent deck's
  `updatedAt`. The sync merge therefore treated the deck's old metadata as a
  newer deck version and correctly applied last-write-wins to the wrong
  timestamp. Record-level conflict resolution cannot share one timestamp
  across independently mutable records.
- **Fix:** give each mutable record its own version timestamp. Note content,
  tags, card progress, and reviews may be applied as one note version, but
  they must not touch the deck timestamp. Advance a deck timestamp only for
  deck metadata edits, and store deletion tombstones with independent
  timestamps. Add a two-device regression test where a newer deck rename
  survives an older deck record carrying a newer note edit.

### 27. drift `insertOnConflictUpdate` targets only the primary key — upserts on a natural unique key fail
- **Symptom:** calling `into(table).insertOnConflictUpdate(companion)` to
  upsert on a unique non-PK column (e.g. an external natural key like
  `video_id`) throws `SqliteException: UNIQUE constraint failed` on the
  second insert. The generated SQL shows `ON CONFLICT("id") DO UPDATE` —
  the integer PK, not the unique column being upserted.
- **Root cause:** drift generates the conflict target from the table's
  primary key; there is no public API to name a different unique column
  as the conflict target. With an auto-increment integer PK and a
  separate unique natural key, the insert path always attempts a new row
  and collides with the unique constraint.
- **Fix:** select-then-write inside a `transaction()`, keyed on the
  natural key: select by the unique column; insert if absent, otherwise
  update by the integer PK. Keep integer auto-increment PKs (architecture
  rule) and let the repository impl map external string ids. Caught by a
  simple idempotency test (insert same natural key twice → one row,
  updated fields) — always write that test for any upsert method.

## Web

### 5. Web search inputs show two clear icons
- **Symptom:** a web `<input type="search">` with a custom clear button shows
  two X icons when text is entered — often one native blue icon and one custom
  icon.
- **Root cause:** WebKit/Blink renders its native
  `::-webkit-search-cancel-button` in addition to the app's own button.
- **Fix:** keep one accessible custom clear button and disable the native search
  decorations in global CSS:
  ```css
  input[type='search']::-webkit-search-cancel-button,
  input[type='search']::-webkit-search-decoration {
    -webkit-appearance: none;
    appearance: none;
  }
  ```

### 48. abcjs `getMidiFile` "encoded" returns an array for string input — never rely on href coercion
- **Symptom:** `anchor.setAttribute("href", ABCJS.synth.getMidiFile(abc, { midiOutputType: "encoded" }))` seems to work for a single tune (the download succeeds), but treating the result as a string fails (`midi.substring is not a function`), and anything that stringifies the result directly produces a broken comma-joined href as soon as the array has more than one element.
- **Root cause:** the string-input path of `getMidiFile` routes through abcjs's `renderEngine`, which returns an ARRAY of per-tune results (v6.1.9: one element — only the first tune is processed, see trap #49). The object-input path (`getMidiFile(tuneObject)`) returns a single string. Doc examples imply a plain string, and single-element arrays survive `setAttribute` only via accidental `Array.toString()` coercion — which is why sites built on this pattern appear to work.
- **Fix:** normalize the result before use: `var r = ABCJS.synth.getMidiFile(...); var uris = Array.isArray(r) ? r : [r];` then download each URI separately. Or pass a single parsed tune object (`renderAbc(...)[0]`, or `editor.tunes[i]`) which returns a string directly. Never rely on array-to-string coercion for hrefs. (Found while cloning notabc.app/abc-converter locally; verified against abcjs-basic v6.1.9 in headless Chromium.)

### 49. ABCJS.Editor and renderAbc with one output element process only the first tune of multi-tune ABC
- **Symptom:** pasting multiple tunes (multiple `X:` headers) into an abcjs-powered editor renders, plays and MIDI-exports only the FIRST tune — silently, no error or warning. `ABCJS.parseOnly` on the same string returns ALL tunes with correct titles, so the ABC looks valid and the parser looks broken-but-fine.
- **Root cause:** `renderAbc`'s contract is one output element → one tune processed; multi-tune rendering requires passing an ARRAY of output elements (one div per tune). `ABCJS.Editor` takes a single `canvas_id`, so it inherits the single-tune limit. The parser sees everything; the render/export path is single-tune. (notabc.app/abc-converter has exactly this behavior.)
- **Fix:** if multi-tune support is needed, don't use the single-canvas Editor — count tunes with `ABCJS.parseOnly(abc).length`, create one output div per tune, drive `ABCJS.renderAbc(arrayOfDivs, abc)` yourself on each change, and export MIDI per tune object. If single-tune is acceptable, document the first-tune-only limitation explicitly so users aren't silently losing tunes. (Found while cloning notabc.app locally; confirmed against the official docs at docs.abcjs.net and empirically in headless Chromium.)

### 50. ABCJS.Editor listens to keyup/change, not input — synthetic-event tests must dispatch keyup
- **Symptom:** a headless test sets `textarea.value` and dispatches `new Event('input')`, then sees NO re-render — score and warnings never update, making the live editor look completely broken even though it works fine for real users.
- **Root cause:** abcjs's EditArea binds `keyup` (plus `change`/`focus`), not `input`. Real typing fires keyup, so the app works for humans; only synthetic-event tests are affected. (Grep the bundle's `addEventListener("...")` calls to see which events a library actually listens to.)
- **Fix:** in synthetic tests, dispatch `new Event('keyup', { bubbles: true })` (or `change`) after setting the value, then wait a tick before asserting. When a library's live-update behavior seems dead in tests only, check its actual event bindings before suspecting your wiring. (Found while verifying a local abcjs editor clone in headless Chromium.)

### 51. abcjs docs URLs from training data are dead — docs moved to docs.abcjs.net, sources on Codeberg
- **Symptom:** following `abcjs.net/abcjs-api/*.html` links (common in older tutorials and in model memory) returns "Page not found"; the GitHub repo's `docs/*.md` files are stubs that just point to the new site.
- **Root cause:** the documentation moved to a VuePress site at `https://docs.abcjs.net`; the markdown sources live in a separate repo, `codeberg.org/abcjs/abcjs-docs` (raw files under `docs/...`), not in the GitHub repo.
- **Fix:** fetch current API contracts from `https://docs.abcjs.net` or raw markdown from `https://codeberg.org/abcjs/abcjs-docs/raw/branch/main/docs/<section>/<page>.md`, and verify behavior empirically against the actual bundle (headless Chromium works well for abcjs) rather than trusting remembered URLs or API shapes. (Found while researching abcjs v6.1.9's getMidiFile/renderAbc contracts.)

### 53. pedalboard `load_plugin` waits the full initialization_timeout — verify readiness with a probe render
- **Symptom:** `pedalboard.load_plugin(path, initialization_timeout=N)` takes exactly N seconds (60.2s for N=60, 120.1s for N=120, 10.1s for N=10) and then returns a plugin object anyway. Assuming "load took long = plugin is initializing" or "load returned = plugin is ready" both mislead.
- **Root cause:** some VST3s (Decent Sampler 1.48.0 on Linux observed) never complete the initialization handshake pedalboard waits for, so pedalboard waits out the entire timeout and then proceeds regardless. The returned plugin may or may not be ready.
- **Fix:** pass a small `initialization_timeout` (e.g. 10s) so a dead handshake doesn't stall the script, and verify actual readiness empirically: render a short probe (one note_on/note_off) and check the output is non-silent, retrying for a few seconds. (Found while hosting DecentSampler.vst3 headless on Arch Linux with pedalboard 0.9.26.)

### 54. Headless Decent Sampler preset loading needs `raw_state` surgery — `load_preset` only takes .vstpreset
- **Symptom:** `plugin.load_preset("library.dspreset")` fails with "Plugin failed to load data from preset file"; the plugin renders silence because no instrument is loaded. There is no documented API to load a `.dspreset` into a headless-hosted Decent Sampler.
- **Root cause:** `load_preset` accepts only VST3 `.vstpreset` files. Decent Sampler stores its preset as XML inside a JUCE `VC2!` blob (uint32 size + XML) nested in the VST3 state: outer `<VST3PluginState><IComponent>` holds a JUCE-base64 (custom alphabet, `size.data` format) of an inner `VC2!` blob containing the `<DecentSampler>` preset XML. The dspreset's `<groups>` (or full body) must be injected into that inner XML and re-packed; relative sample paths resolve against the root `_samplePath` attribute, which must be set to the library directory.
- **Fix:** use the reference implementation in UPLUSX/ai-bgm (`scripts/ds_state.py` + `ds_build.py`, MIT): read `plugin.raw_state` as the template, `build_full_state(template, dspreset_text, sample_dir, name)`, assign back to `plugin.raw_state`. Verify the inner XML then contains `<sample` and that a probe render is non-silent. (Found while loading a Steinway .dspreset into DecentSampler.vst3 via pedalboard on Linux; working render confirmed.)

### 55. Decent Sampler applies `raw_state` on a background thread — rendering too early returns silence
- **Symptom:** after setting `plugin.raw_state` to a valid preset state, the first render calls return all-zero audio; nothing indicates why.
- **Root cause:** Decent Sampler applies the new state asynchronously (background thread, ~0.2-0.7s, longer for big sample libraries) and re-serializes its state when done; a render that starts before application completes plays the old (empty) preset.
- **Fix:** after setting `raw_state`, poll `plugin.raw_state` until the re-serialized inner XML contains `<sample`, then probe-render (one note) in a retry loop until the output is non-silent before doing the real render. (Found while rendering headless Decent Sampler via pedalboard; matches the wait_for_state pattern in UPLUSX/ai-bgm.)

### 56. abcjs runs headless in Node — `parseOnly` + `getMidiFile(tuneObject)` needs no DOM
- **Symptom:** assuming abcjs (a browser-oriented library) cannot generate MIDI outside a browser, or that `getMidiFile` needs a DOM because its string path routes through `renderEngine`.
- **Root cause:** the object-input path of `ABCJS.synth.getMidiFile(tuneObject, { midiOutputType: "binary" })` goes straight to the MIDI generator with no DOM access. `ABCJS.parseOnly(abc)` parses without a DOM too. The string-input path also works in Node but returns an Array and processes only the first tune (see traps #48-49).
- **Fix:** in Node, do `ABCJS.parseOnly(abc).forEach(t => fs.writeFileSync(name, Buffer.from(ABCJS.synth.getMidiFile(t, { midiOutputType: "binary" }))))` — one valid `.mid` (starts with `MThd`) per tune, multi-tune included, verified with abcjs 6.7.3 on Node 26 and read back correctly with Python mido. (Found while building an ABC→MIDI→sampler pipeline.)

### 57. Packaging a Python CLI with an embedded JS engine and native audio libs into a PyInstaller onefile
- **Symptom:** (a) build fails with `Unable to find '<path>' when adding binary and data files` for `--add-data` relative paths; (b) the built binary dies with ImportError for modules imported inside function bodies or after `sys.path.insert` (e.g. pedalboard, sibling helper modules); (c) you cannot tell whether the binary secretly needs node/python on PATH.
- **Root cause:** (a) `--add-data`/`--paths` relative paths resolve against the spec file location (`--specpath`), not the cwd; (b) PyInstaller's static analysis misses function-body imports and post-`sys.path.insert` imports — they must be declared via `--hidden-import`/`--paths`; (c) native packages (pedalboard, quickjs) need `--collect-all` so their `.so` files and data get bundled; onefile apps extract to `sys._MEIPASS` at runtime, where shipped data files must be located explicitly.
- **Fix:** use absolute paths for `--add-data`, `--paths` and the script; pass `--paths <module dir>` plus `--hidden-import` for every sibling/dynamic module; `--collect-all` for native packages; locate shipped data via `sys._MEIPASS` when `sys.frozen`. Verify self-containment by running with `env -i HOME=$HOME PATH=/nonexistent ./dist/app ...` (bogus PATH = zero external executables reachable) and byte-compare its output against the dev script. Bonus: abcjs runs inside embedded QuickJS (`pip install quickjs`) with byte-identical MIDI output to Node, so the JS leg needs no Node runtime in the binary (extends trap #56). (Found while packaging abc2wav — ABC→Decent Sampler→WAV — into a 39 MB onefile on Arch Linux.)

### 52. Self-referential verification: round-trip checkers and stubs pass while the real target rejects the output
- **Symptom:** a converter plus its checker reports all-green (ABC→Strudel conversion: "lead 353 of 353 OK, inst 317 of 317 OK"), yet the generated code fails in the real target: `chord(...).anchor(...).voicing is not a function` against the real `@strudel/core`, and every chord symbol and sharp note name in the output was never actually parsed by a real implementation.
- **Root cause:** two circularity holes. (1) The checker compares the artifact against expectations produced by the SAME converter that generated it — it proves faithful encoding of the converter's *interpretation*, not that the interpretation matches the source. (2) The checker stubs load-bearing library functions (a fake `chord()` that accepted any method chain), so API drift and unsupported symbols are invisible. Green means "consistent with our own assumptions", not "correct".
- **Fix:** two independent verification legs. (a) Hand-check a side-by-side alignment report — every source bar next to its generated cell, plus chord maps and section weights — so human eyes verify the interpretation, not just the encoding; fix discrepancies at the source/converter, not by hand-editing generated files (regeneration overwrites them). (b) Exercise the REAL implementation for every load-bearing integration: install the package that actually provides the API (`.voicing()` is registered by `@strudel/tonal`, NOT `@strudel/core` — importing core alone reproduces the failure) and call it with the real inputs (here: all five chord symbols voiced correctly, `G6` and `Em7` included). (Found while converting an ABC tune to Strudel; the stub checker passed 670/670 notes while the real chord chain threw.)

### 60. Ladle + Tailwind v4 generates ZERO utility classes — silently (Vite root sits inside node_modules)
- **Symptom:** a Ladle (`@ladle/react`) + Tailwind v4 project builds and serves without any error, but every story renders completely unstyled. The served CSS contains only the Tailwind preflight and theme variables (~9 KB). `ladle build` also "succeeds" with the same empty CSS, so grepping the output for the `tailwindcss v4` banner comment falsely suggests styles are working.
- **Root cause:** Ladle points Vite's root at its own package directory (`node_modules/@ladle/react/lib/app`). Tailwind v4's automatic source detection scans from the Vite root and ignores `node_modules` — so it scans nothing and emits zero utilities, with no warning in dev or build.
- **Fix:** declare sources explicitly in the CSS entry (paths relative to the CSS file), then restart the dev server:
  ```css
  @import "tailwindcss";
  @source "../src";
  @source "../.ladle";
  ```
  Verify by grepping the SERVED css module (dev: `http://localhost:61000/@fs/<abs-path>/src/index.css`) or the build CSS for a real utility (`.bg-blue-600`), never for the banner comment. (Found while setting up a Ladle 5.1 + Tailwind 4.3 component mockup; the silent build pass cost a full "why is everything unstyled" debugging round.)

### 61. Ladle's `viteConfig` option must be a PATH string — an inline config object crashes the CLI
- **Symptom:** `ladle build` / `ladle serve` crash immediately with `TypeError [ERR_INVALID_ARG_TYPE]: The "paths[0]" argument must be of type string. Received an instance of Object`, thrown from Vite's `loadConfigFromFile` via `@ladle/react/lib/cli/get-user-vite-config.js`.
- **Root cause:** `.ladle/config.mjs`'s `viteConfig` value is passed straight to Vite's `loadConfigFromFile(configEnv, configFile)` as the config-file PATH. Passing an inline object (e.g. `{ plugins: [tailwindcss()] }`) makes `path.resolve` receive an object.
- **Fix:** put the Vite config in a real file (`vite.config.ts` holding the plugins) and point at it: `export default { viteConfig: "./vite.config.ts" }`. Ladle merges that file into its own config and dedupes the React plugin by name (`vite:react-babel`), so only add what Ladle doesn't already provide. (Found while wiring Tailwind into Ladle 5.1.1.)

### 62. Ladle v5 story files: `export const meta` becomes a broken story — meta is an assignment, not an export
- **Symptom:** adding `export const meta = { containerPadding: 0, containerWidth: "100%" }` to a `.stories.tsx` creates a new sidebar entry ("meta") that fails to render, and the padding/width keys have no effect.
- **Root cause:** Ladle treats EVERY named export of a story file as a story. Story metadata is attached differently: per-story via an assignment after the export (`MyStory.meta = { width: 500 }` — must be a serializable object expression, parsed from the AST) or file-wide via the default export (`export default { title, meta }`). In v5 the only meta key actually consumed is `width` (width addon, read in `lib/app/src/story.tsx`); `containerPadding`/`containerWidth` from older docs don't exist in the codebase.
- **Fix:** never export a `meta` const from a story file; use `Story.meta = { ... }` assignments or the default export, and grep the installed version's `lib/app/src/` for which meta keys are really read before relying on documented ones. (Found while trying to remove story container padding in Ladle 5.1.1.)

## Hot Reload (Flutter)

### 6. Hot reload delivers stale code, stale state, or nothing at all
- **Symptom:** (a) edits don't appear on device — remounting the screen
  still shows the old code; (b) seed / init-once data never changes no
  matter how many reloads; (c) a fix "doesn't work" and the layout looks
  half-old/half-new — because state from the *previous* code version
  survived the reload and is still driving the render; (d) a source-verified
  `ThemeData` edit still shows the old color/elevation after hot reload.
- **Root cause:** Hot reload re-renders mounted widgets with new code but
  does NOT re-run `initState` or module-level initialization (repository
  seed data, singletons) and deliberately PRESERVES widget state. Inherited
  theme/state can keep producing the old effective style. When the app was
  backgrounded during the edits, the reload may not be delivered at all
  until a full restart.
- **Fix:** after touching seed data or init-once logic, do a FULL restart
  (stop and `flutter run` again) — never trust hot reload for it. For a
  source-verified `ThemeData`/inherited-theme edit that still looks unchanged
  after `hot_reload()`, call `hot_restart()` (or fully restart) before
  changing the theme again. When debugging any other fix that "doesn't work",
  fully unmount/remount the widget (navigate away and back, or restart) to
  flush preserved state before concluding the new code is broken. Verify fixes
  on fresh state, not on a reload-surviving screen.

### 28. Hot reload fails with "Member not found" on a just-added member, though the source is valid
- **Symptom:** after adding a static const/method to a theme/tokens file
  and using it in a widget, hot reload (and even hot restart) fails with
  `Error: Member not found: 'newMember'` pointing at the *using* file,
  while `dart analyze` on the same files reports `No issues found`.
  Retrying the reload does not help.
- **Root cause:** the flutter tool's incremental frontend server missed
  one of several rapid successive file edits, so it recompiled the
  importing file against a stale cached kernel of the exporting file
  (which lacks the new member). The cached kernel survives reloads and
  restarts of the attached session.
- **Fix:** confirm the source is actually valid first with
  `dart analyze <files>` (fast, no flutter-tool lock). If it is clean,
  stop the session and start a fresh `flutter run` — a cold start
  compiles from current source and clears the stale kernel. Do not keep
  retrying hot reload, and do not "fix" the valid source.

## Device Automation

### 12. Marionette connect fails until the app initializes its binding
- **Symptom:** `connect` to a running debug app's VM service fails with
  `No isolate found with ext.flutter.marionette.getLogs extension` and says
  to make sure the app has `marionette_flutter` initialized.
- **Root cause:** a VM service alone is not enough — the app must install
  `MarionetteBinding` before `runApp`. Custom UI libraries also need their
  Marionette integration, or their controls will not appear in the tree.
- **Fix:** follow **Quick start — from zero to connected** in
  [device-automation.md](device-automation.md): install the binding and any
  custom-UI integration, fully restart `flutter run`, copy the new VM service
  URI, and connect with the connector's current `uri` argument. Use that
  guide's troubleshooting table for missing controls or screenshot failures.

### 23. Marionette native lane: "UiAutomation not connected" from a stale UIAutomator2 server
- **Symptom:** `native_connect` fails with `WebDriverException:
  java.lang.IllegalStateException: UiAutomation not connected … (error:
  session not created) [HTTP 500]`; retrying `native_connect` fails the same
  way. Often preceded by "The native session is gone (connection lost)".
- **Root cause:** a previous UIAutomator2 instrumentation process
  (`io.appium.uiautomator2.server`) is still alive on the device and holds
  the single UiAutomation connection, so no new session can be created.
  Typical after a dropped session or when the device locked mid-session. A
  locked/dreaming device can produce the same error on its own.
- **Fix:** wake and unlock the device first (`adb shell input keyevent
  KEYCODE_WAKEUP`), then `adb shell am force-stop io.appium.uiautomator2.server`
  (and `io.appium.uiautomator2.server.test`), then call `native_connect`
  again — it relaunches the server and the session is created.

## Flutter & UI

### 8. Column inside a bottom sheet overflows ("RenderFlex overflowed by N pixels on the bottom")
- **Symptom:** yellow-and-black stripes / a rendering-library exception
  pointing at a `Column` inside `showModalBottomSheet` content (e.g. a
  picker with many fixed-height rows). Content is cut off at the bottom.
- **Root cause:** without `isScrollControlled: true`, a modal bottom
  sheet caps its height at roughly half the screen. A
  `Column(mainAxisSize: MainAxisSize.min)` cannot shrink children that
  have intrinsic heights — when the rows plus header exceed the cap,
  the flex overflows. The same trap hits horizontal `Row`s of chips on
  narrow screens.
- **Fix:** wrap the scrollable part in
  `Flexible(child: SingleChildScrollView(child: Column(...)))` so it
  scrolls when space is tight, and pass `isScrollControlled: true` when
  the content is legitimately tall. For horizontal chip rows, wrap the
  `Row` in `SingleChildScrollView(scrollDirection: Axis.horizontal)`.

### 9. Multi-write operations without a transaction corrupt state on crash
- **Symptom:** a two-step write (e.g., update a row + append a history/log
  entry) runs as separate statements. If the process dies between them —
  crash, OS kill, battery death — the database is left inconsistent: the
  row is updated but the log entry is missing (or vice versa). No error
  is ever shown; the corruption surfaces only later (undo impossible,
  counts wrong, history gaps, negative counters on the next inverse
  operation).
- **Root cause:** each statement commits independently. SQLite guarantees
  atomicity only within an explicit transaction — "update A then insert
  B" without one is two separate commits.
- **Fix:** wrap every multi-write operation in a single transaction
  (`db.transaction(() async { ... })` in drift). Rule of thumb: if an
  operation's writes must succeed or fail together, they share one
  transaction. Second half of the same trap: if a log entry exists to
  make an operation reversible (undo), it must snapshot EVERY mutable
  field the operation touches — a missing snapshot field means undo
  restores a silently corrupted state (found when a revlog captured
  state/due/stability but not the learning `step`).

### 10. Streams/futures created inside `build()` reset builders to loading on every rebuild
- **Symptom:** skeleton loaders flash or reappear *after* content has
  already loaded; a list blanks out and pops back in while typing in a
  search field; a screen shows its loading spinner again for data that
  loaded moments ago. No error anywhere — it looks like the data source
  is slow or flaky.
- **Root cause:** the `Stream`/`Future` handed to `StreamBuilder` /
  `FutureBuilder` is created **inside `build()`** (e.g.
  `stream: repo.watchItems()`). Every rebuild calls the factory again,
  producing a NEW async object — the builder detects the changed
  instance, unsubscribes, and returns to its waiting state. Loading
  state is tied to object identity, not to whether data has ever
  arrived, so any rebuild (keystroke, theme change, parent setState)
  re-triggers the loading UI.
- **Fix:** create the stream/future ONCE and cache it in State — a
  `late final` field assigned in `initState` — and pass the cached
  instance to the builder. The loading UI then shows only until the
  FIRST emission and never resets on rebuilds. Second half of the same
  trap: for data that changes often (counts, stats, lists under active
  writes), prefer a reactive stream from the data layer (e.g. drift
  `select(...).watch()` or `customSelect(..., readsFrom: {...}).watch()`)
  over one-shot futures — it re-emits on every write, so views stay
  fresh without refetching and without ever flashing a skeleton again.

### 11. Flutter desktop apps stretch content full-width on large monitors
- **Symptom:** on a wide desktop window (1440p/4k), screens and dialogs
  span edge-to-edge — a home screen or a "new item" modal stretches
  across ~2500px, with form fields and buttons comically wide. Looks
  broken and unpolished; the same code looks fine on a phone.
- **Root cause:** Flutter layouts fill the constraints they're offered.
  `Scaffold.body` takes the full window width, and `showDialog`'s default
  `insetPadding` (40px horizontal) scales with the window — on a 2560px
  monitor the dialog is ~2480px wide, and a child with
  `crossAxisAlignment: stretch` fills every bit of it. Nothing caps
  content width, because mobile never needs a cap.
- **Fix:** cap content width centrally, ONCE — wrap the app's Navigator
  in `MaterialApp.builder` with `Center` + `ConstrainedBox(maxWidth:
  720)` so every screen inherits a centered column (narrow windows keep
  full width automatically), and cap dialogs narrower still
  (`ConstrainedBox(maxWidth: 480)`) inside ONE central adaptive-modal
  helper rather than per call site. Keep the width constants in the
  layout tokens file so they stay one-line tweaks.

### 14. Modal routes can strand desktop hotkeys outside their focus subtree
- **Symptom:** after an Add/Edit screen or dialog closes, the underlying
  screen is visible and clickable but every `CallbackShortcuts` hotkey is
  dead. `FocusManager.instance.primaryFocus` is the root scope or a
  `_ModalScopeState` route scope rather than a leaf inside the screen.
  The failure can be intermittent because it depends on async modal
  disposal and post-save reload timing.
- **Root cause:** key events walk from `primaryFocus` UP through its
  ancestors. When primary focus is the root or route scope ABOVE a
  `CallbackShortcuts`, the shortcuts below it never receive the event.
  `Focus(autofocus: true)` requests focus when the node is first attached;
  it does not guarantee focus after a modal route returns or an async
  rebuild. Checking only for the root scope is insufficient — a route
  `FocusScopeNode` also blocks descendant shortcuts.
- **Fix:** let the hotkey wrapper own a `FocusNode`. When its `ModalRoute`
  is current and that node's subtree does NOT have focus, schedule a
  post-frame restoration from `didChangeDependencies` and
  `didUpdateWidget`; recheck `mounted`, `route.isCurrent`, and
  `!focusNode.hasFocus` before `requestFocus()`. This repairs detached
  focus without stealing focus from buttons or text fields inside the
  screen. Reproduce with a controlled post-save reload: pop the modal,
  clear focus, complete the reload, then send the hotkey. Watch the test
  fail before the fix and pass afterward, and exercise the real device
  flow too.

### 19. Mic captures only constant broadband hiss — software unmuted, but no voice ever registers
- **Symptom:** voice typing / ASR always returns empty. A live level meter
  shows a flat ~−36 dB that barely reacts to loud sounds (a phone at full
  volume nearby, clapping). The laptop's hardware mic-mute key toggles
  between digital silence (−91 dB) and the hiss. `wpctl status` shows the
  source unmuted at 100%.
- **Root cause:** the mic element is not in the circuit, so the capture is
  the ADC preamp's self-noise at high gain — not room sound. Software
  config can be perfect while this happens: jack detection reports the
  internal mic present, capture gain maxed, source unmuted. Usual causes:
  the hardware mute switch engaged at a level software cannot override
  (WirePlumber mirrors the key into software mute; `wpctl set-mute 0`
  clears only the software flag and "opens" the path to self-noise, which
  is easily mistaken for a working mic), a BIOS/UEFI "integrated
  microphone" disable, or a dead capsule / broken internal wiring.
  Diagnostic signature: broadband hiss (energy spread across the spectrum,
  only a few dB down when high-passed) that never responds to acoustic
  events.
- **Fix:** diagnose, don't guess. (1) Live meter: `ffmpeg -f pulse -i
  default -ar 16000 -ac 1 -f f32le - | python3 <RMS bar script>`;
  (2) toggle the hardware mic key while watching — OFF must give digital
  silence; (3) check `amixer -c 0 scontents`: internal-mic jack present,
  boost maxed, Capture on; (4) make a loud sound directly at the laptop —
  a working mic at +60 dB gain must jump ≥20 dB. If it doesn't, stop
  debugging software: check the BIOS integrated-mic setting / physical
  privacy slider, then treat it as hardware failure. ASR and voice tools
  need zero changes for a USB or Bluetooth (HFP profile) mic — any
  PipeWire default source works.

### 20. Flutter 3.50 deprecates `package:flutter/material.dart` — Material moved to the first-party `material_ui` package
- **Symptom:** `flutter analyze` on a new app flags every
  `package:flutter/material.dart` import as `deprecated_member_use`
  ("Use package:material_ui/material_ui.dart instead … deprecated after
  v3.47.0-0.0.pre"), and `flutter create` templates now depend on
  `material_ui`. Code written from pre-3.50 knowledge produces a workspace
  full of deprecation infos.
- **Root cause:** Flutter split the Material library out of the framework
  into the first-party `material_ui` package. It is NOT a third-party UI
  kit — the "no pre-styled UI kits" rule targets third-party kits
  (GetWidget etc.) and must not be read as banning `material_ui`.
- **Fix:** import `package:material_ui/material_ui.dart` everywhere and
  keep `material_ui` in pubspec (flutter create adds it). Treat
  `flutter/material.dart` imports in older code/docs as legacy to migrate,
  and never "fix" the deprecation by removing `material_ui` from pubspec.
  API deltas found while porting an app (v2.30) — the APIs are NOT all
  unchanged: `ThemeData.dark()` and `copyWith` no longer accept
  `fontFamily` (set it on the main
  `ThemeData(brightness: …, fontFamily: …)` constructor); `Semantics` has
  no `switch:` param — use `toggled:` (what material_ui's own Switch
  uses); material_ui adds NEW widget names that clash with app widgets
  (its `SearchBar` vs an app search field) — prefix app widgets
  (`AppSearchBar`, `AppTextField`, `AppButton`, …).

### 21. Automated paste/keystroke tests type into the wrong window when focus is assumed
- **Symptom:** an inject test (wl-copy + wtype Ctrl+V, or any simulated
  keystrokes) lands text in the agent's own terminal or the user's focused
  window instead of the intended scratch window; the user has to clear the
  input line afterwards. Text is never executed, but it pollutes whatever
  had focus.
- **Root cause:** launching a window (`nohup … &`, `hyprctl dispatch exec`)
  does NOT guarantee it takes focus, and focus was never verified before
  sending keystrokes. On Wayland there is no "send keys to window X" —
  wtype and friends always target the *focused* window.
- **Fix:** before any inject/keystroke test, verify the target with the
  read-only `hyprctl activewindow` (class/title must match the scratch
  window). Better: verify paste *content* via `wl-paste` piped to a log
  instead of relying on window focus, and have a human focus a scratch
  field for the final end-to-end. Never send keystrokes on assumed focus.

### 22. Hyprland 0.57 `hyprctl dispatch exec` breaks on commands with spaces (Lua parsing)
- **Symptom:** `hyprctl dispatch exec "kitty --class foo cat"` fails with
  `error: 3 [string "return hl.dispatch(exec kitty --class scratch..."]:1:
  ')' expected near 'kitty'` — the command string is parsed as Lua.
- **Root cause:** Hyprland 0.57 moved hyprctl dispatch argument parsing to
  a Lua evaluator; multi-word exec arguments no longer survive the old
  shell-style quoting.
- **Fix:** don't fight it — launch apps directly (`nohup kitty --class foo
  cat &`) and use read-only hyprctl queries (`clients`, `activewindow`),
  which work fine; pipe test inputs/outputs through files for logging. If
  dispatch is unavoidable, check the 0.57 release notes for the new
  quoting syntax.

### 24. CSS gradient angle ported as corner alignments renders wrong on non-square boxes
- **Symptom:** a mockup `linear-gradient(165deg, …)` sheen ported to Flutter
  as `begin: Alignment.topLeft, end: Alignment.bottomRight` looks visibly
  different on a wide card — the mockup sheen is near-vertical, the Flutter
  one sweeps mostly horizontally.
- **Root cause:** CSS gradient angles are absolute (the gradient-line
  direction is fixed in pixels regardless of box shape); Flutter
  Alignment-based gradients are aspect-dependent — corner-to-corner
  direction changes with the box's width:height ratio. Corner alignments
  only reproduce CSS angles on square boxes at 45° multiples.
- **Fix:** derive begin/end from the angle. For CSS angle A the unit
  direction is `d = (sin A, −cos A)` in (x-right, y-down) coordinates; use
  `begin: Alignment(−d.x, −d.y)`, `end: Alignment(d.x, d.y)`. Sanity checks:
  A=180° → topCenter→bottomCenter, A=90° → centerLeft→centerRight.
  Example 165°: `begin: Alignment(-0.259, -0.966)`,
  `end: Alignment(0.259, 0.966)`. Residual aspect skew remains on very
  non-square boxes — verify visually against the mockup screenshot.

### 25. Mockup→Flutter token port drifts silently from the source tokens file
- **Symptom:** the generated app diverges from the approved mockup in
  ways nobody noticed: a divider token ported 8× brighter (white40 vs the
  token's rgb(255 255 255 / 0.05)), a pill missing its uppercase/tracking
  styling, kind-chip icons swapped vs the mockup component.
- **Root cause:** porting happens widget-by-widget with no final diff of
  every token value against the source tokens file. Some divergences are
  deliberate accessibility brightenings (e.g. muted #949494 instead of the
  token's #8a8a8a, which fails WCAG AA 4.5:1 on panel surfaces and is
  pinned by a contrast test) and others are plain bugs — indistinguishable
  without checking each one.
- **Fix:** after any mockup→Flutter port (or design change), diff every
  token — colors, gradients, radii, type scale, spacings, icon choices —
  against the source tokens file and the mockup screenshots. Record each
  DELIBERATE deviation with its WCAG reason and a pinning test in the
  project docs, so future audits don't "fix" it back; fix everything else
  to the token value.

### 29. Browser automation against a Flutter web build sees a blank page, dead clicks, or unreachable text fields
- **Symptom:** agent-browser (or any CDP driver) snapshots a Flutter web
  build as nearly empty (only an "Enable accessibility" button); after
  enabling, ref-based clicks intermittently do nothing or hit the wrong
  element, and typing never reaches text fields.
- **Root cause:** Flutter web renders to canvas and builds its DOM
  semantics tree only after the injected `flt-semantics-placeholder` is
  activated. Once enabled, the a11y tree accumulates STALE nodes across
  re-renders (duplicate textboxes/buttons at old positions), so ref-based
  clicks can land on detached nodes. Text input goes through a hidden
  `input.flt-text-editing` DOM host, not the semantics node.
- **Fix:** activate the placeholder once (JS `.click()` on
  `flt-semantics-placeholder`) to enable the tree. After any re-render,
  prefer coordinate clicks (`mouse move` + `down`/`up`) over ref clicks.
  For text entry, set `input.flt-text-editing`.value and dispatch a
  bubbling `input` event (or click the field first so Flutter focuses its
  host input). Verify state via snapshot immediately before each
  screenshot; never trust full-page captures.

### 30. Widget tests: enterText-then-tap in one frame taps the stale render; pending timers fail teardown
- **Symptom:** `tester.enterText(field, …)` immediately followed by
  `tester.tap(button)` does nothing (the button acts disabled); tests that
  trigger toasts or copy-feedback fail at teardown with
  "A Timer is still pending".
- **Root cause:** `enterText` fires `onChanged` → `setState`, but no frame
  is pumped before the tap, so the hit test runs against the PRE-setState
  render (button still disabled). Toast/copy timers (e.g. 1800ms
  auto-dismiss) outlive the test body, and flutter_test fails any test
  with a timer pending at teardown.
- **Fix:** `pumpAndSettle()` (or `pump()`) between `enterText` and `tap`.
  After actions that start timers, `await tester.pump(Duration(milliseconds: 2000))`
  to flush them before the test ends.

### 33. flutter_rust_bridge codegen/runtime version mismatch crashes the app at startup
- **Symptom:** the app crashes immediately at startup with
  `Bad state: <package>'s codegen version (X) should be the same as runtime
  version (Y)` — e.g. metadata_god codegen 2.11.1 vs runtime 2.13.0.
  `flutter pub get` resolved a NEWER flutter_rust_bridge than the package
  was generated with.
- **Root cause:** the package's pubspec declares the runtime dependency with
  a caret range (`^2.11.1`) while its generated code is pinned to exactly
  2.11.1; pub picks the newest matching version and the bridge refuses
  mismatched codegen/runtime at initialize.
- **Fix:** pin the runtime to the codegen version in the APP's pubspec:
  `dependency_overrides: flutter_rust_bridge: 2.11.1` (the codegen version
  is in the error message or the package's generated files). Re-run
  `flutter pub get` and verify the app starts. (Found with metadata_god
  1.1.0.)

### 34. Riverpod: reading `state` inside `Notifier.build()` throws "uninitialized provider"
- **Symptom:** `Bad state: Tried to read the state of an uninitialized
  provider` when a notifier first builds — looks like a circular
  dependency but isn't. Widget tests using fake notifiers that override
  `build()` never catch it.
- **Root cause:** the notifier's state does not exist until `build()`
  returns, so reading `state` inside `build()` is always invalid, not just
  in circular cases.
- **Fix:** never read `state` in `build()` — use a static const default
  (e.g. `PlaybackState.initialVolume`) or a constructor parameter instead.
  Verify via the run gate (real app launch), not only widget tests with
  fakes.

### 35. Flutter Linux app SIGSEGVs when a native library throws — Flutter's bundled unwinder wins symbol interposition
- **Symptom:** the release app segfaults (exit -11) during playback or
  interaction. The coredump backtrace shows the crash INSIDE a foreign
  library (e.g. libluajit) with `_Unwind_RaiseException` from
  `libflutter_linux_gtk.so` in the stack, and a benign-looking native
  error (e.g. mpv `lavf: Failed to create file cache`) immediately
  precedes the crash. Minimal repro: a program calling `lua_pcall` on
  erroring Lua code survives normally but SIGSEGVs with
  `LD_PRELOAD=.../libflutter_linux_gtk.so`, and survives again when
  `libgcc_s.so.1` is preloaded FIRST.
- **Root cause:** Flutter ≤3.51 statically bundles an incomplete libgcc
  unwinder into libflutter_linux_gtk.so and EXPORTS
  `_Unwind_RaiseException`. Because libflutter appears early in the
  executable's DT_NEEDED, its unwinder wins symbol interposition
  process-wide; when a foreign library (e.g. libmpv's embedded LuaJIT via
  media_kit) throws an exception that must unwind through its own frames,
  Flutter's unwinder crashes inside it. Upstream fix landed in Flutter
  3.52 (flutter/flutter#196402).
- **Fix:** link the system libgcc_s FIRST in `linux/runner/CMakeLists.txt`,
  before the flutter link:
  `target_link_libraries(${BINARY_NAME} PRIVATE "-Wl,--no-as-needed" gcc_s)`.
  Verify: `readelf -d bundle/<app> | grep NEEDED` lists `libgcc_s.so.1`
  BEFORE `libflutter_linux_gtk.so`. Diagnose with `coredumpctl info <pid>`
  + gdb (debuginfod) backtrace, and confirm the mechanism with an
  LD_PRELOAD minimal repro before engineering the fix. Alternative:
  upgrade to Flutter ≥3.52. (Found with media_kit/just_audio_media_kit on
  Flutter 3.50.3 — the native error that triggered the Lua throw was
  benign; the unwinder was the killer.)

### 36. material_ui does not export `ImageFilter` — unprefixed `dart:ui` import collides with material_ui types
- **Symptom:** in a material_ui app, `BackdropFilter(filter: ImageFilter.blur(...))` fails to analyze — `ImageFilter` is undefined. The obvious fix, `import 'dart:ui';`, then produces a wall of ambiguous-export errors (`TextStyle`, `Size`, `Offset`, `Radius`, ... are exported by both dart:ui and material_ui).
- **Root cause:** material_ui re-exports `package:flutter/widgets.dart` plus its own reimplementation of the material library, but NOT all of `dart:ui` — `ImageFilter` (and friends like `Gradient` transforms) stay behind. dart:ui itself defines `TextStyle`/`Size`/`Offset` etc., which collide with material_ui's own versions when imported unprefixed.
- **Fix:** import prefixed — `import 'dart:ui' as ui;` — and write `ui.ImageFilter.blur(sigmaX: 4, sigmaY: 4)`. The prefix sidesteps every ambiguity. (Found porting a mockup dialog backdrop blur to Flutter 3.50.3 + material_ui; FLUTTER_GUIDE-style mapping docs should note it.)

### 37. mDNS self-filtering by source address silently breaks same-machine discovery
- **Symptom:** two instances of an mDNS-discoverable app on the SAME machine never see each other (device list stays empty), while discovery between two different machines works. Streams fire but always emit empty lists. Unit tests pass — they cannot do multicast.
- **Root cause:** the receive handler drops datagrams whose source address belongs to the local machine ("ignore our own traffic"). But multicast loopback and same-machine peers share the machine's address, so the filter discards 100% of same-machine traffic. Self-identification must use the service instance name (from the SRV/TXT records), not the packet's source IP.
- **Fix:** never pre-filter received datagrams by source address. Apply all records to the device table and exclude self at snapshot time by instance name. Verify with a live two-instance probe (two DiscoveryServices in one process, or two app instances) — the only way to catch this class of bug. (Found in the Thunder project's two-instance smoke test.)

### 38. mDNS A records advertising every interface address (docker bridges) make peers dial unreachable IPs
- **Symptom:** discovery works but the discovered device's address is a 172.x docker-bridge IP (or another virtual interface) instead of the LAN address; transfers to real peers fail to connect. On a machine with docker installed, the virtual address often wins because the receiver keeps the last A record per host.
- **Root cause:** the advertiser builds A records from `NetworkInterface.list()` output unfiltered — loopback, docker0/br-*, veth, tunnels all included. Receivers typically store one address per hostname (last write wins), so a virtual address can replace the LAN one.
- **Fix:** advertise only LAN-reachable addresses: exclude loopback and well-known virtual interface names (lo, docker*, br-*, virbr*, veth*, cni*, flannel*, cali*, tun*, tap*, tailscale*, zt*), with a fallback to non-loopback addresses if everything looked virtual. Keep joining the multicast group on ALL interfaces (receiving is fine everywhere); filter only what you ADVERTISE. (Found in the Thunder project: probe discovered peers at 172.18.0.1 instead of 192.168.0.142.)

### 46. Hardcoded chart-axis `reservedSize` leaves dead space — measure the widest label instead
- **Symptom:** a chart reserves a fixed left-title width (e.g. fl_chart `reservedSize: 56`); with short labels ('6', '0%') the plot is pushed right, leaving a visible empty strip inside the card — worst on narrow windows, where the strip eats a large fraction of the width. With long labels or large text scales the same fixed size clips the labels instead.
- **Root cause:** the reserved size was guessed once for a "typical" label instead of being derived from the labels actually rendered; axis title space adapts to neither content nor `MediaQuery.textScalerOf`.
- **Fix:** measure the widest label the axis can render (usually the max value, e.g. '100' or '100%') with `TextPainter` using the same text style as the titles and `textScaler: MediaQuery.textScalerOf(context)`, then set `reservedSize` to `painter.width + title space + small buffer`. (Found in the Recall project's analytics charts; verified with before/after screenshots.)

### 47. Cards in a `Wrap` keep natural heights — one wrapping caption leaves ragged row bottoms
- **Symptom:** a responsive grid of summary cards built with `Wrap` + fixed-width `SizedBox` children looks misaligned: when one card's caption wraps to two lines (narrow widths, large text scales), that card grows taller and the row's bottom edges no longer line up.
- **Root cause:** `Wrap` (like an unstretched `Row`) gives every child its natural height and top-aligns the run; nothing equalizes heights across a row.
- **Fix:** chunk the children into rows of N yourself, then per row use `IntrinsicHeight` + `Row(crossAxisAlignment: CrossAxisAlignment.stretch)` + `Expanded` children so all cards in the row share the tallest height. Verify with a widget test asserting equal `bottom` rects at a width/text-scale where a caption actually wraps. (Found in the Recall project's analytics summary grid.)

### 58. Hard offset shadows on `Ink` decorations are clipped to the Material's bounds, and show through translucent fills
- **Symptom:** a neo-brutalist hard shadow (`BoxShadow` with `blurRadius: 0`, solid color, non-zero `offset`) misbehaves in two ways depending on the fill: with a TRANSLUCENT fill it renders as a solid slab covering the ENTIRE card (text becomes unreadable, e.g. white on white), with only a dark strip along the top/left edges exactly the offset width; with an OPAQUE fill the shadow disappears entirely.
- **Root cause:** two separate mechanisms. (1) A translucent fill composites over whatever is behind it — a shadow painted in the same decoration (or on any layer between the fill and the page background) sits directly behind the fill and shows through everywhere the shadow rect covers. (2) Ink features — including `Ink` decorations and their shadows — are CLIPPED to the `Material`'s bounds: `_RenderInkFeatures.paint` does `canvas.clipRect(Offset.zero & size)` before painting each feature (verified in the Flutter SDK, material.dart). So a shadow on an `Ink` decoration can never paint its offset L outside the card: with an opaque fill the in-bounds part is covered by the fill and the out-of-bounds L is clipped, leaving nothing visible.
- **Fix:** paint the shadow on a plain `Container`/`DecoratedBox` OUTSIDE the `Material`, sized to the card, with the fill painted on top of it (e.g. outer `Container(decoration: BoxDecoration(boxShadow: [...]))` → `Material` → `Ink(decoration: flat fill)`). Plain Container decorations are not clipped, and an opaque fill covers the shadow except the offset L. Keep the fill opaque (a translucent fill lets the in-bounds shadow show through), and reserve margin ≥ the shadow offset on the shadowed sides. Verify with an on-device/emulator SCREENSHOT — widget tests assert widget structure, not compositing or clipping, so they pass while the card renders as a slab or loses its shadow. (Found in the Alarmed hero card across three iterations: translucent gradient + in-Ink shadow = white slab; opaque flat fill + in-Ink shadow = shadow silently gone; fixed by moving the shadow to the outer Container, verified on-device each time.)

## Parsers & Pipelines

### 39. Greedy (deterministic) generation reproduces failures identically — patch saved intermediates instead of re-running
- **Symptom:** a generation pipeline finishes decoding but a downstream deterministic stage (export, validation, notation) fails on malformed generated data. Re-running the whole job "to see if it passes this time" reproduces the byte-identical failure, hours later.
- **Root cause:** greedy/argmax decoding has no sampling noise — same input, same weights, same output, every run. Re-running only helps when the failure source is stochastic (sampling temperature, nondeterministic kernels, race conditions).
- **Fix:** check the decode strategy BEFORE re-running anything expensive. If deterministic, recover from the saved intermediates (events/tokens/logs the pipeline wrote): patch the minimal malformed records — with human approval when the data carries judgment (musical, legal, medical) — then re-run ONLY the deterministic export stage against the patched intermediates. Back up the originals first and record the patch next to the output. (Found in a music-transcription pipeline whose ABC export hard-failed on a duplicated beat-grid label; recovery was a one-row relabel plus re-export from the saved events file, no re-decode.)

### 40. Identifiers emitted from external data can be invalid in the target language — sanitize at emission
- **Symptom:** generated code fails to parse with a syntax error pointing at a declaration name that looks fine in the source data, e.g. `const pre-chorus1 = [` (invalid JS: hyphen reads as minus).
- **Root cause:** names derived from external markers (section headers, comments, file names, user labels) are emitted raw into identifiers. Hyphens, spaces, and leading digits are legal in the data but illegal in the target language's identifiers.
- **Fix:** sanitize at the single emission point: strip everything outside `[A-Za-z0-9_]`, prefix `_` when the result starts with a digit, fall back to a default name when empty — and key any numbering/counters by the SANITIZED name so two raw names that sanitize identically still get distinct declarations. Verify with the target's parser/linter and a regression diff over previously generated outputs. (Found when a `% pre-chorus` section marker reached a generated JS const name.)

### 41. Parser guards that exclude valid inputs silently fall back to a default — cross-check against an independent renderer
- **Symptom:** output is uniformly wrong by a small constant offset — every sharped note one semitone low, every date one day off — while most values verify fine and the parser reports no error.
- **Root cause:** a conservative input guard actually excludes a whole valid class (here: minor keys whose tonic carries an accidental — `D#m`, `F#m`, `Ebm` — excluded by a `key[-2] not in 'b#'` check), and the fallback path silently returns a default (no key signature) instead of failing loudly.
- **Fix:** make unparseable input a loud error, never a silent default; test the parser across the full valid input class (here: every standard key signature, major and minor, natural and accidental tonics); and cross-check parser output against an INDEPENDENT renderer of the same source — a uniform-offset diff pattern is the tell. (Found when a `K:D#m` song verified 37/514 notes with every mismatch exactly −1 semitone; the independent renderer, abc2midi, had the key right all along.)

### 42. Yellow double underlines under Text — missing Material ancestor inherits MaterialApp's fallback style
- **Symptom:** some Text widgets render with a yellow DOUBLE underline (and possibly wrong font family / weight), while identical Text elsewhere in the app looks correct. Classic case: text inside a custom dialog/showDialog content built from plain Containers, while Scaffold-wrapped screens look fine. Easy to misdiagnose as a screenshot-tool artifact or a theme bug — verify with a raw compositor capture (grim), not a screenshot tool.
- **Root cause:** `MaterialApp` passes `_errorTextStyle` (src/app.dart: `decoration: TextDecoration.underline`, `decorationColor: Color(0xFFFFFF00)`, `decorationStyle: TextDecorationStyle.double`, `fontFamily: 'monospace'`, `fontWeight: w900`) as the ROOT `DefaultTextStyle` — a deliberate "you forgot a Material" signal. `Material` widgets replace it with the themed style (`AnimatedDefaultTextStyle(theme.textTheme.bodyMedium)`), and `Scaffold` wraps its body in `Material`, so screen text is safe. But `TextStyle` inheritance is per-field: an explicit `TextStyle(fontSize: 18, color: ...)` overrides size/color yet still INHERITS `decoration`, `decorationColor`, `fontFamily` and `fontWeight` from the fallback — so the text looks almost right (correct size/color) except for the yellow double underline, wrong font and wrong weight.
- **Fix:** wrap the offending subtree in `Material(type: MaterialType.transparency)` — it supplies the themed DefaultTextStyle without painting a background, so custom Container decorations are untouched. Audit other overlay surfaces too: SnackBar wraps itself in Material (safe), Tooltip sets its own DefaultTextStyle (safe), but any custom showDialog/showModalBottomSheet content built from plain Containers needs the wrapper. (Found in the Thunder project's receive dialog; confirmed by zooming a raw grim capture — the double-line style is the fingerprint.)

## Python & ML Environments

### 43. CPU Torch with CUDA Torchvision fails with a misleading circular import
- **Symptom:** importing a package that depends on Torchvision fails with `AttributeError: partially initialized module 'torchvision' has no attribute 'extension' (most likely due to a circular import)`, even though there is no circular import in the project. Torch reports a `+cpu` build while Torchvision was installed separately from the default package index.
- **Root cause:** the default Linux Torchvision wheel can be linked against CUDA and Torch libraries that are absent from a CPU-only Torch installation. The extension fails during initialization, and the resulting partial module surfaces as a misleading circular-import error. `ldd` on `torchvision/_C.so` shows missing `libtorch_*`, `libc10*` or CUDA libraries.
- **Fix:** install matching Torch, Torchvision and Torchaudio versions from the SAME compute index. For CPU only, use `--index-url https://download.pytorch.org/whl/cpu` and reinstall the mismatched package, for example `uv pip install --python .venv/bin/python --index-url https://download.pytorch.org/whl/cpu --reinstall-package torchvision torchvision==0.21.0` for Torch 2.6. Verify both version strings and import the actual dependent framework; a successful package installation alone is not a runtime check.

### 44. Latest PyArrow can require a newer NumPy than the pinned ML stack
- **Symptom:** after an otherwise successful dependency installation, `import datasets` fails with `ImportError: pyarrow requires NumPy 2.0 or newer, found 1.26.4`. The resolver installed the newest PyArrow alongside an explicitly pinned older NumPy without catching the binary runtime requirement.
- **Root cause:** package metadata and resolver constraints do not fully describe every native runtime compatibility requirement. New native packages may drop support for older NumPy versions while older ML stacks still pin NumPy 1.x.
- **Fix:** choose ONE compatible numerical stack deliberately. Either upgrade NumPy and verify every dependent package, or pin contemporary transitive versions—for example `pyarrow==19.0.1 numpy==1.26.4` for an older Torch 2.6 stack. Then run import smoke tests for the real entry points (`datasets`, `lightning`, the audio libraries and the model code), not merely `pip check`.

### 45. Latest einops can break older Torch when packaging is missing
- **Symptom:** a model fails inside `einops._torch_specific` with `ModuleNotFoundError: No module named 'packaging'`, sometimes followed by a fallback error for `pkg_resources`. The traceback points into a Torch version comparison rather than the model's own code.
- **Root cause:** newer einops releases compare `torch.__version__` with strings such as `"2.8"`. Torch's lazy `TorchVersion` comparison imports `packaging.version`; minimal or manually assembled ML environments may not include `packaging`, and the fallback `pkg_resources` path may also be absent.
- **Fix:** install `packaging` (plus `setuptools` when the older stack needs `pkg_resources`), or pin an einops version contemporary with the rest of the environment. Then execute the real operation—for example a small `einops.rearrange` on a Torch tensor and the model's entry point—rather than treating a successful package import as proof.

---

*Add new traps here the moment they're fixed — symptom, root cause, fix.
A trap documented is a trap never paid for twice.*
