The game object provides a container for component objects to add functionality.

<br><br/>

## Object elements

> Object name
```c++
std::string name;
```

> State whether the object is active.
```c++
bool isActive;
```

> Set the position of the object. Calling this function will also update the position of any attached component objects.
```c++
void SetPosition(float x, float y, float z);
```


<br><br/>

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
Component* FindComponent(ComponentType type);
```

> Get a component by its index position.
```c++
Component* GetComponent(unsigned int index);
```
> Get the number of components attached to the game object.
```c++
unsigned int GetComponentCount(void);
```

<br><br/>

## Physics

Physics functions apply only if the game object has a rigid body component, otherwise the functions will have no effect.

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


### Weight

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

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void CalculatePhysics(void);
```


### Damping

> Set the linear movement lock multiplier.
```c++
void SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void SetAngularAxisLockFactor(float x, float y, float z);
```


### Gravity

> Set the gravity state.
```c++
void EnableGravity(bool enabled);
```

### Body type
> Make the rigid body statically non movable.
```c++
void SetStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void SetDynamic(void);
```

