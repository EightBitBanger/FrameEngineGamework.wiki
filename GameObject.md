The game object provides a container for component objects to add functionality.

<br><br/>

## Object elements

> Object name
```c++
std::string GameObject::name;
```

> State whether the object is active.
```c++
bool GameObject::isActive;
```

> Set the position of the object. Calling this function will also update the position of any attached component objects.
```c++
void GameObject::SetPosition(float x, float y, float z);
```


<br><br/>

## Components

> Add a component to the game object.
```c++
void GameObject::AddComponent(Component* component);
```
> Remove a component from the game object.
```c++
bool GameObject::RemoveComponent(Component* component);
```
> Get a component by its template type. Nullptr will be returned if no component type exists in this game object.
```c++
T* GameObject::GetComponent< T >();
```
> Get a script component by its name. Nullptr will be returned if no script component by that name exists in this game object.
```c++
Script* GameObject::GetComponent<Script>(std::string scriptName);
```
> Get a component by its index position.
```c++
Component* GameObject::GetComponentIndex(unsigned int index);
```
> Get the number of components attached to the game object.
```c++
unsigned int GameObject::GetComponentCount(void);
```

<br><br/>

## Physics

Physics functions apply only if the game object has a rigid body component, otherwise the functions will have no effect.

> Add directional force to the rigid body.
```c++
void GameObject::AddForce(float x, float y, float z);
```
> Add rotational torque to the rigid body.
```c++
void GameObject::AddTorque(float x, float y, float z);
```

### Colliders

> Add a collider from a resource tag at the offset position x, y, z.
```c++
void GameObject::AddCollider(ColliderTag* colliderTag, float x, float y, float z);
```
> Add a box collider shape at the offset position x, y, z.
```c++
void GameObject::AddColliderBox(rp3d::BoxShape* boxShape, float x, float y, float z);
```


### Weight

> Set the rigid body mass.
```c++
void GameObject::SetMass(float mass);
```
> Set the rigid body physical resistance to movement.
```c++
void GameObject::SetLinearDamping(float damping);
```
> Set the rigid body physical resistance to rotation.
```c++
void GameObject::SetAngularDamping(float damping);
```

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void GameObject::CalculatePhysics(void);
```


### Damping

> Set the linear movement lock multiplier.
```c++
void GameObject::SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void GameObject::SetAngularAxisLockFactor(float x, float y, float z);
```


### Gravity

> Set the gravity state.
```c++
void GameObject::EnableGravity(bool enabled);
```

### Body type
> Make the rigid body statically non movable.
```c++
void GameObject::SetStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void GameObject::SetDynamic(void);
```

