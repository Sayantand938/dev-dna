# Project Scaffold — Default Flutter Architecture

Step-by-step checklist for starting a new Flutter project with the
monorepo MVVM + Riverpod pattern. Full detail:
[`docs/app-architecture.md`](../docs/app-architecture.md).

Replace `myapp` with your project name throughout.

---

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
description: Pure Dart business logic for MyApp. No Flutter dependencies.
version: 0.1.0
publish_to: none

environment:
  sdk: ^3.14.3

dependencies:

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6
```

**Delete template files, create structure:**
```sh
cd engine
rm lib/myapp_engine.dart lib/src/myapp_engine_base.dart test/myapp_engine_test.dart
rm -rf example CHANGELOG.md README.md

mkdir -p lib/src/db lib/src/models lib/src/repositories
mkdir -p test/db test/models
```

**Create `engine/lib/myapp_engine.dart`:**
```dart
library;
export 'src/myapp_engine.dart';
```

**Create `engine/lib/src/myapp_engine.dart` (facade):**
```dart
import 'db/database.dart';
// import 'repositories/customer_repository.dart';

class MyAppEngine {
  final Database _db;
  // late final CustomerRepository _customers;

  MyAppEngine(this._db) {
    // _customers = CustomerRepository(_db);
  }

  // CustomerRepository get customers => _customers;
  Future<void> close() => _db.close();
}
```

**Create `engine/lib/src/db/database.dart`** — copy from
[`docs/app-architecture.md`](../docs/app-architecture.md) §4.

**Create `engine/lib/src/db/in_memory_database.dart`** — copy from
[`docs/app-architecture.md`](../docs/app-architecture.md) §4.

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
description: "MyApp — Flutter UI shell."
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
  cupertino_icons: ^1.0.8

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
```

**Create provider structure:**
```sh
cd app
mkdir -p lib/providers lib/pages lib/widgets
```

**Create `app/lib/providers/engine_provider.dart`:**
```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:myapp_engine/myapp_engine.dart';

final myAppEngineProvider = Provider<MyAppEngine>((ref) {
  final engine = MyAppEngine(InMemoryDatabase());
  ref.onDispose(() => engine.close());
  return engine;
});
```

**Create `app/lib/providers/list_state.dart`** — copy from
[`docs/app-architecture.md`](../docs/app-architecture.md) §7.

**Update `app/lib/main.dart`:**
```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter/material.dart';

void main() => runApp(const ProviderScope(child: MyApp()));

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'MyApp',
      theme: ThemeData(colorSchemeSeed: Colors.deepPurple, useMaterial3: true),
      home: const Scaffold(body: Center(child: Text('MyApp'))),
    );
  }
}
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
Monorepo MVVM + Riverpod. See dev-dna:
`docs/app-architecture.md` for the full pattern.

- `engine/` — pure Dart, all business logic, zero Flutter imports
- `app/` — Flutter UI + Riverpod providers, imports engine via path
- Swap point: `app/lib/providers/engine_provider.dart`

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

- [ ] `engine/lib/src/models/customer.dart` — entity + enums + value objects
- [ ] `engine/lib/src/repositories/customer_repository.dart` — CRUD
- [ ] `engine/lib/src/myapp_engine.dart` — add `customers` accessor to facade
- [ ] `engine/lib/src/engine.dart` — export new files
- [ ] `engine/test/models/customer_test.dart` — tests
- [ ] `app/lib/providers/customer_provider.dart` — Riverpod notifier + provider
- [ ] `app/lib/pages/customer_page.dart` — ConsumerWidget UI
- [ ] Verify: `dart test` in engine, `flutter test` in app
