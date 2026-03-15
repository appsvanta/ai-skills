# Routing Reference

## Router Setup

The router is configured in `router/app_router.dart`:

```dart
final goRouterProvider = Provider<GoRouter>((ref) {
  return GoRouter(
    initialLocation: RouteNames.splash,
    routes: getRoutes(),
    redirect: (context, state) {
      // Auth redirect logic - see session.md for details
      return null;
    },
  );
});
```

## Adding Routes

### Step 1: Add Route Name

```dart
// router/route_names.dart
class RouteNames {
  static const String myScreen = '/my-screen';
  static const String detail = '/detail/:id';      // Path parameter
  static const String search = '/search';           // Query parameters
}
```

### Step 2: Define Route

```dart
// router/routes.dart
List<RouteBase> getRoutes() {
  return [
    GoRoute(
      path: RouteNames.myScreen,
      builder: (context, state) => const MyScreen(),
    ),
    GoRoute(
      path: RouteNames.detail,
      builder: (context, state) {
        final id = state.pathParameters['id']!;
        return DetailScreen(id: id);
      },
    ),
    GoRoute(
      path: RouteNames.search,
      builder: (context, state) {
        final query = state.uri.queryParameters['q'];
        return SearchScreen(initialQuery: query);
      },
    ),
  ];
}
```

## Type-Safe Navigation Extensions

Each screen folder has up to 3 files. The **navigation file** is the public entry point — it imports and re-exports the screen and args files. External code (including `routes.dart`) imports the navigation file only.

### Without Arguments

```dart
// <screen_name>_navigation.dart — exports screen
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../../router/route_names.dart';
import '<screen_name>_screen.dart';

export '<screen_name>_screen.dart';

extension MyScreenNavigation on MyScreen {
  static void go(BuildContext context) {
    context.go(RouteNames.myScreen);
  }

  static void push(BuildContext context) {
    context.push(RouteNames.myScreen);
  }
}
```

### With Arguments (Map-Based Serialization)

Args live in a **separate file** (`<screen_name>_screen_args.dart`) with `toMap()`/`fromMap()` methods. Args are always serialized to `Map<String, dynamic>` when passed via GoRouter `extra`, and deserialized back in `routes.dart`.

**Screen args file** — standalone, no imports from screen or navigation:

```dart
// <screen_name>_screen_args.dart
class MyScreenArgs {
  final String title;
  final int count;

  const MyScreenArgs({required this.title, required this.count});

  factory MyScreenArgs.fromMap(Map<String, dynamic> map) {
    return MyScreenArgs(
      title: map['title'] as String,
      count: map['count'] as int,
    );
  }

  Map<String, dynamic> toMap() => {'title': title, 'count': count};
}
```

**Screen file** — imports args file:

```dart
// <screen_name>_screen.dart
import '<screen_name>_screen_args.dart';

class MyScreen extends ConsumerStatefulWidget {
  final MyScreenArgs? args;
  const MyScreen({super.key, this.args});
  // ...
}
```

**Navigation file** — imports and exports both screen + args. Takes **individual named parameters** (not the args object), constructs args internally, and passes `.toMap()` as `extra`:

```dart
// <screen_name>_navigation.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../../router/route_names.dart';
import '<screen_name>_screen.dart';
import '<screen_name>_screen_args.dart';

export '<screen_name>_screen.dart';
export '<screen_name>_screen_args.dart';

extension MyScreenNavigation on MyScreen {
  static void go(
    BuildContext context, {
    required String title,
    required int count,
  }) {
    context.go(
      RouteNames.myScreen,
      extra: MyScreenArgs(title: title, count: count).toMap(),
    );
  }

  static void push(
    BuildContext context, {
    required String title,
    required int count,
  }) {
    context.push(
      RouteNames.myScreen,
      extra: MyScreenArgs(title: title, count: count).toMap(),
    );
  }
}
```

**Route in routes.dart** — imports the navigation file, casts extra as `Map<String, dynamic>?`, and deserializes with `.fromMap()`:

```dart
// routes.dart — import the navigation file (re-exports screen + args)
import '../features/<feature>/presentation/screens/<screen_name>/<screen_name>_navigation.dart';

GoRoute(
  path: RouteNames.myScreen,
  builder: (context, state) {
    final args = state.extra as Map<String, dynamic>?;
    return MyScreen(args: MyScreenArgs.fromMap(args!));
  },
),
```

**Dependency graph** (no cycles):
```
<screen_name>_screen_args.dart   (standalone leaf)
       ↑              ↑
       |              |
  screen.dart   navigation.dart  ← exports both screen + args
                      ↑
                      |
                 routes.dart     ← imports navigation file only
```

### Usage

```dart
// Without args
MyScreenNavigation.go(context);
MyScreenNavigation.push(context);

// With args — pass individual named parameters
MyScreenNavigation.go(context, title: 'Hello', count: 42);
MyScreenNavigation.push(context, title: 'Hello', count: 42);

// Go back
context.pop();
context.pop(result);  // With result
```

## Path Parameters

```dart
// Navigate
context.go('/detail/${user.id}');

// Access in route
final id = state.pathParameters['id']!;
```

## Query Parameters

```dart
// Navigate
context.go('/search?q=flutter&page=1');

// Access in route
final query = state.uri.queryParameters['q'];
final page = state.uri.queryParameters['page'];
```

## Nested Routes (ShellRoute)

For persistent navigation shells (bottom nav, tabs):

```dart
ShellRoute(
  builder: (context, state, child) => MainShell(child: child),
  routes: [
    GoRoute(
      path: RouteNames.home,
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: RouteNames.profile,
      builder: (context, state) => const ProfileScreen(),
    ),
  ],
)
```

## Route Guards

### Global Redirect

See [session.md](session.md) for auth-based redirect logic.

### Route-Level Guards

```dart
GoRoute(
  path: RouteNames.adminPanel,
  redirect: (context, state) {
    final isAdmin = /* check admin status */;
    if (!isAdmin) return RouteNames.home;
    return null;
  },
  builder: (context, state) => const AdminPanel(),
)
```

## Deep Linking

GoRouter handles deep links automatically:

```dart
// URL: myapp://detail/123
GoRoute(
  path: '/detail/:id',
  builder: (context, state) {
    final id = state.pathParameters['id']!;
    return DetailScreen(id: id);
  },
)
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Route not found | Verify path matches exactly in route_names.dart |
| Redirect loop | Check redirect logic conditions |
| Pop not working | Ensure there's a route to pop to |
| Extra data null | Verify extra was passed during navigation |
