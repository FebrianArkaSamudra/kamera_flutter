# Camera and Photo Filter App

This Flutter application demonstrates the use of camera functionality and photo filtering capabilities. Users can take photos and apply color filters to them.

## Features

1. Camera Capture
   - Access device camera
   - Preview camera feed
   - Capture photos
   
2. Photo Filtering
   - Apply color filters to captured photos
   - Interactive carousel of filter options
   - Real-time filter preview

## Code Explanation

### Understanding `async` in Practical 1

The `async` keyword in the `main()` function is essential because:

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final cameras = await availableCameras();
  final firstCamera = cameras.first;
  // ...
}
```

1. `async` allows the use of `await` inside the function
2. It's necessary because `availableCameras()` returns a Future - it takes time to check and get permission for camera access
3. We need to wait for the camera list before starting the app, as the camera is required for the first screen

### Understanding Annotations

#### `@immutable`

The `@immutable` annotation (used in FilterSelector, FilterItem, etc.) indicates that:
1. The class and its fields cannot be changed after initialization
2. All instance fields must be `final`
3. Helps enforce immutability at compile time
4. Improves performance by allowing Flutter to optimize rendering

Example:
```dart
@immutable
class FilterItem extends StatelessWidget {
  final Color color;  // Must be final due to @immutable
  final VoidCallback? onFilterSelected;
  
  const FilterItem({
    super.key,
    required this.color,
    this.onFilterSelected,
  });
}
```

#### `@override`

The `@override` annotation:
1. Indicates that a method is intentionally overriding a method from a superclass
2. Helps catch errors if the superclass method signature changes
3. Makes code more readable by explicitly showing inheritance

Example:
```dart
@override
Widget build(BuildContext context) {
  return GestureDetector(
    onTap: onFilterSelected,
    child: AspectRatio(
      aspectRatio: 1.0,
      child: // ...
    ),
  );
}
```

## Application Flow

1. App starts and initializes camera
2. User sees camera preview screen
3. User takes a photo
4. App navigates to filter screen
5. User can apply and preview different color filters
6. User can save or retake photo

## Setup and Running

1. Ensure Flutter is installed and set up
2. Clone this repository
3. Run:
   ```bash
   flutter pub get
   flutter run
   ```

## Screenshots

[Screenshots will be added after running the application]

## Requirements

- Flutter SDK
- Android Studio / XCode
- Physical device or emulator with camera support

## Dependencies

- camera: ^0.11.2+1
- path_provider: ^2.1.5
- path: ^1.9.1
