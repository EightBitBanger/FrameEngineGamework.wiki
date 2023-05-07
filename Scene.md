## Overview
Scene object handle groups of entities to help abstract out complex world scenes. Scenes can have entities added to and removed from them 


<br><br/>
## Scene queue

### Getting entities from a scene
> Return an entity from an index location.
```c++
Entity* GetEntity(unsigned int index);
```
> Return the number of entities in this scene.
```c++
unsigned int GetRenderQueueSize(void);
```

### Add/remove entities

> Add an entity to this scene.
```c++
void AddToSceneRoot(Entity* entity);
```
> Remove an entity from this scene.
```c++
bool RemoveFromSceneRoot(Entity* entity);
```
