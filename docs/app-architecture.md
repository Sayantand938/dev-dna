# App Architecture — Monorepo MVVM + Riverpod

> **This is the DEFAULT architecture for all new Flutter apps.**
> Companion to `AGENTS.md` Section 5. Supersedes the simpler single-package
> data-layer pattern for any app with more than trivial complexity.

---

## 1. Core Principle

**Business logic lives in a pure Dart package. The Flutter app is a dumb UI
shell that imports it.** The engine has zero Flutter dependencies and is
fully testable with `dart test` — no emulator, no widgets.

```
┌─────────────────────────────────────────────────────┐
│  app/          Flutter app — UI + Riverpod providers │
│  ───────────────────────────────────────────────────│
│  engine/       Pure Dart — models, repos, database   │
│                ZERO Flutter imports                  │
└─────────────────────────────────────────────────────┘
         app depends on engine via: path: ../engine
```

## 2. Directory Structure

```
my_app/
├── AGENTS.md                    # Project-specific rules, points to dev-dna
├── engine/                      # Pure Dart package — ALL business logic
│   ├── pubspec.yaml             # name: myapp_engine, NO flutter deps
│   ├── lib/
│   │   ├── myapp_engine.dart    # Main export (app imports ONLY this)
│   │   └── src/
│   │       ├── myapp_engine.dart    # Facade — single entry point
│   │       ├── db/
│   │       │   ├── database.dart         # Abstract Database + Collection<T>
│   │       │   └── in_memory_database.dart
│   │       ├── models/           # Domain entities + enums + value objects
│   │       └── repositories/     # One repository per domain
│   └── test/                     # dart test — runs without Flutter
│
└── app/                         # Flutter app — dumb UI shell
    ├── pubspec.yaml             # depends on engine via path: ../engine
    ├── lib/
    │   ├── main.dart            # ProviderScope + ConsumerWidget
    │   ├── providers/           # Riverpod — THE state layer
    │   │   ├── engine_provider.dart   # ← SWAP POINT (InMemory → Supabase)
    │   │   ├── list_state.dart        # Base immutable ListState<T>
    │   │   └── <domain>_provider.dart # One per domain
    │   ├── pages/               # Screen widgets (View)
    │   └── widgets/             # Reusable UI components
    └── test/                     # flutter test — widget tests
```

## 3. Layer Responsibilities

| Layer | Location | Rules |
|-------|----------|-------|
| **View** | `app/lib/main.dart`, `pages/`, `widgets/` | `ConsumerWidget`. Watches providers via `ref.watch()`. Calls notifier methods via `ref.read()`. **Zero business logic.** No engine imports in widgets. |
| **Provider** | `app/lib/providers/` | Riverpod `Notifier` + `NotifierProvider` per domain. Immutable state via `copyWith`. Calls the engine facade. The **only** layer that imports the engine. |
| **Facade** | `engine/lib/src/<name>_engine.dart` | Single entry point to business logic. Wraps all repositories. Exposes domain-grouped accessors (e.g. `engine.customers`, `engine.orders`). |
| **Repository** | `engine/lib/src/repositories/` | CRUD + query per domain. Depends on abstract `Database` interface, never on concrete implementations. |
| **Data Source** | `engine/lib/src/db/` | `Database` interface + `InMemoryDatabase`. Swap for `SupabaseDatabase` / `DriftDatabase` later. |

## 4. Data Flow

```
User action
    │
    ▼
UI widget (ConsumerWidget)
    │  ref.read(customerProvider.notifier).create(customer)
    ▼
Riverpod Notifier (customer_provider.dart)
    │  await _engine.customers.create(customer)
    ▼
Engine Facade (OptikaEngine)
    │  delegates to CustomerRepository
    ▼
Repository (CustomerRepository)
    │  uses abstract Database interface
    ▼
Database (InMemoryDatabase now, SupabaseDatabase later)
    │
    ▼
State updated → ref.watch() rebuilds UI
```

## 5. Engine Facade Pattern

The facade is the **single contact point** between app and engine.
The app never imports repositories or database classes directly.

```dart
// engine/lib/src/myapp_engine.dart
class MyAppEngine {
  final Database _db;
  late final CustomerRepository _customers;
  late final OrderRepository _orders;

  MyAppEngine(this._db) {
    _customers = CustomerRepository(_db);
    _orders = OrderRepository(_db);
  }

  CustomerRepository get customers => _customers;
  OrderRepository get orders => _orders;
  Future<void> close() => _db.close();
}
```

## 6. Repository CRUD Semantics

Every repository follows the same CRUD contract:

| Method | Behavior |
|--------|----------|
| `create(entity)` | Insert new. Throws `StateError` if id exists. |
| `getById(id)` | Returns entity or `null`. |
| `getAll()` | Returns all entities. |
| `update(entity)` | Modify existing. Throws `StateError` if not found. |
| `delete(id)` | Returns `true` if deleted, `false` if not found. |
| `upsert(entity)` | Insert or replace (convenience, no error). |
| `count()` | Total count. |
| `search(query)` | Domain-specific text search. |

Plus domain-specific filters (e.g. `getByRating()`, `getByDateRange()`).

## 7. Riverpod Provider Pattern

### State (immutable)

