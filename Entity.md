## Overview
The entity object transforms any attached render components. A rigid body object can be attached to the entity to give it physical movement.

<br><br/>
## Attachments

Transform transform;

/// Pointer to a mesh component.
Mesh*     mesh;

/// Pointer to a material component.
Material* material;

/// Pointer to a user script component.
Script*   script;

/// Pointer to a rigid body physics component.
rp3d::RigidBody* rigidBody;

Entity();
~Entity();

/// Add directional force to the rigid body.
void AddForce(float x, float y, float z);
/// Add rotational torque to the rigid body.
void AddTorque(float x, float y, float z);

/// Add a collider from a resource tag at the offset position x, y, z.
void AddCollider(ColliderTag* colliderTag, float x, float y, float z);
/// Add a box collider shape at the offset position x, y, z.
void AddColliderBox(rp3d::BoxShape* boxShape, float x, float y, float z);

/// Set the rigid body mass.
void SetMass(float mass);
/// Set the rigid body physical resistance to movement.
void SetLinearDamping(float damping);
/// Set the rigid body physical resistance to rotation.
void SetAngularDamping(float damping);

/// Set the linear movement lock multiplier.
void SetLinearAxisLockFactor(float x, float y, float z);
/// Set the angular rotation lock multiplier.
void SetAngularAxisLockFactor(float x, float y, float z);

/// Set the gravity state.
void EnableGravity(bool enabled);

/// Calculate the physical weight proportions by the size and offset of attached colliders.
void CalculatePhysics(void);

/// Make the rigid body non movable.
void SetRigidBodyStatic(void);
/// Make the rigid body dynamically movable.
void SetRigidBodyDynamic(void);
