## Overview

The **ZEngine** class is the heart and soul of the Zenith engine, hence its faithful name. It stores the constants and static subsystem instances used throughout the engine. All methods and properties are static members, so there’s no need to create a ZEngine instance. 

The first thing to do when creating any Zenith game is to initialize the engine with a game instance and the desired window dimensions: 
```c++
    ZEngine::Initialize(game, 1920, 1080)
```

This call initializes all the necessary engine subsystems and sets the current game instance. The game argument should be a pointer to a **ZGame** instance, described in the [Game](https://github.com/gitbetter/Zenith/wiki/Game) page. 

To parse a _.zof_ file (more on this in the **[Zenith Object Format](https://github.com/gitbetter/Zenith/wiki/Zenith-Object-Format)** page), we can call the static `LoadZOF` engine method, passing in the path to the _.zof_ file as the only parameter:
```c++
    ZEngine::LoadZOF(path)
```
This method returns a **ZOFLoadResult**, which is a struct that consists of maps for game objects and UI elements, which we can use to add to our game instance, or manipulate in any other way we’d like.

When any application is ready to terminate, it should call the `CleanUp` static engine method to ensure that resources are properly deallocated and all subsystems shutdown successfully.
```c++
    ZEngine::CleanUp()
```
Zenith uses the OpenGL Mathematics library (glm) for most vector and math operations. If you are not familiar with glm, take a look at some of the API documentation at [https://glm.g-truc.net/0.9.9/index.html](https://glm.g-truc.net/0.9.9/index.html).
