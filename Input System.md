## Overview
The input system provides the application with user input from human input devices. Keyboard keys can be queried, as well as mouse input.

> The resource manager can be accessed though the following singleton.

```c++
extern InputSystem Input;

Input.
```


<br><br/>
## Check keyboard input

> Check if a key is currently pressed.
```c++
bool Input.CheckKeyPressed(int keyid);
```
> Check if a key is currently released.
```c++
bool Input.CheckKeyReleased(int keyid);
```
> Check if a key is currently being held down.
```c++
bool Input.CheckKeyCurrent(int keyid);
```


<br><br/>
## Check mouse input

> Check if the left mouse button is pressed.
```c++
bool Input.CheckMouseLeftPressed(void);
```
> Check if the right mouse button is pressed.
```c++
bool Input.CheckMouseRightPressed(void);
```
> Check if the left mouse button is release.
```c++
bool Input.CheckMouseLeftReleased(void);
```
> Check if the right mouse button is release.
```c++
bool Input.CheckMouseRightReleased(void);
```


<br><br/>
## Clear keyboard input

> Clear the key state of the key index ID.
```c++
void Input.ClearKey(int keyid);
```
> Clear the pressed key state of the key index ID.
```c++
void Input.ClearKeyPressed(int keyid);
```
> Clear the released key state of the key index ID.
```c++
void Input.ClearKeyReleased(int keyid);
```
> Clear the current key state of the key index ID.
```c++
void Input.ClearKeyCurrent(int keyid);
```


<br><br/>
## Clear mouse input

> Clear the state of the left mouse button.
```c++
void Input.ClearMouseLeft(void);
```
> Clear the state of the right mouse button.
```c++
void Input.ClearMouseRight(void);
```



<br><br/>
## Set keyboard input states directly

> Set a pressed key state on the key ID index.
```c++
void Input.SetKeyPressed(int keyid);
```
> Set a released key state on the key ID index.
```c++
void Input.SetKeyReleased(int keyid);
```





<br><br/>
## Set mouse input states directly

> Set the left mouse button to a pressed state.
```c++
void Input.SetMouseLeftPressed(bool State);
```
> Set the right mouse button to a pressed state.
```c++
void Input.SetMouseRightPressed(bool State);
```
> Set the left mouse button to a release state.
```c++
void Input.SetMouseLeftReleased(bool State);
```
> Set the right mouse button to a release state.
```c++
void Input.SetMouseRightReleased(bool State);
```


<br><br/>
## Clear all keyboard input states

> Clear all key states.
```c++
void Input.ClearKeys(void);
```
> Clear pressed key states.
```c++
void Input.ClearKeysPressed(void);
```
> Clear released key states.
```c++
void Input.ClearKeysReleased(void);
```
> Clear current key states.
```c++
void Input.ClearKeysCurrent(void);
```
