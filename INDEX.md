# dev-dna — Index

> Global engineering & design guardrails for AI coding agents.
> Start here to find any document in this repo.

## Reading order

1. **[`AGENTS.md`](AGENTS.md)** — the binding rules. Agents read this at
   session start; humans skim §8 (DO/DON'T quick reference) first.
2. **[`docs/INDEX.md`](docs/INDEX.md)** — map of the detailed docs; jump
   to the one matching your task.
3. **[`docs/traps.md`](docs/traps.md)** — before debugging anything
   silent or bizarre, scan the traps (symptom → root cause → fix).
4. **[`templates/INDEX.md`](templates/INDEX.md)** — when starting a new
   project or writing project docs.

## Repo map

| Path | What it is |
|---|---|
| [`AGENTS.md`](AGENTS.md) | Binding guardrails — condensed rules, version + changelog |
| [`README.md`](README.md) | How to use this repo inside a project |
| [`INDEX.md`](INDEX.md) | This file — repo map + reading order |
| [`docs/`](docs/INDEX.md) | Detailed rules by topic (8 docs + index) |
| [`templates/`](templates/INDEX.md) | Copy-paste starters for new projects (3 templates + index) |

## Docs at a glance

| Doc | Read it when… |
|---|---|
| [app-architecture.md](docs/app-architecture.md) | Starting a new Flutter app with persistence — the DEFAULT monorepo pattern (`engine/` + `app/` + `lib/ui/`) |
| [flutter.md](docs/flutter.md) | Any Flutter task — navigation, state, performance, layout (mobile + desktop), imports & barrels |
| [ui-styling.md](docs/ui-styling.md) | Styling or theming UI — design tokens, dark mode, components, typography |
| [ux-patterns.md](docs/ux-patterns.md) | Designing flows — forms, pickers, cross-screen results, FAB patterns |
| [data-layer.md](docs/data-layer.md) | The app is simpler than the monorepo — single-package data layer |
| [device-automation.md](docs/device-automation.md) | Driving a running app on a real device from an agent session (see/tap/screenshot) |
| [mockup-workflow.md](docs/mockup-workflow.md) | Designing a new app or custom UI — web mockup first, freeze tokens, then generate Flutter |
| [traps.md](docs/traps.md) | Debugging anything silent or bizarre — 11 documented traps |

## Templates at a glance

| Template | Use it for… |
|---|---|
| [project-scaffold.md](templates/project-scaffold.md) | Scaffolding a new Flutter app — full checklist, follow top to bottom |
| [guidelines.template.md](templates/guidelines.template.md) | Writing a new project's own AGENTS.md / guidelines doc |
| [specs.template.md](templates/specs.template.md) | Writing a client-facing app specification |

---

*Each fact lives in ONE place — this index only points, never copies
rule text. Bump the version in `AGENTS.md` when rules change.*
