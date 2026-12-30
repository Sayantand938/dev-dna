# Data Layer — Frontend/Backend Decoupling

Companion to `AGENTS.md` Section 5. The goal: build the entire app against
in-memory data now, and swap in persistent storage (Supabase, local SQLite,
or anything else) later by changing **one wiring line** — zero screen changes.

---

## 1. Architecture

```
Screens ──▶ store/hooks (Zustand) ──▶ repository interfaces ──▶ implementation
                                            ├── InMemory (dev/default)
                                            ├── Supabase      (swap-in)
                                            └── SQLite        (swap-in)
```

- **Screens** call store hooks only. They never import a repository or any
  storage/network implementation.
- **One store file per data domain** may import the repository — these are
  the wiring lines. A small app might have one (`appData.ts`); a larger app
  splits by domain (`note-store.ts`, `review-store.ts`, `settings-store.ts`,
  etc.). Screens use `useXStore.getState().method()` for async actions.
- **Repository interfaces** define the contract; implementations are
  interchangeable.

## 2. Repository interface rules

- All methods are **async** and return domain entities — even the in-memory
  implementation. UI code already `await`s everything, so a real backend
  drops in without changing call sites.
- Method shapes mirror real DB calls (`list`, `getById`, `create`, `update`,
  `delete`, plus domain-specific queries) — not UI-shaped helpers.
- **Create methods return the created entity** so callers can use the new
  id immediately (e.g. auto-selecting a just-created record).
- **Domain types are storage-agnostic.** Backend-owned fields (`id`,
  counters, status, timestamps) are assigned by the backend/implementation,
  never by the UI.
- Errors are thrown by implementations; the store/UI surfaces them
  consistently (one error-handling path, not per-screen try/catch sprawl).

## 3. Store layout (Zustand)

Keep two kinds of state in two kinds of stores:

| Store | Holds | Example |
|---|---|---|
| **Server-state store** | Entities fetched/mutated through the repository; the only file that imports it | `useAppData` — customers, consultants, appointments, shop |
| **Draft store** | In-progress form state for multi-step flows (see ux-patterns §3) | `useAppointmentDraft` — date, selected ids, notes |

- The root layout owns the initial `load()` and renders a loading gate until
  it resolves — screens never render against half-loaded state.
- Draft stores are initialized **before** navigating to the form and cleared
  on submit/cancel.

## 4. Swapping in a real backend

1. Implement the repository interface against the new backend
   (`SupabaseRepository`, `SqliteRepository`).
2. Edit the one wiring line in the server-state store.
3. Run the verification gates — no screen or component changes should be
   needed. If any are, the interface leaked implementation detail; fix the
   interface, not the screens.

## 5. Seed / demo data

- Seed data lives **apart** from the repository implementation (its own
  module), so it can become a migration/seed script when a real backend
  arrives.
- The in-memory implementation loads seed data on first `load()`; a real
  backend implementation ignores it.
- Never scatter mock records inside screens or components.
