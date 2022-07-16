# Overview:

XephEngine is a simple 2D Game Engine for C++. XephEngine uses the SFML graphics library and Box2D physics library. The engine down not have a GUI. Everything is implemented within C++ and Visual Studio (made using VS2022). For those familiar with the Unity Game Engine, XephEngine uses a similar structure, with a Scene containing GameObjects that can hold multiple Components (detail on this later on).

## Prerequisites:

Those using XephEngine should be familiar with the following:
* Basic C++ (syntax, data types, if/else/switch, loops, etc…)
* Namespaces
* Object-Oriented Programing within C++ (class, struct, inheritance, private/public/protected)
* Working with pointers and heap allocation (new, delete)
* C++ Standard Library (std::string, std::vector)
* Basic Physics and math (Vector2, other aspects as required…)
* Visual Studio (2019/2022 recommended, although feel free to port the startup project to other IDE’s/compilers)

## Concepts

**Application:** The application instance is created for you in the startup project. This houses anything that needs an instance within your game.

**Scene:** Large loaded sections of your game. The scene holds all assets such as fonts, textures, and sounds. Each scene also holds a Camera, World, and Overlay.

**Camera:** A position representation of the player’s view.

**World:** Contains all GameObjects with positions relative to the Camera.

**Overlay:** Contains all GameObjects with positions independent of the Camera. These GameObjects are rendered on top of those in the World (Note: Not yet implemented).

**GameObject:** Contains a transform (position, rotation, & scale) and a collection of Components. Uses O:: namespace

**Component:** Implementation of functionality (this is where you will do most of your work). You can access pointers of other Components with GetComponent<>(); function, or Components from other GameObjects within the scene using FindObjectOfType<>();. Uses C:: namespace.

_**Note:** GameObjects will often have a “main component” with the same name. O:: and C:: namespaces have been implemented to allow for this. O::Player will be the Player GameObject C::Player will be the Player’s main component. While Components should already have access to the C:: namespace, it is recommended that you still use “C::“ when addressing Components in order to keep your code clear. Generated files for GameObjects and Components will automatically have “C_ ” and “O_ ” ahead of the file name._

**Window:** Manages window properties.

**Time:** Namespace for frame related information.

**Engine:** Namespace to access application, window and scene instances.

**Debug:** Namespace to access logging functions.

**InputSystem:** Namespace to access Keyboard, Mouse, and Gamepad input (recommended to create an InputMap for versatility rather than accessing the InputSystem directly.

**FileSystem:** Namespace for saving and loading information from files.

**Math:** Namespace for math functions.
