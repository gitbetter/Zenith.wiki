## Overview

As mentioned in the **[ZPhysicsComponent](https://github.com/gitbetter/Zenith/wiki/Components#zphysicscomponent)** section, Zenith currently uses the [Bullet Physics](https://github.com/bulletphysics/bullet3) library as it's primary physics implementation. **ZPhysics** is subsystem abstraction built on top, which has a few useful methods we can use to manipulate physical game object behavior.

Every game has its own physics universe, queryable with a call to the game or scene's `PhysicsUniverse()` getter.

We can add a bullet **btRigidBody** to the physics world by calling the `AddRigidBody` method:
```c++
    ZEngine::Physics()->AddRigidBody(rigidBody);
```
Note that currently the physics system is directly coupled to the [Bullet Physics](https://github.com/bulletphysics/bullet3) implementation, but there are plans to abstract the interface away from the underlying library so that physics systems can be swapped at will, like many of the other Zenith systems.

We can perform simple ray casting using the `RayCast` method, which accepts the start position and direction of the ray and returns a raw **[ZGameObject](https://github.com/gitbetter/Zenith/wiki/Game-Objects)** pointer if one was hit:
```c++
    ZGameObject* objectHit = ZEngine::Physics()->RayCast(start, direction);
    if (objectHit) {
        // Do something game-worthy
    }
```
Both the start position and direction parameters are `glm::vec3` types.

If we'd like to visually debug a collision mesh, we can toggle `DebugDraw` in our rendering code:
```c++
    // ... Some rendering stuff happens
    ZEngine::Physics()->DebugDraw();
    // ... Some more rendering stuff happens
```
An concrete example of this can be seen [here](https://github.com/gitbetter/Zenith/blob/5daf69d71a821b3c86595010579633d27c511c85/_Source/Core/ZGame.cpp#L90).

## Forces

Zenith allows us to register forces on objects. There are several predefined forces ready for use:

**[ZGravityForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZGravityForce.hpp)**

**[ZSpringForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZSpringForce.hpp)**

**[ZStiffSpringForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZStiffSpringForce.hpp)**

**[ZAnchoredSpringForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZAnchoredSpringForce.hpp)**

**[ZDragForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZDragForce.hpp)**

**[ZBuoyancyForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZBuoyancyForce.hpp)**

**[ZBungeeForce](https://github.com/gitbetter/Zenith/blob/master/_Headers/Physics/Forces/ZBungeeForce.hpp)**

The physics system contains a force registry that allows us to register forces with individual game objects. This is the primary way to make game objects react to different forces. We can access the force registry with the `Registry` method, which is of type **ZObjectForceRegistry**. We can then call the `Add` method of the registry, passing in a raw game object pointer and a raw force object pointer, to register that force with that game object:
```c++
    ZGameObject gameObject;
    ZGravityForce gravity(-20.0f);
    ZEngine::Physics()->Registry()->Add(&gameObject, &gravity);
```
Internally, the physics system will take care of updating the game objects by applying the registered forces on every physics step.