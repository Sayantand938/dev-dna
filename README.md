# App Dev Docs

Global software-engineering and design guardrails for AI coding agents —
reusable across **every** project, not tied to any single app.

> **Stack focus:** Flutter / Dart for the mobile-specific docs. The universal
> engineering rules in `AGENTS.md` Section 1 apply to any project, any stack.

> **Repo map:** [INDEX.md](INDEX.md) · [docs/](docs/INDEX.md) · [templates/](templates/INDEX.md)

---

## How to use this repo

**Option A — copy into a project (recommended):**

```bash
curl -o AGENTS.md https://raw.githubusercontent.com/Sayantand938/dev-dna/main/AGENTS.md
```

Agents read `AGENTS.md` at the project root automatically at session start.

**Option B — point the agent at the hosted files:**

Tell the agent at session start:

> "Read and follow the rules at
> https://raw.githubusercontent.com/Sayantand938/dev-dna/main/AGENTS.md
> before writing any code."

**Option C — reference from a project's own docs:**

Link the relevant files below from the project's `docs/` folder so conventions
stay discoverable inside the repo.

---

## Contents

| File | What it covers |
|---|---|
| [`AGENTS.md`](AGENTS.md) | **Master guardrails.** Universal engineering rules, Flutter rules, UI styling rules, navigation & state patterns, app architecture, verification gates, agent workflow. Start here. |
| [`docs/app-architecture.md`](docs/app-architecture.md) | **DEFAULT architecture for new Flutter apps.** Monorepo MVVM + Riverpod: pure Dart `engine/` + Flutter `app/`, path dependency, facade pattern, Riverpod providers, swappable data source. |
| [`docs/traps.md`](docs/traps.md) | **Read before debugging.** Traps actually encountered and their verified fixes — async races, date shifts, hot reload staleness, shell pitfalls. Add new traps here when fixed. |
| [`docs/flutter.md`](docs/flutter.md) | Detailed Flutter architecture rules: navigation, platform channels, state management, performance, date/timezone safety, library stack, layout & accessibility. |
| [`docs/ui-styling.md`](docs/ui-styling.md) | Flutter-native styling: ThemeData, design tokens, custom components, dark mode, shadows & gradients, typography. |
| [`docs/ux-patterns.md`](docs/ux-patterns.md) | Standard UX flows and navigation patterns: list → detail → form, pickers as real screens, anti-patterns to avoid. |
| [`docs/data-layer.md`](docs/data-layer.md) | Simpler single-package data-layer pattern for trivial apps. For full apps, see `app-architecture.md`. |
| [`docs/device-automation.md`](docs/device-automation.md) | Driving a running Flutter app on a real device from an agent session — Marionette MCP Flutter lane. |
| [`templates/project-scaffold.md`](templates/project-scaffold.md) | Step-by-step checklist for scaffolding a new project with the default architecture. |
| [`templates/specs.template.md`](templates/specs.template.md) | Client-facing spec-sheet template: feature checklist with status legend and a client review checklist. |
| [`templates/guidelines.template.md`](templates/guidelines.template.md) | Project dev-guidelines template that points back at these global docs. |

---

## Rules of engagement

- A project's own `AGENTS.md` **wins** over these docs on any conflict;
  otherwise these rules apply.
- Project `AGENTS.md` files should hold **only project-specific context**
  and point here — never copies of these global rules. New traps and
  reusable rules found in a project get generalized into this repo
  (traps → `docs/traps.md`, rules → `AGENTS.md` + the owning doc).
- These docs are **binding guardrails**, not suggestions. Agents should
  re-read `AGENTS.md` at the start of each session.
- When a rule changes, bump the version in `AGENTS.md` and note the change in
  the commit message so agents can tell when their cached copy is stale.

---

*Maintained by the repo owner. Contributions via PR welcome.*
