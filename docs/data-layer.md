# Data Layer — Frontend/Backend Decoupling

Companion to `AGENTS.md` Section 5. The goal: build the entire app against
local storage now, and swap in a different backend (REST API, cloud DB,
or anything else) later by changing **one wiring file** — zero screen changes.

For the full architecture (domain models, AppState, Riverpod wiring), see
[`app-architecture.md](app-architecture.md). This doc focuses on the
repository contract and decoupling rules.

---

## Contents

- [1. Architecture](#1-architecture)
- [2. Repository interface rules](#2-repository-interface-rules)
- [3. State layout](#3-state-layout)
  - [With Riverpod (the pattern):](#with-riverpod-the-pattern)
- [4. Swapping in a real backend](#4-swapping-in-a-real-backend)
- [5. Seed / demo data](#5-seed--demo-data)

## 1. Architecture

```
Screens ──▶ AppState ──▶ Repository interface ──▶ Repository impl ──▶ Engine/DB
              │              (domain types)         (maps types)
              │              app/lib/data/           app/lib/data/
              ▼
         app/lib/state/
```

- **Screens** call `AppState` methods only (via `appStateProvider`).
  They never import a repository or any storage/network implementation.
- **AppState** (`app/lib/state/app_state.dart`) is a thin passthrough.
  It holds a `RecallRepository` ref and exposes methods. Single contact
  point for the UI layer.
- **Repository interface** (`app/lib/data/<name>_repository.dart`) defines
  the contract using **domain types only**. Zero engine imports.
- **Repository impl** (same file) maps engine/storage types ↔ domain types.
  One of only 2 files that imports the engine.
- **Swap point** is `app/lib/db_provider.dart` — construct a different
  impl, override the provider, done.

## 2. Repository interface rules

- All methods are **async** (`Future<T>` or `Stream<T>`) and return domain
  entities — even the local implementation. UI code already `await`s
  everything, so a real backend drops in without changing call sites.
- **Reactive queries return `Stream<T>`** (`watchDecks()`,
  `watchNotesForDeck()`) when data can change without user action.
  One-shot queries return `Future<T>` (`listDecks()`, `getDeck()`).
  Single-user CRUD may use Future-only + re-fetch after mutations —
  document the choice in the project AGENTS.md.
- Method shapes mirror real DB calls (`list`, `getById`, `create`, `update`,
  `delete`, plus domain-specific queries) — not UI-shaped helpers.
- **Create methods return the created id** (`Future<int>`) so callers can
  use it immediately (e.g. auto-selecting a just-created record).
- **Domain types are storage-agnostic.** Backend-owned fields (`id`,
  counters, status, timestamps) are assigned by the backend/implementation,
  never by the UI.
- Errors are thrown by implementations; `AppState` or the UI surfaces them
  consistently (one error-handling path, not per-screen try/catch sprawl).
- **Raw SQL must use generated storage names, not Dart identifiers.** Drift's
  default table and column names are snake_case (for example, a Dart
  `appSettings` table may be `app_settings` in SQLite). Inspect
  `database.g.dart`, `sqlite_master`, or `pragma_table_info(...)` before
  writing `customStatement` SQL, and exercise every custom migration statement
  with a test that starts at the previous schema version. Prefer drift's
  query builder/companions when they express the operation (trap #13).
- **Drift `clientDefault` does not apply to raw SQL.** Supply required values
  explicitly in raw inserts, and construct client-default generators inside
  the closure so the generated Drift library can resolve them. Never hand-edit
  generated database files (traps #16–17).
- **SQLite cannot `ADD COLUMN` a non-null unique value.** Rebuild the table
  with `migrator.alterTable(TableMigration(...))`, backfill distinct values,
  and test the upgrade from the previous schema version (trap #18).

## 3. State layout

```
app/lib/state/app_state.dart    # Thin passthrough — screens depend on this
app/lib/providers.dart          # Riverpod: recallRepositoryProvider + appStateProvider
app/lib/db_provider.dart        # Swap point: constructs impl, overrides provider
```

- `AppState` is a **plain class** (no `ChangeNotifier`, no `extends`).
  All reactivity comes from repository streams, not from mutable state.
- The root widget (`db_provider.dart buildApp()`) constructs the repository
  and overrides `recallRepositoryProvider` in `ProviderScope`.
- Screens use `ref.watch(appStateProvider)` to get the `AppState` instance,
  then `StreamBuilder` for reactive data or `await` for one-shot calls.

### With Riverpod (the pattern):
```dart
// providers.dart
final recallRepositoryProvider = Provider<RecallRepository>((ref) {
  throw UnimplementedError('Overridden in db_provider.dart');
});

final appStateProvider = Provider<AppState>((ref) {
  return AppState(ref.watch(recallRepositoryProvider));
});

// db_provider.dart — the swap point
Widget buildApp({required Widget home}) {
  final db = AppDatabase(_openConnection());
  final repo = DriftRecallRepository(db, FsrsService(db));
  return ProviderScope(
    overrides: [recallRepositoryProvider.overrideWithValue(repo)],
    child: home,
  );
}

// screen
final appState = ref.watch(appStateProvider);
StreamBuilder<List<DeckInfo>>(
  stream: appState.watchDecks(),
  builder: (context, snapshot) { /* … */ },
)
```

## 4. Swapping in a real backend

1. Write a new `RestRecallRepository implements RecallRepository` in
   `app/lib/data/` (or a new file).
2. Edit `app/lib/db_provider.dart` — change the construction line:
   ```dart
   // Before:
   final repo = DriftRecallRepository(db, fsrs);
   // After:
   final repo = RestRecallRepository(apiClient);
   ```
3. Run the verification gates — no screen, domain, state, or provider
   changes should be needed. If any are, the interface leaked
   implementation detail; fix the interface, not the screens.

## 5. Seed / demo data

- Seed data lives **apart** from the repository implementation
  (`app/lib/data/seed_data.dart`), so it can become a migration/seed
  script when a real backend arrives.
- Seeding happens in `db_provider.dart` after constructing the repository
  (`_seedIfEmpty(repo)`), not inside the repository itself.
- Never scatter mock records inside screens or components.
