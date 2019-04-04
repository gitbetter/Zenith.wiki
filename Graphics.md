## Overview

The **ZGraphics** subsystem is responsible for anything and everything to do with rendering objects on the screen.

A draw call can be processed by calling the Draw method, which takes in a map of game objects as it’s first parameter, a map of game lights as it’s second, and the frame mix as it’s third. 
```c++
    ZEngine::Graphics()->Draw(gameObjectMap, lightsMap, 0.67f);
```
The frame mix is an interpolation factor that is used to interpolate object positions and orientations between frames so that we don’t get any spurious jumps, which may happen if the physics system updates object transforms much faster than the graphics system can render the objects. It is not necessary to call Draw directly, as it is an included call within the game loop processing, but it is instructive in knowing the graphics system operations.