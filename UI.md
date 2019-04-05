## Overview

In order to have more control over the creative output, Zenith makes use of a custom UI solution in lieu of a standard UI library. This allows us to integrate custom UI components and animations without having to leave the familiar territory of the engine.

The UI subsystem is not unlike many of the subsystems we've already seen. It includes standard, non-parametrized `Initialize` and `Draw` methods, which we won't bother with since they're handled directly by the engine.

We can add UI elements with the `AddElement` and `AddElements` methods. The first is much like the **[ZGame](https://github.com/gitbetter/Zenith/wiki/Game)** `AddGameObject` method, but it takes a shared pointer to a **[ZUIElement](#ui-elements)** instance as opposed to a **[ZGameObject](https://github.com/gitbetter/Zenith/wiki/Game-Objects)**. The latter is a convenience method that takes an initializer list of elements:
```c++
    ZEngine::UI()->AddElement(button);
    ZEngine::UI()->AddElements({panel1, panel2, panel3});
```
We can use the UI system to register external font's with the engine, mostly for use by **ZUIText** elements:
```c++
    ZEngine::UI()->RegisterFont("Assets/Fonts/roboto.ttf");
```
Certain getters might be of use:
```c++
    // Get the ZUICursor if one is set
    ZEngine::UI()->Cursor();
    // Get a map of all top level UI elements
    ZEngine::UI()->Elements(); 
    // The shader we use to draw text elements
    ZEngine::UI()->TextShader();
    // The shader we use to draw most other UI elements
    ZEngine::UI()->UIShader(); 
```
We can also use the templated `FindElement` method to find a UI element of a certain type, passing in the object id as the sole parameter:
```c++
    auto backgroundImage = ZEngine::UI()->FindElement<ZUIImage>("ZUI_15");
```
## UI Elements
The UI system operates in a hierarchical fashion. All UI elements can have multiple children, all children should only have a single parent, and only the top level root elements are stored within the UI subsystem. The parent child hierarchy is walked down in order to render UI elements and update element states (e.g. If a parent is hidden, all children should be hidden as well).

Several useful methods help us query UI element states, such as the `Hidden`, `Enabled` and `Selected` methods.