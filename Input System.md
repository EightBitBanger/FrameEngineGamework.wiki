## Overview
The input system provides the application with user input from human input devices. Keyboard keys can be queried, as well as mouse input.


<br><br/>
## Check keyboard input

> Check if a key is currently pressed.
```c++
bool InputSystem::CheckKeyPressed(int keyid);
```
> Check if a key is currently released.
```c++
bool InputSystem::CheckKeyReleased(int keyid);
```
> Check if a key is currently being held down.
```c++
bool InputSystem::CheckKeyCurrent(int keyid);
```


<br><br/>
## Check mouse input

> Check if the left mouse button is pressed.
```c++
bool InputSystem::CheckMouseLeftPressed(void);
```
> Check if the right mouse button is pressed.
```c++
bool InputSystem::CheckMouseRightPressed(void);
```
> Check if the left mouse button is release.
```c++
bool InputSystem::CheckMouseLeftReleased(void);
```
> Check if the right mouse button is release.
```c++
bool InputSystem::CheckMouseRightReleased(void);
```


<br><br/>
## Clear keyboard input

> Clear the key state of the key index ID.
```c++
void InputSystem::ClearKey(int keyid);
```
> Clear the pressed key state of the key index ID.
```c++
void InputSystem::ClearKeyPressed(int keyid);
```
> Clear the released key state of the key index ID.
```c++
void InputSystem::ClearKeyReleased(int keyid);
```
> Clear the current key state of the key index ID.
```c++
void InputSystem::ClearKeyCurrent(int keyid);
```


<br><br/>
## Clear mouse input

> Clear the state of the left mouse button.
```c++
void InputSystem::ClearMouseLeft(void);
```
> Clear the state of the right mouse button.
```c++
void InputSystem::ClearMouseRight(void);
```



<br><br/>
## Set keyboard input states directly

> Set a pressed key state on the key ID index.
```c++
void InputSystem::SetKeyPressed(int keyid);
```
> Set a released key state on the key ID index.
```c++
void InputSystem::SetKeyReleased(int keyid);
```





<br><br/>
## Set mouse input states directly

> Set the left mouse button to a pressed state.
```c++
void InputSystem::SetMouseLeftPressed(bool State);
```
> Set the right mouse button to a pressed state.
```c++
void InputSystem::SetMouseRightPressed(bool State);
```
> Set the left mouse button to a release state.
```c++
void InputSystem::SetMouseLeftReleased(bool State);
```
> Set the right mouse button to a release state.
```c++
void InputSystem::SetMouseRightReleased(bool State);
```


<br><br/>
## Clear all keyboard input states

> Clear all key states.
```c++
void InputSystem::ClearKeys(void);
```
> Clear pressed key states.
```c++
void InputSystem::ClearKeysPressed(void);
```
> Clear released key states.
```c++
void InputSystem::ClearKeysReleased(void);
```
> Clear current key states.
```c++
void InputSystem::ClearKeysCurrent(void);
```
