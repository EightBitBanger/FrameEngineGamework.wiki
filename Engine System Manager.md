The engine system manager provides the upper engine API for managing lower level systems and objects. Object allocation and de-allocation will be handled internally through any function whose name starts with Create / Destroy.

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
Components.MeshRenderer
Components.Camera
Components.Light
Components.Script
Components.RigidBody
Components.Actor
```

> Create a component object of the type specified and return its pointer.
```c++
Component* Engine.CreateComponent(ComponentType type);
```
> Destroy a component object.
```c++
void Engine.DestroyComponent(Component* componentPtr);
```


<br><br/>
## Special game objects and components
The game objects returned will be assembled with required components.

### Camera controller
> Create a camera controller game object and return its pointer.
```c++
GameObject* Engine.CreateCameraController(glm::vec3 position, glm::vec3 scale);
```

### Sky generation
> Generate a sky object and return its pointer.
```c++
GameObject* Engine.CreateSky(string meshTagName,
                             string shaderTagName,
                             Color colorLow,
                             Color colorHigh,
                             float biasMul);
```

### Mesh renderer component
> Create a mesh renderer component from a mesh and a material and return its pointer.
```c++
Component* Engine.CreateComponentMeshRenderer(Mesh* meshPtr, Material* materialPtr);
```

### Light component
> Create a light component at the given position and return its pointer.
```c++
Component* Engine.CreateComponentLight(glm::vec3 position);
```
