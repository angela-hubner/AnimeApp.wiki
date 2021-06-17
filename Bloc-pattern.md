# Bloc pattern

BLoC (Business Logic Components) is a design pattern, a State management library as well as an architectural pattern.

The goal is to separate all logic from the UI. The blocs and UI will communicate with each other through Streams and Sinks.

We are using the [flutter_bloc](https://pub.dev/packages/flutter_bloc) package for easier Bloc implementation which was published by a verified pub.dev publisher.

Even though using Bloc can increase development time (more or less depending on your familiarity with it), we felt it was worth it considering its advantages:
- Data layer, Logic and UI are completely independant
- Easier testing  thanks to this separation
- Reusable code
- Optimization: Bloc makes it able to rebuild only the widgets that need to be rebuilt based on state change.
