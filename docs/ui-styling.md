# UI Styling — Tailwind-classFirst with NativeWind

Companion to `AGENTS.md` Section 3. Binding rules for styling in any
Expo / React Native project.

---

## 1. Why className over StyleSheet

Tailwind-style `className` utilities are dramatically better for designing UI
with AI agents than standard React Native `StyleSheet` objects:

- AI models are heavily trained on web Tailwind CSS — they write className
  strings faster and make fewer layout mistakes.
- Design systems copy-paste directly from web React prototypes into Expo.
- Spacing and color consistency is enforced by the Tailwind config, not by
  agent discipline across hundreds of style objects.

Pure `StyleSheet` avoids extra dependencies, but agents burn more tokens
writing separate style objects at the bottom of every file and struggle to
keep spacing and colors consistent across screens.

## 2. NativeWind vs Uniwind

| Feature | NativeWind (v4) | Uniwind (by Unistyles team) |
|---|---|---|
| AI familiarity | Highest — huge training footprint; Expo has official Tailwind setup skills | High — identical Tailwind v4 className syntax, newer |
| Component ecosystem | Mature docs & tooling. UI kits exist but are **not adopted** — components are custom-built (see §8) | Growing |
| Performance | CssInterop wrapper around RN views; can feel heavier on very large lists | Build-time style computation, zero component wrapping; faster runtime theme switching |
| Theming & dark mode | `vars()` in JS or CSS variables | Native Tailwind v4 `@theme` and `@variant` blocks in global.css |
| Licensing | 100% free & open source | Free MIT core (JS engine), paid Pro tier for C++ Nitro engine |

**Default pick: NativeWind v4 stable.** Smoothest, lowest-friction AI
workflow — Expo's official Tailwind setup skills and docs assume
NativeWind, so agents hit fewer configuration bugs. Consider Uniwind only if
you specifically need Tailwind v4 CSS theming (`@variant` blocks) or faster
dynamic theme switching. Both use the same className strings, so UI code is
portable between them.

**Version pinning:** use NativeWind **v4 stable** (e.g. `4.2.x`). v5 is
release-candidate only — do not adopt RCs without explicit user approval and
an SDK-compatibility check against the project's Expo SDK.

## 3. Setup checklist (NativeWind v4)

1. Install: `npx expo install nativewind react-native-worklets` and
   `npm i -D tailwindcss@^3.4` (v4 pairs with Tailwind v3; `react-native-worklets`
   is required alongside Reanimated 4).
2. `tailwind.config.js` — content globs cover `src/**/*.{js,jsx,ts,tsx}`,
   `presets: [require('nativewind/preset')]`, theme tokens mapped under
   `theme.extend` (see §4).
3. `babel.config.js` — `jsxImportSource: 'nativewind'` and the
   `nativewind/babel` preset.
4. `metro.config.js` — wrap with `withNativeWind(config, { input: './global.css' })`.
5. `global.css` — `@tailwind base; @tailwind components; @tailwind utilities;`
   imported once from the root layout.
6. `nativewind-env.d.ts` — `/// <reference types="nativewind/types" />` plus
   `declare module '*.css';` so TypeScript accepts the side-effect CSS import.
7. Verify with a real bundle build (`expo export`) — a type check alone does
   not prove classes compile.

## 4. Design tokens — single source of truth

Colors, spacing, radii, and font sizes must exist in **exactly one place**,
shared by both consumers:

```
tokens.json ──▶ tailwind.config.js   (build-time: bg-surface, p-md, rounded-lg...)
            └─▶ theme/colors.ts      (runtime: typed re-export for inline styles,
                                       icon color props, animated values)
```

- `tailwind.config.js` maps token keys to class names (kebab-case keys for
  multi-word tokens: `surfaceElevated` → `surface-elevated` → `bg-surface-elevated`).
- `colors.ts` re-exports the same JSON with types, so inline styles and icon
  `color` props read from the identical values.
- **Never** maintain a second, hand-copied palette in the Tailwind config —
  the two will drift.

## 5. Conventions — what goes in className vs inline style

