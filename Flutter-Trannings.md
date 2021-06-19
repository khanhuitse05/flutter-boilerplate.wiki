# Dart language

Base on https://dart.dev/guides/language

These two resources are popular with both beginning Dart developers and experts: Language Tour and Effective Dart

## 1. Language Tour

How to use each major Dart feature, from variables and operators to classes and libraries, with the assumption that you already know how to program in another language

### Goal: 

Basic Dart: Variables, Built-in types, Functions, Operators, Control Flow Statements, Classes, Generics, asynchrony support, typedefs, metadata, comments

### Documents:
- https://dart.dev/guides/language/language-tour

### Tools: 
- https://dartpad.dartlang.org/

## 2. Effective Dart, Coding standard

### Goal:

- Learn about Dart style

### Documents:

- https://dart.dev/guides/language/effective-dart

## 3. Iterable collections

### Goal:

- How to read elements of an Iterable.
- How to check if the elements of an Iterable satisfy a condition.
- How to filter the contents of an Iterable.
- How to map the contents of an Iterable to a different value.

### Documents:

- https://dart.dev/codelabs/iterables

## 4. Asynchronous programming: futures, async, await

### Goal:

- How and when to use the async and await keywords.
- How using async and await affects execution order.
- How to handle errors from an asynchronous call using try-catch expressions in async functions.

### Documents:

- https://dart.dev/codelabs/async-await
- https://www.youtube.com/watch?v=SmTCmDMi4BY

## 5. Asynchronous programming: Streams

### Goal:

- What is a Stream
- How to use a stream
- Use case of stream

### Documents:

- https://dart.dev/tutorials/language/streams
- https://www.youtube.com/watch?v=nQBpOIHE4eE
- https://medium.com/flutter-community/flutter-stream-basics-for-beginners-eda23e44e32f

## 6. Null safety

### Goal:
- Nullable and non-nullable types.
- When to add ? or ! to indicate nullability or non-nullability.
- Flow analysis and type promotion.
- How the late keyword affects variables and initialization.

### Documents:

- https://dart.dev/codelabs/null-safety
- https://www.youtube.com/watch?v=iYhOU9AuaFs

## 7. Dart libraries

### Goal:
- Review core libraries, and how to use a library

### Documents:
- How to use libraries: https://dart.dev/guides/language/language-tour#libraries-and-visibility
- Core libraries: https://dart.dev/guides/libraries/library-tour
- How to use packages: https://dart.dev/guides/packages
- From another platform?
- Flutter for React Native developers: https://flutter.dev/docs/get-started/flutter-for/react-native-devs
- Flutter for web developers: https://flutter.dev/docs/get-started/flutter-for/web-devs

# Setup

### Goal

- Get the Flutter SDK
- Setup for iOS and Android
- Install Code editor & Add some extension for Flutter & Dart

### Documents
- https://flutter.dev/docs/get-started/install
- https://flutter.dev/docs/get-started/editor
- https://app.gitbook.com/@bentran/s/golden-owl-tech-hub/~/drafts/-McTUD2DkLrIDueFA_-H/flutter/flutter-code-edtior

# Flutter - the real fun begins

## 1. Basic Widgets

### Goal:
- Review some basic widgets

### Documents:

- https://flutter.dev/docs/development/ui/widgets-intro

### MaterialApp Widget
- https://andrious.medium.com/decode-materialapp-b730ee4eaed1
- https://api.flutter.dev/flutter/material/TextTheme-class.html
- https://www.youtube.com/watch?v=DL0Ix1lnC4w

### Note:
- Create a new flutter project and run in simulator
- Update code to try all basic widget
- Use hot reload to see the widget on screen

## 2: Layout in Flutter

- Learn about some layout widgets: Row, Column, Stack, Listview, Girdview, PageView
- Understanding constraints

### Documents:
- https://flutter.dev/docs/development/ui/layout
- https://flutter.dev/docs/development/ui/layout/constraints
- Create a new project then try this tutorial:
https://flutter.dev/docs/development/ui/layout/tutorial

## 3: Navigation and routing

### Goal: 
- Create two routes.
- Navigate to the second route using Navigator.push().
- Return to the first route using Navigator.pop().

### Documents: 
- https://flutter.dev/docs/cookbook/navigation/navigation-basics

# Flutter - Tutorial

## 1: Write your first app

### Goal:
- How to write a Flutter app (Basic structure)
- Find and use Flutter package
- Using hot-reload
- How to implement StatefullWidget and StatelessWidget

### Documents:
- https://flutter.dev/docs/get-started/codelab

## 2: Upgrade your first app: State management

As a starting point, pipe authentication state through a dedicated cubit. Management app state (authentication and not)

### Goal:
- Implement state management
- How to use Provider (or Bloc)

### Documents:
- https://pub.dev/packages/provider
- https://pub.dev/packages/flutter_bloc

## 3: Upgrade your first app: Routing management

### Goal:
- Implement state management
- How to use Beamer (or Auto_route)

### Documents:
- https://pub.dev/packages/beamer
- https://pub.dev/packages/auto_route

# Flutter Library

- Widget index: https://flutter.dev/docs/reference/widgets
- Widget catalog: https://flutter.dev/docs/development/ui/widgets
- Must watch: (introduce all flutter widget) https://www.youtube.com/watch?v=b_sQ9bMltGU&list=PLjxrf2q8roU23XGwz3Km7sQZFTdB996iG
- Flutter Gallery app: https://flutter.github.io/samples/gallery.html
- Flutter Widget livebook: https://flutter-widget.live/basics/introduction
- Widget catalog: https://play.google.com/store/apps/details?id=com.pingak9.flutterwidget
