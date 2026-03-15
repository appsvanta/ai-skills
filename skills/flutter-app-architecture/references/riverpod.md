# Riverpod Patterns Reference

## Provider Types

### Provider (Immutable)

Use for static, computed, or injected dependencies that never change.

```dart
// Dependency injection
final dioProvider = Provider<Dio>((ref) {
  return Dio(BaseOptions(baseUrl: ApiConstants.baseUrl));
});

final authRepositoryProvider = Provider<AuthRepository>((ref) {
  return AuthRepositoryImpl(ref.watch(dioProvider));
});
```

### NotifierProvider (Mutable, Synchronous)

Use for simple, synchronous state that needs modification.

```dart
final counterProvider = NotifierProvider<CounterNotifier, int>(() {
  return CounterNotifier();
});

class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state++;
  void decrement() => state--;
}
```

### AsyncNotifierProvider (Mutable, Asynchronous)

Use for complex async state like auth, data fetching, API calls.

```dart
final userProvider = AsyncNotifierProvider<UserController, User?>(
  () => UserController(),
);

class UserController extends AsyncNotifier<User?> {
  @override
  Future<User?> build() async => null;

  Future<void> loadUser(String id) async {
    state = const AsyncValue.loading();
    final response = await ref.read(userRepositoryProvider).getUser(id);

    response.when(
      success: (user) => state = AsyncValue.data(user),
      error: (error) => state = AsyncValue.error(error, StackTrace.current),
    );
  }
}
```

## Reading Providers

### ref.watch() - Reactive Updates

Use in `build()` methods. Widget rebuilds when state changes.

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  final user = ref.watch(userProvider);  // Rebuilds on change
  return Text(user.name);
}
```

### ref.read() - One-Time Read

Use in callbacks, event handlers, initState. Does not listen for changes.

```dart
ElevatedButton(
  onPressed: () {
    ref.read(counterProvider.notifier).increment();  // One-time read
  },
  child: Text('Increment'),
)
```

### ref.listen() - Side Effects

Use for side effects like showing snackbars, navigation.

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  ref.listen(authProvider, (prev, next) {
    next.whenOrNull(
      error: (e, _) => ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(e.toString())),
      ),
    );
  });
  // ...
}
```

## In Other Providers

```dart
class MyController extends AsyncNotifier<Data> {
  @override
  Future<Data> build() async {
    final dio = ref.watch(dioProvider);      // Watch dependencies
    final sessionId = ref.read(sessionIdProvider);  // Read without watching
    return fetchData();
  }
}
```

## AsyncValue Handling

### In Controllers

```dart
class DataController extends AsyncNotifier<List<Item>> {
  @override
  Future<List<Item>> build() async => [];

  Future<void> loadData() async {
    state = const AsyncValue.loading();

    final response = await ref.read(repositoryProvider).fetch();

    response.when(
      success: (data) => state = AsyncValue.data(data),
      error: (e) => state = AsyncValue.error(e, StackTrace.current),
    );
  }

  void addItem(Item item) {
    state = AsyncValue.data([...state.value ?? [], item]);
  }
}
```

### In UI

```dart
return state.when(
  data: (data) => MyContent(data: data),
  loading: () => const LoadingIndicator(),
  error: (err, stack) => ErrorView(message: err.toString()),
);
```

## Common Patterns

### Pagination

```dart
class PaginatedController extends AsyncNotifier<List<Item>> {
  int _page = 1;
  bool _hasMore = true;

  @override
  Future<List<Item>> build() async => [];

  Future<void> loadMore() async {
    if (!_hasMore) return;

    final response = await ref.read(repositoryProvider).fetchItems(page: _page);

    response.when(
      success: (items) {
        if (items.isEmpty) {
          _hasMore = false;
        } else {
          state = AsyncValue.data([...state.value ?? [], ...items]);
          _page++;
        }
      },
      error: (e) => state = AsyncValue.error(e, StackTrace.current),
    );
  }
}
```

### Refresh

```dart
Future<void> refresh() async {
  state = const AsyncValue.loading();
  _page = 1;
  _hasMore = true;
  await loadData();
}
```

## Best Practices

| Do | Don't |
|----|-------|
| `ref.watch()` in build methods | `ref.read()` in build methods |
| `ref.read()` in callbacks | `ref.watch()` in callbacks |
| Separate controller from provider | Mix logic with declaration |
| Use AsyncValue pattern | Manual loading/error state |
| Read dependencies in methods | Store ref in instance variables |
