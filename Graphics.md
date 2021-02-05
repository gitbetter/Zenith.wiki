### [Outdated documentation. To be updated]

## Overview

The **ZGraphics** subsystem is responsible for anything and everything to do with rendering objects on the screen. The graphics subsystem, as well as most other Zenith subsystems, use the [strategy pattern](https://en.wikipedia.org/wiki/Strategy_pattern) to allow the systems to be modular, so we can easily swap in different implementations for a given subsystem. Take a look at the [ZGraphicsStrategy](https://github.com/gitbetter/Zenith/blob/master/_Headers/Graphics/Strategies/ZGraphicsStrategy.hpp) class declaration to get a feel for some of the operations available in the graphics system.

A draw call can be processed by calling the `Draw` method, which takes in a map of game objects as it’s first parameter, a map of game lights as it’s second, and the frame mix as it’s third. 
```c++
    ZEngine::Graphics()->Draw(gameObjectMap, lightsMap, 0.67f);
```
The frame mix is an interpolation factor that is used to interpolate object positions and orientations between frames so that we don’t get any spurious jumps, which may happen if the physics system updates object transforms much faster than the graphics system can render the objects. It is not necessary to call `Draw` directly, as it is an included call within the game loop processing logic, but it is instructive in knowing how the graphics system operates.

We can query certain useful properties of the graphics system, including a map of all currently loaded textures, as well as a corresponding map for shaders:
```c++
    auto& textures = ZEngine::Graphics()->Textures();
    auto& shaders = ZEngine::Graphics()->Shaders();
```
We can also add additional textures and shaders to the internal maps for each:
```c++
    ZEngine::Graphics()->AddTexture(texture);
    ZEngine::Graphics()->AddShader(shader);
```
The corresponding maps act as caches so that a given shader or texture is only loaded once, and looked up via the graphics system thereafter.

When loading textures and shaders from a zof file (see the [Zenith Object Format](https://github.com/gitbetter/Zenith/wiki/Zenith-Object-Format) page), we can call the `Load` method with a **ZOFTree** pointer and let the graphics system do the necessary loading for us:
```c++
    ZEngine::Graphics()->Load(treeNode);
```
This method is implicitly called when parsing a zof file using the `ZEngine::LoadZOF` static method, so it is seldom necessary to call it ourselves.

The graphics system also includes a handy method to compute the tangents and bitangents of a set of vertices if the need arises:
```c++
    ZEngine::Graphics()->ComputTangentBitangent(&v1, &v2, &v3);
```
Where v1, v2 and v3 are three **ZVertex3D** instances that specify the three vertices of a triangle. The tangents and bitangents are stored within the **ZVertex3D** struct of each instance and passed along the graphics pipeline into any shaders that need them.

## Models

In order for game objects to be rendered on screen, we need to attach a [graphics component](https://github.com/gitbetter/Zenith/wiki/Components#zgraphicscomponent) to them and specify a model. A model is a collection of renderable meshes. Zenith comes with a few primitive models that we can play with, but we can also load our own models authored in third party DCC applications.

We can create a new model by calling the **ZModel** constructor. If we wish to load our own model, we can use the single argument constructor:
```c++
    auto model = std::make_shared<ZModel>(pathToModel);
```
We can also create one of the Zenith primitive models:
```c++
    auto model = std::make_shared<ZModel>(ZPrimitiveType::Sphere, glm::vec3(3.0f));
```
The second argument in the above call is optional and specifies the scale of the loaded model. There are several primitive types we can choose from, including `ZPrimitiveType::Sphere`, `ZPrimitiveType::Cube` and `ZPrimitiveType::Plane`. `ZPrimitiveType::Cylinder` and `ZPrimitiveType::Cone` are in development.

It is also possible to create models using the static **ZModel** factory methods:
```c++
    auto sphere = ZModel::NewSpherePrimitive();
    auto cube = ZModel::NewCubePrimitive();
    auto plane = ZModel::NewPlanePrimitive();
```
Optionally, we can also pass in a scale to the above calls to scale the initial model.

## Meshes

Meshes are the building blocks of our models. We can access the set of meshes of a model by calling the model’s `Meshes` getter, which returns a map of meshes:
```c++
    auto meshes = cube->Meshes();
```
**ZMesh** is the base interface for all kinds of Zenith meshes. By far the most common **ZMesh** subclass is **ZMesh3D**, which is the skeleton of all 3D objects in our scenes. Zenith meshes are essentially just wrappers for vertex data, which is stored in **ZVertex3D** objects. These objects store vertex positions, texture coordinates, normal vectors, tangent vectors and bitangent vectors, which is passed through the graphics system and into shaders.

## Materials

No model is comely and complete without some attached materials. In Zenith, we can use the **ZMaterial** class to specify materials. We can load external textures into a **ZMaterial** instance, and we can also create our own simple materials within the engine by passing in a **ZMaterialProperties** struct instead.

To load our own textures we use our graphic strategy's `LoadTexure` method. The first parameter is the file name and the second the directory path. Optionally, you can pass in the full path as the first argument and an empty string as the second:
```c++
    ZTexture texture = ZEngine::Graphics()->Strategy()->LoadTexture("path/to/my/texture", "");
```
An optional third argument is a boolean that specifies whether we are loading an HDRI texture or not. This defaults to false. An optional fourth argument is also a boolean that specifies whether or not we'd like to vertically flip our texture (in case it is upside down), and also defaults to false.

After loading any number of textures, we can store them in a list and pass this in to the **ZMaterial** constructor to create a texture based material:
```c++
    ZMaterial material(myTextures);
```

A second option is to author simple materials with the ZMaterialsProperty struct. This struct contains an `albedo` field for the base color of the material. If we are using a PBR workflow, we can set the PBR properties of our struct: `metallic`, `roughness` and `ao` (ambient occlusion). Otherwise, we can set the standard Blinn-Phong properties: `emission`, `diffuse`, `ambient`, `specular` and `shininess`. Here's an example of two materials for both cases:
```c++
    ZMaterialProperty pbrProps;
    pbrProps.albedo = glm::vec4(0.23f, 0.83f, 0.1f, 1.f);
    pbrProps.metallic = 0.7f;
    pbrProps.roughness = 0.4f;
    pbrProps.ao = 0.2f;

    ZMaterialProperty blinnPhongProps;
    blinnPhongProps.albedo = glm::vec4(0.53f, 0.78f, 0.51f, 1.0f);
    blinnPhongProps.emission = 0.f;
    blinnPhongProps.diffuse = 0.5f;
    blinnPhongProps.ambiend = 0.2f;
    blinnPhongProps.specular = 0.8f;
    blinnPhongProps.shininess = 5.f;

    ZMaterial pbrMat(pbrProps);
    ZMaterial blinnPhongMat(blinnPhongProps);
```
The **ZMaterial** class includes methods to set the mesh id, the material properties and to add additional textures. These are `SetMeshID`, `SetMaterialProperties` and `AddTexture`, respectively.

We can also determine if a material is a PBR material by calling the `IsPBR` method:
```c++
    if (material->IsPBR()) {
        // Do something PBR related
    }
```
If any of the PBR material properties is set, Zenith assumes a PBR material, and the above call will be truthy.

## Shaders

Zenith abstracts certain shader operations into the **ZShader** class, which helps us create shaders, set uniforms and pass material and light information into the graphics pipeline.

To create a shader, we simply construct a new one and call the `Initialize` method, passing in a vertex shader path, a fragment shader path and a geometry shader path:
```c++
    ZShader grassShader;
    grassShader->Initialize(vertexPath, fragmentPath, geometryPath);
```
The geometry shader is optional, so the last parameter can be omitted if none is available.

Before using or modifying a shader, we must make sure to activate it using the `Activate` method. We can also pass in materials and lights to our shaders by calling the `Use` method with the appropriate parameter:
```c++
    grassShader->Activate();
    grassShader->Use(gameLights);    // Passing in a map of lights
    grassShader->Use(grassMaterial); // Passing in a raw ZMaterial pointer
```

We can set shader uniforms with calls such as `SetFloat` and `SetMat4`:
```c++
    grassShader->SetFloat("grassDewAmount", 3.0f);
    grassShader->SetMat4("modelMatrix", grassModelMatrix);
```
For a full listing of uniform setters, take a look at the **[ZShader](https://github.com/gitbetter/Zenith/blob/master/_Headers/Graphics/ZShader.hpp)** class declaration.