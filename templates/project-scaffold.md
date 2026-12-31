# Project Scaffold — Default Flutter Architecture

Step-by-step checklist for starting a new Flutter project with the
domain-driven repository pattern. Full detail:
[`docs/app-architecture.md`](../docs/app-architecture.md).

Replace `myapp` with your project name throughout.

---

## Contents

- [1. Root + Engine (pure Dart)](#1-root--engine-pure-dart)
- [2. App (Flutter)](#2-app-flutter)
- [3. Root AGENTS.md](#3-root-agentsmd)
- [4. Verify](#4-verify)
- [5. First Domain Checklist](#5-first-domain-checklist)

## 1. Root + Engine (pure Dart)

```sh
mkdir myapp && cd myapp

# Engine package
mkdir engine && cd engine
dart create -t package --force .
```

**Edit `engine/pubspec.yaml`:**
```yaml
name: myapp_engine
description: Pure Dart storage + algorithms for MyApp. No Flutter dependencies.
version: 0.1.0
publish_to: none

environment:
  sdk: ^3.14.3

dependencies:
  drift: ^2.26.1
  sqlite3: ^2.9.0
  path: ^1.9.1

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6
  build_runner: ^2.4.15
  drift_dev: ^2.26.1
```

**Delete template files, create structure:**
```sh
cd engine
rm lib/myapp_engine.dart lib/src/myapp_engine_base.dart test/myapp_engine_test.dart
rm -rf example CHANGELOG.md README.md

mkdir -p lib/src/db lib/src/<algorithm> test
```

**Create `engine/lib/engine.dart` (barrel):**
```dart
library;
export 'src/db/database.dart';
export 'src/db/tables.dart';
// export 'src/<algorithm>/<algorithm>_service.dart';
```

**Create `engine/lib/src/db/tables.dart`** — drift table definitions:
```dart
import 'package:drift/drift.dart';

class Decks extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get name => text()();
}
// … more tables
```

**Create `engine/lib/src/db/database.dart`:**
```dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'tables.dart';

part 'database.g.dart';

@DriftDatabase(tables: [Decks])
class AppDatabase extends _$AppDatabase {
  AppDatabase(QueryExecutor e) : super(e);

  @override
  int get schemaVersion => 1;

  // CRUD methods — raw rows, no domain knowledge
  Future<List<Deck>> getAllDecks() => select(decks).get();
  Stream<List<Deck>> watchAllDecks() => select(decks).watch();
  Future<int> insertDeck(DecksCompanion c) => into(decks).insert(c);
  Future<void> deleteDeck(int id) =>
      (delete(decks)..where((t) => t.id.equals(id))).go();
}
```

**Generate drift code:**
```sh
dart run build_runner build
```

```sh
cd ..
```

---

## 2. App (Flutter)

```sh
mkdir app && cd app
flutter create --project-name=myapp_app --platforms=android,ios,linux,macos,web,windows .
```

**Edit `app/pubspec.yaml`:**
```yaml
name: myapp_app
description: "MyApp — Flutter app."
publish_to: 'none'
version: 0.1.0+1

environment:
  sdk: ^3.14.3

dependencies:
  flutter:
    sdk: flutter
  myapp_engine:
    path: ../engine
  flutter_riverpod: ^2.6.1
  drift: ^2.26.1
  sqlite3_flutter_libs: ^0.5.32
  path_provider: ^2.1.5
  path: ^1.9.1
  cupertino_icons: ^1.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
```

**Create directory structure:**
```sh
cd app
mkdir -p lib/domain lib/data lib/state lib/ui/theme lib/ui/screens lib/ui/widgets lib/ui/utils
```

**Create `app/lib/domain/models.dart`** — pure Dart domain types:
```dart
library;  // Zero imports allowed

class DeckInfo {
  final int id;
  final String name;
  const DeckInfo({required this.id, required this.name});
}
// … more domain types
```

**Create `app/lib/data/myapp_repository.dart`** — interface + impl:
```dart
import 'package:drift/drift.dart' as drift;
import 'package:myapp_engine/myapp_engine.dart' as engine;
import '../domain/models.dart';

abstract interface class MyAppRepository {
  Stream<List<DeckInfo>> watchDecks();
  Future<int> createDeck(String name);
  Future<void> deleteDeck(int id);
}

class DriftMyAppRepository implements MyAppRepository {
  final engine.AppDatabase _db;
  DriftMyAppRepository(this._db);

  static DeckInfo _deck(engine.Deck d) => DeckInfo(id: d.id, name: d.name);

  @override
  Stream<List<DeckInfo>> watchDecks() =>
      _db.watchAllDecks().map((l) => l.map(_deck).toList());

  @override
  Future<int> createDeck(String name) =>
      _db.insertDeck(engine.DecksCompanion(name: drift.Value(name)));

  @override
  Future<void> deleteDeck(int id) => _db.deleteDeck(id);
}
```

**Create `app/lib/state/app_state.dart`** — thin passthrough:
```dart
import '../domain/models.dart';
import '../data/myapp_repository.dart';

class AppState {
  final MyAppRepository _repo;
  AppState(this._repo);

  Stream<List<DeckInfo>> watchDecks() => _repo.watchDecks();
  Future<int> createDeck(String name) => _repo.createDeck(name);
  Future<void> deleteDeck(int id) => _repo.deleteDeck(id);
}
```

**Create `app/lib/providers.dart`:**
```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'data/myapp_repository.dart';
import 'state/app_state.dart';

final myAppRepositoryProvider = Provider<MyAppRepository>((ref) {
  throw UnimplementedError('Overridden in db_provider.dart');
});

final appStateProvider = Provider<AppState>((ref) {
  return AppState(ref.watch(myAppRepositoryProvider));
});
```

**Create `app/lib/db_provider.dart`** — the swap point:
```dart
import 'dart:io';
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:myapp_engine/myapp_engine.dart' as engine;
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';
import 'data/myapp_repository.dart';
import 'providers.dart';

LazyDatabase _openConnection() {
  return LazyDatabase(() async {
    final dir = await getApplicationDocumentsDirectory();
    final dbPath = p.join(dir.path, 'myapp.db');
    return NativeDatabase.createInBackground(File(dbPath));
  });
}

Widget buildApp({required Widget home}) {
  final db = engine.AppDatabase(_openConnection());
  final repo = DriftMyAppRepository(db);

  return ProviderScope(
    overrides: [myAppRepositoryProvider.overrideWithValue(repo)],
    child: home,
  );
}
```

**Create the UI layer + barrels** (all UI code lives under `lib/ui/`):
```sh
# Token files — design tokens are the single source of truth:
#   lib/ui/theme/app_colors.dart   (all colors)
#   lib/ui/theme/app_theme.dart    (ThemeData + button padding/radius via
#                                   filledButtonTheme/outlinedButtonTheme)
#   lib/ui/theme/app_layout.dart   (content/dialog max-width limits)
#   lib/ui/theme/theme.dart        (barrel):
#     library;
#     export 'app_colors.dart';
#     export 'app_layout.dart';
#     export 'app_theme.dart';

# lib/ui/screens/home_screen.dart (first ConsumerWidget screen) +
# lib/ui/screens/screens.dart barrel:
#   library;
#   export 'home_screen.dart';

# lib/ui/widgets/widgets.dart barrel — add one export line per widget file
#   as you create them (library; export 'app_card.dart'; …)

# lib/ui/app_page_route.dart — central route class defining the app-wide
#   page transition; use it at EVERY Navigator.push call site instead of
#   MaterialPageRoute, so the transition is a one-file change.
```

**Update `app/lib/main.dart`:**
```dart
import 'package:flutter/material.dart';
import 'db_provider.dart';
import 'ui/screens/screens.dart';  // barrel
import 'ui/theme/theme.dart';      // barrel — tokens + button metrics

void main() => runApp(buildApp(home: const HomeScreen()));
```

```sh
cd ..
```

---

## 3. Root AGENTS.md

Create `myapp/AGENTS.md`:

```markdown
# MyApp — Project AGENTS.md

## Architecture
Domain-driven repository pattern. See dev-dna:
`docs/app-architecture.md` for the full pattern.

- `engine/` — pure Dart toolbox (drift tables, AppDatabase, algorithms).
  Zero Flutter, zero domain knowledge.
- `app/lib/domain/` — pure Dart domain models, zero imports
- `app/lib/data/` — repository interface + impl (maps engine↔domain)
- `app/lib/state/` — AppState thin passthrough
- `app/lib/ui/` — ALL UI code (theme/ tokens + button metrics + width limits,
  screens/, widgets/, utils/, app_page_route.dart) with per-directory
  barrels; cross-directory imports via barrels, same-directory direct
- `app/lib/db_provider.dart` — swap point (only 2 files import engine)
- Data flow: UI → AppState → Repository → Engine → Database

## Commands

cd engine && dart analyze && dart test
cd app && flutter analyze && flutter test

## Global rules
See dev-dna: `/home/sayantan/Coding/dev-dna/AGENTS.md`
```

---

## 4. Verify

```sh
cd engine && dart pub get && dart analyze && dart test
cd ../app && flutter pub get && flutter analyze && flutter test
```

Both must pass clean before writing any feature code.

---

## 5. First Domain Checklist

When adding the first domain (e.g. `Customer`):

- [ ] `app/lib/domain/models.dart` — add `CustomerInfo` domain type
- [ ] `engine/lib/src/db/tables.dart` — add `Customers` drift table
- [ ] `engine/lib/src/db/database.dart` — add CRUD methods
- [ ] Run `dart run build_runner build` in engine
- [ ] `app/lib/data/myapp_repository.dart` — add interface methods + impl
- [ ] `app/lib/state/app_state.dart` — add passthrough methods
- [ ] `app/lib/ui/screens/customer_screen.dart` — ConsumerWidget UI
- [ ] Add the screen to the `app/lib/ui/screens/screens.dart` barrel
- [ ] Verify: `dart test` in engine, `flutter analyze` in app
- [ ] Verify: `grep -rln "package:myapp_engine" app/lib/` returns only
      `db_provider.dart` and `data/myapp_repository.dart`
