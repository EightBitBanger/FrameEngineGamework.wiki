## Overview
The game object provides a container for component objects.




> Object name
```c++
std::string name;
```

> State whether the object is active.
bool isActive;


## Components

> Add a component to the game object.
```c++
void AddComponent(Component* component);
```
> Remove a component from the game object.
```c++
bool RemoveComponent(Component* component);
```
> Find a component by its type.
```c++
Component* FindComponent(unsigned int component_type);
```

> Get a component by its index position.
```c++
Component* GetComponent(unsigned int index);
```
> Get the number of components attached to the game object.
```c++
unsigned int GetComponentCount(void);
```


## Physics functions

> Set the position of the object.
```c++
void SetPosition(float x, float y, float z);
```
> Add directional force to the rigid body.
```c++
void AddForce(float x, float y, float z);
```
> Add rotational torque to the rigid body.
```c++
void AddTorque(float x, float y, float z);
```

### Colliders

> Add a collider from a resource tag at the offset position x, y, z.
```c++
void AddCollider(ColliderTag* colliderTag, float x, float y, float z);
```
> Add a box collider shape at the offset position x, y, z.
```c++
void AddColliderBox(rp3d::BoxShape* boxShape, float x, float y, float z);
```

> Set the rigid body mass.
```c++
void SetMass(float mass);
```
> Set the rigid body physical resistance to movement.
```c++
void SetLinearDamping(float damping);
```
> Set the rigid body physical resistance to rotation.
```c++
void SetAngularDamping(float damping);
```

> Set the linear movement lock multiplier.
```c++
void SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void SetAngularAxisLockFactor(float x, float y, float z);
```

> Set the gravity state.
```c++
void EnableGravity(bool enabled);
```

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void CalculatePhysics(void);
```

> Make the rigid body non movable.
```c++
void SetRigidBodyStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void SetRigidBodyDynamic(void);
```

