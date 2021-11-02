# Stateless and Stateful Widgets
Widgets come in two flavors: stateless and stateful

**Stateful Widgets**
```dart
class MyPages extends StatefulWidget {
  const MyPages({ Key? key }) : super(key: key);

  @override
  State<MyPages> createState() => _MyPagesState();
}

class _MyPagesState extends State<MyPages> {
  @override
  Widget build(BuildContext context) {
    return Container(color: const Color(0xFFFFE306));
  }
}
```
**Stateless Widgets**
```dart
class GreenFrog extends StatelessWidget {
  const GreenFrog({ Key? key }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Container(color: const Color(0xFF2DBD3A));
  }
}
```