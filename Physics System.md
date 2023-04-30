## Overview
This framework uses <a href="https://github.com/DanielChappuis/reactphysics3d">ReactPhysics3D</a>⁭ to simulate physical interaction. The physics engine is lightly wrapped by the physics system which provides simpler functions pertaining to rigid bodies and collider objects.


<br><br/>
## Setting up the physics world

> Physics engine factory singleton.
```c++
rp3d::PhysicsCommon common;
```
> Pointer to the main physics world simulation.
```c++
rp3d::PhysicsWorld* world;
```
> Set the gravity for the world simulation.
```c++
void SetWorldGravity(float x, float y, float z);
```

<br><br/>
## Rigid bodies

> Rigid bodies represent physical objects in the world simulation.
```c++
rp3d::RigidBody* CreateRigidBody(float x=0.0, float y=0.0, float z=0.0);
void DestroyRigidBody(rp3d::RigidBody* rigidBodyPtr);
```

<br><br/>
## Colliders

> Create a box collider scaled by xscale, yscale, zscale.
```c++
rp3d::BoxShape*     CreateColliderBox(float xscale, float yscale, float zscale);
```
> Create a sphere collider scaled by radius.
```c++
rp3d::SphereShape*  CreateColliderSphere(float radius);
```
> Create a capsule collider scaled by radius and height.
```c++
rp3d::CapsuleShape* CreateColliderCapsule(float radius, float height);
```
