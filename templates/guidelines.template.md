# Project Guidelines — <Project Name>

> Copy this file to `docs/guidelines.md` in a new project, fill in the
> placeholders, and delete the sections that don't apply. The global rules
> live in the [dev-dna](https://github.com/Sayantand938/dev-dna)
> repo — this file only records project-specific decisions and pointers.

---

## 1. Global rules (binding)

This project follows the global agent guardrails:

- **Master guardrails:** `AGENTS.md` at the project root (copied from
  [dev-dna](https://github.com/Sayantand938/dev-dna/blob/main/AGENTS.md))
- **Expo & RN architecture:** [docs/expo-react-native.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/expo-react-native.md)
- **UI styling (NativeWind):** [docs/ui-styling.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/ui-styling.md)
- **UX & navigation patterns:** [docs/ux-patterns.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/ux-patterns.md)
- **Data layer:** [docs/data-layer.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/data-layer.md)

Where this file and the global docs conflict, this file wins.

## 2. Project-specific decisions

| Decision | Choice | Reason |
|---|---|---|
| Expo SDK version | <e.g. SDK 58> | <why> |
| Styling engine | <e.g. NativeWind v4.2.x> | <why> |
| State management | <e.g. Zustand> | <why> |
| Storage backend | <e.g. in-memory now, Supabase planned> | <why> |
| Dev client vs Expo Go | <which, and why> | <e.g. JDK mismatch blocks native builds> |

## 3. Design language

- **Theme:** <dark/light, color direction — e.g. dark forest greens, never blue>
- **Shape language:** <e.g. rounded squares (25% radius) for avatars/FAB, not circles>
- **Tab bar:** <e.g. floating, icon-only with sliding active label>
- **Tokens:** single source of truth at `<path to tokens.json>`; Tailwind
  config and runtime theme module both read from it.

## 4. Project structure

```
src/
├── app/            # Expo Router routes (thin re-exports of screens)
├── screens/        # one screen per file, ≤ 300 lines
├── components/     # ui/ = bespoke primitives (variant/size props);
│                   # <feature>/ = feature-specific widgets, one per file
├── store/          # Zustand stores (server state + drafts)
├── data/           # repository interfaces + implementations + seed data
├── theme/          # tokens.json, runtime re-export, cssInterop registry
└── utils/          # formatters, helpers
```

## 5. Verification gates

Before declaring any task done:

1. `npx tsc --noEmit` clean
2. `CI=1 npx expo export --platform android` bundle succeeds (routing /
   dependency / styling changes)
3. Flow exercised on a device for feature work
4. Dev-client rebuild after native dependency changes — or an explicit
   caveat if the machine can't run native builds

## 6. Docs

- `docs/specs.md` — client-facing spec sheet (from
  [specs.template.md](https://github.com/Sayantand938/dev-dna/blob/main/templates/specs.template.md));
  the client reviews this against their requirements.
- This file — developer guidelines.
