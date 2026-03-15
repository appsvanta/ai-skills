# Theme System Reference

## Structure

```
core/theme/
├── app_theme.dart       # Main entry — static helpers + light/dark ThemeData
├── app_colors.dart      # AppColors (ThemeExtension, auto light/dark)
├── app_typography.dart   # AppTypography singleton (Inter font styles)
└── app_spacing.dart      # AppSpacing singleton (spacing, radii, sizes)
```

## Accessing Theme — The `AppTheme` Pattern

Always use the three `AppTheme` static helpers to access design tokens. Import only `app_theme.dart` (it re-exports the other files).

```dart
import '../../../../../core/theme/app_theme.dart';

@override
Widget build(BuildContext context) {
  final colors = AppTheme.colors(context);
  final spacing = AppTheme.spacing(context);
  final typography = AppTheme.typography(context);

  return Container(
    color: colors.surface,
    padding: EdgeInsets.symmetric(horizontal: spacing.lg),
    child: Text(
      'Title',
      style: typography.titleLarge.copyWith(
        color: colors.textPrimary,
      ),
    ),
  );
}
```

## Colors (`AppColors`)

`AppColors` is a `ThemeExtension` — it resolves light/dark automatically based on the active theme. Access via `AppTheme.colors(context)`.

### Available Properties

```dart
final colors = AppTheme.colors(context);

// Brand
colors.primary
colors.accent
colors.warning

// Background & Surface
colors.background
colors.surface
colors.surfaceVariant      // Cards, elevated containers

// Text
colors.textPrimary
colors.textSecondary
colors.textTertiary
colors.textOnSurface       // Body text on cards/surfaces

// Muted
colors.brandMuted

// Borders
colors.border
colors.borderSubtle        // Softer card borders

// State
colors.error
colors.success
colors.info

// Decorative
colors.accentBlue

// Utility
colors.overlay
colors.divider
colors.track               // Progress tracks, subtle separators
```

## Typography (`AppTypography`)

Singleton accessed via `AppTheme.typography(context)`. Based on Inter font (Google Fonts). Styles have **no color** — always apply color via `.copyWith(color: colors.xxx)`.

### Available Styles

```dart
final typography = AppTheme.typography(context);

// Display — Large headings (32px, 28px)
typography.displayLarge
typography.displayMedium

// Headline — Section headers (24px, 20px, 18px)
typography.headlineLarge
typography.headlineMedium
typography.headlineSmall

// Title — Card titles, section headers (18px, 16px, 14px)
typography.titleLarge
typography.titleMedium
typography.titleSmall

// Body — Main content (16px, 14px, 12px)
typography.bodyLarge
typography.bodyMedium
typography.bodySmall

// Label — Buttons, badges (16px, 14px, 12px)
typography.labelLarge
typography.labelMedium
typography.labelSmall

// Special
typography.caption         // 11px
typography.captionBold     // 11px bold
typography.overline        // 12px, wide letter-spacing
```

### Applying Color to Text

```dart
Text(
  'Section Title',
  style: typography.titleLarge.copyWith(
    fontWeight: FontWeight.w700,
    color: colors.textPrimary,
  ),
)

Text(
  'Secondary info',
  style: typography.bodyMedium.copyWith(
    color: colors.textSecondary,
  ),
)
```

## Spacing (`AppSpacing`)

Singleton accessed via `AppTheme.spacing(context)`. Based on a 4px grid.

### Spacing Scale

```dart
final spacing = AppTheme.spacing(context);

spacing.xs    // 4.0
spacing.sm    // 8.0
spacing.md    // 12.0
spacing.lg    // 16.0
spacing.xl    // 24.0
spacing.xxl   // 32.0
spacing.xxxl  // 48.0
```

### EdgeInsets Presets

```dart
spacing.paddingXS           // EdgeInsets.all(4.0)
spacing.paddingSM           // EdgeInsets.all(8.0)
spacing.paddingMD           // EdgeInsets.all(12.0)
spacing.paddingLG           // EdgeInsets.all(16.0)
spacing.paddingXL           // EdgeInsets.all(24.0)
spacing.paddingXXL          // EdgeInsets.all(32.0)

spacing.paddingHorizontalLG // EdgeInsets.symmetric(horizontal: 16.0)
spacing.paddingHorizontalXL // EdgeInsets.symmetric(horizontal: 24.0)
spacing.paddingVerticalLG   // EdgeInsets.symmetric(vertical: 16.0)
spacing.paddingVerticalXL   // EdgeInsets.symmetric(vertical: 24.0)
```

### Border Radius

```dart
spacing.borderRadiusXS      // 4.0
spacing.borderRadiusSM      // 8.0
spacing.borderRadiusMD      // 12.0
spacing.borderRadiusLG      // 16.0
spacing.borderRadiusXL      // 24.0
spacing.borderRadiusFull    // 9999.0

// Component-specific
spacing.buttonRadius        // 12.0
spacing.cardRadius          // 16.0
spacing.inputRadius         // 12.0
spacing.sheetRadius         // 24.0
```

### Icon & Component Sizes

```dart
spacing.iconXS              // 16.0
spacing.iconSM              // 20.0
spacing.iconMD              // 24.0
spacing.iconLG              // 32.0
spacing.iconXL              // 48.0

spacing.buttonHeightSM      // 48.0
spacing.buttonHeightMD      // 56.0
spacing.inputHeight         // 56.0
spacing.appBarHeight        // 56.0
```

## Dark Mode

Configured in `app.dart`:

```dart
MaterialApp.router(
  theme: AppTheme.lightTheme,
  darkTheme: AppTheme.darkTheme,
  themeMode: ThemeMode.system,
  ...
)
```

`AppColors` is registered as a `ThemeExtension`, so `AppTheme.colors(context)` automatically returns light or dark colors — no manual `isDark` checks needed.

## Best Practices

### Do

```dart
final colors = AppTheme.colors(context);
final spacing = AppTheme.spacing(context);
final typography = AppTheme.typography(context);

Container(
  color: colors.surface,
  padding: EdgeInsets.symmetric(horizontal: spacing.lg),
  child: Text(
    'Hello',
    style: typography.bodyMedium.copyWith(
      color: colors.textPrimary,
    ),
  ),
)
```

### Don't

```dart
// Don't use raw Theme.of(context) — use AppTheme helpers
final colorScheme = Theme.of(context).colorScheme;

// Don't use static AppSpacing/AppColors constants directly
AppSpacing.paddingMD  // wrong — use AppTheme.spacing(context).paddingMD
AppColors.primary     // wrong — use AppTheme.colors(context).primary

// Don't hardcode values
Container(
  color: Color(0xFFFF0000),    // Hardcoded color
  padding: EdgeInsets.all(16), // Magic number
  child: Text(
    'Hello',
    style: TextStyle(fontSize: 16), // Not from theme
  ),
)
```
