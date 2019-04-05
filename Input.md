## Overview

The input subsystem is currently very bare-bones, as it mostly passes its work along to the event system to handle input events. Go to the [Events](https://github.com/gitbetter/Zenith/wiki/Events) page for more information on events and the event system.

The only useful method here is `GetPointerPosition`, which writes out the current mouse position, in screen coordinates, to two out parameters:
```c++
    double x, double y;
    ZEngine::Input()->GetPointerPosition(&x, &y);
```

If you would like to register your own events for an input key or axis of your choosing, take a look at the **[ZGLInput](https://github.com/gitbetter/Zenith/blob/master/_Source/Input/ZGLInput.cpp)** concrete implementation, in which you can query for additional input keys and trigger your own events. There are plans for making the input system more robust and user friendly, so stay tuned.