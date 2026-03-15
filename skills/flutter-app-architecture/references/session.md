# Session Handling Reference

## Architecture Overview

Session management uses four components:

1. **SessionStorage** — Persists session ID to SharedPreferences
2. **SessionController / sessionProvider** — Riverpod `Notifier<SessionState>` managing auth lifecycle
3. **Auth Interceptor** — Dio interceptor that attaches `Authorization: Bearer` header
4. **Router Integration** — GoRouter redirect logic driven by `SessionState`

## Session State

```dart
// core/providers/session_provider.dart
enum SessionStatus {
  initial,
  loading,
  authenticated,
  unauthenticated,
  connectionError,
  serverError,
  error,
}

class SessionState {
  final SessionStatus status;
  final User? user;
  final String? error;

  // Named constructors: .initial(), .loading(), .unauthenticated(),
  // .authenticated(user:), .connectionError(msg), .serverError(msg), .error(msg)

  bool get isLoading => status == loading || status == initial;
  bool get isAuthenticated => status == authenticated;
  String? get uid => user?.id;
}
```

## Session Provider

```dart
final sessionProvider = NotifierProvider<SessionController, SessionState>(() {
  return SessionController();
});

class SessionController extends Notifier<SessionState> {
  // Check stored session against backend
  Future<void> verifyAuthentication() async { ... }

  // Anonymous sign-in with device timezone/currency
  Future<String?> signInAnonymously() async { ... }

  // Verify email/phone code
  Future<String?> verifyLogin({required String id, required String code}) async { ... }

  // Clear session and sign out
  Future<void> signOut() async { ... }
}
```

**Error categorization in `verifyAuthentication()`:**
- Network errors (`connection_error`, timeouts) → `connectionError` (session preserved)
- Server errors (5xx) → `serverError` (session preserved)
- Auth errors (401/403) → clears session → `unauthenticated`
- Unknown errors → `connectionError` (session preserved, safe default)

## Auth Interceptor

Embedded in `dioProvider`. Reads session ID directly from `SessionStorage`.

```dart
// core/network/dio_provider.dart
final dioProvider = Provider<Dio>((ref) {
  final dio = Dio(BaseOptions(baseUrl: ApiConstants.baseUrl, ...));
  final sessionStorage = SessionStorage(ref.watch(sharedPreferencesProvider));

  dio.interceptors.add(InterceptorsWrapper(
    onRequest: (options, handler) {
      final sessionId = sessionStorage.getSessionId();
      if (sessionId != null) {
        options.headers['Authorization'] = 'Bearer $sessionId';
      }
      return handler.next(options);
    },
  ));
  return dio;
});
```

## Router Integration

`_AuthNotifier` bridges `sessionProvider` to GoRouter's `refreshListenable`.

```dart
// router/app_router.dart
const _publicRoutes = [splash, welcome, signUp, emailInput, passcodeVerification, connectionError];

redirect: (context, state) {
  final session = ref.read(sessionProvider);
  final isPublicRoute = _publicRoutes.contains(state.matchedLocation);

  if (session.isLoading)                              → splash
  if (session.hasConnectionError || hasServerError)   → connectionError
  if (session.isAuthenticated && isPublicRoute)       → main
  if (session.isUnauthenticated && !isPublicRoute)    → welcome
  if (session.hasError && !isPublicRoute)             → welcome
}
```

## Session Flow

```
App Start → verifyAuthentication()
  ├─ No stored session → unauthenticated → router redirects to welcome
  ├─ Stored session + valid /me response → authenticated(user) → router redirects to main
  ├─ Stored session + network error → connectionError → router redirects to error screen
  └─ Stored session + 401/403 → clears session → unauthenticated → welcome

Sign In (anonymous or verified login)
  └─ Success → saves sessionId to SessionStorage → authenticated(user) → main

Sign Out
  └─ Clears SessionStorage → calls authRepo.signOut() → unauthenticated → welcome
```

## Key Consumers

| Location | Usage |
|----------|-------|
| `app.dart` | Calls `verifyAuthentication()` on startup |
| `app_router.dart` | Listens to state for redirect logic |
| `sign_up_screen.dart` | Calls `signInAnonymously()` |
| `passcode_verification_screen.dart` | Calls `verifyLogin()` |
| `settings_screen.dart` | Displays user info, calls `signOut()` |
| `connection_error_screen.dart` | Retry button calls `verifyAuthentication()` |
