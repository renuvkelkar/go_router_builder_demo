# Go Router Builder - Quick Reference Guide

## Essential Commands

### Setup Commands
```bash
# Create new Flutter project
flutter create go_router_builder_demo
cd go_router_builder_demo

# Add dependencies
flutter pub get

# Generate routes (one-time)
dart run build_runner build

# Watch for changes during development
dart run build_runner watch

# Clean and rebuild if issues occur
dart run build_runner build --delete-conflicting-outputs
```

### Development Commands
```bash
# Run the app
flutter run

# Run on specific device
flutter run -d chrome
flutter run -d macos

# Analyze code
flutter analyze

# Check for issues
flutter doctor
```

## Key Dependencies (pubspec.yaml)

```yaml
dependencies:
  go_router: ^14.6.1
  go_router_builder: ^1.0.4

dev_dependencies:
  build_runner: ^2.4.13
```

## Basic Route Definition

```dart
@TypedGoRoute<HomeRoute>(path: '/')
class HomeRoute extends GoRouteData {
  const HomeRoute();
  
  @override
  Widget build(BuildContext context, GoRouterState state) {
    return const HomePage();
  }
}
```

## Navigation Methods

```dart
// Navigate to route
const ProfileRoute().go(context);

// Push route (with back button)
const ProfileRoute().push(context);

// Replace current route
const ProfileRoute().pushReplacement(context);
```

## Router Configuration

```dart
final GoRouter router = GoRouter(
  routes: $appRoutes, // Generated routes
  initialLocation: '/',
);
```

## Main App Setup

```dart
MaterialApp.router(
  title: 'App Title',
  routerConfig: router,
)
```

## File Structure

```
lib/
├── main.dart              # App entry point
├── app_router.dart        # Route definitions
└── app_router.g.dart      # Generated code (don't edit)
```

## Common Patterns

### Route with Parameters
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
```

### Multiple Routes
```dart
@TypedGoRoute<HomeRoute>(path: '/')
class HomeRoute extends GoRouteData { /* ... */ }

@TypedGoRoute<ProfileRoute>(path: '/profile')
class ProfileRoute extends GoRouteData { /* ... */ }

@TypedGoRoute<SettingsRoute>(path: '/settings')
class SettingsRoute extends GoRouteData { /* ... */ }
```

## Troubleshooting

### Build Issues
```bash
# Clean build
dart run build_runner clean
dart run build_runner build --delete-conflicting-outputs
```

### Import Errors
- Ensure `part 'app_router.g.dart';` is included
- Run build runner after changes

### Navigation Issues
- Check route definitions
- Verify router configuration
- Ensure generated files are up to date

## Generated Code Features

- **`$appRoutes`**: List of all routes
- **`.go()`**: Navigate to route
- **`.push()`**: Push route with back button
- **`.pushReplacement()`**: Replace current route
- **Type Safety**: Compile-time route checking

## Best Practices

1. **Always run build runner** after adding new routes
2. **Don't edit generated files** (app_router.g.dart)
3. **Use meaningful route names** for better maintainability
4. **Group related routes** in the same file
5. **Test navigation** on different platforms

## Development Workflow

1. Define route in `app_router.dart`
2. Run `dart run build_runner build`
3. Use generated navigation methods
4. Test the navigation
5. Repeat for new routes

---

**Remember**: The generated code provides type-safe navigation methods automatically. Always use the generated `.go()`, `.push()`, and `.pushReplacement()` methods instead of manual navigation.
