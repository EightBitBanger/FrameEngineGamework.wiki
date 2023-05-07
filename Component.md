## Overview
Components represent functionality that can be added to a game object to provide a behavior.

<br><br/>


## Object elements

> Component name.
```c++
std::string name;
```

### Get component data

> Return the object pointer.
```c++
void* GetComponent(void);
```

> Return the component type.
```c++
componentENUM GetType(void);
```

### Set the component type

> Set the component type and reference object.
```c++
void SetComponent(componentENUM type, void* object);
```
