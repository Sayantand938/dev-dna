# Data Layer — Frontend/Backend Decoupling

Companion to `AGENTS.md` Section 5. The goal: build the entire app against
in-memory or local data now, and swap in persistent storage (REST API,
local SQLite, or anything else) later by changing **one wiring line** —
zero screen changes.

---

## 1. Architecture

```
Screens ──▶ Provider/Riverpod ──▶ repository interfaces ──▶ implementation
                                            ├── InMemory (dev/default)
                                            ├── Drift/SQLite  (local)
                                            └── REST/GraphQL  (remote)
```

- **Screens** call provider/state notifiers only. They never import a
  repository or any storage/network implementation.
- **One state file per data domain** may import the repository — these are
  the wiring lines. A small app might have one (`app_state.dart`); a larger
  app splits by domain (`note_state.dart`, `review_state.dart`,
  `settings_state.dart`, etc.).
- **Repository interfaces** define the contract; implementations are
  interchangeable.

## 2. Repository interface rules

- All methods are **async** (`Future<T>`) and return domain entities — even
  the in-memory implementation. UI code already `await`s everything, so a
  real backend drops in without changing call sites.
- Method shapes mirror real DB calls (`list`, `getById`, `create`, `update`,
  `delete`, plus domain-specific queries) — not UI-shaped helpers.
- **Create methods return the created entity** so callers can use the new
  id immediately (e.g. auto-selecting a just-created record).
- **Domain types are storage-agnostic.** Backend-owned fields (`id`,
  counters, status, timestamps) are assigned by the backend/implementation,
  never by the UI.
- Errors are thrown by implementations; the state layer/UI surfaces them
  consistently (one error-handling path, not per-screen try/catch sprawl).

## 3. State layout (Provider/Riverpod)

Keep two kinds of state in two kinds of notifiers:

| Notifier | Holds | Example |
|---|---|---|
| **Data notifier** | Entities fetched/mutated through the repository; the only file that imports it | `DeckNotifier` — decks, notes, cards |
| **Draft notifier** | In-progress form state for multi-step flows (see ux-patterns §3) | `NoteDraftNotifier` — question, options, answer |

- The root widget owns the initial `load()` and renders a loading gate until
  it resolves — screens never render against half-loaded state.
- Draft notifiers are initialized **before** navigating to the form and
  cleared on submit/cancel.

### With Provider:
```dart
class DeckNotifier extends ChangeNotifier {
  final DeckRepository _repo;
  List<Deck> _decks = [];
  List<Deck> get decks => _decks;

  DeckNotifier(this._repo);

  Future<void> load() async {
    _decks = await _repo.listDecks();
    notifyListeners();
  }
}
```

### With Riverpod:
```dart
final deckNotifierProvider = StateNotifierProvider<DeckNotifier, List<Deck>>((ref) {
  return DeckNotifier(ref.watch(deckRepositoryProvider));
});
```

## 4. Swapping in a real backend

1. Implement the repository interface against the new backend
   (`RestRepository`, `DriftRepository`).
2. Edit the one wiring line in the data notifier's provider/constructor.
3. Run the verification gates — no screen or component changes should
   be needed. If any are, the interface leaked implementation detail; fix
   the interface, not the screens.

## 5. Seed / demo data

- Seed data lives **apart** from the repository implementation (its own
  module), so it can become a migration/seed script when a real backend
  arrives.
- The in-memory implementation loads seed data on first `load()`; a real
  backend implementation ignores it.
- Never scatter mock records inside screens or components.
