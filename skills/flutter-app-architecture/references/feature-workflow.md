# Feature Implementation Workflow

Follow this workflow when implementing new features.

## Checklist

```
Feature: [Feature Name]
- [ ] 1. Plan structure
- [ ] 2. Create data model (if needed)
- [ ] 3. Create repository (if API involved)
- [ ] 4. Register repository provider in data/repositories/repo_provider.dart
- [ ] 5. Create controller
- [ ] 6. Wire controller to provider
- [ ] 7. Create screen
- [ ] 8. Create screen args file (if screen takes args)
- [ ] 9. Add route
- [ ] 10. Create navigation extension
- [ ] 11. Test navigation
```

## Step 1: Plan Structure

```
features/<feature>/
├── presentation/
│   ├── screens/<screen_name>/
│   │   ├── <screen_name>_screen.dart
│   │   ├── <screen_name>_screen_args.dart   # If screen takes args
│   │   └── <screen_name>_navigation.dart
│   └── widgets/
│       └── <feature>_widget.dart
└── providers/
    ├── <feature>_controller.dart
    └── <feature>_provider.dart
```

## Step 2: Create Data Model

```dart
// data/models/<domain>/<model>.dart
class MyModel {
  final String id;
  final String name;
  final DateTime createdAt;

  MyModel({required this.id, required this.name, required this.createdAt});

  factory MyModel.fromJson(Map<String, dynamic> json) {
    return MyModel(
      id: json['id'] as String,
      name: json['name'] as String,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'name': name,
    'created_at': createdAt.toIso8601String(),
  };
}
```

## Step 3: Create Repository

See [networking.md](networking.md) for detailed repository patterns.

```dart
// data/repositories/<domain>/<domain>_repository.dart
abstract class MyRepository {
  Future<ApiResponse<MyModel>> fetchData();
  Future<ApiResponse<MyModel>> createItem(Map<String, dynamic> data);
}

// data/repositories/<domain>/<domain>_repository_impl.dart
class MyRepositoryImpl implements MyRepository {
  final Dio _dio;
  MyRepositoryImpl({required Dio dio}) : _dio = dio;

  @override
  Future<ApiResponse<MyModel>> fetchData() async {
    try {
      final response = await _dio.get('/v1/data');
      return ApiResponse.fromResponse(
        response.data,
        dataParser: (data) => MyModel.fromJson(data as Map<String, dynamic>),
      );
    } on Exception catch (e) {
      return ApiResponse.fromException(e);
    }
  }
}
```

## Step 4: Register Repository Provider

Add the provider to the central `data/repositories/repo_provider.dart` file:

```dart
// data/repositories/repo_provider.dart
final myRepositoryProvider = Provider<MyRepository>((ref) {
  final dio = ref.watch(dioProvider);
  return MyRepositoryImpl(dio: dio);
});
```

**Note**: Never define providers inside `*_impl.dart` files. All repository providers live in `repo_provider.dart`.

See [riverpod.md](riverpod.md) for detailed controller patterns.

```dart
// features/<feature>/providers/<feature>_controller.dart
class MyFeatureController extends AsyncNotifier<MyModel?> {
  @override
  Future<MyModel?> build() async => null;

  Future<void> loadData() async {
    state = const AsyncValue.loading();

    final response = await ref.read(myRepositoryProvider).fetchData();

    response.when(
      success: (data) => state = AsyncValue.data(data),
      error: (error) => state = AsyncValue.error(error, StackTrace.current),
    );
  }

  Future<void> refresh() async {
    state = const AsyncValue.loading();
    await loadData();
  }
}
```

## Step 6: Wire Controller to Provider

```dart
// features/<feature>/providers/<feature>_provider.dart
final myFeatureProvider = AsyncNotifierProvider<MyFeatureController, MyModel?>(
  () => MyFeatureController(),
);
```

## Step 7: Create Screen

See [widgets.md](widgets.md) for widget type selection.

