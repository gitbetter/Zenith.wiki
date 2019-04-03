## Overview

Components are the behavioral brains of Zenith game objects. They can easily be plugged in and reused to provide highly extensible game object operations. We can easily create our own by subclassing the **ZComponent** class. The ZComponent interface itself subclasses **ZProcess**, so all of the relevant methods are avaiable.

We initialize any ZComponent by calling it’s corresponding `Initialize` method, or using the overloaded initializer of the same name that takes a **ZOFNode** as it’s parameter.
```c++
    auto comp = std::make_shared<ZComponent>();
    auto anotherComp = std::make_shared<ZComponent>();
    comp->Initialize(node);
    anotherComp->Initialize();   // Subclasses may overload Initialize with different argument lists
```
These components can then be added to game objects, as described in the Game Objects page
```c++
    gameObject->AddComponent(comp);
    anotherGameObject->AddComponent(anotherComp);
```
Zenith comes with some useful, prebuilt components: **[ZGraphicsComponent](#zgraphicscomponent)**, **[ZCameraComponent](#zcameracomponent)**, **[ZPhysicsComponent](#zphysicscomponent)** and **[ZScriptComponent](#zscriptcomponent)**. These are described below.

## ZGraphicsComponent

If a game object intends to appear on screen, it needs a **ZGraphicsComponent**. This component holds the model and shader information necessary to draw an object into the current framebuffer. 

This component can be initialized in one of two ways. The first is the standard ZOFNode initializer mentioned in the [Component overview](#overview). The second requires a **ZModel** pointer and a **ZShader** pointer:
```c++
    auto graphicsComp1 = std::make_shared<ZGraphicsComponent>();
    auto graphicsComp2 = std::make_shared<ZGraphicsComponent>();
    graphicsComp1->Initialize(node);
    graphicsComp2->Initialize(model, shader);
```
We can enable object outlines by calling the `SetOutline` method, optionally passing in a `glm::vec4` color parameter:
```c++        
    graphicsComp1->SetOutline(glm::vec4(0.3f, 0.7f, 0.75f, 1.f));
```
This is still an experimental feature, but it is useful for debugging or general purpose object selection feedback.

We can also set the active camera through which we wish to render the object, as well as the lights in the scene that will affect the given object.
```c++
    graphicsComp1->SetGameCamera(myCamera);
    graphicsComp1->SetGameLights(myLights);
```
The above two methods are mostly used internally within the engine, but are made public for flexibility.

Adding a material to a game object with a ZGraphicsComponent can be done through the component’s `AddMaterial` method. A ZGraphicsComponent can support many materials per object, which allows us to set different materials for the different mesh groups of a model.

## ZCameraComponent

## ZPhysicsComponent

## ZScriptComponent