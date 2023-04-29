## Overview
Material objects provide texture and color information to the render pipeline for the final draw. 


<br><br/>
## Texture

> Upload the texture buffer onto the GPU.
```c++
void UpdateTextureBuffer(void* textureData);
```

<br><br/>
## Depth testing

> Enable/disable depth testing.
```c++
void EnableDepthTest(void);
void DisableDepthTest(void);
```
> Set the depth testing function.
```c++
void SetDepthFunction(GLint func);
```

<br><br/>
## Face culling

> Enable/disable face culling.
```c++
void EnableCulling(void);
void DisableCulling(void);
```
> Set the size which will be culled during rendering.
```c++
void SetFaceCullingSide(GLint side);
```
> Set the winding direction for drawing triangles.
```c++
void SetFaceWindingOrder(GLint direction);
```

<br><br/>
## Color blending

> Enable/disable blending.
```c++
void EnableBlending(void);
void DisableBlending(void);
```

### Blend sources / destinations
```c++
#define  BLEND_ZERO                      GL_ZERO
#define  BLEND_ONE                       GL_ONE
#define  BLEND_SRC_COLOR                 GL_SRC_COLOR
#define  BLEND_DST_COLOR                 GL_DST_COLOR
#define  BLEND_SRC_ALPHA                 GL_SRC_ALPHA
#define  BLEND_DST_ALPHA                 GL_DST_ALPHA
#define  BLEND_CONSTANT_COLOR            GL_CONSTANT_COLOR
#define  BLEND_CONSTANT_ALPHA            GL_CONSTANT_ALPHA
#define  BLEND_ONE_MINUS_SRC_COLOR       GL_ONE_MINUS_SRC_COLOR
#define  BLEND_ONE_MINUS_DST_COLOR       GL_ONE_MINUS_DST_COLOR
#define  BLEND_ONE_MINUS_SRC_ALPHA       GL_ONE_MINUS_SRC_ALPHA
#define  BLEND_ONE_MINUS_DST_ALPHA       GL_ONE_MINUS_DST_ALPHA
#define  BLEND_ONE_MINUS_CONSTANT_COLOR  GL_ONE_MINUS_CONSTANT_COLOR
#define  BLEND_ONE_MINUS_CONSTANT_ALPHA  GL_ONE_MINUS_CONSTANT_ALPHA
```

> Set blending source and destination.
```c++
void SetBlending(GLint src, GLint dest);
```
> Set blending source and destination with alpha.
```c++
void SetBlendingAlpha(GLint srca, GLint desta);
```

### Blend functions
```c++
#define  BLEND_EQUATION_MIN              GL_MIN
#define  BLEND_EQUATION_MAX              GL_MAX
#define  BLEND_EQUATION_ADD              GL_FUNC_ADD
#define  BLEND_EQUATION_SUB              GL_FUNC_SUBTRACT
#define  BLEND_EQUATION_REV_SUB          GL_FUNC_REVERSE_SUBTRACT
```

> Set blending function.
```c++
void SetBlendingFunction(GLint func);
```