| Goes in `className` | Stays in inline `style` / props |
|---|---|
| All static layout: flex, padding, margin, gap, borders, radii, background & text colors from tokens, font sizes/weights, text transforms | — (pressed feedback goes in `className` as `active:` variants, see §7) |
| Static arbitrary values: `rounded-[25%]`, `w-[52px]`, `tracking-[-0.5px]` | Animated values (`Animated.View` interpolations) |
| Text decoration: `line-through`, `underline` — **confirmed working** via className on `<Text>` (device-verified, NativeWind 4.2 / css-interop 0.2) | |
| Conditional static variants via ternary of full class strings | Per-record dynamic colors (e.g. `customer.color + '20'`) |
| `contentContainerClassName` for ScrollView/FlatList content | Layout constants shared with JS logic (e.g. a `TAB_BAR_CLEARANCE` export) — **plain object style only, never a function** |
| | Platform-specific shadows (`Platform.select`) and icon `color` props |
| | **Shadows** — css-interop cannot compile them (drops offset/opacity; `elevation`/`boxShadow` not compilable at all). Plain object `style` with RN's `boxShadow` string, values from `tokens.json` (traps.md #5) |
| | **Gradients** — impossible via className (RN platform ceiling, not a bug). Native component (`expo-linear-gradient`) inside a shared wrapper component (traps.md #15) |

Rationale: classes are compile-time static; anything that changes at runtime
or comes from data must stay in JS. Plain-object inline styles merge with
(and win over) classes — but see §7 for the function-style trap.

**The className boundary (mental model):** css-interop compiles classes
into RN style props — only what exists as an RN style prop is expressible.
className = layout, spacing, typography, flat colors (the 95%). Plain
object styles + tokens = shadows and dynamic values. Native components =
gradients, blur, camera, exotic visuals. Reanimated = animations. When a
class silently does nothing, check traps.md before assuming your syntax
is wrong.

## 6. Third-party components — cssInterop registration

NativeWind v4 only auto-processes `className` on **React Native core**
components. Third-party components (e.g. `SafeAreaView` from
`react-native-safe-area-context`, `BlurView` from `expo-blur`) **silently
ignore** `className` unless registered. This fails at *runtime*, not at build
time — bundle builds and type checks both pass.

Register them once, for side effects, imported by the root layout:

```ts
// theme/interop.ts
import { cssInterop } from 'nativewind';
import { SafeAreaView } from 'react-native-safe-area-context';
import { BlurView } from 'expo-blur';

cssInterop(SafeAreaView, { className: 'style' });
cssInterop(BlurView, { className: 'style' });
```

**Rule:** any new third-party component that receives a `className` must be
added to this registry in the same PR. After styling-system changes, verify
visually on a device — silent failures are invisible to `tsc` and `expo export`.

## 7. Known gotchas (v4.2.x)

Quick list — full stories with root causes: [traps.md](traps.md) #1–5, #15.

- **Shadow utilities (`shadow-*`) silently produce broken shadows** — the parser keeps only color+radius and drops offset/opacity; `elevation`/`boxShadow` are not compilable properties. Use plain object `boxShadow` style props with values from tokens. (traps.md #5)
- **Gradient classes compile to nothing** — RN platform ceiling, not a css-interop bug; no engine can fix it. Use `expo-linear-gradient` in a shared component. (traps.md #15)

- `ImageBackground` deprecation warning on newer RN — harmless; prefer `expo-image`.
- rem-string `borderRadius` bug fixed in 4.2.7 — stay on ≥ 4.2.7; pin v4 stable, never RCs without an SDK check.
- Duplicate `className` JSX attribute = syntax error — use `contentContainerClassName` for scroll content.
- `TS2882` side-effect CSS import error — add `declare module '*.css';` to `nativewind-env.d.ts`.
- **Function-valued `style` props are silently dropped when `className` is present** — breaks positions and pressed states with no build/type error. Fix pattern: `active:` variants for pressed feedback, plain object styles for dynamic constants, className ternaries for conditional states. Never write `style={({ pressed }) => ...}` alongside `className`. (Story + source-level root cause: [traps.md #1](traps.md).)

## 8. Custom components — no shadcn-style UI kits

Projects following these docs **design their own component library** on top of
NativeWind primitives (`View`, `Text`, `Pressable` + `className`). Do **not**
adopt pre-styled UI kits — `react-native-reusables` (shadcn port),
`react-native-paper`, `gluestack`, `native-base`, or similar:

- Kit components carry someone else's design language — overriding them
  fights the kit instead of expressing the project's own design tokens.
- Custom components keep the file-and-widget hygiene rules enforceable: one
  widget per file, tokens centralized, styling fully owned by the project.
- When a pattern repeats (buttons, inputs, cards, badges, search bars),
  extract it as a **project-owned** component in `components/` — styled from
  the project's tokens, never from a kit's defaults.
- Primitives live in `components/ui/` with clean **`variant`/`size` props**
  (`AppButton`, `AppCard`, `AppText`, `AppInput`, `AppBadge`) — never repeat
  long class strings across screens.
- **Read the project's design language doc (e.g. `DESIGN.md`) and tokens
  before creating or changing UI.**
- **Colors only via token classes** — raw hex is banned everywhere,
  including inside arbitrary values (`bg-[#4CA77A]`). One-off non-color
  arbitrary values (`rounded-[25%]`, `w-[52px]`) are acceptable.
