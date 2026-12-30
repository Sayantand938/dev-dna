# App Dev Docs

Global software-engineering and design guardrails for AI coding agents —
reusable across **every** project, not tied to any single app.

> **Stack focus:** Expo / React Native / TypeScript for the mobile-specific
> docs. The universal engineering rules in `AGENTS.md` Section 1 apply to any
> project, any stack.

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
| [`AGENTS.md`](AGENTS.md) | **Master guardrails.** Universal engineering rules, Expo/RN rules, UI styling rules, navigation & state patterns, data-layer pattern, verification gates, agent workflow. Start here. |
| [`docs/traps.md`](docs/traps.md) | **Read before debugging.** Traps actually encountered and their verified fixes — silent styling failures, navigation context duplicates, build/toolchain issues, date shifts. Add new traps here when fixed. |
| [`docs/expo-react-native.md`](docs/expo-react-native.md) | Detailed Expo & React Native architecture rules: Expo Router, CNG, native modules, `'use dom'`, modern SDK APIs, date/timezone safety, library stack, layout & accessibility, performance. |
| [`docs/ui-styling.md`](docs/ui-styling.md) | Tailwind-classFirst styling with NativeWind: why className over StyleSheet, NativeWind vs Uniwind, setup, design-token single-source pattern, third-party component registration. |
| [`docs/ux-patterns.md`](docs/ux-patterns.md) | Standard UX flows and navigation patterns: list → detail → form, pickers as real screens, root-stack modals, anti-patterns to avoid. |
| [`docs/data-layer.md`](docs/data-layer.md) | Frontend/backend decoupling: async repository interfaces, Zustand store layout, swapping in persistent storage (Supabase / SQLite) later. |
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
