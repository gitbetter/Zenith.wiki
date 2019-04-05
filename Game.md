## Overview

If the **[ZEngine](https://github.com/gitbetter/Zenith/wiki/Engine)** is the heart and soul of a Zenith application, the **ZGame** is the circulatory system. It is responsible for running the main, high-level game loop, and keeps track of game objects, cameras, lights and the game's skybox. 

All Zenith objects are handled using pointers, so creating a new **ZGame** instance is a trivial task:
```c++
    auto game = std::make_shared<ZGame>();
```
A game instance should be provided to the engine upon initialization, as described in the [Engine](https://github.com/gitbetter/Zenith/wiki/Engine) page.

The main purpose of the **ZGame** class is to handle the main game loop, so it would behoove us not to call the appreciably important `RunGameLoop` method when we are ready to run the game:
```c++
    game->RunGameLoop();
```
We can add game objects to the game instance using the `AddGameObject` or `AddGameObjects` instance methods, the latter of which takes an initializer list of **[ZGameObject](https://github.com/gitbetter/Zenith/wiki/Game-Objects)** pointers:
```c++
    game->AddGameObject(go1);
    game->AddGameObjects({go2, go3, go4});
```
We can also tell the game to use the default engine skybox by calling the `SetDefaultSkybox` method:
```c++
    game->SetDefaultSkybox();
```
This uses the default skybox textures, declared in the **[ZEngine](https://github.com/gitbetter/Zenith/blob/master/_Headers/Core/ZEngine.hpp)** implementation.

The `CleanUp` method can be called to properly free up any resources, but this method is automatically called when `ZEngine::CleanUp` executes, so call that instead on application shutdown.
