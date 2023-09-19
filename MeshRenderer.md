The mesh renderer object transforms any attached render components.


<br><br/>

## Transform
> A mesh renderer can be transformed through the matrix transform.
```c++
Transform MeshRenderer::transform;
```



<br><br/>
## Attachments

### Mesh

> Attach a mesh object to the mesh renderer.
```c++
void MeshRenderer::AttachMesh(Mesh* meshPtr);
```
> Detach the mesh object from the mesh renderer.
```c++
void MeshRenderer::DetachMesh(void);
```
> Return the attached mesh object.
```c++
Mesh* MeshRenderer::GetAttachedMesh(void);
```

### Material

> Attach a material object to the mesh renderer.
```c++
void MeshRenderer::AttachMaterial(Material* materialPtr);
```
> Detach the material object from the mesh renderer.
```c++
void MeshRenderer::DetachMaterial(void);
```
> Return the attached material object.
```c++
Material* MeshRenderer::GetAttachedMaterial(void);
```