```dart
// features/<feature>/presentation/screens/<screen_name>/<screen_name>_screen.dart
class MyFeatureScreen extends ConsumerStatefulWidget {
  const MyFeatureScreen({super.key});

  @override
  ConsumerState<MyFeatureScreen> createState() => _MyFeatureScreenState();
}

class _MyFeatureScreenState extends ConsumerState<MyFeatureScreen> {
  @override
  void initState() {
    super.initState();
    Future.microtask(() {
      ref.read(myFeatureProvider.notifier).loadData();
    });
  }

  @override
  Widget build(BuildContext context) {
    final state = ref.watch(myFeatureProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('My Feature')),
      body: state.when(
        data: (data) => data != null
            ? _buildContent(data)
            : const Center(child: Text('No data')),
        loading: () => const Center(child: LoadingIndicator()),
        error: (err, stack) => ErrorView(
          message: err.toString(),
          onRetry: () => ref.read(myFeatureProvider.notifier).loadData(),
        ),
      ),
    );
  }

  Widget _buildContent(MyModel data) {
    return RefreshIndicator(
      onRefresh: () => ref.read(myFeatureProvider.notifier).refresh(),
      child: ListView(
        padding: AppSpacing.paddingMD,
        children: [
          Text(data.name, style: Theme.of(context).textTheme.titleLarge),
        ],
      ),
    );
  }
}
```

## Step 8: Create Screen Args (if screen takes args)

Args live in a **separate file** to avoid circular dependencies between screen and navigation.

```dart
// features/<feature>/presentation/screens/<screen_name>/<screen_name>_screen_args.dart
class MyFeatureScreenArgs {
  final String id;
  final String title;

  const MyFeatureScreenArgs({required this.id, required this.title});

  factory MyFeatureScreenArgs.fromMap(Map<String, dynamic> map) {
    return MyFeatureScreenArgs(
      id: map['id'] as String,
      title: map['title'] as String,
    );
  }

  Map<String, dynamic> toMap() => {'id': id, 'title': title};
}
```

Then import it in the screen file:

```dart
// <screen_name>_screen.dart
import '<screen_name>_screen_args.dart';

class MyFeatureScreen extends ConsumerStatefulWidget {
  final MyFeatureScreenArgs? args;
  const MyFeatureScreen({super.key, this.args});
  // ...
}
```

## Step 9: Add Route

See [routing.md](routing.md) for detailed routing patterns.

```dart
// router/route_names.dart
class RouteNames {
  static const String myFeature = '/my-feature';
}
```

**Without args** — import navigation file, use const screen:

```dart
// router/routes.dart
import '../features/<feature>/presentation/screens/<screen_name>/<screen_name>_navigation.dart';

GoRoute(
  path: RouteNames.myFeature,
  builder: (context, state) => const MyFeatureScreen(),
),
```

**With args** — import navigation file, cast extra as `Map<String, dynamic>?`, deserialize with `.fromMap()`:

```dart
// router/routes.dart
import '../features/<feature>/presentation/screens/<screen_name>/<screen_name>_navigation.dart';

GoRoute(
  path: RouteNames.myFeature,
  builder: (context, state) {
    final args = state.extra as Map<String, dynamic>?;
    return MyFeatureScreen(args: MyFeatureScreenArgs.fromMap(args!));
  },
),
```

**Note**: Always import the **navigation file** in routes.dart (not the screen file directly). The navigation file re-exports the screen and args.

## Step 10: Create Navigation Extension

The navigation file is the **public entry point** for the screen folder. It imports and re-exports the screen and args files.

**Without args:**

```dart
// <screen_name>_navigation.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../../router/route_names.dart';
import '<screen_name>_screen.dart';

export '<screen_name>_screen.dart';

extension MyFeatureScreenNavigation on MyFeatureScreen {
  static void go(BuildContext context) {
    context.go(RouteNames.myFeature);
  }

  static void push(BuildContext context) {
    context.push(RouteNames.myFeature);
  }
}
```

**With args** — takes individual named parameters, constructs args internally, passes `.toMap()` as extra:

```dart
// <screen_name>_navigation.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../../router/route_names.dart';
import '<screen_name>_screen.dart';
import '<screen_name>_screen_args.dart';

export '<screen_name>_screen.dart';
export '<screen_name>_screen_args.dart';

extension MyFeatureScreenNavigation on MyFeatureScreen {
  static void go(
    BuildContext context, {
    required String id,
    required String title,
  }) {
    context.go(
      RouteNames.myFeature,
      extra: MyFeatureScreenArgs(id: id, title: title).toMap(),
    );
  }

  static void push(
    BuildContext context, {
    required String id,
    required String title,
  }) {
    context.push(
      RouteNames.myFeature,
      extra: MyFeatureScreenArgs(id: id, title: title).toMap(),
    );
  }
}
```

## Step 11: Test Navigation

