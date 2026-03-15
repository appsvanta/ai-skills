---
name: flutter-mobile-scaffold
description: Scaffold a production-ready Flutter mobile app with Dio networking, Riverpod state management, GoRouter navigation, SharedPreferences, theming, session handling, utilities, and extensions. Use this skill whenever the user wants to set up, scaffold, bootstrap, or initialize a Flutter mobile project's folder structure and core infrastructure. This includes requests like "set up my flutter app", "scaffold mobile project", "add dio/riverpod/gorouter setup", "initialize flutter project structure", "bootstrap my flutter app", or any request to create the foundational architecture for a Flutter mobile application. This is NOT for creating a brand new Flutter project from scratch (use `flutter create` for that) — it's for setting up the internal lib/ architecture inside an existing Flutter project.
---

# Flutter Mobile App Scaffold

This skill sets up a production-ready Flutter mobile app architecture inside an existing Flutter project. It creates the complete folder structure, networking layer, state management, routing, theming, session handling, utilities, and extensions.

## Prerequisites

The user should already have a Flutter project created (via `flutter create` or similar). This skill scaffolds the `lib/` internals.

## Before You Begin

Ask the user these questions before generating code:

1. **What is the app name?** (used for imports, theme titles, etc.)
2. **What is the API base URL?** (for Dio setup — provide dev and prod URLs, or placeholders if unknown)
3. **What are your brand colors?**
   - **Primary Color** — Main brand color used for buttons, app bar accents, links, and active states (e.g. `#2F3A8F`)
   - **Accent/Action Color** — Call-to-action color for FABs, toggles, progress indicators, and success states (e.g. `#4DB6AC`)
4. **Do you want NewRelic analytics?** (adds analytics service, provider, and constants)
5. **Do you want RevenueCat in-app purchases?** (adds purchase service and provider)

Use the answers to conditionally include or skip the NewRelic and RevenueCat sections, and to generate the theme colors.

## Folder Structure

Create this exact structure under `lib/`:

```
lib/
├── core/
│   ├── constants/
│   │   ├── app_constants.dart
│   │   ├── api_constants.dart
│   │   └── (analytics_constants.dart — if NewRelic)
│   │   └── (revenue_cat_constants.dart — if RevenueCat)
│   ├── network/
│   │   ├── dio_provider.dart
│   │   ├── api_response.dart
│   │   ├── api_error.dart
│   │   └── pagination_data.dart
│   ├── theme/
│   │   ├── app_theme.dart
│   │   ├── app_colors.dart
│   │   ├── app_typography.dart
│   │   └── app_spacing.dart
│   ├── services/
│   │   └── (analytics_service.dart — if NewRelic)
│   │   └── (purchase_service.dart — if RevenueCat)
│   ├── providers/
│   │   ├── shared_preferences_provider.dart
│   │   └── session_provider.dart
│   │   └── (analytics_provider.dart — if NewRelic)
│   │   └── (purchase_provider.dart — if RevenueCat)
│   └── utils/
│       ├── session_storage.dart
│       ├── message_utils.dart
│       ├── debounce.dart
│       ├── color_utils.dart
│       ├── date_utils.dart
│       ├── locale_utils.dart
│       └── num_utils.dart
├── data/
│   ├── models/
│   │   └── user.dart
│   └── repositories/
│       └── (empty — user adds repos as needed)
├── features/
│   └── home/
│       └── presentation/
│           └── screens/
│               └── home_screen.dart
├── shared/
│   ├── widgets/
│   │   └── (empty — user adds shared widgets)
│   ├── layouts/
│   │   └── (empty — user adds layout shells)
│   ├── screens/
│   │   └── (empty — user adds shared screens)
│   └── extensions/
│       ├── context_extensions.dart
│       └── extensions.dart
├── router/
│   ├── app_router.dart
│   ├── route_names.dart
│   └── routes.dart
├── app.dart
└── main.dart
```

## Dependencies

Add these to `pubspec.yaml` using the Dart MCP `pub add` tool:

**Always required:**
- `flutter_riverpod` — State management
- `go_router` — Navigation
- `dio` — HTTP client
- `shared_preferences` — Local storage
- `google_fonts` — Typography
- `ulid` — Unique ID generation
- `intl` — Date/number formatting
- `flutter_timezone` — Device timezone detection

**If NewRelic:**
- `newrelic_mobile` — Analytics and crash reporting

**If RevenueCat:**
- `purchases_flutter` — In-app purchases

## File Contents

Generate each file with the exact patterns shown below. Replace `{app_name}` with the user's app name (snake_case for imports, Title Case for display), and `{api_base_url_dev}` / `{api_base_url_prod}` with their API base URLs.

---

### `lib/core/constants/app_constants.dart`

```dart
const flavorProd = 'prod';
const flavorDev = 'dev';

const appStoreId = ''; // TODO: Replace with real App Store ID when published
```

### `lib/core/constants/api_constants.dart`

```dart
import 'package:{app_name}/core/constants/app_constants.dart'
    show flavorProd;
import 'package:flutter/services.dart' show appFlavor;

const _kApiBaseUrlDev = '{api_base_url_dev}';
const _kApiBaseUrlProd = '{api_base_url_prod}';

class ApiConstants {
  static String get baseUrl {
    if (appFlavor == flavorProd) {
      return _kApiBaseUrlProd;
    } else {
      return _kApiBaseUrlDev;
    }
  }

  static const Duration connectTimeout = Duration(seconds: 30);
  static const Duration receiveTimeout = Duration(seconds: 90);
  static const Duration sendTimeout = Duration(seconds: 60);

  static const Map<String, String> defaultHeaders = {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  };
}
```

### `lib/core/network/api_error.dart`

```dart
class ApiError implements Exception {
  final String code;
  final String message;
  final dynamic error;

  ApiError({required this.code, required this.message, this.error});

  factory ApiError.fromJson(Map<String, dynamic> json) {
    return ApiError(
      code: json['code'] as String? ?? 'unknown',
      message: json['message'] as String? ?? 'Unknown error occurred',
      error: json['error'] as dynamic,
    );
  }

  @override
  String toString() => message;
}
```

### `lib/core/network/pagination_data.dart`

```dart
/// Pagination information for paginated API responses
class PaginationData {
  final int totalRecords;
  final int currentPage;
  final int totalPages;
  final int? nextPage;
  final int? prevPage;

  const PaginationData({
    required this.totalRecords,
    required this.currentPage,
    required this.totalPages,
    this.nextPage,
    this.prevPage,
  });

  factory PaginationData.fromJson(Map<String, dynamic> json) {
    return PaginationData(
      totalRecords: json['totalRecords'] as int? ?? json['total'] as int? ?? 0,
      currentPage: json['currentPage'] as int? ?? json['page'] as int? ?? 1,
      totalPages: json['totalPages'] as int? ?? 0,
      nextPage: json['nextPage'] as int?,
      prevPage: json['prevPage'] as int?,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'totalRecords': totalRecords,
      'currentPage': currentPage,
      'totalPages': totalPages,
      'nextPage': nextPage,
      'prevPage': prevPage,
    };
  }

  @override
  String toString() {
    return 'PaginationData(totalRecords: $totalRecords, currentPage: $currentPage, '
        'totalPages: $totalPages, nextPage: $nextPage, prevPage: $prevPage)';
  }

  PaginationData copyWith({
    int? totalRecords,
    int? currentPage,
    int? totalPages,
    int? nextPage,
    int? prevPage,
  }) {
    return PaginationData(
      totalRecords: totalRecords ?? this.totalRecords,
      currentPage: currentPage ?? this.currentPage,
      totalPages: totalPages ?? this.totalPages,
      nextPage: nextPage ?? this.nextPage,
      prevPage: prevPage ?? this.prevPage,
    );
  }
}
```

### `lib/core/network/api_response.dart`

This is the core API response wrapper. It handles success, error, pagination, and DioException parsing with pattern matching support.

