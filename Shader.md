## Overview
Shader objects manage the scripts for and the compilation/linking of shader program files.


<br><br/>
## Setting uniforms

> Set the color of the material.
```c++
void SetMaterialColor(Color color);
```
> Set the uniform model matrix.
```c++
void SetModelMatrix(glm::mat4 &ModelMatrix);
```
> Set the uniform projection matrix.
```c++
void SetProjectionMatrix(glm::mat4 &projectionMatrix);
```
> Set the texture sampler index.
```c++
void SetTextureSampler(unsigned int index);
```
> Set default uniform locations.
```c++
void SetUniformLocations(void);
```


<br><br/>
## Compile a shader

> Compile a vertex and fragment script into a shader program.
```c++
int CreateShaderProgram(std::string VertexScript, std::string FragmentScript);
```
> Build a default shader program.
```c++
bool BuildDefault(void);
```

