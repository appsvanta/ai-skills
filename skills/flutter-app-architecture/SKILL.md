---
name: flutter-app-architecture
description: >
  Flutter mobile app architecture guide. Trigger on: creating/designing screens, navigation, adding features, state management, API integration, routing, or architecture questions.
---

# Flutter App Architecture Guide

Mobile app reside in `apps/mobile` directory.

## Project Structure

```
lib/
├── main.dart                 # App entry, ProviderScope init
├── app.dart                  # MaterialApp.router, theme, router wiring
├── core/                     # Cross-cutting utilities
│   ├── constants/            # API, app constants, strings
│   ├── network/              # Dio client, ApiResponse, interceptors
│   ├── theme/                # AppTheme, colors, typography, spacing
│   ├── auth/                 # Session management (sessionIdProvider)
│   └── providers/            # Core providers (SharedPreferences, etc.)
├── router/                   # GoRouter configuration
├── shared/widgets/           # Reusable UI components
├── data/                     # Shared data layer
│   ├── models/               # Plain Dart models (manual JSON)
│   └── repositories/         # Repository interfaces and implementations
│       ├── repo_provider.dart # Central file for ALL repository Riverpod providers
│       └── <repo>/           # One folder per repository (interface + impl only)
└── features/<feature>/       # Feature modules
    ├── presentation/
    │   ├── screens/<screen_name>/
    │   │   ├── <screen_name>_screen.dart
    │   │   ├── <screen_name>_screen_args.dart   # If screen takes args
    │   │   └── <screen_name>_navigation.dart
    │   └── widgets/
    └── providers/
        ├── <feature>_controller.dart
        └── <feature>_provider.dart
```

## Dependency Direction

```
UI (Screens, Widgets)
        ↓
Providers (Controllers, State)
        ↓
Repositories (Data access)
        ↓
Core (Utilities, Network, Theme)
```

**Rule**: Dependencies flow downward only. Core never depends on features.

## Quick Decision Trees

### State Management: Riverpod vs setState

```
Shared across widgets? ──Yes──> Riverpod
        │
       No
        │
Async operations (API)? ──Yes──> Riverpod (AsyncNotifier)
        │
       No
        │
Simple UI state? ──Yes──> setState
```

### Provider Type Selection

```
Static/injected dependency? ──Yes──> Provider
        │
       No
        │
Synchronous mutable state? ──Yes──> NotifierProvider
        │
       No
        │
Async state (API calls)? ──Yes──> AsyncNotifierProvider
```

### Widget Type Selection

```
Needs Riverpod state? ──Yes──> ConsumerWidget / ConsumerStatefulWidget
        │
       No
        │
Needs local mutable state? ──Yes──> StatefulWidget
        │
       No
        │
StatelessWidget
```

## Repository Pattern

Repositories follow a **split pattern**: interface + implementation in their own folder, provider wired centrally.

```
data/repositories/
├── repo_provider.dart          # ALL repository providers live here
├── auth/
│   ├── auth_repository.dart       # Abstract interface
│   └── auth_repository_impl.dart  # Implementation (no provider here)
├── receipt/
│   ├── receipt_repository.dart
│   └── receipt_repository_impl.dart
└── ...
```

**Rules**:
- `*_repository.dart` — abstract class defining the contract
- `*_repository_impl.dart` — concrete class implementing it (only Dio + logic, NO provider)
- `repo_provider.dart` — single file that imports all impls and exposes all `Provider<XRepository>` instances
- When adding a new repository, add its provider to `repo_provider.dart`
- Consumers import `repo_provider.dart` to access any repository provider (never import `*_impl.dart` for providers)

## Feature Implementation Checklist

```
- [ ] 1. Plan structure under features/<feature>/
- [ ] 2. Create data model in data/models/ (if needed)
- [ ] 3. Create repository interface and implementation (if API)
- [ ] 4. Register repository provider in data/repositories/repo_provider.dart
- [ ] 5. Create controller (AsyncNotifier/Notifier)
- [ ] 6. Wire controller to provider
- [ ] 7. Create screen folder with screen file
- [ ] 8. Create screen args file (if screen takes args)
- [ ] 9. Add route in router/routes.dart
- [ ] 10. Create navigation extension file
- [ ] 11. Test navigation with MyScreenNavigation.go(context)
```

## Navigation Quick Reference

- **Without args**: `MyScreenNavigation.go(context)` / `.push(context)`
- **With args**: `MyScreenNavigation.go(context, title: 'Hello', count: 42)` — pass individual named parameters, not the args object
- **Navigation file** (`_navigation.dart`): The public entry point — imports and `export`s both the screen and args files. `routes.dart` imports this file only.
- **Args serialization**: Navigation calls `.toMap()` before passing as `extra`; `routes.dart` casts extra as `Map<String, dynamic>?` and calls `ScreenArgs.fromMap(args!)`
- **Args file**: Always define `MyScreenArgs` in a separate `<screen_name>_screen_args.dart` file with `toMap()`/`fromMap()` — never inside the screen or navigation file
- **Go back**: `context.pop()`

## Theme Quick Reference

Access via `AppTheme` helpers (import `app_theme.dart`):

```dart
final colors = AppTheme.colors(context);     // AppColors (ThemeExtension)
final typography = AppTheme.typography(context); // AppTypography
final spacing = AppTheme.spacing(context);    // AppSpacing
```

- Colors: `colors.primary`, `colors.textPrimary`, `colors.background`
- Typography: `typography.titleLarge`, `typography.bodyMedium`
- Spacing: `spacing.lg`, `spacing.paddingLG`, `spacing.borderRadiusMD`

## Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Files | snake_case | `user_repository.dart` |
| Classes | PascalCase | `UserRepository` |
| Variables | camelCase | `sessionId` |
| Providers | `<name>Provider` | `authProvider` |
| Controllers | `<Feature>Controller` | `AuthController` |
| Routes | kebab-case | `/profile-setup` |

## Common Troubleshooting

| Issue | Solution |
|-------|----------|
| Provider not found | Verify ProviderScope wraps app in main.dart |
| State not updating | Use `ref.watch()` in build, not `ref.read()` |
| Navigation not working | Check route names match, context inside MaterialApp.router |
| API errors unhandled | Wrap Dio calls in try-catch, return `ApiResponse.fromException(e)` |

## Reference Files

| Topic | File | Use When |
|-------|------|----------|
| Riverpod | [riverpod.md](references/riverpod.md) | Provider types, reading providers, state updates |
| Networking | [networking.md](references/networking.md) | Dio setup, ApiResponse, HTTP requests |
| Routing | [routing.md](references/routing.md) | GoRouter setup, navigation extensions, route guards |
| Theming | [theming.md](references/theming.md) | Colors, typography, spacing constants |
| Widgets | [widgets.md](references/widgets.md) | Widget types, creating shared/feature widgets |
| Session | [session.md](references/session.md) | Session provider, auth interceptor, auth flow |
| Feature workflow | [feature-workflow.md](references/feature-workflow.md) | Complete step-by-step implementation guide |