```dart
import 'package:dio/dio.dart';

import 'api_error.dart';
import 'pagination_data.dart';

/// Generic API response wrapper with success and error states
class ApiResponse<T> {
  final bool isSuccess;
  final String code;
  final String message;
  final T? data;
  final PaginationData? pagination;
  final ApiError? error;

  ApiResponse._({
    this.data,
    this.error,
    required this.isSuccess,
    required this.code,
    required this.message,
    this.pagination,
  });

  factory ApiResponse.success({
    required String message,
    required T data,
    String code = 'ok',
  }) {
    return ApiResponse._(
      data: data,
      isSuccess: true,
      code: code,
      message: message,
    );
  }

  factory ApiResponse.fromResponse(
    Map<String, dynamic> responseData, {
    required T Function(dynamic) dataParser,
  }) {
    dynamic data = dataParser(responseData['data']);
    PaginationData? pagination;
    if (responseData['pagination'] != null) {
      pagination = PaginationData.fromJson(responseData['pagination']);
    }
    return ApiResponse._(
      data: data,
      isSuccess: true,
      code: responseData['code'] as String? ?? 'ok',
      message: responseData['message'] as String? ?? 'Success',
      pagination: pagination,
    );
  }

  factory ApiResponse.error(ApiError error) {
    return ApiResponse._(
      error: error,
      isSuccess: false,
      code: error.code,
      message: error.message,
    );
  }

  factory ApiResponse.errorMessage(String message, {String code = 'unknown'}) {
    return ApiResponse._(
      error: ApiError(code: code, message: message),
      isSuccess: false,
      code: code,
      message: message,
    );
  }

  factory ApiResponse.paginated(
    T data, {
    required PaginationData pagination,
    String? message,
  }) {
    return ApiResponse._(
      data: data,
      isSuccess: true,
      code: 'ok',
      message: message ?? 'Success',
      pagination: pagination,
    );
  }

  factory ApiResponse.fromException(Exception exception) {
    if (exception is DioException) {
      final response = exception.response;
      String code = 'network_error';
      String message = 'A network error occurred';
      dynamic errorData;

      switch (exception.type) {
        case DioExceptionType.connectionTimeout:
          code = 'connection_timeout';
          message =
              'Connection timeout. Please check your internet connection.';
          break;
        case DioExceptionType.sendTimeout:
          code = 'send_timeout';
          message = 'Request timeout. Please try again.';
          break;
        case DioExceptionType.receiveTimeout:
          code = 'receive_timeout';
          message = 'Response timeout. Please try again.';
          break;
        case DioExceptionType.badCertificate:
          code = 'bad_certificate';
          message = 'Security certificate error. Please contact support.';
          break;
        case DioExceptionType.badResponse:
          code = response?.statusCode?.toString() ?? 'bad_response';
          if (response?.data is Map<String, dynamic>) {
            final data = response!.data as Map<String, dynamic>;
            message = data['message'] as String? ?? 'Server error occurred';
            errorData = data['error'];
          } else {
            message =
                'Server returned an error (${response?.statusCode ?? 'unknown'})';
          }
          break;
        case DioExceptionType.cancel:
          code = 'request_cancelled';
          message = 'Request was cancelled';
          break;
        case DioExceptionType.connectionError:
          code = 'connection_error';
          message = 'Unable to connect. Please check your internet connection.';
          break;
        case DioExceptionType.unknown:
          code = 'unknown';
          message = exception.message ?? 'An unexpected error occurred';
          break;
      }

      return ApiResponse.error(
        ApiError(code: code, message: message, error: errorData ?? exception.error),
      );
    } else {
      return ApiResponse.error(
        ApiError(code: 'exception', message: exception.toString(), error: exception),
      );
    }
  }

  bool get isError => !isSuccess;
  bool get isPaginated => pagination != null;

  T get dataOrThrow {
    if (isSuccess && data != null) return data!;
    throw error ?? ApiError(code: 'unknown', message: 'No data available');
  }

  R when<R>({
    required R Function(T data) success,
    required R Function(ApiError error) error,
  }) {
    if (isSuccess && data != null) {
      return success(data as T);
    } else {
      return error(
        this.error ?? ApiError(code: 'unknown', message: 'Unknown error'),
      );
    }
  }

  R maybeWhen<R>({
    required R Function(T data) success,
    R Function(ApiError error)? error,
    required R Function() orElse,
  }) {
    if (isSuccess && data != null) {
      return success(data as T);
    } else if (this.error != null && error != null) {
      return error(this.error!);
    } else {
      return orElse();
    }
  }

  Map<String, dynamic> toJson() {
    if (isSuccess) {
      return {
        'code': code,
        'message': message,
        'data': data,
        if (pagination != null) 'pagination': pagination!.toJson(),
      };
    } else {
      return {'code': code, 'message': message, 'error': error};
    }
  }

  @override
  String toString() {
    if (isSuccess) {
      return 'ApiResponse.success(code: $code, data: $data, message: $message, pagination: $pagination)';
    } else {
      return 'ApiResponse.error(code: $code, error: $error, message: $message)';
    }
  }
}
```

### `lib/core/network/dio_provider.dart`

```dart
import 'package:dio/dio.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../constants/api_constants.dart';
import '../utils/session_storage.dart';
import '../providers/shared_preferences_provider.dart';

final dioProvider = Provider<Dio>((ref) {
  final dio = Dio(
    BaseOptions(
      baseUrl: ApiConstants.baseUrl,
      connectTimeout: ApiConstants.connectTimeout,
      receiveTimeout: ApiConstants.receiveTimeout,
      sendTimeout: ApiConstants.sendTimeout,
      headers: ApiConstants.defaultHeaders,
    ),
  );

  final prefs = ref.watch(sharedPreferencesProvider);
  final sessionStorage = SessionStorage(prefs);

  dio.interceptors.add(
    InterceptorsWrapper(
      onRequest: (options, handler) {
        final sessionId = sessionStorage.getSessionId();
        if (sessionId != null) {
          options.headers['Authorization'] = 'Bearer $sessionId';
        }
        return handler.next(options);
      },
    ),
  );

  dio.interceptors.add(LogInterceptor(requestBody: true, responseBody: true));

  return dio;
});
```

### `lib/core/providers/shared_preferences_provider.dart`

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:shared_preferences/shared_preferences.dart';

/// Must be overridden in main.dart with the actual instance.
final sharedPreferencesProvider = Provider<SharedPreferences>((ref) {
  throw UnimplementedError(
    'SharedPreferences must be initialized in main.dart. '
    'Override this provider with SharedPreferences.getInstance().',
  );
});
```

### `lib/core/utils/session_storage.dart`

```dart
import 'package:shared_preferences/shared_preferences.dart';
import 'package:ulid/ulid.dart';

class SessionStorage {
  static const String _sessionIdKey = 'session_id';
  static const String _deviceIdKey = 'device_id';

  final SharedPreferences _prefs;

  SessionStorage(this._prefs);

  Future<void> saveSessionId(String sessionId) async {
    await _prefs.setString(_sessionIdKey, sessionId);
  }

  String? getSessionId() {
    return _prefs.getString(_sessionIdKey);
  }

  Future<void> clearSessionId() async {
    await _prefs.remove(_sessionIdKey);
  }

