## Overview

No game, and verily no graphical application in general, is complete without assets such as images, sounds and any other kind of data that the application can serialize or read from the disk. Assets are represented by Zenith as resources, and it would be wasteful and time consuming to read the same resource form disk every time we need it, as disk access times can be cumbersome for real time applications. For this reason, Zenith relies heavily on the resource cache, and we should use it whenever possible.

## Resource Cache

We can create a resource by using the **ZResource** class, which is a simple container that points to a resource and contains only the resource path:
```c++
    ZResource imageResource("my_image.png");
```
This class, along with the **ZResourceCache**, itself an engine subsystem, allow us to load our assets in an efficient manner. We can pass in a raw **ZResource** pointer to the `GetHandle` resource cache method to obtain the data we need:
```c++
    auto imageHandle = ZEngine::ResourceCache()->GetHandle(&imageResource);
```
This will load the resource into main memory if it wasn't already there, but will otherwise fetch the cached resource, which is much faster than going out to disk every time. The above will return a **[ZResourceHandle](#resource-handles)** pointer, described in more detail below.

## Resource Handles