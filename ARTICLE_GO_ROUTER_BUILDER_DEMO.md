# Building a Go Router Builder Demo: A Complete Step-by-Step Guide

## Table of Contents
1. [Introduction](#introduction)
2. [What is go_router_builder?](#what-is-go_router_builder)
3. [Prerequisites](#prerequisites)
4. [Step-by-Step Implementation](#step-by-step-implementation)
5. [Understanding the Generated Code](#understanding-the-generated-code)
6. [Testing the Demo](#testing-the-demo)
7. [Key Benefits](#key-benefits)
8. [Troubleshooting](#troubleshooting)
9. [Conclusion](#conclusion)

## Introduction

In this article, we'll walk through creating a complete Flutter demo application using `go_router_builder` - a powerful code generation tool that provides type-safe routing for Flutter applications. This demo showcases how to set up a multi-page application with clean, maintainable navigation.

## What is go_router_builder?

`go_router_builder` is a code generation package that works with `go_router` to provide:
- **Type-safe routing**: Compile-time route checking
- **Generated navigation methods**: Automatic `.go()`, `.push()`, `.pushReplacement()` methods
- **IDE support**: Better autocomplete and refactoring
- **Maintainability**: Centralized route definitions

## Prerequisites

Before starting, ensure you have:
- Flutter SDK installed (version 3.8.1 or higher)
- A code editor (VS Code, Android Studio, etc.)
- Basic understanding of Flutter and Dart

## Step-by-Step Implementation

### Step 1: Create a New Flutter Project

```bash
flutter create go_router_builder_demo
cd go_router_builder_demo
```

### Step 2: Add Dependencies to pubspec.yaml

Update your `pubspec.yaml` file to include the necessary dependencies:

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

**Key Dependencies Explained:**
- `go_router`: The main routing package
- `go_router_builder`: Code generation for type-safe routes
- `build_runner`: Required for code generation

### Step 3: Install Dependencies

```bash
flutter pub get
```

### Step 4: Create the Router Configuration

Create a new file `lib/app_router.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

part 'app_router.g.dart'; // This file will be generated

final GoRouter router = GoRouter(
  routes: $appRoutes, // Generated routes
  initialLocation: '/',
);

// Route Definitions
@TypedGoRoute<HomeRoute>(path: '/')
class HomeRoute extends GoRouteData {
  const HomeRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const HomePage();
  }
}

@TypedGoRoute<ProfileRoute>(path: '/profile')
class ProfileRoute extends GoRouteData {
  const ProfileRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const ProfilePage();
  }
}

@TypedGoRoute<SettingsRoute>(path: '/settings')
class SettingsRoute extends GoRouteData {
  const SettingsRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const SettingsPage();
  }
}

// Page Widgets
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Home'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Text(
              'Welcome to Home Page!',
              style: TextStyle(fontSize: 24),
            ),
            const SizedBox(height: 20),
            Text(
              'This is a demo of go_router_builder',
              style: Theme.of(context).textTheme.bodyLarge,
            ),
            const SizedBox(height: 30),
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                ElevatedButton(
                  onPressed: () => const ProfileRoute().go(context),
                  child: const Text('Profile'),
                ),
                ElevatedButton(
                  onPressed: () => const SettingsRoute().go(context),
                  child: const Text('Settings'),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

class ProfilePage extends StatelessWidget {
  const ProfilePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Profile'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(
              Icons.person,
              size: 100,
              color: Colors.blue,
            ),
            const SizedBox(height: 20),
            const Text(
              'Profile Page',
              style: TextStyle(fontSize: 24),
            ),
            const SizedBox(height: 10),
            Text(
              'Navigate using go_router_builder',
              style: Theme.of(context).textTheme.bodyLarge,
            ),
            const SizedBox(height: 30),
            ElevatedButton(
              onPressed: () => const HomeRoute().go(context),
              child: const Text('Back to Home'),
            ),
          ],
        ),
      ),
    );
  }
}

class SettingsPage extends StatelessWidget {
  const SettingsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Settings'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            const Icon(
              Icons.settings,
              size: 100,
              color: Colors.orange,
            ),
            const SizedBox(height: 20),
            const Text(
              'Settings Page',
              style: TextStyle(fontSize: 24),
            ),
            const SizedBox(height: 10),
            Text(
              'Configure your app settings here',
              style: Theme.of(context).textTheme.bodyLarge,
            ),
            const SizedBox(height: 30),
            Column(
              children: [
                ElevatedButton(
                  onPressed: () => const HomeRoute().go(context),
                  child: const Text('Back to Home'),
                ),
                const SizedBox(height: 10),
                ElevatedButton(
                  onPressed: () => const ProfileRoute().go(context),
                  child: const Text('Go to Profile'),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

**Key Concepts Explained:**

1. **`@TypedGoRoute` Annotation**: Defines a route with a specific path
2. **`GoRouteData` Extension**: Each route extends this class
3. **`$appRoutes`**: Generated list of all routes
4. **Navigation Methods**: `.go()`, `.push()`, `.pushReplacement()` are generated automatically

### Step 5: Update main.dart

Replace the contents of `lib/main.dart`:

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
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
        useMaterial3: true,
      ),
      routerConfig: router,
    );
  }
}
```

**Key Changes:**
- Use `MaterialApp.router` instead of `MaterialApp`
- Pass the `router` configuration
- Remove the default `home` property

### Step 6: Generate the Route Code

Run the build runner to generate the route files:

```bash
# One-time generation
dart run build_runner build

# Watch for changes during development
dart run build_runner watch

# Clean and rebuild if you encounter issues
dart run build_runner build --delete-conflicting-outputs
```

This will create `lib/app_router.g.dart` with all the generated code.

### Step 7: Test the Application

```bash
# Run the app
flutter run

# Or run on a specific device
flutter run -d chrome
```

## Understanding the Generated Code

The build runner generates `lib/app_router.g.dart` with:

```dart
// GENERATED CODE - DO NOT MODIFY BY HAND

part of 'app_router.dart';

List<RouteBase> get $appRoutes => [
  $homeRoute,
  $profileRoute,
  $settingsRoute,
];

RouteBase get $homeRoute => GoRouteData.$route(
  path: '/',
  factory: $HomeRouteExtension._fromState,
);

extension $HomeRouteExtension on HomeRoute {
  static HomeRoute _fromState(GoRouterState state) => const HomeRoute();

  String get location => GoRouteData.$location('/');

  void go(BuildContext context) => context.go(location);
  Future<T?> push<T>(BuildContext context) => context.push<T>(location);
  void pushReplacement(BuildContext context) => context.pushReplacement(location);
}
```

**Generated Features:**
- **Route List**: `$appRoutes` contains all defined routes
- **Navigation Extensions**: Each route gets `.go()`, `.push()`, `.pushReplacement()` methods
- **Type Safety**: Compile-time checking of route parameters
- **Location Generation**: Automatic URL generation

## Testing the Demo

### Navigation Testing

1. **Home Page**: Shows welcome message and navigation buttons
2. **Profile Page**: Displays profile icon and back navigation
3. **Settings Page**: Shows settings icon and multiple navigation options

### Navigation Methods

```dart
// Navigate to a route
const ProfileRoute().go(context);

// Push a route (with back button)
Future<T?> result = const ProfileRoute().push(context);

// Replace current route
const ProfileRoute().pushReplacement(context);
```

## Key Benefits

### 1. Type Safety
- Compile-time route checking
- No more string-based route names
- IDE autocomplete support

### 2. Maintainability
- Centralized route definitions
- Easy refactoring
- Clear route structure

### 3. Developer Experience
- Better IDE support
- Automatic code generation
- Consistent navigation patterns

### 4. Performance
- Optimized route resolution
- Efficient navigation
- Minimal runtime overhead

## Troubleshooting

### Common Issues

1. **Build Runner Errors**
   ```bash
   # Clean and rebuild
   dart run build_runner clean
   dart run build_runner build --delete-conflicting-outputs
   ```

2. **Import Errors**
   - Ensure `part 'app_router.g.dart';` is included
   - Run build runner after adding new routes

3. **Navigation Not Working**
   - Check if routes are properly defined
   - Verify the router configuration in main.dart

4. **Generated File Issues**
   - Delete `lib/app_router.g.dart`
   - Run `dart run build_runner build`

### Development Workflow

```bash
# 1. Add new route to app_router.dart
# 2. Run build runner
dart run build_runner build

# 3. Test the changes
flutter run

# 4. For continuous development
dart run build_runner watch
```

## Advanced Features

### Adding Route Parameters

```dart
@TypedGoRoute<UserRoute>(path: '/user/:id')
class UserRoute extends GoRouteData {
  final String id;
  
  const UserRoute({required this.id});
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return UserPage(userId: id);
  }
}

// Usage
const UserRoute(id: '123').go(context);
```

### Nested Routes

```dart
@TypedGoRoute<DashboardRoute>(path: '/dashboard')
class DashboardRoute extends GoRouteData {
  const DashboardRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const DashboardPage();
  }
}
```

## Conclusion

This demo showcases the power of `go_router_builder` for creating type-safe, maintainable navigation in Flutter applications. The key advantages include:

- **Type Safety**: Compile-time route checking
- **Code Generation**: Automatic navigation methods
- **Developer Experience**: Better IDE support
- **Maintainability**: Centralized route management

By following this guide, you've created a fully functional demo that demonstrates the core concepts of go_router_builder. This foundation can be extended with more complex routing scenarios, nested routes, and advanced navigation patterns.

### Next Steps

1. **Add More Routes**: Experiment with different route patterns
2. **Route Parameters**: Implement dynamic routes with parameters
3. **Nested Navigation**: Create complex navigation hierarchies
4. **Route Guards**: Add authentication and authorization
5. **Deep Linking**: Handle external URL navigation

The generated code provides a solid foundation for building scalable Flutter applications with robust navigation systems.

---

**Resources:**
- [go_router Documentation](https://pub.dev/packages/go_router)
- [go_router_builder Documentation](https://pub.dev/packages/go_router_builder)
- [Flutter Navigation Guide](https://docs.flutter.dev/development/ui/navigation)