  /// Returns a stable device ID, generating one if it doesn't exist yet.
  /// Persists across app restarts; survives token refreshes.
  String getOrCreateDeviceId() {
    final existing = _prefs.getString(_deviceIdKey);
    if (existing != null) return existing;
    final deviceId = Ulid().toString();
    _prefs.setString(_deviceIdKey, deviceId);
    return deviceId;
  }
}
```

### `lib/core/providers/session_provider.dart`

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../../data/models/user.dart';
import '../utils/session_storage.dart';
import 'shared_preferences_provider.dart';

/// Session status representing auth and data loading states.
enum SessionStatus {
  initial,
  loading,
  authenticated,
  unauthenticated,
  connectionError,
  serverError,
  error,
}

/// Error codes that indicate a network/connectivity issue (not an auth failure).
const _networkErrorCodes = {
  'connection_error',
  'connection_timeout',
  'send_timeout',
  'receive_timeout',
};

/// HTTP status codes that indicate a server-side issue (not an auth failure).
bool _isServerErrorCode(String code) {
  final statusCode = int.tryParse(code);
  return statusCode != null && statusCode >= 500;
}

/// HTTP status codes that indicate the session is invalid.
bool _isAuthErrorCode(String code) {
  final statusCode = int.tryParse(code);
  return statusCode == 401 || statusCode == 403;
}

/// Combined state for user session including auth and user data.
class SessionState {
  final SessionStatus status;
  final User? user;
  final String? error;

  const SessionState._({
    required this.status,
    this.user,
    this.error,
  });

  const SessionState.initial() : this._(status: SessionStatus.initial);
  const SessionState.loading() : this._(status: SessionStatus.loading);
  const SessionState.unauthenticated()
    : this._(status: SessionStatus.unauthenticated);

  const SessionState.authenticated({User? user})
    : this._(status: SessionStatus.authenticated, user: user);

  const SessionState.connectionError(String message)
    : this._(status: SessionStatus.connectionError, error: message);

  const SessionState.serverError(String message)
    : this._(status: SessionStatus.serverError, error: message);

  const SessionState.error(String message)
    : this._(status: SessionStatus.error, error: message);

  bool get isLoading =>
      status == SessionStatus.loading || status == SessionStatus.initial;
  bool get isAuthenticated => status == SessionStatus.authenticated;
  bool get isUnauthenticated => status == SessionStatus.unauthenticated;
  bool get hasConnectionError => status == SessionStatus.connectionError;
  bool get hasServerError => status == SessionStatus.serverError;
  bool get hasError => status == SessionStatus.error;
  String? get uid => user?.id;
}

/// Controller for user session. Handles authentication and user data loading.
class SessionController extends Notifier<SessionState> {
  @override
  SessionState build() {
    return SessionState.initial();
  }

  /// Checks for a locally stored session and verifies it with the backend.
  /// If valid, sets the session to authenticated with user data.
  /// If no session found, sets to unauthenticated.
  /// If network/server error, preserves the session and sets an error state.
  Future<void> verifyAuthentication() async {
    final storage = ref.read(_sessionStorageProvider);
    final sessionId = storage.getSessionId();

    if (sessionId == null) {
      state = const SessionState.unauthenticated();
      return;
    }

    state = const SessionState.loading();

    // TODO: Call your auth verification endpoint here
    // Example:
    // final authRepo = ref.read(authRepositoryProvider);
    // final apiResponse = await authRepo.me();
    //
    // apiResponse.when(
    //   success: (meResponse) {
    //     state = SessionState.authenticated(user: meResponse.user);
    //   },
    //   error: (apiError) async {
    //     if (_networkErrorCodes.contains(apiError.code)) {
    //       state = SessionState.connectionError(apiError.message);
    //     } else if (_isServerErrorCode(apiError.code)) {
    //       state = SessionState.serverError(apiError.message);
    //     } else if (_isAuthErrorCode(apiError.code)) {
    //       await storage.clearSessionId();
    //       state = const SessionState.unauthenticated();
    //     } else {
    //       state = SessionState.connectionError(apiError.message);
    //     }
    //   },
    // );

    state = const SessionState.unauthenticated();
  }

  /// Sign out and clear stored session.
  Future<void> signOut() async {
    final storage = ref.read(_sessionStorageProvider);
    await storage.clearSessionId();
    state = const SessionState.unauthenticated();
  }
}

/// Provider for SessionStorage
final _sessionStorageProvider = Provider<SessionStorage>((ref) {
  final prefs = ref.watch(sharedPreferencesProvider);
  return SessionStorage(prefs);
});

final sessionProvider = NotifierProvider<SessionController, SessionState>(() {
  return SessionController();
});
```

### `lib/data/models/user.dart`

```dart
class User {
  final String id;
  final String name;
  final String? email;

  const User({
    required this.id,
    required this.name,
    this.email,
  });

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as String,
      name: json['name'] as String? ?? 'Guest',
      email: json['email'] as String?,
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'email': email,
    };
  }

  User copyWith({
    String? id,
    String? name,
    String? email,
  }) {
    return User(
      id: id ?? this.id,
      name: name ?? this.name,
      email: email ?? this.email,
    );
  }

  @override
  String toString() => 'User(id: $id, name: $name, email: $email)';

  @override
  bool operator ==(Object other) {
    if (identical(this, other)) return true;
    return other is User && other.id == id;
  }

  @override
  int get hashCode => id.hashCode;
}
```

### `lib/core/theme/app_colors.dart`

Generate this file using the user's provided **primary** and **accent** hex colors. Derive the remaining palette colors as follows:

**Light theme derivation rules:**
- `primary` → user's Primary Color as-is
- `accent` → user's Accent/Action Color as-is
- `warning` → `Color(0xFFF4B400)` (amber)
- `background` → `Color(0xFFF7F9FC)` (neutral light gray — works with any brand)
- `surface` → `Color(0xFFFFFFFF)` (white)
- `textPrimary` → `Color(0xFF2E2E2E)` (near-black)
- `textSecondary` → `Color(0xFF8A8F98)` (medium gray)
- `textTertiary` → `Color(0xFFB0B5BD)` (light gray)
- `border` → `Color(0xFFE2E5EB)` (subtle gray)
- `error` → `Color(0xFFE53935)` (red)
- `success` → use the accent color (action color often doubles as success)
- `info` → use the primary color
- `divider` → same as border

**Dark theme derivation rules:**
- `primary` → lighten the user's Primary Color by ~20-30% to ensure readability on dark backgrounds. Use HSL: keep hue, reduce saturation slightly, increase lightness to ~65-75%.
- `accent` → keep accent as-is (action colors like teal/green usually work on both themes)
- `warning` → same as light theme
- `background` → `Color(0xFF1A1D2E)` (deep navy-gray)
- `surface` → `Color(0xFF222640)` (slightly lighter than background)
- `textPrimary` → `Color(0xFFFFFFFF)` (white)
- `textSecondary` → `Color(0xFF94A3B8)` (muted blue-gray)
- `textTertiary` → `Color(0xFFB0B5BD)` (lighter gray)
- `border` → `Color(0xFF3A3F55)` (dark border)
- `error`, `success`, `warning` → same as light theme
- `info` → use the dark primary
- `divider` → `Color(0xFF2E3348)`

