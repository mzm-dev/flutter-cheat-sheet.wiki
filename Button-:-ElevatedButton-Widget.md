# ElevatedButton 
(https://www.kindacode.com/article/working-with-elevatedbutton-in-flutter/)

You can create a ElevatedButton in Flutter by calling its constructor.

ElevatedButton:

```dart
ElevatedButton({
  Key? key, 
  required VoidCallback? onPressed, 
  VoidCallback? onLongPress, 
  ButtonStyle? style, 
  FocusNode? focusNode, 
  bool autofocus = false, 
  Clip clipBehavior = Clip.none, 
  required Widget? child
})
```

ElevatedButton with icon:

```dart
ElevatedButton.icon({
  Key key, 
  @required VoidCallback onPressed, 
  VoidCallback onLongPress, 
  ButtonStyle style, 
  FocusNode focusNode, 
  bool autofocus, 
  Clip clipBehavior, 
  @required Widget icon, 
  @required Widget label
})
```