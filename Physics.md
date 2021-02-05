## Overview

As mentioned in the **[ZPhysicsComponent](https://github.com/gitbetter/Zenith/wiki/Components#zphysicscomponent)** section, Zenith currently uses the [Bullet Physics](https://github.com/bulletphysics/bullet3) library as it's primary physics implementation. **ZPhysics** is subsystem abstraction built on top, which has a few useful methods we can use to manipulate physical game object behavior.

Every game has its own physics universe, queryable with a call to the game or scene's `PhysicsUniverse()` getter.

We can add a **ZRigidBody** to the physics universe by calling the `AddRigidBody` method:
```c++
    PhysicsUniverse()->AddRigidBody(rigidBody);
```
Note that currently part of the physics subsystem is directly coupled to the [Bullet Physics](https://github.com/bulletphysics/bullet3) implementation at the moment, but there are plans to abstract the interface away further for the sake of orthogonality.

We can perform simple ray casting using the `RayCast` method, which accepts the start position and direction of the ray and returns a **ZRaycastHitResult** with a pointer to the **ZGameObject** hit, if any, the position of the hit, and other information:
```c++
    ZRaycastHitResult hit = PhysicsUniverse()->RayCast(start, direction);
    if (hit.objectHit) {
        // Do something game-worthy
    }
```
Both the start position and direction parameters are `glm::vec3` types.

If we'd like to visually debug a collision mesh, we can toggle `DebugDraw` in our rendering code, passing in the scene to draw:
```c++
    // ... Some rendering stuff happens
    PhysicsUniverse()->DebugDraw(scene);
    // ... Some more rendering stuff happens
```
An concrete example of this can be seen [here](https://github.com/gitbetter/Zenith/blob/5daf69d71a821b3c86595010579633d27c511c85/_Source/Core/ZGame.cpp#L90).