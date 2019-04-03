## Overview

Zenith was built with data driven design in mind. It makes use of a custom objects format, the **Zenith Object Format** (zof for short), to specify a scene’s elements, so that recompilation is not a burden if we decide to modify object properties or add components to a game object.

Zenith object files, those with a .zof extension, can be parsed within the engine using the `ZEngine::LoadZOF` function, as described in the [Engine](https://github.com/gitbetter/Zenith/wiki/Engine) page.

The current implementation uses a simple scanner and recursive descent parser to populate a **[ZOFTree](#zoftree)** structure with all object data. This tree can then be walked to retrieve the needed data.

## Format Specification

All objects in a zof file can be delimited by an initial identifier and a terminating ^ caret. Properties are delimited between two colons. Here's an example of simple game object:
```
    ZGO_05
        :position [10.0, 10.0, 0.0]:
        :scale [3.0, 3.0, 3.0]:
        :enabled No:
    ^
```
White space, new lines and carriage returns are safely ignored, so we are just as well writing:
```
    ZGO_05 :position [10.0, 10.0, 0.0]: :scale [3.0, 3.0, 3.0]: :enabled No: ^
```
Although this is clearly not as readable.
## ZOFTree