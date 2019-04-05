## Overview

Unlike other subsystems, the windowing system is relatively straightforward. Windowing operations are performed via the Zenith **ZDomain** class, of which an instance is initialized within the engine during engine initialization.

We can query such things as the current window size and resolution easily:
```c++
    unsigned int windowWidth = ZEngine::Domain()->WindowWidth();
    unsigned int resX = ZEngine::Domain()->ResolutionX();
```
Note that window size and resolution are kept separately, as some displays and low-level windowing APIs compute window sizes in units that do not always maintain a 1-to-1 correspondence with the number of pixels. To this end, the windowing system can also return a relative resolution ratio, which is used internally to keep UI elements properly sized on different displays. See the [UI Elements](https://github.com/gitbetter/Zenith/wiki/UI#ui-elements) section for more info.

