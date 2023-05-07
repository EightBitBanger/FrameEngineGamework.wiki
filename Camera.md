## Overview
The camera object sets a projection angle for rendering. The camera has a transform from which you can set the projection angles manually. The projection angles can be updated to the movement of the mouse automatically by enabling mouse looking. A physics rigid body can be assigned to the camera to create a physical camera.


<br><br/>

## Transform
> A camera can be transformed through the camera`s transform type.
```c++
Transform Camera::transform;
```


<br><br/>

## Mouse look

> Enable/disable mouse look.
```c++
void Camera::EnableMouseLook(void);
void Camera::DisableMouseLook(void);
```
> Update the mouse look state by the deltaTime. The mouse will reset to screen positions mouseResetX and mouseResetY.
```c++
void Camera::MouseLook(float deltaTime, int mouseResetX, int mouseResetY);
```
> Set the position that the mouse will reset to when calling mouse look update.
```c++
void Camera::SetMouseCenter(int mouseResetX, int mouseResetY);
```

