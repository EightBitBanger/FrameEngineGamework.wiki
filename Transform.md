Transforms allow you to describe an objects position, orientation and scale within the scene.

<br><br/>
## Values

> Position vector of three floats.
```c++
glm::vec3 position;
```
> Orientation vector of four floats representing a quaternion.
```c++
glm::quat orientation;
```
> Scale vector of three floats.
```c++
glm::vec3 scale;
```

<br><br/>
## Set the transform values

> Set the position of the transform matrix.
```c++
void SetPosition(float x, float y, float z);
void SetPosition(glm::vec3 newPosition);
```
> Set the rotation of the transform matrix.
```c++
void SetOrientation(float w, float x, float y, float z);
void SetOrientation(glm::quat newRotation);
```
> Set the scale of the transform matrix.
```c++
void SetScale(float x, float y, float z);
void SetScale(glm::vec3 newScale);
```


<br><br/>
## Get the transform values

> Get the position of the transform matrix.
```c++
glm::vec3 GetPosition(void);
```
> Get the rotation of the transform matrix.
```c++
glm::quat GetOrientation(void);
```
> Get the scale of the transform matrix.
```c++
glm::vec3 GetScale(void);
```

<br><br/>
## Transformation

> Translate the transform by the given amount.
```c++
void Translate(float x, float y, float z);
```
> Translate the transform by the given amount.
```c++
void Translate(glm::vec3 translation);
```
> Rotate the transform on the axis by the given angle amount.
```c++
void RotateAxis(float angle, glm::vec3 axis);
```
> Rotate the transform by the given Euler angles.
```c++
void RotateEuler(float yaw, float pitch, float roll);
```
> Rotate the transform by the given Euler angles.
```c++
void RotateEuler(glm::vec3 eulerAngle);
```
> Scale the transform by the given amount.
```c++
void Scale(float x, float y, float z);
```
> Scale the transform by the given amount.
```c++
void Scale(glm::vec3 eulerAngle);
```

<br><br/>
## Clear and update the matrix

> Return an identity transform.
```c++
void Identity(void);
```

> Update the model matrix from the current position, rotation and scale.
```c++
void UpdateMatrix(void);
```
