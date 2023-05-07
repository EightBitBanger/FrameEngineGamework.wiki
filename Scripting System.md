## Overview
The scripting system manages and updates script objects. The script function `OnCreate()` will be called once, while `OnUpdate()` will be called once per frame. The script functions are pointers to user defined script functions.

> The render system can be accessed though the following singleton.
```c++
// Example
extern ScriptSystem Scripting;

Scripting.
```


<br><br/>
##

## Components

> Create a script object and return its pointer.
```c++
Script* ScriptSystem::CreateScript(void);
```
> Destroy a script object.
```c++
bool ScriptSystem::DestroyScript(Script* scriptPtr);
```

