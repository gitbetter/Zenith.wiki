## Overview

Zenith features an extensible event system that works across engine subsystems and even Lua scripts. The **ZEvent** class is the base interface for all events and can be sub-classed to create custom events. If your intent is to create a custom event for use with the engine, make sure to create a static `Type` property with a unique identifier for your event. Take a look at the [ready made events](https://github.com/gitbetter/Zenith/tree/master/_Source/EventAgent/Events) for some examples.

Events also include a timestamp property that can be queried with the `TimeStamp` method. This timestamp is set when the event is initially fired, to indicate the time of the event.