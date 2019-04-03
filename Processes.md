## Overview

Zenith attempts to stay true to an [entity-component architecture](https://en.wikipedia.org/wiki/Entity_component_system), so it would be remiss not to have an interface that can be inherited by all updatable and renderable objects and components. The **ZProcess** class is an abstract interface that includes such methods, alongside other useful methods, such as for pausing and aborting a process.

Upon creating a ZProcess pointer, we can attach it to the engine process runner:
```c++
    ZEngine::ProcessRunner()->AttachProcess(process);
```
Take a look at the ZProcessRunner section for more information on the process runner implementation.

We can query the state of a process using some of the provided helper methods:
```c++
    process->IsAlive();   // running or paused
    process->IsDead();    // finished, failed or aborted
    process->IsPaused();  // self explanatory
```
We can also query the raw state of the process:
```c++
    process->State();
```
Or set the state:
```c++
    process->SetState(ZProcessState::Aborted);
```
An interesting property of processes is that we can chain them. Any child we attach to a process will run after the parent process has finished.
```c++
    process->AttachChild(childProcess);
```
All Zenith processes, whether objects, components or other classes, contain a protected `id_` member, which should be set when the object is initialized. For this purpose, Zenith also provides an id sequence generator, which uses the STL mersenne twister implementation to generate pseudo-random number sequences for use as ids. More info is available in the ZIDSequence page.
```c++
    // Set a unique id for every subclass instance of ZProcess.
    // Append or prepend to this as you see fit and feel free to use your own RNG implementation.
    id_ = ZEngine::IDSequence()->Next();
```