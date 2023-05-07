## Overview
Collider tags contain a physics collision body shape from which colliders can be created.

<br><br/>

## Collider tag properties

> Collider resource name.
```c++
std::string name;
```

> Collider state is static or reacts dynamically.
```c++
bool  isStatic;
```
### Collision shape
> Physical box collider shape.
```c++
rp3d::BoxShape* colliderShape;
```
