Components are simple containers for other objects which can be added to a game object to add special functionality. This example will show you how to work with components.

<br>

### Create a component and add it to a game object
The following code example describes how to get a component from the engine. The component will contain the object specified by argument.

```c++
// Get a component from the engine. The component in this example is a mesh renderer component.
Component* componentPtr = Engine.CreateComponent< MeshRenderer >();

// Add the mesh renderer component to the game object.
gameObject->AddComponent( componentPtr );

// You can get the object contained within the component using the follow example.
MeshRenderer* meshRenderer = gameObject->GetComponent< MeshRenderer >();
```

<br>

### Get a component from a game object
In this example a rigid body component is being returned from its attached game object.

```c++
// You can use the `GetComponent<>()` function to get the object contained within the component.
// Note: If the component you are trying to get is not attached to the game object then NULLPTR will be returned.

RigidBody* rigidBody = gameObject->GetComponent< RigidBody >();

```
