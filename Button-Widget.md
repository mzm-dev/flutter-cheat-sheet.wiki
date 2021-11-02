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
    child: Text('Woolha.com'),
    onPressed: () {
      print('Pressed');
    }
  )
```
## TextButton with icon
```dart
  TextButton.icon(
    label: Text('Woolha.com'),
    icon: Icon(Icons.web),
    onPressed: () {
      print('Pressed');
    }
  )
```
