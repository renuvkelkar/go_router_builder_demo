# Go Router Builder Demo

This is a simple demo showcasing how to use `go_router_builder` for type-safe routing in Flutter.

## Setup

### 1. Add Dependencies (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  go_router: ^14.6.1
  go_router_builder: ^1.0.4

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
  build_runner: ^2.4.13
```

### 2. Router Configuration (app_router.dart)

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

part 'app_router.g.dart';

final GoRouter router = GoRouter(
  routes: $appRoutes,
  initialLocation: '/',
);

@TypedGoRoute<HomeRoute>(path: '/')
class HomeRoute extends GoRouteData {
  const HomeRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const HomePage();
  }
}
```

### 3. Navigation Usage

Use the generated route classes for type-safe navigation:

```dart
// Navigate to Profile
const ProfileRoute().go(context);

// Navigate with push
Future<T?> pushed = const ProfileRoute().push(context);

// Navigate with replacement
const ProfileRoute().pushReplacement(context);
```

### 4. Main App Setup

```dart
import 'package:flutter/material.dart';
import 'app_router.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      title: 'Go Router Builder Demo',
      routerConfig: router,
    );
  }
}
```

## Key Advantages

- **Type Safety**: Compile-time route checking
- **Generated Extensions**: Automatic `go()`, `push()`, `pushReplacement()` methods
- **IDE Support**: Better autocomplete and refactoring
- **Maintainability**: Centralized route definitions

## Commands for Development

```bash
# Install dependencies
flutter pub get

# Generate routes (one-time)
dart run build_runner build

# Watch for changes during development
dart run build_runner watch

# Clean and rebuild if you encounter issues
dart run build_runner build --delete-conflicting-outputs
```

## Routes in This Demo

1. **Home (`/`)** - Welcome page with navigation buttons
2. **Profile (`/profile`)** - Demo profile page with back navigation
3. **Settings (`/settings`)** - Settings page demonstrating navigation

## How It Works

1. Define route classes with `@TypedGoRoute` annotations
2. Place the routes list in `$appRoutes` for the router
3. Let `go_router_builder` generate extensions for type-safe navigation
4. Use the generated extension methods for navigation

The generated files are:
- `lib/app_router.g.dart` - Contains generated route definitions and navigation methods
