## Overview
Script objects provide function pointers for the user to assign custom functionality to an object. Function pointers are set to a default dummy function by default to prevent seg faults. 

<br><br/>
## Function pointers

> State tracking whether OnCreate() has already been called.
```c++
bool Script::hasBeenInitiated;
```

> This function pointer will be called on object creation.
```c++
void(*Script::OnCreate)();
```

> This function pointer will be called once per frame.
```c++
void(*Script::OnUpdate)();
```

