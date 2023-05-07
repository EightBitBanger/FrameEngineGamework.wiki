## Overview
The entity object transforms any attached render components. A rigid body object can be attached to the entity to give it physical movement.


<br><br/>

## Transform
> An entity can be transformed through the entitie`s transform type.
```c++
Transform Entity::transform;
```



<br><br/>
## Attachments

### Mesh

> Attach a mesh object to the entity.
```c++
void Entity::AttachMesh(Mesh* meshPtr);
```
> Detach the mesh object from the entity.
```c++
void Entity::DetachMesh(void);
```
> Return the attached mesh object.
```c++
Mesh* Entity::GetAttachedMesh(void);
```

### Material

> Attach a material object to the entity.
```c++
void Entity::AttachMaterial(Material* materialPtr);
```
> Detach the material object from the entity.
```c++
void Entity::DetachMaterial(void);
```
> Return the attached material object.
```c++
Material* Entity::GetAttachedMaterial(void);
```
