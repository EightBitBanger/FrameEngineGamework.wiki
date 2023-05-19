Scene object handle groups of entities to help abstract out complex world scenes. Scenes can have entities and lights attached to them.


<br><br/>

### Entities

> Add an entity to this scene.
```c++
void AddEntityToSceneRoot(Entity* entity);
```
> Remove an entity from this scene.
```c++
bool RemoveEntityFromSceneRoot(Entity* entity);
```
> Return the number of entities in this scene.
```c++
unsigned int GetEntityQueueSize(void);
```
> Return an entity from an index location in the entity list.
```c++
Entity* GetEntity(unsigned int index);
```


### Lights

> Add a light to this scene.
```c++
void AddLightToSceneRoot(Light* light);
```
> Remove a light from this scene.
```c++
bool RemoveLightFromSceneRoot(Light* light);
```
> Return the number of lights in this scene.
```c++
unsigned int GetLightQueueSize(void);
```
> Return a light from an index location in the light list.
```c++
Light* GetLight(unsigned int index);
```
