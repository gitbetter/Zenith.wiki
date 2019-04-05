## Overview

In order to have more control over the creative output, Zenith makes use of a custom UI solution in lieu of a standard UI library. This allows us to integrate custom UI components and animations without having to leave the familiar territory of the engine.

The UI subsystem is not unlike many of the subsystems we've already seen. It includes standard, non-parametrized `Initialize` and `Draw` methods, which we won't bother with since they're handled directly by the engine.

We can add UI elements with the `AddElement` and `AddElements` methods. The first is much like the **[ZGame](https://github.com/gitbetter/Zenith/wiki/Game)** `AddGameObject` method, but it takes a shared pointer to a **[ZUIElement](#ui-elements)** instance as opposed to a **[ZGameObject](https://github.com/gitbetter/Zenith/wiki/Game-Objects)**. The latter is a convenience method that takes an initializer list of elements:
```c++
    ZEngine::UI()->AddElement(button);
    ZEngine::UI()->AddElements({panel1, panel2, panel3});
```

## UI Elements