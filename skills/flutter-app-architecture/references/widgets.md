# Widgets Reference

## Shared Widgets

Located in `lib/shared/widgets/`. Reusable, theme-aware components.

### PrimaryButton

```dart
PrimaryButton(
  text: 'Submit',
  onPressed: () {},
  isLoading: false,
)
```

### LoadingIndicator

```dart
const LoadingIndicator()
```

### ErrorView

```dart
ErrorView(
  message: 'Something went wrong',
  onRetry: () {},
)
```

### CustomTextField

```dart
CustomTextField(
  label: 'Email',
  controller: _emailController,
  validator: (value) {
    if (value?.isEmpty ?? true) return 'Email is required';
    return null;
  },
)
```

## Widget Types

### StatelessWidget

Use when no mutable state is needed.

```dart
class MyWidget extends StatelessWidget {
  final String title;

  const MyWidget({super.key, required this.title});

  @override
  Widget build(BuildContext context) {
    return Text(title);
  }
}
```

### StatefulWidget

Use for local mutable state (toggles, animations, controllers).

```dart
class MyWidget extends StatefulWidget {
  const MyWidget({super.key});

  @override
  State<MyWidget> createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  bool _isVisible = false;

  @override
  Widget build(BuildContext context) {
    return IconButton(
      icon: Icon(_isVisible ? Icons.visibility : Icons.visibility_off),
      onPressed: () => setState(() => _isVisible = !_isVisible),
    );
  }
}
```

### ConsumerWidget

Use when Riverpod state is needed.

```dart
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final data = ref.watch(myProvider);
    return Text(data.toString());
  }
}
```

### ConsumerStatefulWidget

Use when both Riverpod state AND local state are needed.

```dart
class MyScreen extends ConsumerStatefulWidget {
  const MyScreen({super.key});

  @override
  ConsumerState<MyScreen> createState() => _MyScreenState();
}

class _MyScreenState extends ConsumerState<MyScreen> {
  final _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    Future.microtask(() {
      ref.read(myProvider.notifier).loadData();
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final state = ref.watch(myProvider);
    return state.when(
      data: (data) => MyContent(data: data),
      loading: () => const LoadingIndicator(),
      error: (e, _) => ErrorView(message: e.toString()),
    );
  }
}
```

## Creating Shared Widgets

### Template

```dart
// shared/widgets/my_widget.dart

/// A reusable widget that displays...
class MyWidget extends StatelessWidget {
  final String title;
  final VoidCallback? onTap;
  final bool isLoading;

  const MyWidget({
    super.key,
    required this.title,
    this.onTap,
    this.isLoading = false,
  });

  @override
  Widget build(BuildContext context) {
    final colors = AppTheme.colors(context);
    final spacing = AppTheme.spacing(context);
    final typography = AppTheme.typography(context);

    if (isLoading) {
      return const LoadingIndicator();
    }

    return GestureDetector(
      onTap: onTap,
      child: Container(
        padding: spacing.paddingMD,
        decoration: BoxDecoration(
          color: colors.surface,
          borderRadius: spacing.borderRadiusMD,
        ),
        child: Text(
          title,
          style: typography.titleMedium.copyWith(
            color: colors.textPrimary,
          ),
        ),
      ),
    );
  }
}
```

### Checklist

- [ ] Theme-aware: Use `AppTheme.colors/spacing/typography(context)` not hardcoded values
- [ ] Reusable: Accept parameters for customization
- [ ] Handle states: Loading/error/empty states
- [ ] Use const constructors where possible
- [ ] Pure: Avoid side effects in build()

## Feature-Specific Widgets

Located in `features/<feature>/presentation/widgets/`.

```dart
// features/home/presentation/widgets/trending_section.dart
class TrendingSection extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final trendingItems = ref.watch(trendingItemsProvider);

    return trendingItems.when(
      data: (items) => ListView.builder(
        itemCount: items.length,
        itemBuilder: (context, index) => TrendingCard(item: items[index]),
      ),
      loading: () => const LoadingIndicator(),
      error: (err, stack) => ErrorView(message: err.toString()),
    );
  }
}
```

## Form Handling

```dart
class MyFormScreen extends ConsumerStatefulWidget {
  @override
  ConsumerState<MyFormScreen> createState() => _MyFormScreenState();
}

class _MyFormScreenState extends ConsumerState<MyFormScreen> {
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();

  @override
  void dispose() {
    _nameController.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    if (_formKey.currentState!.validate()) {
      final success = await ref.read(myProvider.notifier).submitForm({
        'name': _nameController.text,
      });

      if (success && mounted) {
        context.pop();
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      child: Column(
        children: [
          CustomTextField(
            controller: _nameController,
            label: 'Name',
            validator: (value) {
              if (value?.isEmpty ?? true) return 'Name is required';
              return null;
            },
          ),
          PrimaryButton(text: 'Submit', onPressed: _submit),
        ],
      ),
    );
  }
}
```

## Guidelines

### Do

- Small, focused widgets with single responsibility
- Use const constructors
- Break complex screens into smaller widgets
- Use theme colors and spacing constants

### Don't

- Large widgets handling multiple concerns
- Logic in build methods (move to controller)
- Hardcoded colors or dimensions