```dart
// Without args
MyFeatureScreenNavigation.go(context);

// With args — pass individual named parameters
MyFeatureScreenNavigation.push(context, id: '1', title: 'Hello');
```

---

## Complete Example: Product Details

### File Structure

```
features/product_details/
├── presentation/
│   ├── screens/product_details/
│   │   ├── product_details_screen.dart
│   │   ├── product_details_screen_args.dart
│   │   └── product_details_navigation.dart
│   └── widgets/
│       ├── product_header.dart
│       └── product_info_section.dart
└── providers/
    ├── product_details_controller.dart
    └── product_details_provider.dart

data/
├── models/product/product.dart
└── repositories/product/
    ├── product_repository.dart
    └── product_repository_impl.dart
```

### Model

```dart
class Product {
  final String id;
  final String name;
  final String description;
  final double price;

  Product({required this.id, required this.name, required this.description, required this.price});

  factory Product.fromJson(Map<String, dynamic> json) => Product(
    id: json['id'] as String,
    name: json['name'] as String,
    description: json['description'] as String,
    price: (json['price'] as num).toDouble(),
  );
}
```

### Repository

```dart
// data/repositories/product/product_repository.dart
abstract class ProductRepository {
  Future<ApiResponse<Product>> getProduct(String id);
}

// data/repositories/product/product_repository_impl.dart
class ProductRepositoryImpl implements ProductRepository {
  final Dio _dio;
  ProductRepositoryImpl({required Dio dio}) : _dio = dio;

  @override
  Future<ApiResponse<Product>> getProduct(String id) async {
    try {
      final response = await _dio.get('/v1/products/$id');
      return ApiResponse.fromResponse(
        response.data,
        dataParser: (data) => Product.fromJson(data as Map<String, dynamic>),
      );
    } on Exception catch (e) {
      return ApiResponse.fromException(e);
    }
  }
}

// data/repositories/repo_provider.dart (add to existing file)
final productRepositoryProvider = Provider<ProductRepository>((ref) {
  final dio = ref.watch(dioProvider);
  return ProductRepositoryImpl(dio: dio);
});
```

### Controller & Provider

```dart
// product_details_controller.dart
class ProductDetailsController extends AsyncNotifier<Product?> {
  @override
  Future<Product?> build() async => null;

  Future<void> loadProduct(String id) async {
    state = const AsyncValue.loading();
    final response = await ref.read(productRepositoryProvider).getProduct(id);
    response.when(
      success: (product) => state = AsyncValue.data(product),
      error: (e) => state = AsyncValue.error(e, StackTrace.current),
    );
  }
}

// product_details_provider.dart
final productDetailsProvider = AsyncNotifierProvider<ProductDetailsController, Product?>(
  () => ProductDetailsController(),
);
```

### Screen Args

```dart
// product_details_screen_args.dart
class ProductDetailsScreenArgs {
  final String productId;

  const ProductDetailsScreenArgs({required this.productId});

  factory ProductDetailsScreenArgs.fromMap(Map<String, dynamic> map) {
    return ProductDetailsScreenArgs(productId: map['productId'] as String);
  }

  Map<String, dynamic> toMap() => {'productId': productId};
}
```

### Route & Navigation

```dart
// route_names.dart
static const String productDetails = '/product-details';

// routes.dart — imports navigation file (re-exports screen + args)
import '../features/product_details/presentation/screens/product_details/product_details_navigation.dart';

GoRoute(
  path: RouteNames.productDetails,
  builder: (context, state) {
    final args = state.extra as Map<String, dynamic>?;
    return ProductDetailsScreen(args: ProductDetailsScreenArgs.fromMap(args!));
  },
),

// product_details_navigation.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../../../../../router/route_names.dart';
import 'product_details_screen.dart';
import 'product_details_screen_args.dart';

export 'product_details_screen.dart';
export 'product_details_screen_args.dart';

extension ProductDetailsScreenNavigation on ProductDetailsScreen {
  static void go(
    BuildContext context, {
    required String productId,
  }) {
    context.go(
      RouteNames.productDetails,
      extra: ProductDetailsScreenArgs(productId: productId).toMap(),
    );
  }

  static void push(
    BuildContext context, {
    required String productId,
  }) {
    context.push(
      RouteNames.productDetails,
      extra: ProductDetailsScreenArgs(productId: productId).toMap(),
    );
  }
}

// Usage — individual named parameters
ProductDetailsScreenNavigation.push(context, productId: product.id);
```
