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

Attaching a **ZCameraComponent** to any game object will allow that object to act as a game camera. We can create a camera component with the usual **ZOFNode** initializer:
```c++
    auto cameraComp = std::make_shared<ZCameraComponent>();
    cameraComp->Initialize(node);
```
We can also also call the ZCameraComponent constructor with the camera type and/or camera position:
```c++
    auto cameraComp = std::make_shared<ZCameraComponent>(ZCameraType::Perspective, glm::vec3(1.0f, 10.0f, 10.0f));
```
Several getters allow us to query some of the camera's properties. Two of the most common, needed by renderable game objects, are `ViewMatrix` and `ProjectionMatrix`:
```c++
    cameraComp->ViewMatrix();        // Returns a glm::mat4 view matrix
    cameraComp->ProjectionMatrix();  // Returns a glm::mat4 projection matrix
```
As a bonus, we can set the camera movement style to either `ZCameraMovementStyle::Normal` or `ZCameraMovementStyle::Follow`, the latter giving us a damped follow camera effect.
```c++
    cameraComp->SetMovementStyle(ZCameraMovementStyle::Follow);
```
After creating and initializing our camera component, we can attach it to a game object using the game object's `AddComponent` method, add this to our game and set it as the active camera if we wish.
```c++
    cameraObject->AddComponent(cameraComp);
    game->AddGameObject(cameraObject);
    game->SetActiveCamera(cameraObject);
```
Note that we can access the current game using `ZEngine::Game()`. I used a simple `game` variable here to keep it short.
## ZPhysicsComponent

## ZScriptComponent