```dart
import 'package:flutter/material.dart';

/// Color palette as a ThemeExtension.
/// Provides theme-aware colors that automatically resolve based on
/// the current light/dark theme — eliminating manual `isDark` checks.
@immutable
class AppColors extends ThemeExtension<AppColors> {
  const AppColors({
    required this.primary,
    required this.accent,
    required this.warning,
    required this.background,
    required this.surface,
    required this.textPrimary,
    required this.textSecondary,
    required this.textTertiary,
    required this.border,
    required this.error,
    required this.success,
    required this.info,
    required this.divider,
  });

  final Color primary;
  final Color accent;
  final Color warning;
  final Color background;
  final Color surface;
  final Color textPrimary;
  final Color textSecondary;
  final Color textTertiary;
  final Color border;
  final Color error;
  final Color success;
  final Color info;
  final Color divider;

  // Replace these hex values with the user's colors and their derived variants.
  // Example below uses Primary=#2F3A8F, Accent=#4DB6AC.
  static const light = AppColors(
    primary: Color(0xFF2F3A8F),       // ← user's Primary Color
    accent: Color(0xFF4DB6AC),        // ← user's Accent/Action Color
    warning: Color(0xFFF4B400),
    background: Color(0xFFF7F9FC),
    surface: Color(0xFFFFFFFF),
    textPrimary: Color(0xFF2E2E2E),
    textSecondary: Color(0xFF8A8F98),
    textTertiary: Color(0xFFB0B5BD),
    border: Color(0xFFE2E5EB),
    error: Color(0xFFE53935),
    success: Color(0xFF4DB6AC),       // ← matches accent
    info: Color(0xFF2F3A8F),          // ← matches primary
    divider: Color(0xFFE2E5EB),
  );

  static const dark = AppColors(
    primary: Color(0xFF818CF8),       // ← lightened variant of user's Primary
    accent: Color(0xFF4DB6AC),        // ← accent stays the same
    warning: Color(0xFFF4B400),
    background: Color(0xFF1A1D2E),
    surface: Color(0xFF222640),
    textPrimary: Color(0xFFFFFFFF),
    textSecondary: Color(0xFF94A3B8),
    textTertiary: Color(0xFFB0B5BD),
    border: Color(0xFF3A3F55),
    error: Color(0xFFE53935),
    success: Color(0xFF4DB6AC),
    info: Color(0xFF818CF8),          // ← matches dark primary
    divider: Color(0xFF2E3348),
  );

  @override
  AppColors copyWith({
    Color? primary,
    Color? accent,
    Color? warning,
    Color? background,
    Color? surface,
    Color? textPrimary,
    Color? textSecondary,
    Color? textTertiary,
    Color? border,
    Color? error,
    Color? success,
    Color? info,
    Color? divider,
  }) {
    return AppColors(
      primary: primary ?? this.primary,
      accent: accent ?? this.accent,
      warning: warning ?? this.warning,
      background: background ?? this.background,
      surface: surface ?? this.surface,
      textPrimary: textPrimary ?? this.textPrimary,
      textSecondary: textSecondary ?? this.textSecondary,
      textTertiary: textTertiary ?? this.textTertiary,
      border: border ?? this.border,
      error: error ?? this.error,
      success: success ?? this.success,
      info: info ?? this.info,
      divider: divider ?? this.divider,
    );
  }

  @override
  AppColors lerp(AppColors? other, double t) {
    if (other is! AppColors) return this;
    return AppColors(
      primary: Color.lerp(primary, other.primary, t)!,
      accent: Color.lerp(accent, other.accent, t)!,
      warning: Color.lerp(warning, other.warning, t)!,
      background: Color.lerp(background, other.background, t)!,
      surface: Color.lerp(surface, other.surface, t)!,
      textPrimary: Color.lerp(textPrimary, other.textPrimary, t)!,
      textSecondary: Color.lerp(textSecondary, other.textSecondary, t)!,
      textTertiary: Color.lerp(textTertiary, other.textTertiary, t)!,
      border: Color.lerp(border, other.border, t)!,
      error: Color.lerp(error, other.error, t)!,
      success: Color.lerp(success, other.success, t)!,
      info: Color.lerp(info, other.info, t)!,
      divider: Color.lerp(divider, other.divider, t)!,
    );
  }
}
```

### `lib/core/theme/app_typography.dart`

```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

/// Typography system based on Inter font family.
class AppTypography {
  AppTypography._internal();
  static final AppTypography instance = AppTypography._internal();

  static final TextStyle _baseStyle = GoogleFonts.inter();

  // Display Styles
  final TextStyle displayLarge = _baseStyle.copyWith(fontSize: 32, fontWeight: FontWeight.w700, height: 1.2, letterSpacing: -0.5);
  final TextStyle displayMedium = _baseStyle.copyWith(fontSize: 28, fontWeight: FontWeight.w700, height: 1.25, letterSpacing: -0.5);

  // Headline Styles
  final TextStyle headlineLarge = _baseStyle.copyWith(fontSize: 24, fontWeight: FontWeight.w700, height: 1.3);
  final TextStyle headlineMedium = _baseStyle.copyWith(fontSize: 20, fontWeight: FontWeight.w700, height: 1.3);
  final TextStyle headlineSmall = _baseStyle.copyWith(fontSize: 18, fontWeight: FontWeight.w700, height: 1.3);

  // Title Styles
  final TextStyle titleLarge = _baseStyle.copyWith(fontSize: 18, fontWeight: FontWeight.w600, height: 1.3);
  final TextStyle titleMedium = _baseStyle.copyWith(fontSize: 16, fontWeight: FontWeight.w600, height: 1.4);
  final TextStyle titleSmall = _baseStyle.copyWith(fontSize: 14, fontWeight: FontWeight.w600, height: 1.4);

  // Body Styles
  final TextStyle bodyLarge = _baseStyle.copyWith(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5);
  final TextStyle bodyMedium = _baseStyle.copyWith(fontSize: 14, fontWeight: FontWeight.w400, height: 1.5);
  final TextStyle bodySmall = _baseStyle.copyWith(fontSize: 12, fontWeight: FontWeight.w400, height: 1.5);

  // Label Styles
  final TextStyle labelLarge = _baseStyle.copyWith(fontSize: 16, fontWeight: FontWeight.w600, height: 1.2, letterSpacing: 0.5);
  final TextStyle labelMedium = _baseStyle.copyWith(fontSize: 14, fontWeight: FontWeight.w500, height: 1.2, letterSpacing: 0.3);
  final TextStyle labelSmall = _baseStyle.copyWith(fontSize: 12, fontWeight: FontWeight.w500, height: 1.2, letterSpacing: 0.5);
}
```

### `lib/core/theme/app_spacing.dart`

```dart
import 'package:flutter/widgets.dart';

/// Spacing, sizing, and radius constants for consistent UI design.
class AppSpacing {
  AppSpacing._internal();
  static final AppSpacing instance = AppSpacing._internal();

  // Spacing Scale - Based on 4px grid
  final double xs = 4.0;
  final double sm = 8.0;
  final double md = 12.0;
  final double lg = 16.0;
  final double xl = 24.0;
  final double xxl = 32.0;
  final double xxxl = 48.0;

  // Padding Presets
  final EdgeInsets paddingXS = EdgeInsets.all(4.0);
  final EdgeInsets paddingSM = EdgeInsets.all(8.0);
  final EdgeInsets paddingMD = EdgeInsets.all(12.0);
  final EdgeInsets paddingLG = EdgeInsets.all(16.0);
  final EdgeInsets paddingXL = EdgeInsets.all(24.0);
  final EdgeInsets paddingXXL = EdgeInsets.all(32.0);

  final EdgeInsets paddingHorizontalLG = EdgeInsets.symmetric(horizontal: 16.0);
  final EdgeInsets paddingHorizontalXL = EdgeInsets.symmetric(horizontal: 24.0);
  final EdgeInsets paddingVerticalLG = EdgeInsets.symmetric(vertical: 16.0);
  final EdgeInsets paddingVerticalXL = EdgeInsets.symmetric(vertical: 24.0);

  // Border Radius
  final double radiusXS = 4.0;
  final double radiusSM = 8.0;
  final double radiusMD = 12.0;
  final double radiusLG = 16.0;
  final double radiusXL = 24.0;
  final double radiusFull = 9999.0;

  // Border Radius Presets
  final BorderRadius borderRadiusXS = BorderRadius.all(Radius.circular(4.0));
  final BorderRadius borderRadiusSM = BorderRadius.all(Radius.circular(8.0));
  final BorderRadius borderRadiusMD = BorderRadius.all(Radius.circular(12.0));
  final BorderRadius borderRadiusLG = BorderRadius.all(Radius.circular(16.0));
  final BorderRadius borderRadiusXL = BorderRadius.all(Radius.circular(24.0));
  final BorderRadius borderRadiusFull = BorderRadius.all(Radius.circular(9999.0));

  // Icon Sizes
  final double iconSM = 20.0;
  final double iconMD = 24.0;
  final double iconLG = 32.0;

  // Component Heights
  final double buttonHeightSM = 48.0;
  final double buttonHeightMD = 56.0;
  final double inputHeight = 56.0;
  final double appBarHeight = 56.0;
}
```

### `lib/core/theme/app_theme.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'app_colors.dart';
import 'app_typography.dart';
import 'app_spacing.dart';

export 'app_colors.dart';
export 'app_typography.dart';
export 'app_spacing.dart';

class AppTheme {
  AppTheme._();

  static AppColors colors(BuildContext context) =>
      Theme.of(context).extension<AppColors>()!;

  static AppTypography typography(BuildContext context) =>
      AppTypography.instance;

  static AppSpacing spacing(BuildContext context) => AppSpacing.instance;

