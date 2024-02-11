Components are simple containers for objects to be added to a game object. This example will show you how to work with components.

<br>

### Create a component and add it to a game object

The following code example describes how to get a component from the `Engine.` system. The component will contain the object specified by argument.

```c++
// Get a component from the `Engine.` system.
Component* componentPtr = Engine.CreateComponent( Components.MeshRenderer );

// Add the component to the game object.
gameObject->AddComponent( componentPtr );

```
