The engine system manager provides the upper most engine API for creating and managing lower level systems and objects. Object allocation and de-allocation will be handled internally through the create and destroy functions.

>The engine system manager can be accessed though the following singleton.
```c++
extern EngineSystemManager Engine;

Engine.
```


<br><br/>
## Game objects


> Create a game object and return its pointer.
```c++
GameObject* Engine.CreateGameObject(void);
```
> Destroy a game object.
```c++
void Engine.DestroyGameObject(GameObject* gameObjectPtr);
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
Component* Engine.CreateComponent(unsigned int component_type);
```
> Destroy a component object.
```c++
void Engine.DestroyComponent(Component* componentPtr);
```


<br><br/>
## Special game objects and components

### Camera controller
> Create a camera controller game object and return its pointer.
>
> Note that the game object will come with a camera component and a scripting component.
```c++
GameObject* Engine.CreateCameraController(float x=0, float y=0, float z=0);
```

### Entity renderer component
> Create an entity renderer component from a mesh and a material and return its pointer.
```c++
Component* Engine.CreateComponentEntityRenderer(Mesh* meshPtr, Material* materialPtr);
```
