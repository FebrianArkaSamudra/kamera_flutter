# Flutter Camera — Lab 1 & Practical Assignment

This repository combines the Lab 1 (camera) example with a photo filter feature.
The README provides instructions to run the app, a short explanation of async and annotations used, and references to the GIF files showing the lab results.


## Brief Explanation: async and Annotations

- async/await:
  - Camera initialization involves asynchronous operations such as availableCameras() and controller.initialize().
  Use await to pause execution until these complete before building the UI.
  - Example:
    ```dart
    Future<void> main() async {
      WidgetsFlutterBinding.ensureInitialized();
      final cameras = await availableCameras();
      final firstCamera = cameras.first;
      runApp(MyApp(camera: firstCamera));
    }
    ```

- Anotasi (`@immutable`, `@override`):
  - @immutable indicates that a class should not be mutable; all its fields must be final.
  - @override signifies that a method overrides a superclass implementation, helping detect potential errors.

## How the Filter Feature Works

- FilterPhotoScreen displays a photo (from a file path) with a FilterSelector widget at the bottom.

- FilterSelector uses a PageController with viewportFraction to create a horizontally scrollable carousel.

- Each FilterItem shows a colored circle as a preview. When selected, FilterSelector triggers the onFilterChanged callback to apply a color overlay to the photo.

## Troubleshooting

- If the filter preview shows a placeholder or cross icon, ensure lib/widget/filter_item.dart uses a local color preview, it has been updated to avoid using network images.

- CameraX-related crashes when closing the screen often stem from the native plugin trying to access a display from an invalid context, check the native stack trace if it occurs.

## Output Images

- `img/Lab1.gif`

![alt text](img/Lab1.gif)

- `img/PracticalAssignment.gif`

![alt text](img/PracticalAssignment.gif)


