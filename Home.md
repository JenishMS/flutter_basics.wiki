# Flutter

### What is Flutter?

Flutter is an open source framework by Google. Introduced in Dec 4, 2018. Flutter uses a reactive programming language called Dart. Latest version of flutter is **3.7.0** on **24 Jan, 2023**.

### Why Flutter

Flutter framework for building beautiful, natively compiled, multi-platform applications from a single codebase. You need to write the code only once in Flutter and you can rest assured that the app will work across the other platforms.

### Advantages

- **Fast**
  - Flutter code compiles to ARM or Intel machine code as well as Javascript, for fast performance on any devices.
- **Productive**
  - Build and iterate quickly with Hot Reload. Update code and see changes almost instantly, without losing state.
- **Flexible**
  - Control every pixel to create customized, adaptive designs look and feel great on any screen.

### Widgets

Each element on a screen of the Flutter app is a widget. The view of the screen completely depends upon the choice and sequence of the widgets used to build the apps. And the structure of the code of an apps is a tree of widgets. There are broadly two types widgets in the flutter.

- **Stateless Widget**
- **Stateful Widget**

### Stateless Widget

Stateless Widgets are those widgets that don’t need to deal with the State as they don’t change powerfully at runtime. It becomes permanent like on variables, buttons, symbols, and so forth, or any express that can’t be changed on the application to recover information. </br></br>

    class MyApp extends StatelessWidget {
      @override
      Widget build(BuildContext context) {
          return Container();
      }
    }

### Stateful Widget

Stateful Widgets are those widgets that hold the State and the UI being portrayed can change progressively at runtime. It is a changeable widget, so it is attracted numerous times during its lifetime.

    class MyApp extends StatefulWidget {
      @override
      _MyAppState createState() => _MyAppState();
    }

    class _MyAppState extends State<MyApp> {
      @override
      Widget build(BuildContext context) {
        return Container();
      }
    }

### Widget Lifecycle
![Widget Life Cycle](https://miro.medium.com/v2/resize:fit:828/format:webp/1*XGgoTyEdU_5wh6vqfvAGFg.png)</br>
The life cycle depends on the state and how it changes.
- createState() </br>
  This method is called when we create another Stateful Widget
- **initState()** </br>
  This method this code will execute first even before the widgets are being built
        `@override
        void initState(){
          super.initState();
        }`
- **didChangeDependencies()** </br>
  This method is called following the initState() method whenever the widget initially is constructed. You can incorporate not many functionalities like API calls dependent on parent data changes, variable re-initializations.
    `@override
      void didChangeDependencies() {
    }`
- **build()** </br>
  This strategy is the main method as the rendering of all the widgets relies upon it. It is called each time when we need to render the UI Widgets on the screen </br>
  `@override
    Widget build(BuildContext context) {
    return Scaffold()
  }`
- **didUpdateWidget()** </br>
  It is essentially called each time we hot reload the application for survey the updates made to the widget. </br>
    `@protected
    void didUpdateWidget(Home oldWidget) {
      super.didUpdateWidget(oldWidget);
    }`
- **setState()** </br>
  The setState() method illuminates the framework that the internal state of this item has changed in a manner that may affect the UI which makes the structure plan a build for this State of the object. </br>
  `setState(() {});`
- **deactivate()**
  This method is considered when the State is removed out from the tree
     `@override
     void deactivate(){
      super.deactivate();
    }`
- **dispose()** > It is considered when the object and its State should be eliminated from the Widget Tree forever and won’t ever assemble again. </br>
  `@override
void dispose(){
  super.dispose();
  }`

### MaterialApp Widget

An application that uses Material Design. A convenience widget that wraps a number of widgets that are commonly required for Material Design applications. It builds upon a WidgetsApp by adding material-design specific functionality, such as AnimatedTheme and GridPaper. MaterialApp configures its WidgetsApp

### Cupertino Widget

An application that uses Cupertino design. A convenience widget that wraps a number of widgets that are commonly required for an iOS-design targeting application. It builds upon a WidgetsApp by iOS specific defaulting such as fonts and scrolling physics.

### Layout Widgets [Link](https://docs.flutter.dev/development/ui/widgets)

#### Single-Child Layout Widgets

- Container
- Padding
- SizedBox
- Center
- ConstrainedBox
- FittedBox
- Expanded
- Flexible

#### Multi-Child Layout Widgets

- Column
- Row
- GridView
- ListView
- ListBody
- Stack
- Table
- Wrap

### Assets Widgets

- Icon
- Image

### Styling Widget
- Padding
- MediaQuery
- Theme

### Text Widget
- DefaultTextStyle
- RichText
- Text

Material Widgets [Link](https://docs.flutter.dev/development/ui/widgets/material)

### Navigation and routing
#### Using Navigator
The Navigator widget displays screens as a stack using the correct transition animations for the target platform. To navigate to a new screen, access the Navigator through the route’s BuildContext and call imperative methods such as push() or pop():
```
onPressed: () {
  Navigator.of(context).push(
    MaterialPageRoute(
      builder: (context) => const SongScreen(song: song),
    ),
  );
},
child: Text(song.name),
```

To remove route from context
```
Navigator.pop(context); 
```

#### Using named routes
Applications with simple navigation and deep linking requirements can use the Navigator for navigation and the MaterialApp.routes parameter,
```
@override
  Widget build(BuildContext context) {
  return MaterialApp(
    routes: {
      '/': (context) => HomeScreen(),
      '/details': (context) => DetailScreen(),
    },
  );
}
``` 

### Build Context
BuildContext is a locator that is used to track each widget in a tree and locate them and their position in the tree. The BuildContext of each widget is passed to their build method. Remember that the build method returns the widget tree a widget renders. Each BuildContext is unique to a widget.
