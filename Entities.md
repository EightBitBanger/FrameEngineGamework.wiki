## Overview
The entity object transforms any attached render components. A rigid body object can be attached to the entity to give it physical movement.

<br><br/>
## Attachments

> Pointer to a mesh component.
```c++
Mesh*     mesh;
```
> Pointer to a material component.
```c++
Material* material;
```
> Pointer to a user script component.
```c++
Script*   script;
```
> Pointer to a rigid body physics component.
```c++
rp3d::RigidBody* rigidBody;
```

> Add directional force to the rigid body.
```c++
void AddForce(float x, float y, float z);
```
> Add rotational torque to the rigid body.
```c++
void AddTorque(float x, float y, float z);
```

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
