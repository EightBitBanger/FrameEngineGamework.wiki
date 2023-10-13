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
void MeshRenderer::SetMesh(Mesh* meshPtr);
```
> Return the attached mesh object.
```c++
Mesh* MeshRenderer::GetMesh(void);
```

### Material

> Attach a material object to the mesh renderer.
```c++
void MeshRenderer::SetMaterial(Material* materialPtr);
```
> Return the attached material object.
```c++
Material* MeshRenderer::GetMaterial(void);
```
