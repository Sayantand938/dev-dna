# UI Styling — Flutter Native

Companion to `AGENTS.md` Section 3. Binding rules for styling in any
Flutter project.

---

## Contents

- [1. Flutter's styling system](#1-flutters-styling-system)
- [2. Design tokens — single source of truth](#2-design-tokens--single-source-of-truth)
- [3. Dark mode](#3-dark-mode)
- [4. Custom components — no UI kits](#4-custom-components--no-ui-kits)
- [5. Shadows & gradients](#5-shadows--gradients)
- [6. Typography](#6-typography)
- [7. Anti-patterns](#7-anti-patterns)

## 1. Flutter's styling system

Flutter doesn't use CSS or className utilities. Styling is done through:

- **`ThemeData`** — app-wide colors, text themes, component themes
- **`BoxDecoration`** — container backgrounds, borders, shadows, gradients
- **`TextStyle`** — font family, size, weight, color, decoration
- **`EdgeInsets`** — padding and margin
- **Widget composition** — `Padding`, `Container`, `SizedBox`, `Flexible`

There is no className system. Flutter's widget composition IS the styling
system. This is a feature, not a limitation — it's type-safe, toolable, and
hot-reloadable.

## 2. Design tokens — single source of truth

Colors, spacing, radii, and font sizes must exist in **exactly one place**:

```
lib/ui/theme/
├── app_colors.dart      ← all color constants
├── app_theme.dart       ← ThemeData built from AppColors + component
│                          themes (button padding/radius live HERE)
├── app_layout.dart      ← width limits (content/dialog max-width)
├── app_spacing.dart     ← padding/margin constants (optional)
└── theme.dart           ← barrel — other directories import this
```

- `AppColors` holds every color as a `static const Color`.
- `AppTheme` builds `ThemeData` from `AppColors` — both light and dark.
- Widgets read colors via `AppColors.xxx` or `Theme.of(context).colorScheme.xxx`.
- **Never** hardcode `Color(0xFF...)` inline in widget build methods.
- **Interactive metrics are tokens too** — button padding/radius go in
  `AppTheme`'s component themes (`filledButtonTheme`,
  `outlinedButtonTheme`, …), content and dialog max-widths in
  `app_layout.dart`. Screens override **colors** per-widget, never layout
  metrics — a one-line change in the token file restyles the whole app.
- **App-wide behavior lives in one central place** — e.g. the page
  transition animation in a single route class (`ui/app_page_route.dart`)
  used at every navigation call site, not configured per screen.

Example:
```dart
// app_colors.dart
abstract final class AppColors {
  static const Color oledBlack = Color(0xFF000000);
  static const Color surfaceCard = Color(0xFF1A1A1A);
  static const Color statNew = Colors.blue;
  // ... all colors here
}

// In a widget:
Container(
  decoration: BoxDecoration(
    color: AppColors.surfaceCard,  // ✅ token reference
    borderRadius: BorderRadius.circular(16),
  ),
)

// NOT:
Container(
  decoration: BoxDecoration(
    color: Color(0xFF1A1A1A),  // ❌ hardcoded hex
  ),
)
```

## 3. Dark mode

- Define both light and dark `ThemeData` in `AppTheme`.
- Use `Theme.of(context).brightness` or `Theme.of(context).colorScheme` to
  read the correct colors at build time.
- Never hardcode light/dark colors in widgets — let the theme handle it.
- For OLED dark mode, set `scaffoldBackgroundColor: Colors.black` and use
  near-black surface colors (`#0A0A0A`, `#1A1A1A`) for cards.

## 4. Custom components — no UI kits

Projects following these docs **design their own component library** on top
of Flutter primitives (`Container`, `Text`, `InkWell`, `Padding`). Do **not**
adopt pre-styled UI kits — the project owns its component library and design
language.

- When a pattern repeats (buttons, inputs, cards, badges, search bars),
  extract it as a **project-owned** widget in `lib/ui/widgets/` (or
  `lib/components/` for single-package apps).
- Primitives get clean **`variant`/`size` props** — never repeat long
  decoration chains across screens.
- **Read the project's design language doc and tokens before creating UI.**

Example primitive:
```dart
class AppCard extends StatelessWidget {
  final Widget child;
  final EdgeInsetsGeometry? padding;
  final double? radius;

  const AppCard({super.key, required this.child, this.padding, this.radius});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: padding ?? const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: AppColors.surfaceCard,
        borderRadius: BorderRadius.circular(radius ?? 16),
        boxShadow: [AppShadows.card],  // centralized shadow
      ),
      child: child,
    );
  }
}
```

## 5. Shadows & gradients

- **Shadows:** use `BoxShadow` in `BoxDecoration.boxShadow`. Centralize
  shadow definitions as constants (e.g. `AppShadows.card`, `AppShadows.fab`).
- **Gradients:** use `LinearGradient` / `RadialGradient` in
  `BoxDecoration.gradient`. Centralize gradient color stops in `AppColors`.
- Both are first-class in Flutter — no platform ceiling like RN.

## 6. Typography

- Define text styles in `AppTheme.textTheme` or as `AppText` constants.
- Use `Theme.of(context).textTheme.headlineSmall` etc. for semantic styles.
- For custom fonts: bundle TTFs in `pubspec.yaml`, one file per weight.
  Reference via `fontFamily` — **not** `fontWeight` (Flutter maps weights
  to separate font files, unlike RN where `fontWeight` is silently ignored
  for custom fonts).

## 7. Anti-patterns

| Anti-pattern | Standard replacement |
|---|---|
| Hardcoded `Color(0xFF...)` in build methods | `AppColors.xxx` token reference |
| Long `BoxDecoration` chains inline | Extract `AppCard` / `AppButton` widget |
| `fontWeight` for custom font weights | Separate TTF per weight, reference via `fontFamily` |
| Per-screen magic padding numbers | `AppSpacing` constants |
| Light/dark colors hardcoded in widgets | `Theme.of(context)` / `AppTheme` |