  static ThemeData get lightTheme {
    const c = AppColors.light;
    final s = AppSpacing.instance;
    final t = AppTypography.instance;

    return ThemeData(
      brightness: Brightness.light,
      useMaterial3: true,
      extensions: const [AppColors.light],
      colorScheme: ColorScheme.light(
        primary: c.primary,
        onPrimary: Colors.white,
        secondary: c.accent,
        onSecondary: Colors.white,
        surface: c.surface,
        onSurface: c.textPrimary,
        error: c.error,
        onError: Colors.white,
        outline: c.border,
      ),
      scaffoldBackgroundColor: c.background,
      appBarTheme: AppBarTheme(
        backgroundColor: c.background.withValues(alpha: 0.95),
        foregroundColor: c.textPrimary,
        elevation: 0,
        centerTitle: false,
        systemOverlayStyle: SystemUiOverlayStyle.dark,
        titleTextStyle: t.titleLarge.copyWith(color: c.textPrimary),
      ),
      cardTheme: CardThemeData(
        color: c.surface,
        elevation: 0,
        shape: RoundedRectangleBorder(
          borderRadius: s.borderRadiusLG,
          side: BorderSide(color: c.border, width: 1),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        fillColor: c.surface,
        contentPadding: s.paddingLG,
        border: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.border),
        ),
        enabledBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.border),
        ),
        focusedBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.primary, width: 1),
        ),
        errorBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.error),
        ),
        hintStyle: t.bodyLarge.copyWith(color: c.textTertiary),
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: c.primary,
          foregroundColor: Colors.white,
          minimumSize: Size.fromHeight(s.buttonHeightMD),
          padding: s.paddingHorizontalXL,
          shape: RoundedRectangleBorder(borderRadius: s.borderRadiusMD),
          elevation: 0,
          textStyle: t.labelLarge,
        ),
      ),
      textButtonTheme: TextButtonThemeData(
        style: TextButton.styleFrom(
          foregroundColor: c.primary,
          textStyle: t.labelMedium,
        ),
      ),
      dividerTheme: DividerThemeData(color: c.divider, thickness: 1, space: 1),
      progressIndicatorTheme: ProgressIndicatorThemeData(color: c.accent),
      textTheme: TextTheme(
        displayLarge: t.displayLarge.copyWith(color: c.textPrimary),
        displayMedium: t.displayMedium.copyWith(color: c.textPrimary),
        headlineLarge: t.headlineLarge.copyWith(color: c.textPrimary),
        headlineMedium: t.headlineMedium.copyWith(color: c.textPrimary),
        headlineSmall: t.headlineSmall.copyWith(color: c.textPrimary),
        titleLarge: t.titleLarge.copyWith(color: c.textPrimary),
        titleMedium: t.titleMedium.copyWith(color: c.textPrimary),
        titleSmall: t.titleSmall.copyWith(color: c.textPrimary),
        bodyLarge: t.bodyLarge.copyWith(color: c.textPrimary),
        bodyMedium: t.bodyMedium.copyWith(color: c.textPrimary),
        bodySmall: t.bodySmall.copyWith(color: c.textSecondary),
        labelLarge: t.labelLarge,
        labelMedium: t.labelMedium,
        labelSmall: t.labelSmall,
      ),
    );
  }

  static ThemeData get darkTheme {
    const c = AppColors.dark;
    final s = AppSpacing.instance;
    final t = AppTypography.instance;

    return ThemeData(
      brightness: Brightness.dark,
      useMaterial3: true,
      extensions: const [AppColors.dark],
      colorScheme: ColorScheme.dark(
        primary: c.primary,
        onPrimary: Colors.white,
        secondary: c.accent,
        onSecondary: Colors.white,
        surface: c.surface,
        onSurface: c.textPrimary,
        error: c.error,
        onError: Colors.white,
        outline: c.border,
      ),
      scaffoldBackgroundColor: c.background,
      appBarTheme: AppBarTheme(
        backgroundColor: c.background.withValues(alpha: 0.95),
        foregroundColor: c.textPrimary,
        elevation: 0,
        centerTitle: false,
        systemOverlayStyle: SystemUiOverlayStyle.light,
        titleTextStyle: t.titleLarge.copyWith(color: c.textPrimary),
      ),
      cardTheme: CardThemeData(
        color: c.surface,
        elevation: 0,
        shape: RoundedRectangleBorder(
          borderRadius: s.borderRadiusLG,
          side: BorderSide(color: c.border, width: 1),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        fillColor: c.surface,
        contentPadding: s.paddingLG,
        border: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.border),
        ),
        enabledBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.border),
        ),
        focusedBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.primary, width: 1),
        ),
        errorBorder: OutlineInputBorder(
          borderRadius: s.borderRadiusMD,
          borderSide: BorderSide(color: c.error),
        ),
        hintStyle: t.bodyLarge.copyWith(color: c.textTertiary),
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          backgroundColor: c.primary,
          foregroundColor: Colors.white,
          minimumSize: Size.fromHeight(s.buttonHeightMD),
          padding: s.paddingHorizontalXL,
          shape: RoundedRectangleBorder(borderRadius: s.borderRadiusMD),
          elevation: 0,
          textStyle: t.labelLarge,
        ),
      ),
      textButtonTheme: TextButtonThemeData(
        style: TextButton.styleFrom(
          foregroundColor: c.primary,
          textStyle: t.labelMedium,
        ),
      ),
      dividerTheme: DividerThemeData(color: c.divider, thickness: 1, space: 1),
      progressIndicatorTheme: ProgressIndicatorThemeData(color: c.accent),
      textTheme: TextTheme(
        displayLarge: t.displayLarge.copyWith(color: c.textPrimary),
        displayMedium: t.displayMedium.copyWith(color: c.textPrimary),
        headlineLarge: t.headlineLarge.copyWith(color: c.textPrimary),
        headlineMedium: t.headlineMedium.copyWith(color: c.textPrimary),
        headlineSmall: t.headlineSmall.copyWith(color: c.textPrimary),
        titleLarge: t.titleLarge.copyWith(color: c.textPrimary),
        titleMedium: t.titleMedium.copyWith(color: c.textPrimary),
        titleSmall: t.titleSmall.copyWith(color: c.textPrimary),
        bodyLarge: t.bodyLarge.copyWith(color: c.textPrimary),
        bodyMedium: t.bodyMedium.copyWith(color: c.textPrimary),
        bodySmall: t.bodySmall.copyWith(color: c.textSecondary),
        labelLarge: t.labelLarge,
        labelMedium: t.labelMedium,
        labelSmall: t.labelSmall,
      ),
    );
  }
}
```

### `lib/core/utils/message_utils.dart`

```dart
import 'package:flutter/material.dart';
import '../network/api_response.dart';
import '../network/api_error.dart';
import '../theme/app_theme.dart';

class MessageUtils {
  MessageUtils._();

  static void showErrorFromResponse(
    BuildContext context,
    ApiResponse response, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    if (response.isError && response.error != null) {
      showError(context, response.error!.message, duration: duration, action: action);
    }
  }

  static void showSuccessFromResponse(
    BuildContext context,
    ApiResponse response, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    if (response.isSuccess) {
      showSuccess(context, response.message, duration: duration, action: action);
    }
  }

  static void showError(
    BuildContext context,
    String message, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    final colors = AppTheme.colors(context);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            const Icon(Icons.error_outline, color: Colors.white),
            const SizedBox(width: 12),
            Expanded(
              child: Text(message, style: const TextStyle(color: Colors.white)),
            ),
          ],
        ),
        backgroundColor: colors.error,
        duration: duration,
        action: action,
        behavior: SnackBarBehavior.floating,
      ),
    );
  }

  static void showSuccess(
    BuildContext context,
    String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    final colors = AppTheme.colors(context);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            const Icon(Icons.check_circle_outline, color: Colors.white),
            const SizedBox(width: 12),
            Expanded(
              child: Text(message, style: const TextStyle(color: Colors.white)),
            ),
          ],
        ),
        backgroundColor: colors.success,
        duration: duration,
        action: action,
        behavior: SnackBarBehavior.floating,
      ),
    );
  }

  static void showInfo(
    BuildContext context,
    String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    final colors = AppTheme.colors(context);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            const Icon(Icons.info_outline, color: Colors.white),
            const SizedBox(width: 12),
            Expanded(
              child: Text(message, style: const TextStyle(color: Colors.white)),
            ),
          ],
        ),
        backgroundColor: colors.info,
        duration: duration,
        action: action,
        behavior: SnackBarBehavior.floating,
      ),
    );
  }

  static void showWarning(
    BuildContext context,
    String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    final colors = AppTheme.colors(context);
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Row(
          children: [
            const Icon(Icons.warning_amber_outlined, color: Colors.white),
            const SizedBox(width: 12),
            Expanded(
              child: Text(message, style: const TextStyle(color: Colors.white)),
            ),
          ],
        ),
        backgroundColor: colors.warning,
        duration: duration,
        action: action,
        behavior: SnackBarBehavior.floating,
      ),
    );
  }

  static void showApiError(
    BuildContext context,
    ApiError error, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    showError(context, error.message, duration: duration, action: action);
  }

  static void showErrorWithCode(
    BuildContext context,
    String code,
    String message, {
    Map<String, String>? codeMessageMap,
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    final displayMessage = codeMessageMap?[code] ?? message;
    showError(context, displayMessage, duration: duration, action: action);
  }
}
```

### `lib/core/utils/debounce.dart`

```dart
import 'dart:async';

