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
- **Flutter architecture:** [docs/flutter.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/flutter.md)
- **UI styling:** [docs/ui-styling.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/ui-styling.md)
- **UX & navigation patterns:** [docs/ux-patterns.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/ux-patterns.md)
- **Data layer:** [docs/data-layer.md](https://github.com/Sayantand938/dev-dna/blob/main/docs/data-layer.md)

Where this file and the global docs conflict, this file wins.

## 2. Project-specific decisions

| Decision | Choice | Reason |
|---|---|---|
| Flutter SDK version | <e.g. 3.50.x> | <why> |
| State management | <e.g. Provider / Riverpod> | <why> |
| Storage backend | <e.g. drift/SQLite now, REST planned> | <why> |
| Navigation | <e.g. go_router> | <why> |
| Target platforms | <e.g. Android + Linux> | <why> |

## 3. Design language

- **Theme:** <dark/light, color direction — e.g. OLED black, navy accents>
- **Shape language:** <e.g. rounded corners (16px radius) for cards>
- **Typography:** <e.g. JetBrains Mono for all text>
- **Tokens:** single source of truth at `lib/app_colors.dart`; theme built
  from it in `lib/app_theme.dart`.

## 4. Project structure

```
lib/
├── main.dart           # entry point, app widget
├── app_colors.dart     # color tokens (single source of truth)
├── app_theme.dart      # ThemeData built from AppColors
├── screens/            # one screen per file, ≤ 300 lines
├── widgets/            # ui/ = bespoke primitives (variant/size props);
│                       # <feature>/ = feature-specific widgets, one per file
├── state/              # Provider/Riverpod notifiers (data + drafts)
├── data/               # repository interfaces + implementations + seed data
└── utils/              # formatters, helpers
```

## 5. Verification gates

Before declaring any task done:

1. `flutter analyze` clean
2. `flutter test` passes
3. `flutter build apk` (or target platform) succeeds (routing / dependency /
   styling changes)
4. Flow exercised on a device for feature work

## 6. Docs

- `docs/specs.md` — client-facing spec sheet (from
  [specs.template.md](https://github.com/Sayantand938/dev-dna/blob/main/templates/specs.template.md));
  the client reviews this against their requirements.
- This file — developer guidelines.