```dart
// app/lib/providers/list_state.dart
class ListState<T> {
  final List<T> items;
  final bool isLoading;
  final String? error;

  const ListState({this.items = const [], this.isLoading = false, this.error});

  bool get isEmpty => items.isEmpty && !isLoading;

  ListState<T> copyWith({List<T>? items, bool? isLoading, String? error, bool clearError = false}) {
    return ListState<T>(
      items: items ?? this.items,
      isLoading: isLoading ?? this.isLoading,
      error: clearError ? null : (error ?? this.error),
    );
  }
}
```

### Notifier + Provider

```dart
// app/lib/providers/customer_provider.dart
typedef CustomerState = ListState<Customer>;

class CustomerNotifier extends Notifier<CustomerState> {
  @override
  CustomerState build() => const CustomerState();

  MyAppEngine get _engine => ref.read(myAppEngineProvider);

  Future<void> loadAll() => _run(() async {
    state = state.copyWith(items: await _engine.customers.getAll());
  });

  Future<void> create(Customer c) => _run(() async {
    await _engine.customers.create(c);
    state = state.copyWith(items: await _engine.customers.getAll());
  });

  Future<void> delete(String id) => _run(() async {
    await _engine.customers.delete(id);
    state = state.copyWith(items: await _engine.customers.getAll());
  });

  Future<void> _run(Future<void> Function() op) async {
    state = state.copyWith(isLoading: true, clearError: true);
    try {
      await op();
      state = state.copyWith(isLoading: false);
    } catch (e) {
      state = state.copyWith(isLoading: false, error: e.toString());
    }
  }
}

final customerProvider =
    NotifierProvider<CustomerNotifier, CustomerState>(CustomerNotifier.new);
```

### Engine Provider (the swap point)

```dart
// app/lib/providers/engine_provider.dart
final myAppEngineProvider = Provider<MyAppEngine>((ref) {
  final engine = MyAppEngine(InMemoryDatabase());
  ref.onDispose(() => engine.close());
  return engine;
});
```

## 8. UI Pattern

```dart
// app/lib/main.dart
void main() => runApp(const ProviderScope(child: MyApp())));

class HomePage extends ConsumerStatefulWidget { ... }

class _HomePageState extends ConsumerState<HomePage> {
  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) {
      ref.read(customerProvider.notifier).loadAll();
    });
  }

  @override
  Widget build(BuildContext context) {
    final state = ref.watch(customerProvider);  // rebuilds on change

    if (state.isLoading) return const CircularProgressIndicator();
    if (state.error != null) return Text('Error: ${state.error}');
    if (state.isEmpty) return const Text('No items yet.');

    return ListView.builder(
      itemCount: state.items.length,
      itemBuilder: (context, i) {
        final item = state.items[i];
        return ListTile(
          title: Text(item.name),
          onTap: () => ref.read(customerProvider.notifier).delete(item.id),
        );
      },
    );
  }
}
```

## 9. Swapping the Data Source

Change **ONE file** — `app/lib/providers/engine_provider.dart`:

```dart
// Before (development):
final engine = MyAppEngine(InMemoryDatabase());

// After (production):
final engine = MyAppEngine(SupabaseDatabase(supabaseClient));
// or:
final engine = MyAppEngine(DriftDatabase(appDatabase));
```

Zero changes in providers, UI, repositories, or engine facade.

To add a new backend:
1. Write `SupabaseDatabase implements Database` in `engine/lib/src/db/`
2. Change the one line in `engine_provider.dart`
3. Run tests — everything should pass unchanged

## 10. Hard Rules

1. **Engine has zero Flutter imports.** `dart analyze` in `engine/` passing
   proves purity. No `flutter:` SDK deps in `engine/pubspec.yaml`.

2. **App imports engine via path dependency only.**
   ```yaml
   dependencies:
     myapp_engine:
       path: ../engine
   ```

3. **UI never imports the engine.** Only files in `app/lib/providers/` may
   import `package:myapp_engine/`. Widgets use `ref.watch()` / `ref.read()`.

4. **State is immutable.** Always `copyWith`, never mutate.

5. **One provider file per domain.** `customer_provider.dart`,
   `order_provider.dart`, etc. No god-provider.

6. **Engine is testable without Flutter.** `dart test` in `engine/` — no
   emulator, no `TestWidgetsFlutterBinding`.

7. **All persistence goes through the `Database` interface.** Repositories
   depend on the abstraction, never on `InMemoryDatabase` directly.

8. **IDs are strings.** Generated by the caller (e.g. timestamp-based or
   UUID) before calling `create()`. The database does not auto-generate.

## 11. Scaffolding a New Project

```sh
# 1. Create root
mkdir my_app && cd my_app

# 2. Engine (pure Dart)
mkdir engine && cd engine
dart create -t package --force .
# Edit pubspec.yaml: name: myapp_engine, publish_to: none
# Delete template files, create lib/src/ structure
cd ..

# 3. App (Flutter)
mkdir app && cd app
flutter create --project-name=myapp_app --platforms=android,ios,linux,macos,web,windows .
# Edit pubspec.yaml: add myapp_engine path dep + flutter_riverpod
cd ..

# 4. Create AGENTS.md at root pointing to dev-dna + this architecture
```

See `templates/project-scaffold.md` for the full checklist.

---

*This pattern was proven in the Optika project (optical shop management:
customers, consultants, lenses, frames, prescriptions — 5 domains, 177 engine
tests, Riverpod UI).*