class Debounce {
  final Duration delay;
  Timer? _timer;

  Debounce({this.delay = const Duration(milliseconds: 500)});

  void run(void Function() action) {
    _timer?.cancel();
    _timer = Timer(delay, action);
  }

  void cancel() {
    _timer?.cancel();
    _timer = null;
  }

  bool get isPending => _timer?.isActive ?? false;

  void dispose() {
    cancel();
  }
}
```

### `lib/core/utils/color_utils.dart`

```dart
import 'dart:ui';

extension ColorFromHex on Color {
  static Color fromHex(String hex) {
    final buffer = StringBuffer();
    if (hex.startsWith('#')) hex = hex.substring(1);
    if (hex.length == 6) buffer.write('FF');
    buffer.write(hex);
    return Color(int.parse(buffer.toString(), radix: 16));
  }
}
```

### `lib/core/utils/date_utils.dart`

```dart
import 'package:intl/intl.dart';

DateTime? parseDateTime(dynamic value) {
  if (value == null) return null;
  if (value is DateTime) return value;
  if (value is String) return DateTime.tryParse(value);
  if (value is int) return DateTime.fromMillisecondsSinceEpoch(value);
  return null;
}

// Cached DateFormat instances for better performance
final _shortDateFormat = DateFormat('MMM d, y');
final _longDateFormat = DateFormat('MMMM d, y');
final _monthDayFormat = DateFormat('MMM d');
final _weekdayMonthDayFormat = DateFormat('EEEE, MMM d');
final _time12HourFormat = DateFormat('h:mm a');
final _dateTimeShortFormat = DateFormat("MMM d, y 'at' h:mm a");
final _isoDateFormat = DateFormat('y-MM-dd');
final _monthYearFormat = DateFormat('MMMM y');
final _shortMonthYearFormat = DateFormat('MMM y');
final _monthOnlyFormat = DateFormat('MMMM');
final _monthKeyFormat = DateFormat('yyyy-MM');

/// Formats date as "Jan 15, 2026"
String formatShortDate(DateTime date) => _shortDateFormat.format(date);

/// Formats date as "January 15, 2026"
String formatLongDate(DateTime date) => _longDateFormat.format(date);

/// Formats date as "Jan 15"
String formatMonthDay(DateTime date) => _monthDayFormat.format(date);

/// Formats date as "Monday, Jan 15"
String formatWeekdayMonthDay(DateTime date) =>
    _weekdayMonthDayFormat.format(date);

/// Formats time as "3:30 PM" (12-hour format)
String formatTime12Hour(DateTime date) => _time12HourFormat.format(date);

/// Formats datetime as "Jan 15, 2026 at 3:30 PM"
String formatDateTimeShort(DateTime date) => _dateTimeShortFormat.format(date);

/// Formats date as ISO 8601 string (e.g., "2026-01-15")
String formatIsoDate(DateTime date) => _isoDateFormat.format(date);

/// Formats date as "January 2026"
String formatMonthYear(DateTime date) => _monthYearFormat.format(date);

/// Formats date as "Jan 2026"
String formatShortMonthYear(DateTime date) =>
    _shortMonthYearFormat.format(date);

/// Formats date as "2026-01" (YYYY-MM key for API calls)
String formatMonthKey(DateTime date) => _monthKeyFormat.format(date);

/// Formats date as "Today", "Tomorrow", "Yesterday", or falls back to short date
String formatRelativeDate(DateTime date, {DateTime? relativeTo}) {
  final now = relativeTo ?? DateTime.now();
  final today = DateTime(now.year, now.month, now.day);
  final targetDate = DateTime(date.year, date.month, date.day);
  final difference = targetDate.difference(today).inDays;

  if (difference == 0) return 'Today';
  if (difference == 1) return 'Tomorrow';
  if (difference == -1) return 'Yesterday';
  return formatShortDate(date);
}

/// Formats date as "January" (month name only)
String formatMonthName(DateTime date) => _monthOnlyFormat.format(date);

/// Parses a "YYYY-MM" month key string into a DateTime.
DateTime? parseMonthKey(String monthKey) {
  final parts = monthKey.split('-');
  if (parts.length != 2) return null;
  final year = int.tryParse(parts[0]);
  final month = int.tryParse(parts[1]);
  if (year == null || month == null) return null;
  return DateTime(year, month);
}

/// Formats date using a custom pattern
String formatCustom(DateTime date, String pattern) =>
    DateFormat(pattern).format(date);
```

### `lib/core/utils/locale_utils.dart`

```dart
import 'dart:io' show Platform;

import 'package:flutter_timezone/flutter_timezone.dart';
import 'package:intl/intl.dart';

/// Gets the device's current IANA timezone (e.g., 'America/New_York').
Future<String> getDeviceTimezone() async {
  try {
    return await FlutterTimezone.getLocalTimezone();
  } catch (_) {
    return DateTime.now().timeZoneName;
  }
}

/// Gets the currency symbol for the device's locale (e.g., '$', '€', '£').
String getCurrencySymbolForDeviceLocale() {
  var format = NumberFormat.simpleCurrency(locale: Platform.localeName);
  return format.currencySymbol;
}
```

### `lib/core/utils/num_utils.dart`

```dart
double? asDouble(dynamic value) {
  if (value == null) return null;
  if (value is num) return value.toDouble();
  return double.tryParse(value.toString());
}
```

### `lib/shared/extensions/context_extensions.dart`

```dart
import 'package:flutter/material.dart';
import '../../core/network/api_response.dart';
import '../../core/network/api_error.dart';
import '../../core/utils/message_utils.dart';

extension MessageExtension on BuildContext {
  void showError(String message, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    MessageUtils.showError(this, message, duration: duration, action: action);
  }

  void showSuccess(String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    MessageUtils.showSuccess(this, message, duration: duration, action: action);
  }

  void showInfo(String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    MessageUtils.showInfo(this, message, duration: duration, action: action);
  }

  void showWarning(String message, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    MessageUtils.showWarning(this, message, duration: duration, action: action);
  }

  void showApiError(ApiError error, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    MessageUtils.showApiError(this, error, duration: duration, action: action);
  }

  void showErrorFromResponse(ApiResponse response, {
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    MessageUtils.showErrorFromResponse(this, response, duration: duration, action: action);
  }

  void showSuccessFromResponse(ApiResponse response, {
    Duration duration = const Duration(seconds: 3),
    SnackBarAction? action,
  }) {
    MessageUtils.showSuccessFromResponse(this, response, duration: duration, action: action);
  }

  void showErrorWithCode(String code, String message, {
    Map<String, String>? codeMessageMap,
    Duration duration = const Duration(seconds: 4),
    SnackBarAction? action,
  }) {
    MessageUtils.showErrorWithCode(this, code, message,
      codeMessageMap: codeMessageMap, duration: duration, action: action);
  }
}

extension ThemeExtension on BuildContext {
  ThemeData get theme => Theme.of(this);
  TextTheme get textTheme => theme.textTheme;
  ColorScheme get colorScheme => theme.colorScheme;
  MediaQueryData get mediaQuery => MediaQuery.of(this);
  Size get screenSize => mediaQuery.size;
  double get screenWidth => screenSize.width;
  double get screenHeight => screenSize.height;
  EdgeInsets get padding => mediaQuery.padding;
  EdgeInsets get viewInsets => mediaQuery.viewInsets;
  bool get isKeyboardVisible => viewInsets.bottom > 0;
}
```

### `lib/shared/extensions/extensions.dart`

```dart
export 'context_extensions.dart';
```

### `lib/router/route_names.dart`

```dart
class RouteNames {
  RouteNames._();

