Game objects are the base object into which components can be added. In this example you will learn how to create and destroy a game object.

<br>

### Create a game object

The following code example describes how to get a game object from the `Engine.` system. The game object will contain a transform component by default. Note: The transform component should not be removed for proper functionality of the game object with its respective systems.

```c++
// Create and return a pointer from the create function while the
// type is specified as a GameObject.

GameObject* objectPtr = Engine.Create< GameObject >();

```

<br>

### Destroy a game object

Destroying a game object is as simple as calling the complementary destroy function from the `Engine.` system. Note: Any attached components will be cleaned up unless the component is removed from the game object prior to deletion.
```c++
// If any components should not be destroyed they must be marked 
// as shared by setting the resource`s `isShared` variable to true.
// This will tell the garbage collector to not destroy the associated resource.
MeshRenderer* rendererPtr = objectPtr->GetComponent< MeshRenderer >();
rendererPtr->mesh->isShared = true;

// The pointer is passed into the destroy function while the type is specified as a GameObject

Engine.Destroy< GameObject >( objectPtr );
```
