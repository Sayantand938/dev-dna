# App Architecture — Domain-Driven Repository Pattern

> **This is the DEFAULT architecture for all new Flutter apps.**
> Companion to `AGENTS.md` Section 5. Supersedes the Optika-style
> engine-facade pattern (v2.1 and earlier).

---

## Contents

- [1. Core Principle](#1-core-principle)
- [2. Directory Structure](#2-directory-structure)
- [3. Layer Responsibilities](#3-layer-responsibilities)
- [4. Data Flow](#4-data-flow)
- [5. Domain Models Pattern](#5-domain-models-pattern)
- [6. Repository Pattern](#6-repository-pattern)
  - [Interface (domain types only)](#interface-domain-types-only)
  - [Implementation (maps engine ↔ domain)](#implementation-maps-engine--domain)
- [7. AppState Pattern](#7-appstate-pattern)
- [8. Riverpod Wiring](#8-riverpod-wiring)
- [9. UI Pattern](#9-ui-pattern)
- [10. Engine Package Pattern](#10-engine-package-pattern)
- [11. Hard Rules](#11-hard-rules)
- [12. Scaffolding a New Project](#12-scaffolding-a-new-project)
- [13. When to Use This vs. Simpler Patterns](#13-when-to-use-this-vs-simpler-patterns)

## 1. Core Principle

**Domain models live in the app, not the engine. The repository interface
is defined in the app against domain types. The engine is a pure Dart
package providing storage + algorithms — it never defines the app's
domain vocabulary.**

```
┌─────────────────────────────────────────────────────┐
│  app/          Flutter app                          │
│  ├── domain/   Pure Dart domain models              │
│  ├── data/     Repository interface + impl          │
│  ├── state/    AppState (thin passthrough)          │
│  ├── providers.dart  Riverpod wiring                │
│  ├── db_provider.dart  ← SWAP POINT (only 2 files   │
│  ├── screens/  UI widgets (ConsumerWidget)    import │
│  └── widgets/  Reusable UI components         engine)│
│  ───────────────────────────────────────────────────│
│  engine/       Pure Dart — storage + algorithms     │
│                ZERO Flutter imports, ZERO domain    │
│                knowledge. AppDatabase + FsrsService.│
└─────────────────────────────────────────────────────┘
         app depends on engine via: path: ../engine
```

**Key insight:** The engine is a *toolbox* (drift tables, FSRS scheduler),
not a *domain model*. The app owns its domain vocabulary (`DeckInfo`,
`NoteContent`, `CardInfo`). The engine provides raw storage rows
(`Deck`, `Note`, `Card`) and the repository impl maps between them.

## 2. Directory Structure

```
my_app/
├── AGENTS.md                    # Project-specific rules, points to dev-dna
├── engine/                      # Pure Dart package — storage + algorithms
│   ├── pubspec.yaml             # name: myapp_engine, NO flutter deps
│   ├── lib/
│   │   ├── engine.dart          # Barrel — 3-5 exports only
│   │   └── src/
│   │       ├── db/
│   │       │   ├── tables.dart       # Drift table definitions
│   │       │   ├── database.dart     # AppDatabase (CRUD + queries)
│   │       │   └── database.g.dart   # Generated
│   │       └── <algorithm>/          # e.g. fsrs/fsrs_service.dart
│   └── test/                     # dart test — runs without Flutter
│
└── app/                         # Flutter app
    ├── pubspec.yaml             # depends on engine via path: ../engine
    ├── lib/
    │   ├── main.dart            # Entry point → buildApp()
    │   ├── db_provider.dart     # ← SWAP POINT: wires engine → repo → ProviderScope
    │   ├── providers.dart       # Riverpod provider definitions
    │   ├── domain/
    │   │   └── models.dart      # Pure Dart domain types (DeckInfo, NoteContent…)
    │   ├── data/
    │   │   ├── recall_repository.dart  # Interface + DriftImpl (maps engine↔domain)
    │   │   └── seed_data.dart          # Demo/seed data
    │   ├── state/
    │   │   └── app_state.dart   # Thin passthrough — screens depend on this
    │   └── ui/                      # ALL UI code — one layer, clear boundary
    │       ├── theme/               # Design tokens + theme.dart barrel
    │       │   ├── app_colors.dart  # Color tokens (single source of truth)
    │       │   ├── app_theme.dart   # ThemeData + button metrics (central)
    │       │   ├── app_layout.dart  # Width limits (content/dialog max-width)
    │       │   └── theme.dart       # Barrel
    │       ├── screens/             # Screen widgets + screens.dart barrel
    │       ├── widgets/             # Reusable UI + widgets.dart barrel
    │       │   ├── app_card.dart
    │       │   ├── app_dialogs.dart  # PC dialogs
    │       │   ├── app_sheets.dart   # Mobile bottom sheets
    │       │   └── <domain>/         # Domain widgets + own barrel
    │       ├── utils/               # platform.dart, state mixins
    │       └── app_page_route.dart  # App-wide page transition (one class)
    └── test/                     # flutter test — widget tests
```

## 3. Layer Responsibilities

| Layer | Location | Rules |
|-------|----------|-------|
| **Domain** | `app/lib/domain/models.dart` | Pure Dart classes. Zero imports from engine/drift/fsrs/flutter. These are the ONLY types the UI and state layers see. |
| **Repository interface** | `app/lib/data/<name>_repository.dart` | `abstract interface class` using domain types only. Defines the contract. Zero engine imports. |
| **Repository impl** | Same file as interface | `class DriftRecallRepository implements RecallRepository`. **One of only 2 files** that imports engine. Maps engine rows ↔ domain models. |
| **AppState** | `app/lib/state/app_state.dart` | Thin passthrough. Holds a `RecallRepository` ref, exposes methods. Screens call `AppState` methods, never the repository directly. |
| **Providers** | `app/lib/providers.dart` | Riverpod `Provider` definitions. `recallRepositoryProvider` (overridden at startup) + `appStateProvider`. |
| **Swap point** | `app/lib/db_provider.dart` | **The OTHER file** that imports engine. Constructs `AppDatabase` + `FsrsService` + `DriftRecallRepository`, overrides provider in `ProviderScope`. |
| **View** | `app/lib/ui/` (theme/, screens/, widgets/, utils/) | `ConsumerWidget` / `ConsumerStatefulWidget`. Watches `appStateProvider`. Calls `AppState` methods. **Zero engine imports.** |
| **Engine** | `engine/lib/src/` | Pure Dart. Drift tables + `AppDatabase` (CRUD) + algorithm services (e.g. `FsrsService`). Zero Flutter, zero domain knowledge. |

## 4. Data Flow

```
User action
    │
    ▼
UI widget (ConsumerWidget)
    │  ref.read(appStateProvider).createDeck("Math")
    ▼
AppState (app/lib/state/app_state.dart)
    │  _repo.createDeck("Math")
    ▼
RecallRepository interface (app/lib/data/recall_repository.dart)
    │  (contract — domain types only)
    ▼
DriftRecallRepository (same file)
    │  Maps domain → engine types, calls engine
    ▼
Engine (engine/lib/src/)
    │  AppDatabase (drift) + FsrsService
    ▼
SQLite database
    │
    ▼
Stream emits → ref.watch() rebuilds UI
```

**Reactivity:** Repository methods return `Stream<T>` for reactive queries
(`watchDecks()`, `watchNotesForDeck()`). UI uses `StreamBuilder` or
`ref.watch()` on a `StreamProvider`. No manual state mutation — the
database stream is the source of truth.

**When streams are optional:** for single-user CRUD apps where every
mutation is user-initiated (no multi-device sync, no background pushes,
no time-based state), `Future`-only repositories + explicit re-fetch
after each mutation are an acceptable, simpler alternative — no stream
subscriptions to manage, no disposal bugs, no race conditions between
stream events and UI state. If you choose this, document it in the
project AGENTS.md. Streams become necessary when data can change
without the user acting: multi-device sync, live dashboards, background
pushes, time-based state (e.g. flashcards becoming due). Proven in
Optika (Future-only, single optician) vs Recall (streams, time-based
due cards).

**Record-level sync versions:** when using last-write-wins, each mutable
record needs its own `updatedAt`. A note's content, tags, card progress, and
review history may travel as one versioned unit, but those writes must not
advance the parent deck's metadata timestamp. Otherwise an older deck name
with a newer note timestamp can overwrite a genuinely newer deck rename.
Touch a deck timestamp only for deck metadata edits; use deletion tombstones
with their own timestamps (trap #21).

## 5. Domain Models Pattern

Domain models are **pure Dart classes** with zero dependencies. They are
the vocabulary of the app.

```dart
// app/lib/domain/models.dart
library;  // ← 'library;' directive signals: zero imports allowed

/// A deck (collection of notes).
class DeckInfo {
  final int id;
  final String name;
  const DeckInfo({required this.id, required this.name});
}

/// A note (question + 4 options + answer + explanation).
class NoteContent {
  final int id;
  final int deckId;
  final String question;
  final String option1, option2, option3, option4;
  final int answer; // 1-4
  final String explanation;

  const NoteContent({
    required this.id, required this.deckId,
    required this.question,
    required this.option1, required this.option2,
    required this.option3, required this.option4,
    required this.answer, required this.explanation,
  });

  List<String> get options => [option1, option2, option3, option4];

  NoteContent copyWith({String? question, int? answer, /* … */}) {
    return NoteContent(
      id: id, deckId: deckId,
      question: question ?? this.question,
      answer: answer ?? this.answer,
      // …
    );
  }
}
```

**Rules:**
- `library;` directive at top — enforce zero imports
- All fields `final`, constructor `const`
- `copyWith` for immutable updates
- Convenience getters (`options`, `isEmpty`, etc.) are fine
- **No** engine/drift/fsrs/flutter imports — ever

## 6. Repository Pattern

### Interface (domain types only)

```dart
// app/lib/data/recall_repository.dart
import '../domain/models.dart';

/// Zero engine imports. Swap implementations freely.
abstract interface class RecallRepository {
  // ── Decks ──
  Stream<List<DeckInfo>> watchDecks();
  Future<List<DeckInfo>> listDecks();
  Future<DeckInfo> getDeck(int id);
  Future<int> createDeck(String name);
  Future<void> renameDeck(int id, String newName);
  Future<void> deleteDeck(int id);

  // ── Notes ──
  Stream<List<NoteContent>> watchNotesForDeck(int deckId);
  Future<int> createNote({required int deckId, required String question, /* … */});
  Future<void> updateNote({required int id, /* … */});
  Future<void> deleteNote(int id);

  // ── Domain-specific ──
  Future<DeckStats> getDeckStats(int deckId);
  Future<List<StudyCard>> getDueCards({int? deckId});
  Future<void> reviewCard(int cardRowId, int rating, {int? durationMs});
  Future<bool> undoReview(int cardRowId);
}
```

### Implementation (maps engine ↔ domain)

```dart
// Same file — the ONLY place engine types appear (besides db_provider.dart)
import 'package:drift/drift.dart' as drift;
import 'package:engine/engine.dart' as engine;
import 'package:fsrs/fsrs.dart' as fsrs;
import '../domain/models.dart';

class DriftRecallRepository implements RecallRepository {
  final engine.AppDatabase _db;
  final engine.FsrsService _fsrs;

  DriftRecallRepository(this._db, this._fsrs);

  // ── Type mappers: engine → domain ──
  static DeckInfo _deck(engine.Deck d) =>
      DeckInfo(id: d.id, name: d.deckName);

  static NoteContent _note(engine.Note n) => NoteContent(
        id: n.id, deckId: n.deckId,
        question: n.question,
        option1: n.option1, option2: n.option2,
        option3: n.option3, option4: n.option4,
        answer: n.answer, explanation: n.explanation,
      );

  // ── Interface methods ──
  @override
  Stream<List<DeckInfo>> watchDecks() =>
      _db.watchAllDecks().map((l) => l.map(_deck).toList());

  @override
  Future<int> createDeck(String name) => _db.insertDeck(
        engine.DecksCompanion(deckName: drift.Value(name)),
      );

  // … all other methods follow the same pattern: map → call → map back
}
```

**Key rules:**
- Interface and impl live in the **same file** (keeps the contract visible)
- All engine→domain mapping happens in **static `_mapper` methods**
- Drift `Companion` objects use `drift.Value(...)` for non-nullable fields
- The impl is the **only** file (besides `db_provider.dart`) that imports engine

## 7. AppState Pattern

`AppState` is a **thin passthrough** — it holds a repository reference and
exposes methods. Screens depend on `AppState`, never on the repository
directly. This gives a single contact point for the UI layer.

```dart
// app/lib/state/app_state.dart
import '../domain/models.dart';
import '../data/recall_repository.dart';

class AppState {
  final RecallRepository _repo;
  AppState(this._repo);

  Stream<List<DeckInfo>> watchDecks() => _repo.watchDecks();
  Future<int> createDeck(String name) => _repo.createDeck(name);
  Future<void> deleteDeck(int id) => _repo.deleteDeck(id);
  // … one passthrough method per repository method
}
```

**Why not skip AppState and call the repository directly from UI?**
- Single contact point — if you later add caching, logging, or auth,
  it goes in one place
- Screens import `state/app_state.dart`, not `data/recall_repository.dart`
- Clean separation: UI → State → Repository → Engine

## 8. Riverpod Wiring

```dart
// app/lib/providers.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'data/recall_repository.dart';
import 'state/app_state.dart';

/// Repository provider — overridden in db_provider.dart at startup.
final recallRepositoryProvider = Provider<RecallRepository>((ref) {
  throw UnimplementedError('Overridden in db_provider.dart buildApp()');
});

/// App state — provided via Riverpod.
final appStateProvider = Provider<AppState>((ref) {
  return AppState(ref.watch(recallRepositoryProvider));
});
```

```dart
// app/lib/db_provider.dart — THE SWAP POINT
import 'package:engine/engine.dart' as engine;
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'data/recall_repository.dart';
import 'providers.dart';

Widget buildApp({required Widget home}) {
  final db = engine.AppDatabase(_openConnection());
  final fsrs = engine.FsrsService(db);
  final repo = DriftRecallRepository(db, fsrs);

  return ProviderScope(
    overrides: [
      recallRepositoryProvider.overrideWithValue(repo),
    ],
    child: home,
  );
}
```

**Swapping backends = changing `db_provider.dart` only.**
To swap drift for Isar, or local SQLite for Supabase:
1. Write a new `IsarRecallRepository implements RecallRepository`
2. Change the construction in `db_provider.dart`
3. Zero changes in domain, state, providers, or UI

## 9. UI Pattern

```dart
// app/lib/ui/screens/home_screen.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../providers.dart';
import '../../domain/models.dart';
import '../theme/theme.dart';      // barrel — cross-directory import
import '../widgets/widgets.dart';  // barrel — cross-directory import

class HomeScreen extends ConsumerStatefulWidget {
  const HomeScreen({super.key});

  @override
  ConsumerState<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends ConsumerState<HomeScreen> {
  late final Stream<List<DeckInfo>> _decksStream;

  @override
  void initState() {
    super.initState();
    // Streams/futures are created ONCE in initState, never in build()
    // (trap #10 — a new instance per build resets the builder to loading).
    _decksStream = ref.read(appStateProvider).watchDecks();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: StreamBuilder<List<DeckInfo>>(
        stream: _decksStream,
        builder: (context, snapshot) {
          if (!snapshot.hasData) return const DeckCardSkeleton();
          final decks = snapshot.data!;
          if (decks.isEmpty) return const EmptyState();
          return ListView.builder(
            itemCount: decks.length,
            itemBuilder: (ctx, i) => DeckCard(deck: decks[i]),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _showAddDeck,
        child: const Icon(Icons.add),
      ),
    );
  }

  Future<void> _showAddDeck() async {
    final name = await showTextInputDialog(context, title: 'New Deck');
    if (name != null) {
      await ref.read(appStateProvider).createDeck(name);
    }
  }
}
```

**Rules:**
- All screens are `ConsumerWidget` or `ConsumerStatefulWidget`
- Watch `appStateProvider` via `ref.watch()`
- Call methods via `ref.read(appStateProvider).methodName()`
- Use `StreamBuilder` for reactive data from `watch*` methods (or
  `FutureBuilder` + re-fetch after mutations if the project documented
  the Future-only choice)
- **Zero** imports from `package:engine/` or `package:drift/` in any screen or widget
- Cross-directory imports go through the directory's **barrel**
  (`../theme/theme.dart`, `../widgets/widgets.dart`); files in the same
  directory import each other directly — a file never imports its own
  directory's barrel (import cycle)
- UI-wide tweaks (button metrics, width limits, page transitions) are
  centralized in `ui/theme/` + `ui/app_page_route.dart` — screens
  override colors only, never layout metrics

## 10. Engine Package Pattern

The engine is a **pure Dart toolbox** — storage + algorithms. It has zero
knowledge of the app's domain.

```
engine/
├── lib/
│   ├── engine.dart              # Barrel — 3-5 exports
│   └── src/
│       ├── db/
│       │   ├── tables.dart      # Drift table definitions (raw columns)
│       │   ├── database.dart    # AppDatabase — CRUD + query methods
│       │   └── database.g.dart  # Generated by build_runner
│       └── fsrs/
│           └── fsrs_service.dart  # FSRS algorithm service
└── test/                         # dart test — no Flutter needed
```

```dart
// engine/lib/engine.dart — barrel export
export 'src/db/database.dart';
export 'src/db/tables.dart';
export 'src/fsrs/fsrs_service.dart';
```

```dart
// engine/lib/src/db/database.dart
@DriftDatabase(tables: [Decks, Notes, Cards, ReviewLogs])
class AppDatabase extends _$AppDatabase {
  AppDatabase(QueryExecutor e) : super(e);

  @override
  int get schemaVersion => 5;

  // CRUD methods — raw rows, no domain knowledge
  Future<List<Deck>> getAllDecks() => select(decks).get();
  Stream<List<Deck>> watchAllDecks() => select(decks).watch();
  Future<int> insertDeck(DecksCompanion c) => into(decks).insert(c);
  Future<void> deleteDeck(int id) =>
      (delete(decks)..where((t) => t.id.equals(id))).go();
  // …
}
```

**Engine rules:**
- Zero Flutter imports — `dart analyze` passing proves purity
- Zero domain knowledge — tables use raw column names (`deck_name`, not `DeckInfo`)
- All business algorithms (FSRS, etc.) live here as services
- Fully testable with `dart test` — no emulator

## 11. Hard Rules

1. **Engine has zero Flutter imports.** `dart analyze` in `engine/` passing
   proves purity. No `flutter:` SDK deps in `engine/pubspec.yaml`.

2. **Domain models have zero imports.** `app/lib/domain/models.dart` starts
   with `library;` and imports nothing. Pure Dart types only.

3. **Only 2 files import the engine:**
   - `app/lib/db_provider.dart` (constructs engine + repository)
   - `app/lib/data/<name>_repository.dart` (the impl class)
   
   Verify with: `grep -rln "package:engine\|package:drift\|package:fsrs" app/lib/`

4. **UI never imports the engine or repository.** Screens depend on
   `AppState` (via `appStateProvider`). Widgets use `ref.watch()` /
   `ref.read()`.

5. **Repository interface uses domain types only.** The `abstract interface
class` has zero engine imports. The impl class is in the same file.

6. **AppState is a thin passthrough.** No business logic, no caching
   (yet). Just `_repo.method()` calls. Add complexity here when needed.

7. **Reactivity is an explicit, documented choice.** Default: repository
   `watch*` methods return `Stream<T>`, UI uses `StreamBuilder`, the
   database is the source of truth. Exception: single-user CRUD where
   every mutation is user-initiated may use `Future` + re-fetch instead
   — document the choice in the project AGENTS.md.

8. **Engine is testable without Flutter.** `dart test` in `engine/` —
   no emulator, no `TestWidgetsFlutterBinding`.

9. **IDs are integers** (drift auto-increment). Domain models use `int id`.
   If you need string IDs (e.g. for Supabase), the repository impl maps
   between them.

10. **All UI code lives under `app/lib/ui/`.** `theme/` (design tokens +
    button metrics + width limits), `screens/`, `widgets/`, `utils/`, plus
    `app_page_route.dart` for the app-wide page transition. UI-wide tweaks
    are one-file changes in these central files — screens override colors
    only, never layout metrics.

11. **Cross-directory imports go through barrels; same-directory imports
    are direct.** Each multi-file directory has a barrel (`theme.dart`,
    `screens.dart`, `widgets.dart`) exporting its files. A file never
    imports its own directory's barrel (import cycle). Single-file modules
    (`domain/models.dart`, `providers.dart`) are imported directly.

## 12. Scaffolding a New Project

```sh
# 1. Create root
mkdir my_app && cd my_app

# 2. Engine (pure Dart)
mkdir engine && cd engine
dart create -t package --force .
# Edit pubspec.yaml: name: myapp_engine, publish_to: none
# Add drift, sqlite3, path deps
# Create lib/src/db/{tables,database}.dart + lib/src/<algorithm>/
# Delete template files
cd ..

# 3. App (Flutter)
mkdir app && cd app
flutter create --project-name=myapp_app --platforms=android,ios,linux,macos,web,windows .
# Edit pubspec.yaml: add myapp_engine path dep + flutter_riverpod + drift
cd ..

# 4. Create domain models
# app/lib/domain/models.dart — start with 'library;' + pure Dart classes

# 5. Create repository interface + impl
# app/lib/data/myapp_repository.dart

# 6. Create AppState
# app/lib/state/app_state.dart

# 7. Create providers + db_provider
# app/lib/providers.dart + app/lib/db_provider.dart

# 7b. Create UI layer + barrels
# app/lib/ui/{theme,screens,widgets,utils}/
# app/lib/ui/theme/{app_colors,app_theme,app_layout}.dart + theme.dart barrel
# app/lib/ui/screens/screens.dart barrel + first screen
# app/lib/ui/widgets/widgets.dart barrel
# app/lib/ui/app_page_route.dart — central page-transition route class

# 8. Create AGENTS.md at root pointing to dev-dna + this architecture
```

See `templates/project-scaffold.md` for the full checklist.

## 13. When to Use This vs. Simpler Patterns

| Scenario | Pattern |
|----------|---------|
| Trivial app (< 5 screens, no persistence) | Single package, `setState` |
| App with local persistence (drift/isar) | **This pattern** (Recall style) |
| App with complex algorithms (FSRS, etc.) | **This pattern** — engine as toolbox |
| App needing backend swap (local → cloud) | **This pattern** — swap `db_provider.dart` |
| Multi-domain app (5+ domains) | **This pattern** — one repo per domain or grouped |

---

*This pattern was proven in the Recall project (spaced-repetition flashcards:
decks, notes, cards, FSRS scheduling — 4 engine tables, 26 engine tests,
Riverpod + StreamBuilder UI). It supersedes the Optika engine-facade pattern
(v2.1) because domain models belong to the app, not the engine.*
