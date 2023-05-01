## Overview
The camera object sets a projection angle for rendering. The camera has a transform from which you can set the projection angles manually. The projection angles can be updated to the movement of the mouse automatically by enabling mouse looking. A physics rigid body can be assigned to the camera to create a physical camera.


<br><br/>
## Mouse look

> Enable/disable mouse look.
```c++
void Camera::EnableMouseLook(void);
void Camera::DisableMouseLook(void);
```
> Update the mouse look state by the deltaTime. The mouse will reset to screen positions mouseResetX and mouseResetY.
```c++
void Camera::MouseLook(float deltaTime, int mouseResetX, int mouseResetY);
```
> Set the position that the mouse will reset to when calling mouse look update.
```c++
void Camera::SetMouseCenter(int mouseResetX, int mouseResetY);
```


<br><br/>
## Attachments

### Scripts

> Attach a script object to the camera.
```c++
void Camera::AttachScript(Script* scriptPtr);
```
> Detach the script object from the camera.
```c++
void Camera::DetachScript(void);
```
> Return the currently attached script object.
```c++
Script* Camera::GetAttachedScript(void);
```

### Rigid bodies

> Attach a rigid body object to the camera.
```c++
void Camera::AttachRigidBody(rp3d::RigidBody* rigidBodyPtr);
```
> Detach the rigid body object from the camera.
```c++
void Camera::DetachRigidBody(void);
```
> Return the currently attached script object.
```c++
rp3d::RigidBody* Camera::GetAttachedRigidBody(void);
```



<br><br/>
## Physics

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void Camera::CalculatePhysics(void);
```

> Add directional force to the rigid body.
```c++
void Camera::AddForce(float x, float y, float z);
```
> Add rotational torque to the rigid body.
```c++
void Camera::AddTorque(float x, float y, float z);
```


### Colliders

> Add a collider from a resource tag at the offset position x, y, z.
```c++
void Camera::AddCollider(ColliderTag* colliderTag, float x, float y, float z);
```
> Add a box collider shape at the offset position x, y, z.
```c++
void Camera::AddColliderBox(rp3d::BoxShape* boxShape, float x, float y, float z);
```


### Gravity

> Set the gravity state.
```c++
void Camera::EnableGravity(bool enabled);
```

### Weight

> Set the rigid body mass.
```c++
void Camera::SetMass(float mass);
```
> Set the rigid body physical resistance to movement.
```c++
void Camera::SetLinearDamping(float damping);
```
> Set the rigid body physical resistance to rotation.
```c++
void Camera::SetAngularDamping(float damping);
```

### Lock factor

> Set the linear movement lock multiplier.
```c++
void Camera::SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void Camera::SetAngularAxisLockFactor(float x, float y, float z);
```

### Body type

> Make the rigid body non movable.
```c++
void Camera::SetRigidBodyStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void Camera::SetRigidBodyDynamic(void);
```
