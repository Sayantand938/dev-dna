# docs/ — Index

> Detailed rules by topic. Condensed binding versions live in
> [../AGENTS.md](../AGENTS.md); war stories in [traps.md](traps.md).
> Repo map: [../INDEX.md](../INDEX.md).

| File | Covers | Read it when… |
|---|---|---|
| [app-architecture.md](app-architecture.md) | Domain-driven repository pattern: monorepo `engine/` + `app/`, the `lib/ui/` layer, layer responsibilities, data flow, hard rules, scaffolding | Starting any new Flutter app with persistence — this is the DEFAULT architecture |
| [flutter.md](flutter.md) | Flutter rules: navigation (§1), state management (§3), performance (§4), layout mobile + desktop (§7), imports & barrels (§8), library stack (§6) | Any Flutter coding task |
| [ui-styling.md](ui-styling.md) | Flutter-native styling: design tokens incl. interactive metrics (§2), dark mode (§3), custom components (§4), typography (§6), anti-patterns (§7) | Styling or theming any UI |
| [ux-patterns.md](ux-patterns.md) | Proven UX flows: standard module flow, forms & pickers, cross-screen results, FAB patterns, anti-patterns | Designing screens and navigation flows |
| [data-layer.md](data-layer.md) | Simpler data-layer pattern for single-package apps (no engine split) | The app doesn't justify the monorepo |
| [device-automation.md](device-automation.md) | Driving a running Flutter app on a real Android device from an agent session (Marionette MCP lanes) | You need to see, tap, type into, or screenshot the running app |
| [mockup-workflow.md](mockup-workflow.md) | Mockup-first design workflow: Vite+React+Tailwind mockup → design-tokens.json + agent-readable docs → Flutter generation | Starting a new app or major feature with custom UI — design in a web mockup first, then generate Flutter from the frozen spec |
| [traps.md](traps.md) | 59 documented traps — symptom → root cause → fix (shell, async, data, web, hot reload, Flutter UI, desktop) | Debugging anything silent, bizarre, or "it worked before" |

---

*Each fact lives in ONE place — this index only points; never copy rule
text between files. Add new docs here the moment they're created.*
