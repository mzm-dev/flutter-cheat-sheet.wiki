# TextButton


You can create a TextButton in Flutter by calling its constructor.

```dart
  const TextButton({
    Key key,
    @required VoidCallback onPressed,
    VoidCallback onLongPress,
    ButtonStyle style,
    FocusNode focusNode,
    bool autofocus = false,
    Clip clipBehavior = Clip.none,
    @required Widget child,
  })
```
## Basic TextButton
```dart
  TextButton(
    child: Text('Text Button'),
    onPressed: () {
      print('Pressed');
    }
  )
```
## TextButton with icon
```dart
  TextButton.icon(
    label: Text('Text Button Icon'),
    icon: Icon(Icons.web),
    onPressed: () {
      print('Pressed');
    }
  )
```
## How to disable a TextButton
```dart
  TextButton(
    child: Text('Text Button Disable '),
    onPressed: null
  )
```

## How to style a TextButton
Using TextButton.styleFrom

```dart
styleFrom({
  Color? primary, 
  Color? onSurface, 
  Color? backgroundColor, 
  Color? shadowColor, 
  double? elevation, 
  TextStyle? textStyle, 
  EdgeInsetsGeometry? padding, 
  Size? minimumSize, 
  Size? fixedSize, 
  BorderSide? side, 
  OutlinedBorder? shape, 
  MouseCursor? enabledMouseCursor, 
  MouseCursor? disabledMouseCursor, 
  VisualDensity? visualDensity, 
  MaterialTapTargetSize? tapTargetSize, 
  Duration? animationDuration, 
  bool? enableFeedback, 
  AlignmentGeometry? alignment, 
  InteractiveInkFeatureFactory? splashFactory
})
```