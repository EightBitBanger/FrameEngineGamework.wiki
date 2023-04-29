## Overview
The camera object sets a projection angle for rendering. The camera has a transform from which you can set the projection angles manually. The projection angles can be updated to the movement of the mouse automatically by enabling mouse looking. A physics rigid body can be assigned to the camera to create a physical camera.


<br><br/>
## Mouse look

> Enable/disable mouse look.
```c++
void EnableMouseLook(void);
void DisableMouseLook(void);
```
> Update the mouse look state by the deltaTime. The mouse will reset to screen positions mouseResetX and mouseResetY.
```c++
void MouseLook(float deltaTime, int mouseResetX, int mouseResetY);
```
> Set the position that the mouse will reset to when calling mouse look update.
```c++
void SetMouseCenter(int mouseResetX, int mouseResetY);
```


<br><br/>
## Camera attachments

> Pointer to a user script object.
```c++
Script* script;
```
> Pointer to an attached rigid body object.
```c++
rp3d::RigidBody* rigidBody;
```


<br><br/>
## Camera physics

> Calculate the physical weight proportions by the size and offset of attached colliders.
```c++
void CalculatePhysics(void);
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

### Gravity

> Set the gravity state.
```c++
void EnableGravity(bool enabled);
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

### Lock factor

> Set the linear movement lock multiplier.
```c++
void SetLinearAxisLockFactor(float x, float y, float z);
```
> Set the angular rotation lock multiplier.
```c++
void SetAngularAxisLockFactor(float x, float y, float z);
```

### Body type

> Make the rigid body non movable.
```c++
void SetRigidBodyStatic(void);
```
> Make the rigid body dynamically movable.
```c++
void SetRigidBodyDynamic(void);
```
