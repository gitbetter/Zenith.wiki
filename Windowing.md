## Overview

Unlike other subsystems, the windowing system is relatively straightforward. Windowing operations are performed via the Zenith **ZDomain** class, of which an instance is initialized within the engine during engine initialization.

We can query such things as the current window size and resolution easily:
```c++
    unsigned int windowWidth = ZEngine::Domain()->WindowWidth();
    unsigned int resX = ZEngine::Domain()->ResolutionX();
```
Note that window size and resolution are kept separately, as some displays and low-level windowing APIs compute window sizes in units that do not always maintain a 1-to-1 correspondence with the number of pixels. To this end, the windowing system can also return a relative resolution ratio, which, as an example, is used internally to keep UI elements properly sized on different displays:
```c++
    float yRatio = ZEngine::Domain()->ResolutionYRatio();
```

Additionally, we can resize the window with the `ResizeWindow` method:
```c++
    ZEngine::Domain()->ResizeWindow(800, 600);
``` 
Remember that this does not necessarily imply we are changing the resolution as well, so there is no guarantee that specifying these dimensions in pixels will give the desired results.

Take a look at the **[ZDomainStrategy](https://github.com/gitbetter/Zenith/blob/master/_Headers/Windowing/ZDomainStrategy.hpp)** interface for some more windowing operations that might be useful. You can access the strategy of the windowing system with the `Strategy` method:
```c++
     ZEngine::Domain()->Strategy();
```
