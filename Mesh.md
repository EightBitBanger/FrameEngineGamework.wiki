## Overview
The mesh object abstracts out the complexities of sub meshes and vertex buffers. This complexity is simplified down to a few functions. The mesh object can have an attached shader to draw the associated vertex buffer.


<br><br/>
## Setting up the mesh

> Reallocate new memory on the GPU.
```c++
void Mesh::Reallocate(unsigned int newBufferSize);
```
> Set and enable a vertex attribute layout.
```c++
void Mesh::SetAttribute(int index, int attributeCount, int vertexSize, int byteOffset);
```
> Disable a vertex attribute.
```c++
void Mesh::DisableAttribute(int index);
```

> Load vertex buffer data onto the GPU.
```c++
void Mesh::LoadVertexBuffer(Vertex* bufferData, int vertexCount);
```
> Load index buffer data onto the GPU.
```c++
void Mesh::LoadIndexBuffer(Index* bufferData, int indexCount);
```


<br><br/>
## Attachments

> Attach a shader object to the mesh.
```c++
void Shader::AttachShader(Shader* shaderPtr);
```
> Detach the shader object from the mesh.
```c++
void Shader::DetachShader(void);
```
> Get the attached shader object from the mesh.
```c++
Shader* Shader::GetAttachedShader(void);
```


### Primitive drawing types

```c++
#define  MESH_POINTS          GL_POINTS
#define  MESH_LINES           GL_LINES
#define  MESH_LINE_STRIP      GL_LINE_STRIP
#define  MESH_LINE_LOOP       GL_LINE_LOOP

#define  MESH_TRIANGLES       GL_TRIANGLES
#define  MESH_TRIANGLE_STRIP  GL_TRIANGLE_STRIP
#define  MESH_TRIANGLE_FAN    GL_TRIANGLE_FAN

#define  MESH_QUADS           GL_QUADS
#define  MESH_QUAD_STRIP      GL_QUAD_STRIP
#define  MESH_POLYGON         GL_POLYGON
```

> Set the primitive drawing type for the vertex data.
```c++
void Mesh::SetPrimitive(int primitiveType);
```


<br><br/>
## Rendering the vertex buffer

> Run a draw call on this vertex buffer.
```c++
void Mesh::DrawVertexArray(void);
```
> Run a draw call on this index buffer.
```c++
void Mesh::DrawIndexArray(void);
```

<br><br/>
## Generating primitives

> Add a plain sub mesh to the vertex buffer.
```c++
void Mesh::AddPlain(float x, float y, float z, float width, float height, Color color);
```
> Add a sub divided plain sub mesh to the vertex buffer.
```c++
void Mesh::AddPlainSubDivided(float x, float y, float z, float width, float height, Color color, unsigned int widthSub, unsigned int heightSub);
```

> Add a wall sub mesh to the vertex buffer.
```c++
void Mesh::AddWall(float x, float y, float z, float width, float height, Color color);
```
> Add a sub divided wall sub mesh to the vertex buffer.
```c++
void Mesh::AddWallSubDivided(float x, float y, float z, float width, float height, Color color, unsigned int widthSub, unsigned int heightSub);
```

<br><br/>
## Sub meshes

> Add a sub mesh into this vertex buffer.
```c++
bool Mesh::AddSubMesh(float x, float y, float z, SubMesh& mesh);
```
> Add a vertex buffer directly into this vertex buffer.
```c++
bool Mesh::AddSubMesh(float x, float y, float z, std::vector<Vertex>& vrtxBuffer, std::vector<Index>& indxBuffer);
```
> Remove a sub mesh from this vertex buffer.
```c++
bool Mesh::RemoveSubMesh(unsigned int index);
```
> Return the number of sub meshes in this vertex buffer.
```c++
unsigned int Mesh::GetSubMeshCount(void);
```
> Copy this vertex buffer into a sub mesh.
```c++
bool Mesh::CopySubMesh(unsigned int index, SubMesh& mesh);
```
> Copy this vertex buffer directly into a vertex buffer.
```c++
bool Mesh::CopySubMesh(unsigned int index, std::vector<Vertex>& vrtxBuffer, std::vector<Index>& indxBuffer);
```

<br><br/>
## Updating sub meshes

> Update the color of a sub mesh.
```c++
bool Mesh::ChangeSubMeshColor(unsigned int index, Color newColor);
```
> Update the position of a sub mesh.
```c++
bool Mesh::ChangeSubMeshPosition(unsigned int index, float x, float y, float z);
```
> Fully re upload the vertex buffer into the GPU buffer.
```c++
void Mesh::UpdateMesh(void);
```

