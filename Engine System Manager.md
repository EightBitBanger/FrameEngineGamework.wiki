## Overview
The engine system manager provides the upper most engine API for creating and managing lower level systems and objects.

> The engine system manager can be accessed though the following singleton.
```c++
// Example:
extern EngineSystemManager Engine;

Engine.
```


<br><br/>
## Game objects


> Create a game object and return its pointer.
```c++
GameObject* EngineSystemManager::CreateGameObject(void);
```
> Destroy a game object.
```c++
void EngineSystemManager::DestroyGameObject(GameObject* gameObjectPtr);
```


<br><br/>
## Components

### Defined component types
```c++
COMPONENT_TYPE_RENDERER
COMPONENT_TYPE_RIGIDBODY
COMPONENT_TYPE_SCRIPT
COMPONENT_TYPE_CAMERA
```

> Create a component object with initial type information and return its pointer.
```c++
Component* EngineSystemManager::CreateComponent(unsigned int component_type);
```
> Destroy a component object.
```c++
void EngineSystemManager::DestroyComponent(Component* componentPtr);
```


<br><br/>
## Special game objects and components

> Create a camera controller game object and return its pointer.
>
> Note: Game object will have a camera component and a scripting component.
```c++
GameObject* EngineSystemManager::CreateCameraController(float x=0, float y=0, float z=0);
```

> Create an entity renderer component from a mesh and a material and return its pointer.
```c++
Component* EngineSystemManager::CreateComponentEntityRenderer(Mesh* meshPtr, Material* materialPtr);
```


<br><br/>
## Special game objects

> Create a camera controller game object and return its pointer. This game object will come with a camera and a script component.
```c++
GameObject* EngineSystemManager::CreateCameraController(float x=0, float y=0, float z=0);
```