  static const String splash = '/';
  static const String home = '/home';
}
```

### `lib/router/routes.dart`

```dart
import 'package:go_router/go_router.dart';

import '../features/home/presentation/screens/home_screen.dart';
import 'route_names.dart';

List<RouteBase> getRoutes() {
  return [
    GoRoute(
      path: RouteNames.home,
      builder: (context, state) => const HomeScreen(),
    ),
  ];
}
```

### `lib/router/app_router.dart`

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';

import '../core/providers/session_provider.dart';
import 'route_names.dart';
import 'routes.dart';

/// Routes that don't require authentication.
const _publicRoutes = [
  RouteNames.splash,
];

/// Notifier that triggers GoRouter redirect when session state changes.
class _AuthNotifier extends ChangeNotifier {
  SessionStatus _status = SessionStatus.initial;

  SessionStatus get status => _status;

  void update(SessionState session) {
    if (_status != session.status) {
      _status = session.status;
      notifyListeners();
    }
  }
}

final goRouterProvider = Provider<GoRouter>((ref) {
  final authNotifier = _AuthNotifier();

  ref.listen<SessionState>(sessionProvider, (_, next) {
    authNotifier.update(next);
  });

  return GoRouter(
    initialLocation: RouteNames.splash,
    refreshListenable: authNotifier,
    routes: getRoutes(),
    redirect: (context, state) {
      final session = ref.read(sessionProvider);
      final currentPath = state.matchedLocation;
      final isPublicRoute = _publicRoutes.contains(currentPath);

      // While still loading, stay on splash
      if (session.isLoading) {
        return currentPath == RouteNames.splash ? null : RouteNames.splash;
      }

      // Connection or server error → show error screen (add route as needed)
      if (session.hasConnectionError || session.hasServerError) {
        // TODO: Add connection error route
        return null;
      }

      // Authenticated user on a public route → go to home
      if (session.isAuthenticated && isPublicRoute) {
        return RouteNames.home;
      }

      // Unauthenticated user on a protected route → go to splash
      if (session.isUnauthenticated && !isPublicRoute) {
        return RouteNames.splash;
      }

      return null;
    },
  );
});
```

### `lib/features/home/presentation/screens/home_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../../../../core/theme/app_theme.dart';

class HomeScreen extends ConsumerWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final colors = AppTheme.colors(context);
    final typography = AppTheme.typography(context);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Home'),
      ),
      body: Center(
        child: Text(
          'Hello World',
          style: typography.headlineLarge.copyWith(color: colors.primary),
        ),
      ),
    );
  }
}
```

### `lib/app.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'core/providers/session_provider.dart';
import 'core/theme/app_theme.dart';
import 'router/app_router.dart';

class App extends ConsumerStatefulWidget {
  const App({super.key});

  @override
  ConsumerState<App> createState() => _AppState();
}

class _AppState extends ConsumerState<App> with WidgetsBindingObserver {
  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);

    // Bootstrap authentication check (outside build cycle)
    Future.microtask(() {
      ref.read(sessionProvider.notifier).verifyAuthentication();
    });
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    // TODO: Handle app lifecycle changes (e.g., refresh session on resume)
  }

  @override
  Widget build(BuildContext context) {
    final router = ref.watch(goRouterProvider);

    return MaterialApp.router(
      title: '{App Display Name}',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.system,
      routerConfig: router,
    );
  }
}
```

### `lib/main.dart`

Generate `main.dart` based on which optional services the user chose:

**Base (always):**
```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:shared_preferences/shared_preferences.dart';

import 'app.dart';
import 'core/providers/shared_preferences_provider.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  final sharedPreferences = await SharedPreferences.getInstance();

  runApp(
    ProviderScope(
      overrides: [
        sharedPreferencesProvider.overrideWithValue(sharedPreferences),
      ],
      child: const App(),
    ),
  );
}
```

**With NewRelic — add imports and wrap in runZonedGuarded:**
```dart
import 'dart:async';
import 'package:newrelic_mobile/newrelic_mobile.dart';
import 'core/services/analytics_service.dart';
import 'core/providers/analytics_provider.dart';
import 'core/constants/newrelic_constants.dart';

void main() async {
  runZonedGuarded(
    () async {
      WidgetsFlutterBinding.ensureInitialized();
      FlutterError.onError = NewrelicMobile.onError;
      await NewrelicMobile.instance.startAgent(newRelicConfig);

      final analyticsService = AnalyticsService(NewrelicMobile.instance);

      // ... other initialization ...

      runApp(
        ProviderScope(
          overrides: [
            // ... other overrides ...
            analyticsServiceProvider.overrideWithValue(analyticsService),
          ],
          child: const App(),
        ),
      );
    },
    (Object error, StackTrace stackTrace) {
      NewrelicMobile.instance.recordError(error, stackTrace);
    },
  );
}
```

**With RevenueCat — add imports and initialization:**
```dart
import 'core/services/purchase_service.dart';
import 'core/providers/purchase_provider.dart';

// In main(), before runApp:
final purchaseService = PurchaseService();
await purchaseService.initialize();

// Add to overrides:
purchaseServiceProvider.overrideWithValue(purchaseService),
```

---

## Conditional Files

### If NewRelic: `lib/core/constants/analytics_constants.dart`

```dart
/// Custom event types (table names for your analytics backend).
class AnalyticsEventTypes {
  static const String userAction = 'UserAction';
  static const String engagement = 'Engagement';
  static const String navigation = 'Navigation';
}

/// Analytics event names.
class AnalyticsEvents {
  static const String screenViewed = 'Screen Viewed';
}

/// Maps route paths to human-readable screen names for analytics.
const kScreenNames = <String, String>{
  '/': 'Splash',
  '/home': 'Home',
};
```

### If NewRelic: `lib/core/constants/newrelic_constants.dart`

```dart
import 'dart:io';

import 'package:{app_name}/core/constants/app_constants.dart';
import 'package:flutter/services.dart';
import 'package:newrelic_mobile/config.dart';

const _appTokeniOSDev = 'YOUR_IOS_DEV_TOKEN';
const _appTokenAndroidDev = 'YOUR_ANDROID_DEV_TOKEN';

const _appTokeniOSProd = 'YOUR_IOS_PROD_TOKEN';
const _appTokenAndroidProd = 'YOUR_ANDROID_PROD_TOKEN';

String get newRelicAppToken {
  if (appFlavor == flavorProd) {
    return Platform.isIOS ? _appTokeniOSProd : _appTokenAndroidProd;
  } else {
    return Platform.isIOS ? _appTokeniOSDev : _appTokenAndroidDev;
  }
}

Config get newRelicConfig {
  return Config(
    accessToken: newRelicAppToken,
    analyticsEventEnabled: true,
    networkErrorRequestEnabled: true,
    networkRequestEnabled: true,
    crashReportingEnabled: true,
    interactionTracingEnabled: true,
    httpResponseBodyCaptureEnabled: true,
    loggingEnabled: true,
    printStatementAsEventsEnabled: true,
    httpInstrumentationEnabled: true,
    offlineStorageEnabled: true,
  );
}
```

### If NewRelic: `lib/core/services/analytics_service.dart`

```dart
import 'package:newrelic_mobile/newrelic_mobile.dart';

import '../../data/models/user.dart';
import '../constants/analytics_constants.dart';

const breadCrumbName = 'navigation';

/// Thin wrapper around NewRelic for easy swapping/disabling.
class AnalyticsService {
  final NewrelicMobile _newrelicMobile;
  String? _previousScreenName;

  AnalyticsService(this._newrelicMobile);

