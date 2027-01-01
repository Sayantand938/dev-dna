# Mockup-First Workflow — Design → Flutter

> **Version:** 1.0 · **Date:** 2027-01-01
> Companion to `AGENTS.md`. Describes the standard workflow for designing
> new apps: build a reference mockup first, then generate Flutter from it.

---

## Contents

- [1. Why mockup-first](#1-why-mockup-first)
- [2. The workflow](#2-the-workflow)
- [3. Mockup project structure](#3-mockup-project-structure)
- [4. Design tokens file](#4-design-tokens-file)
- [5. Documentation for AI agents](#5-documentation-for-ai-agents)
- [6. From mockup to Flutter](#6-from-mockup-to-flutter)
- [7. Rules](#7-rules)

---

## 1. Why mockup-first

Building Flutter UI directly from a text description leads to inconsistent
spacing, ad-hoc colors, and design drift between screens. The mockup-first
workflow solves this by:

1. **Designing visually first** — iterate on the look in a fast web mockup
   (Vite + React + Tailwind) where hot-reload is instant and screenshot
   verification is trivial.
2. **Freezing the design as data** — extract every color, spacing, radius,
   and typography value into a machine-readable `design-tokens.json`.
3. **Writing agent-readable docs** — produce markdown specs that another
   AI agent (or a fresh session) can consume to generate pixel-faithful
   Flutter components without seeing the original conversation.
4. **Generating Flutter from the spec** — the Flutter app is built against
   the frozen design, not against memory or description.

This separates **design iteration** (fast, visual, web) from **implementation**
(type-safe, native, Flutter) — each done in the environment best suited for it.

## 2. The workflow

```
┌──────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ 1. DESIGN    │────▶│ 2. FREEZE        │────▶│ 3. GENERATE     │
│              │     │                  │     │                 │
│ Vite+React+  │     │ design-tokens.   │     │ Flutter app     │
│ Tailwind     │     │ json + docs/     │     │ built from spec │
│ mockup       │     │ (agent-readable) │     │                 │
│              │     │                  │     │                 │
│ Iterate with │     │ Single source of │     │ Reference docs  │
│ screenshots  │     │ truth for all    │     │ + tokens.json   │
│ until happy  │     │ design decisions │     │ are the input   │
└──────────────┘     └──────────────────┘     └─────────────────┘
```

### Phase 1 — Design (mockup)

- Scaffold with `npm create vite@latest <project>/mockup -- --template react`
- Add Tailwind CSS v4 (`@tailwindcss/vite` plugin)
- Build all screens as React components with mock data
- Iterate visually: run dev server, screenshot with agent-browser, refine
- The mockup uses **real interactive components** — not static images —
  so spacing, alignment, and interaction patterns are proven before Flutter

### Phase 2 — Freeze (extract design system)

Once the design is approved, create:

- **`design-tokens.json`** — every design decision as machine-readable data
  (see §4)
- **`docs/DESIGN_SYSTEM.md`** — philosophy, principles, color/type/spacing
- **`docs/COMPONENTS.md`** — per-component prop API + styling notes +
  Flutter implementation tips
- **`docs/FLUTTER_GUIDE.md`** — React→Flutter pattern mapping with Dart
  code examples
- **`docs/SCREENS.md`** — ASCII wireframes + interaction specs per screen
- **`src/config/`** — centralized app config (nav tabs, presets, defaults)

### Phase 3 — Generate (Flutter)

- Feed `design-tokens.json` + `docs/` to the agent generating Flutter code
- The agent reads tokens for exact values (hex → `Color(0xFF...)` is
  pre-computed in the JSON) and docs for layout/component patterns
- Flutter app follows `docs/app-architecture.md` and `docs/ui-styling.md`
  as usual — the mockup provides **what** to build, dev-dna provides
  **how** to build it

## 3. Mockup project structure

```
<project>/mockup/
├── design-tokens.json          # ★ Machine-readable tokens (START HERE)
├── docs/
│   ├── DESIGN_SYSTEM.md        # ★ Philosophy, colors, typography, spacing
│   ├── COMPONENTS.md           # ★ Component API reference
│   ├── FLUTTER_GUIDE.md        # ★ React→Flutter mapping with code
│   └── SCREENS.md              # ★ Screen wireframes + interactions
├── src/
│   ├── config/                 # ★ Centralized configuration
│   │   ├── app.config.js       #   Timer presets, goals, layout constants
│   │   ├── navigation.config.js #   Tab definitions + icon paths
│   │   └── subjects.config.js  #   Domain-specific defaults (e.g. subjects)
│   ├── components/             # One file per widget, self-contained
│   ├── screens/                # One file per screen
│   ├── data/mockData.js        # Mock data for development
│   ├── App.jsx                 # App shell with routing
│   └── index.css               # Tailwind v4 @theme tokens
├── index.html                  # Font loading, meta
├── vite.config.js              # React + Tailwind plugins
└── README.md                   # ★ Entry point directing agents to docs
```

★ = essential reading for the agent generating Flutter code.

## 4. Design tokens file

`design-tokens.json` is the **single source of truth** for all design
decisions. Every token includes its Flutter equivalent pre-computed:

```json
{
  "color": {
    "primary": {
      "value": "#DC2626",
      "description": "Ember red - primary actions, active states",
      "flutter": "Color(0xFFDC2626)"
    }
  },
  "typography": {
    "fontFamily": {
      "value": "JetBrains Mono",
      "flutter": "GoogleFonts.jetBrainsMono()"
    }
  },
  "borderRadius": {
    "full": { "value": "9999px", "flutter": "double.infinity" }
  },
  "shadows": {
    "primary": {
      "value": "0 8px 16px rgba(220,38,38,0.2)",
      "flutter": "BoxShadow(color: Color(0x33DC2626), blurRadius: 16, offset: Offset(0,8))"
    }
  }
}
```

**Required token categories:**

| Category | Contents |
|---|---|
| `color` | Background, surface, primary, accent, destructive, borders, domain-specific colors (e.g. subject colors), data-viz scales (e.g. heatmap levels) |
| `typography` | Font family (with Flutter package ref), size scale, weight scale, letter-spacing |
| `spacing` | 4px-base scale with Flutter pixel values |
| `borderRadius` | Radius scale — `full` for pills, numeric for cards |
| `shadows` | Elevation + colored glows, with Flutter `BoxShadow` equivalents |
| `sizing` | Icon sizes, touch targets, component-specific dimensions |
| `animation` | Duration + easing tokens with Flutter `Curves` equivalents |
| `layout` | Screen padding, card padding, content max-width, nav offsets |

**Rule:** if a value appears in the mockup CSS, it must appear in
`design-tokens.json`. No orphan values.

## 5. Documentation for AI agents

Each doc has a specific job — don't merge them:

| File | Job | Key content |
|---|---|---|
| `README.md` | Entry point | Directs agents to the right doc in reading order |
| `DESIGN_SYSTEM.md` | Philosophy | Design principles, color palette tables, type scale, spacing system, component patterns |
| `COMPONENTS.md` | API reference | Per-component: props table, styling notes (Tailwind → Flutter), implementation tips |
| `FLUTTER_GUIDE.md` | Pattern mapping | React/Tailwind → Flutter translation table, copy-paste Dart for common patterns (pill button, card, timer ring, floating nav), theme setup, state management suggestions |
| `SCREENS.md` | Layout specs | ASCII wireframe per screen, interaction list, responsive behavior |

**Writing rules for these docs:**

- Every Tailwind class mentioned must have its Flutter equivalent alongside
- Every hex color must have its `Color(0xFF...)` form
- Code examples must be complete enough to paste into a Flutter project
- ASCII wireframes must show actual layout structure, not just text descriptions

## 6. From mockup to Flutter

When generating the Flutter app:

1. **Read `design-tokens.json` first** — create `lib/ui/theme/app_colors.dart`,
   `app_theme.dart`, `app_layout.dart` directly from the token values
   (per `docs/ui-styling.md` §2)
2. **Read `docs/FLUTTER_GUIDE.md`** — use the pattern mappings and code
   examples as starting points, not from scratch
3. **Read `docs/SCREENS.md`** — build screens in the specified order,
   matching the ASCII wireframe layout
4. **Read `docs/COMPONENTS.md`** — implement each component with the
   specified props and styling
5. **Follow dev-dna rules** — `docs/app-architecture.md`,
   `docs/flutter.md`, `docs/ux-patterns.md` all still apply. The mockup
   defines **what**; dev-dna defines **how**.

### Verification

- Screenshot the Flutter app on-device (see `docs/device-automation.md`)
- Compare side-by-side with mockup screenshots
- Check: colors match tokens, spacing matches, border radii match,
  typography matches, interaction patterns match
- **Diff every ported token value against the source tokens file** — not
  just a visual once-over. CSS gradient angles need angle-derived
  alignments (traps.md #24), and silent value drift is the norm without a
  diff (traps.md #25). Record each deliberate deviation (e.g. WCAG-driven
  brightenings) with its reason and a pinning test in the project docs.

## 7. Rules

1. **Mockup before Flutter** for any new app or major feature with custom
   UI. Exception: trivial CRUD screens using standard Material components.
2. **`design-tokens.json` is mandatory** — no Flutter generation without
   frozen tokens. "I'll remember the colors" is how design drift starts.
3. **Every token has a Flutter equivalent** in the JSON. The generating
   agent should never need to convert formats manually.
4. **Mockup components are real and interactive** — not static images or
   divs-with-text. Interactions (nav expansion, kebab menus, toggles) must
   work in the mockup so they can be specified accurately.
5. **One component per file** in the mockup. The file boundary in React
   maps to the widget boundary in Flutter.
6. **Config is centralized** in `src/config/` — no magic numbers scattered
   across component files.
7. **The mockup is disposable, the tokens are permanent.** Delete the
   React code after Flutter is generated if desired; keep
   `design-tokens.json` and `docs/` as the project's design record.
8. **Update tokens when design changes.** If the Flutter app diverges from
   the mockup, update the tokens first, then regenerate. Never patch
   Flutter styles inline to match a changed design.
