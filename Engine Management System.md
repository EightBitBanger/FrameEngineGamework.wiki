## Overview
The engine system manager provides the upper most engine API for creating and managing lower level systems and objects.


<br><br/>
## Game objects


> Create a game object and return its pointer.
```c++
GameObject* CreateGameObject(void);
```
> Destroy a game object.
```c++
void DestroyGameObject(GameObject* gameObjectPtr);
```


<br><br/>
## Components

> Create a component object with initial type information and return its pointer.
```c++
Component* CreateComponent(unsigned int component_type);
```
> Destroy a component object.
```c++
void DestroyComponent(Component* componentPtr);
```


<br><br/>
## Component objects

> Create an entity renderer component and return its pointer.
```c++
Entity* CreateEntityRenderer(Mesh* meshPtr, Material* materialPtr);
```
> Destroy an entity renderer component.
```c++
void DestroyEntityRenderer(Entity* entityPtr);
```


<br><br/>
## Special game objects

> Create a camera controller game object and return its pointer. This game object will come with a camera and a script component.
```c++
GameObject* CreateCameraController(float x=0, float y=0, float z=0);
```
