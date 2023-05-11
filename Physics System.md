## Overview
This framework uses <a href="https://github.com/DanielChappuis/reactphysics3d">ReactPhysics3D</a>⁭ to simulate physical interaction. The physics engine is lightly wrapped by the physics system which provides simpler functions pertaining to rigid bodies and collider objects.

> The physics system can be accessed though the following singleton.
```c++
extern PhysicsSystem Physics;

Physics.
```


<br><br/>
## Setting up the physics world

> React physics engine`s singleton.
```c++
rp3d::PhysicsCommon PhysicsSystem::common;
```
> Pointer to the main physics world simulation.
```c++
rp3d::PhysicsWorld* PhysicsSystem::world;
```
> Set the gravity for the world simulation.
```c++
void PhysicsSystem::SetWorldGravity(float x, float y, float z);
```

<br><br/>
## Rigid body

> Create a rigid body object and return its pointer.
```c++
rp3d::RigidBody* PhysicsSystem::CreateRigidBody(float x=0.0, float y=0.0, float z=0.0);
```
> Destroy a rigid body. Note that the rigid body objects are not destroyed but are added to a free list pool.
```c++
void PhysicsSystem::DestroyRigidBody(rp3d::RigidBody* rigidBodyPtr);
```


<br><br/>
## Colliders

> Create a box collider scaled by xscale, yscale, zscale.
```c++
rp3d::BoxShape* PhysicsSystem::CreateColliderBox(float xscale, float yscale, float zscale);
```
> Create a sphere collider scaled by radius.
```c++
rp3d::SphereShape* PhysicsSystem::CreateColliderSphere(float radius);
```
> Create a capsule collider scaled by radius and height.
```c++
rp3d::CapsuleShape* PhysicsSystem::CreateColliderCapsule(float radius, float height);
```
