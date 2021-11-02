# TextButton
(https://www.kindacode.com/article/working-with-textbutton-in-flutter/)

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
Using Using ButtonStyle

```dart
ButtonStyle({
  MaterialStateProperty<TextStyle?>? textStyle, 
  MaterialStateProperty<Color?>? backgroundColor, 
  MaterialStateProperty<Color?>? foregroundColor, 
  MaterialStateProperty<Color?>? overlayColor, 
  MaterialStateProperty<Color?>? shadowColor, 
  MaterialStateProperty<double?>? elevation, 
  MaterialStateProperty<EdgeInsetsGeometry?>? padding, 
  MaterialStateProperty<Size?>? minimumSize, 
  MaterialStateProperty<Size?>? fixedSize, 
  MaterialStateProperty<BorderSide?>? side, 
  MaterialStateProperty<OutlinedBorder?>? shape, 
  MaterialStateProperty<MouseCursor?>? mouseCursor, 
  VisualDensity? visualDensity, 
  MaterialTapTargetSize? tapTargetSize, 
  Duration? animationDuration, bool? enableFeedback, 
  AlignmentGeometry? alignment, 
  InteractiveInkFeatureFactory? splashFactory
})
```

Example:

```dart
TextButton(
              onPressed: () {},
              child: Text(
                'Text Button',
              ),
              style: ButtonStyle(
                  side: MaterialStateProperty.all(BorderSide(width: 2, color: Colors.red)),
                  foregroundColor: MaterialStateProperty.all(Colors.purple),
                  padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 10, horizontal: 50)),
                  textStyle: MaterialStateProperty.all(TextStyle(fontSize: 30))
              )
),
```