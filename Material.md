Material objects provide texture and color information to the render pipeline for the final draw. 


<br><br/>
## Color

> Color value to add to the mesh during rendering.
```c++
Color Material::color;
```



<br><br/>
## Texture

> Texture image width.
```c++
unsigned int Material::width;
```
> Texture image height.
```c++
unsigned int Material::height;
```

> Upload the texture buffer onto the GPU.
```c++
void Material::UpdateTextureBuffer(void* textureData);
```



<br><br/>
## Depth testing

> Enable/disable depth testing.
```c++
void Material::EnableDepthTest(void);
void Material::DisableDepthTest(void);
```
> Set the depth testing function.
```c++
void Material::SetDepthFunction(GLint func);
```


<br><br/>
## Face culling

> Enable/disable face culling.
```c++
void Material::EnableCulling(void);
void Material::DisableCulling(void);
```
> Set the size which will be culled during rendering.
```c++
void Material::SetFaceCullingSide(GLint side);
```
> Set the winding direction for drawing triangles.
```c++
void Material::SetFaceWindingOrder(GLint direction);
```


<br><br/>
## Texture filtration

> Get texture filtration.
```c++
GLint Material::GetTextureFiltration(void);
```
> Set texture filtration.
```c++
void Material::SetTextureFiltration(GLint filtration);
```


<br><br/>
## Color blending

> Enable/disable blending.
```c++
void Material::EnableBlending(void);
void Material::DisableBlending(void);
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
void Material::SetBlending(GLint src, GLint dest);
```
> Set blending source and destination with alpha.
```c++
void Material::SetBlendingAlpha(GLint srca, GLint desta);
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
void Material::SetBlendingFunction(GLint func);
```


<br><br/>
## MipMaps

> Generate mipmaps for the current texture.
```c++
void Material::GenerateMipMaps(void);
```

<br><br/>
## Shader

> Get the current shader from this material.
```c++
Shader* Material::GetShader(void);
```

> Set the shader for this material.
```c++
void Material::SetShader(Shader* newShader);
```

