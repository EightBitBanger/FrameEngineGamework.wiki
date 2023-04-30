## Overview
The entity object transforms any attached render components. A rigid body object can be attached to the entity to give it physical movement.

<br><br/>
## Attachments

> Pointer to an attached mesh component.
```c++
Mesh* Entity::mesh;
```
> Pointer to an attached material component.
```c++
Material* Entity::material;
```
> Pointer to an attached user script component.
```c++
Script* Entity::script;
```
> Pointer to an attached rigid body physics component.
```c++
rp3d::RigidBody* Entity::rigidBody;
```

<br><br/>
## Physics

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void Entity::CalculatePhysics(void);
```

> Add directional force to the rigid body.
```c++
void Entity::AddForce(float x, float y, float z);
```
> Add rotational torque to the rigid body.
```c++
void Entity::AddTorque(float x, float y, float z);
```

### Colliders

> Add a collider from a resource tag at the offset position x, y, z.
```c++
void Entity::AddCollider(ColliderTag* colliderTag, float x, float y, float z);
```
> Add a box collider shape at the offset position x, y, z.
```c++
void Entity::AddColliderBox(rp3d::BoxShape* boxShape, float x, float y, float z);
```

### Gravity

> Set the gravity state.
```c++
void Entity::EnableGravity(bool enabled);
```

### Weight

> Set the rigid body mass.
```c++
void Entity::SetMass(float mass);
```
> Set the rigid body physical resistance to movement.
```c++
void Entity::SetLinearDamping(float damping);
```
> Set the rigid body physical resistance to rotation.
```c++
void Entity::SetAngularDamping(float damping);
```

### Lock factor

> Set the linear movement lock multiplier.
```c++
void Entity::SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void Entity::SetAngularAxisLockFactor(float x, float y, float z);
```

### Body type

> Make the rigid body non movable.
```c++
void Entity::SetRigidBodyStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void Entity::SetRigidBodyDynamic(void);
```
