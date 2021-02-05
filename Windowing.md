## Overview

Windowing operations are performed via the Zenith **ZDomain** class. Every game instance has it's own domain object, which pertains to the games graphical context. The domain can be queried from within a game or scene using the `Domain` (each has a copy of the domain pointer).

We can query such things as the current window size, resolution and aspect ratio easily:
```c++
    glm::vec2 resolution = Domain()->Resolution();
    glm::vec2 windowSize = Domain()->WindowSize();
    double aspect = Domain()->Aspect();
```
Note that window size and resolution are kept separately, as some displays and low-level windowing APIs compute window sizes in units that do not always maintain a 1-to-1 correspondence with the number of pixels. In most cases, you'll want to be making calls to `Resolution` as this returns a pixel resolution that is more uniform across platforms and easier to control.

Additionally, we can resize the window with the `ResizeWindow` method:
```c++
    ZEngine::Domain()->ResizeWindow(800, 600);
``` 
Remember that this does not necessarily imply we are changing the resolution as well, so there is no guarantee that specifying these dimensions in pixels will give the desired results. Once the window size changes, the resolution should update, so it can be queried again afterwards with a call to `Resolution`.

If ever needed, you can create your own graphical context by creating a new **ZDomain** with a call to `Create` like so
```c++
    ZDomainOptions domainOptions;
    domainOptions.windowSize.x = 1920;
    domainOptions.windowSize.y = 1080;
    std::shared_ptr<ZDomain> domain = ZDomain::Create(domainOptions);
```

Take a look at the **[ZDomain](https://github.com/gitbetter/Zenith/blob/master/Engine/_Headers/Graphics/ZDomain.hpp)** interface for some more windowing operations that might be useful. Ideally, each graphics platform will have its own implementation of **ZDomain**. Currently the engine only contains an OpenGL implementation.