  /// Identifies the user and sets profile properties.
  void identify({required User user, required bool isAnonymous}) {
    _newrelicMobile.setUserId(user.id);
    _newrelicMobile.setAttribute('name', user.name);
    _newrelicMobile.setAttribute('is_anonymous', isAnonymous);
    if (user.email != null && user.email!.isNotEmpty) {
      _newrelicMobile.setAttribute('email', user.email!);
    }
  }

  /// Resets identity and attributes. Call on sign out.
  void reset() {
    _newrelicMobile.setUserId('');
    _newrelicMobile.removeAttribute('name');
    _newrelicMobile.removeAttribute('is_anonymous');
    _newrelicMobile.removeAttribute('email');
  }

  /// Tracks a named event with optional properties.
  void track(String eventType, String eventName,
      [Map<String, dynamic>? properties]) {
    _newrelicMobile.recordCustomEvent(
      eventType,
      eventName: eventName,
      eventAttributes: properties,
    );
  }

  /// Tracks a screen view event from a route path.
  /// Deduplicates consecutive views of the same screen.
  void trackScreenView(String routePath) {
    final screenName = kScreenNames[routePath] ?? routePath;

    if (screenName == _previousScreenName) return;

    _newrelicMobile.recordBreadcrumb(
      breadCrumbName,
      eventAttributes: {
        'screen_name': screenName,
        if (_previousScreenName != null) 'previous_screen': _previousScreenName,
      },
    );

    _previousScreenName = screenName;
  }
}
```

### If NewRelic: `lib/core/providers/analytics_provider.dart`

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../services/analytics_service.dart';

final analyticsServiceProvider = Provider<AnalyticsService>((ref) {
  throw UnimplementedError(
    'AnalyticsService must be initialized in main.dart. '
    'Override this provider with an initialized instance.',
  );
});
```

### If RevenueCat: `lib/core/constants/revenue_cat_constants.dart`

```dart
import 'package:flutter/services.dart';

import 'app_constants.dart' show flavorProd;

const _kRevenueCatAppleApiKeyDev = 'YOUR_APPLE_DEV_KEY';
const _kRevenueCatGoogleApiKeyDev = 'YOUR_GOOGLE_DEV_KEY';

const _kRevenueCatAppleApiKeyProd = 'YOUR_APPLE_PROD_KEY';
const _kRevenueCatGoogleApiKeyProd = 'YOUR_GOOGLE_PROD_KEY';

String get revenueCatAppleApiKey {
  if (appFlavor == flavorProd) {
    return _kRevenueCatAppleApiKeyProd;
  } else {
    return _kRevenueCatAppleApiKeyDev;
  }
}

String get revenueCatGoogleApiKey {
  if (appFlavor == flavorProd) {
    return _kRevenueCatGoogleApiKeyProd;
  } else {
    return _kRevenueCatGoogleApiKeyDev;
  }
}
```

### If RevenueCat: `lib/core/services/purchase_service.dart`

```dart
import 'dart:io';

import 'package:flutter/services.dart';
import 'package:purchases_flutter/purchases_flutter.dart';

import '../constants/revenue_cat_constants.dart';

class PurchaseService {
  bool _isInitialized = false;

  Future<void> initialize() async {
    if (_isInitialized) return;

    final apiKey =
        Platform.isIOS ? revenueCatAppleApiKey : revenueCatGoogleApiKey;

    await Purchases.configure(PurchasesConfiguration(apiKey));
    _isInitialized = true;
  }

  Future<void> login(String userId) async => await Purchases.logIn(userId);
  Future<void> logout() async => await Purchases.logOut();

  Future<CustomerInfo?> purchaseProduct(StoreProduct product) async {
    try {
      final result =
          await Purchases.purchase(PurchaseParams.storeProduct(product));
      return result.customerInfo;
    } on PlatformException {
      return null;
    }
  }

  Future<CustomerInfo> restorePurchases() async =>
      await Purchases.restorePurchases();
}
```

### If RevenueCat: `lib/core/providers/purchase_provider.dart`

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:purchases_flutter/purchases_flutter.dart';

import '../services/purchase_service.dart';

final purchaseServiceProvider = Provider<PurchaseService>((ref) {
  throw UnimplementedError(
    'PurchaseService must be initialized in main.dart. '
    'Override this provider with an initialized instance.',
  );
});

class PurchaseState {
  final bool isLoading;
  final String? error;

  const PurchaseState({this.isLoading = false, this.error});

  PurchaseState copyWith({bool? isLoading, String? error}) {
    return PurchaseState(isLoading: isLoading ?? this.isLoading, error: error);
  }
}

class PurchaseController extends Notifier<PurchaseState> {
  @override
  PurchaseState build() => const PurchaseState();

  Future<void> initialize(String userId) async {
    await ref.read(purchaseServiceProvider).login(userId);
  }

  Future<bool> purchase(StoreProduct product) async {
    state = state.copyWith(isLoading: true, error: null);
    try {
      final result = await ref.read(purchaseServiceProvider).purchaseProduct(product);
      state = state.copyWith(isLoading: false);
      return result != null;
    } catch (e) {
      state = state.copyWith(isLoading: false, error: e.toString());
      return false;
    }
  }

  Future<bool> restore() async {
    state = state.copyWith(isLoading: true, error: null);
    try {
      final info = await ref.read(purchaseServiceProvider).restorePurchases();
      state = state.copyWith(isLoading: false);
      return info.entitlements.active.isNotEmpty;
    } catch (e) {
      state = state.copyWith(isLoading: false, error: e.toString());
      return false;
    }
  }

  Future<void> cleanup() async {
    await ref.read(purchaseServiceProvider).logout();
    state = const PurchaseState();
  }
}

final purchaseProvider = NotifierProvider<PurchaseController, PurchaseState>(() {
  return PurchaseController();
});
```

## Execution Steps

After asking the user the prerequisite questions:

1. **Add dependencies** using the Dart MCP `pub add` tool
2. **Create all directories** under `lib/`
3. **Write all files** listed above, substituting the user's app name and API URLs
4. **Conditionally include** NewRelic and RevenueCat files based on user answers
5. **Run `dart fix --apply`** using the Dart MCP tool to clean up any issues
6. **Run `dart format`** using the Dart MCP tool
7. **Verify** the project analyzes cleanly using the Dart MCP `analyze_files` tool

## Key Design Patterns

These patterns are baked into the scaffold — they aren't arbitrary choices, they're battle-tested conventions:

- **ThemeExtension for colors**: `AppColors` is a `ThemeExtension<AppColors>` so light/dark resolves automatically via `AppTheme.colors(context)`. No manual `isDark` checks needed.
- **Singleton typography/spacing**: `AppTypography.instance` and `AppSpacing.instance` are singletons because they don't change with theme.
- **Provider override pattern**: Services like SharedPreferences are declared as providers that throw `UnimplementedError` and must be overridden in `main.dart`. This makes the dependency explicit and testable.
- **SessionStorage wraps SharedPreferences**: Instead of scattering pref keys around, all session-related storage goes through `SessionStorage`.
- **ApiResponse with pattern matching**: The `when()` method forces handling both success and error cases. The `fromException()` factory converts DioExceptions into user-friendly messages.
- **GoRouter with auth redirect**: The `_AuthNotifier` bridges Riverpod session state to GoRouter's `refreshListenable`, triggering route redirects when auth state changes. Public routes are explicitly listed.
- **Context extensions**: `context.showError()`, `context.theme`, `context.screenWidth` etc. reduce boilerplate throughout the app.
- **Flavor-based configuration**: API URLs, analytics tokens, and RevenueCat keys support dev/prod flavors via `appFlavor` from Flutter's `services.dart`.
- **Resilient session verification**: Network and server errors preserve the session (don't log the user out); only auth errors (401/403) clear the session.
- **ConsumerStatefulWidget for App**: Uses `WidgetsBindingObserver` for app lifecycle events (resume, pause) enabling session refresh on app foreground.
- **Translucent AppBar**: AppBar background uses `.withValues(alpha: 0.95)` for a modern frosted-glass effect.
- **Cached DateFormat instances**: Date formatting uses top-level cached instances for better performance instead of creating new formatters per call.
