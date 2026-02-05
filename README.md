# week3

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

---

# KRS Flutter App - Week 3

## C.1 Thinking Questions
1. **Why does each Flutter screen usually use Scaffold?**
   Scaffold provides the standard visual structure of Material Design. It manages standard layout APIs such as `AppBar`, `Body`, `FloatingActionButton`, and `Drawer`. Without a Scaffold, these elements would be difficult to position correctly, and the screen background would default to black.

2. **What happens if Navigator.pop(context) is called in HomeScreen?**
   If `pop` is called in `HomeScreen` (the first screen in the stack), the application will close (on Android) or display a blank black screen because there are no previous routes in the navigation stack to return to.

3. **Are these two MaterialPageRoute implementations equivalent? Why?**
   Yes, both are equivalent.
   - `builder: (_) => KrsScreen()` is the arrow function syntax (shorthand).
   - `builder: (context) { return KrsScreen(); }` is the standard block function syntax.
   Both implementations instantiate and return the same `KrsScreen` widget instance to the builder property.

4. **When should a screen use StatefulWidget instead of StatelessWidget?**
   Use `StatefulWidget` when the screen contains data that changes (mutable state) while the application is running, such as user form input, animations, checkboxes, or data fetched from an API. Use `StatelessWidget` if the screen display is static and depends only on the initial configuration.

## C.2 Debugging Challenge
**Error:** Initial code: `builder: (_) => KrsScreen,`

**Explanation:**
The error occurs because the `builder` property expects an *Object* (an instance of a Widget), but the code provided the *Class Name* (Type) directly without instantiating it.

**Fix:**
I added parentheses `()` to create an instance of the class.
Fixed code: `builder: (_) => KrsScreen(),`

## C.3 Design Decision (Profile Screen)
I created the **ProfileScreen** using the following widgets:
1. **Column:** To arrange elements (Photo, Name, Button) vertically for a neat layout.
2. **Container & BoxDecoration:** To create a circular border around the profile picture for a modern look.
3. **ElevatedButton:** To provide a clear and easy-to-press navigation button (*call-to-action*).

The layout is arranged using `Center` and `MainAxisAlignment.center` to ensure the user's focus is immediately drawn to the center of the screen.

## C.4 Advanced Navigation (Bonus)
The navigation flow has been changed to a Linear Flow:
**Home -> Dashboard -> Profile -> KRS**

## Reflection (C.5)
1. **Hardest part:** Understanding the concept of the *Navigation Stack* and how data is passed between screens.
2. **Errors encountered:** I briefly forgot to import the new file (`profile_screen.dart`) in `dashboard_screen.dart`, which caused an "Undefined class" error.
3. **Solution:** Added `import 'package:project_name/screens/profile_screen.dart';` (or the relative path) at the top of the file.
4. **Remaining questions:** How do I pass specific data (e.g., Student Name) from the Login page to the Profile page dynamically?