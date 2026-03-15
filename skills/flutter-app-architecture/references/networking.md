# Networking Reference

## Dio Setup

The Dio client is configured in `core/network/dio_provider.dart`:

```dart
final dioProvider = Provider<Dio>((ref) {
  final dio = Dio(
    BaseOptions(
      baseUrl: ApiConstants.baseUrl,
      connectTimeout: ApiConstants.connectTimeout,
      receiveTimeout: ApiConstants.receiveTimeout,
      headers: ApiConstants.defaultHeaders,
    ),
  );

  dio.interceptors.add(AuthInterceptor(ref));
  dio.interceptors.add(LogInterceptor(requestBody: true, responseBody: true));

  return dio;
});
```

## ApiResponse Wrapper

All API responses are wrapped in `ApiResponse<T>` for consistent error handling.

### Creating Responses

```dart
// Success
final response = ApiResponse<User>.success(
  message: 'User fetched',
  data: user,
);

// From API response
final response = ApiResponse.fromResponse(
  responseData,
  dataParser: (data) => User.fromJson(data as Map<String, dynamic>),
);

// Error
final response = ApiResponse<User>.error(apiError);

// From exception (handles DioException)
final response = ApiResponse<User>.fromException(exception);
```

### Pattern Matching

```dart
response.when(
  success: (data) => print('Success: $data'),
  error: (error) => print('Error: ${error.message}'),
);
```

## HTTP Methods

### GET Request

```dart
final response = await _dio.get('/v1/users');
```

### GET with Query Parameters

```dart
final response = await _dio.get(
  '/v1/users',
  queryParameters: {'page': 1, 'limit': 10},
);
```

### POST Request

```dart
final response = await _dio.post(
  '/v1/users',
  data: {'name': 'John', 'email': 'john@example.com'},
);
```

### PUT Request

```dart
final response = await _dio.put(
  '/v1/users/123',
  data: {'name': 'Jane'},
);
```

### DELETE Request

```dart
final response = await _dio.delete('/v1/users/123');
```

### File Upload (multipart/form-data)

```dart
final formData = FormData.fromMap({
  'file': await MultipartFile.fromFile(filePath, filename: 'photo.jpg'),
  'name': 'John',
});
final response = await _dio.post('/v1/upload', data: formData);
```

## Repository Pattern

### Interface

```dart
// data/repositories/user/user_repository.dart
abstract class UserRepository {
  Future<ApiResponse<User>> getUser(String id);
  Future<ApiResponse<List<User>>> getUsers();
  Future<ApiResponse<User>> updateUser(String id, Map<String, dynamic> data);
}
```

### Implementation

```dart
// data/repositories/user/user_repository_impl.dart
class UserRepositoryImpl implements UserRepository {
  final Dio _dio;
  UserRepositoryImpl({required Dio dio}) : _dio = dio;

  @override
  Future<ApiResponse<User>> getUser(String id) async {
    try {
      final response = await _dio.get('/v1/users/$id');
      return ApiResponse.fromResponse(
        response.data,
        dataParser: (data) => User.fromJson(data as Map<String, dynamic>),
      );
    } on Exception catch (e) {
      return ApiResponse.fromException(e);
    }
  }

  @override
  Future<ApiResponse<List<User>>> getUsers() async {
    try {
      final response = await _dio.get('/v1/users');
      return ApiResponse.fromResponse(
        response.data,
        dataParser: (data) => (data as List)
            .map((item) => User.fromJson(item as Map<String, dynamic>))
            .toList(),
      );
    } on Exception catch (e) {
      return ApiResponse.fromException(e);
    }
  }
}
```

### Provider Registration

All repository providers are centralized in `data/repositories/repo_provider.dart`:

```dart
// data/repositories/repo_provider.dart
final userRepositoryProvider = Provider<UserRepository>((ref) {
  final dio = ref.watch(dioProvider);
  return UserRepositoryImpl(dio: dio);
});
```

**Note**: Never define providers inside `*_impl.dart` files. Always add them to `repo_provider.dart`.

## Error Handling

Always wrap Dio calls in try-catch and return `ApiResponse.fromException(e)`:

```dart
Future<ApiResponse<Data>> fetchData() async {
  try {
    final response = await _dio.get('/v1/data');
    return ApiResponse.fromResponse(
      response.data,
      dataParser: (data) => Data.fromJson(data as Map<String, dynamic>),
    );
  } on Exception catch (e) {
    return ApiResponse.fromException(e);
  }
}
```

## Checklist

- [ ] Wrap all Dio calls in try-catch
- [ ] Return `ApiResponse.fromException(e)` in catch blocks
- [ ] Use `response.when()` pattern when consuming responses
- [ ] Define repository interface before implementation
- [ ] Register provider in `data/repositories/repo_provider.dart` (not in impl file)
