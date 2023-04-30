## Overview
Transforms give you the ability to structure scene objects within a scene. Transforms can have a pointer to a parent transform to stack transforms. Note that in the case where an object has a rigid body object attached, the renderer will update the transform to match the rigid body`s transform not the other way around.

<br><br/>
## Type elements

> Position vector of three floats.
```c++
glm::vec3 position;
```
> Rotation vector of four floats to represent a quaternion.
```c++
glm::vec4 rotation;
```
> Scale vector of three floats.
```c++
glm::vec3 scale;
```

<br><br/>
## Parent/child transforms

> Pointer to a parent transform. Can be ignored with nullptr.
```c++
Transform* parent;
```

> Vector array of child transform pointers.
```c++
std::vector<Transform*> child;
```

> Add a transform to this transform as a child transform.
```c++
void ChildAdd(Transform* transform);
```
> Remove a child transform from this transform.
```c++
bool ChildRemove(Transform* transform);
```

<br><br/>
## Identity transform

> Return an identity transform.
```c++
Transform Identity(void);
```
