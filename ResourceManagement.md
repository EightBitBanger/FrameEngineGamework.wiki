
***
***
***
## Resource system 
> Initiate must be called before the resource management system can be used.
```c++
void Initiate(void);
```

## Load a resource from a data source file.

> Load a wavefront model file and assign it a resource tag name.
```c++
bool LoadWaveFront(std::string path, std::string resourceName);
```
> Load a texture image file and assign it a resource tag name.
```c++
bool LoadTexture(std::string path, std::string resourceName);
```
> Load a GLSL shader file and assign it a resource tag name.
```c++
bool LoadShaderGLSL(std::string path, std::string resourceName);
```

## Find a resource by its tag name.

> Find a mesh resource by its resource tag name.
```c++
MeshTag* FindMeshTag(std::string name);
```
> Find a texture resource by its resource tag name.
```c++
TextureTag* FindTextureTag(std::string name);
```
> Find a shader resource by its resource tag name.
```c++
ShaderTag* FindShaderTag(std::string name);
```
> Find a resource by its resource tag name.
```c++
ColliderTag* FindColliderTag(std::string name);
```

## Destroy a loaded asset.

> Destroy and deallocate a mesh model resource by its name.
```c++
bool UnloadMeshTag(std::string name);
```
> Destroy and deallocate a texture image resource by its name.
```c++
bool UnloadTextureTag(std::string name);
```
> Destroy and deallocate a shader program resource by its name.
```c++
bool UnloadShaderTag(std::string name);
```
> Purge all assets loaded in the resource system.
```c++
void DestroyAssets(void);
```

## Create a resource object from a loaded resource.

> Create a render mesh object from a mesh resource tag.
```c++
Mesh* CreateMeshFromTag(std::string name);
```
> Create a material object from a texture image resource tag.
```c++
Material* CreateMaterialFromTag(std::string name);
```
> Create a shader object from a GLSL shader resource tag.
```c++
Shader* CreateShaderFromTag(std::string name);
```
> Get a physics collision shape from a collider resource tag.
```c++
rp3d::BoxShape* GetColliderFromTag(std::string name);
```

## Load a scene from a ".scene" file.

> Load a ".scene" file. Scene files construct scenes on load from definition and location files.
```c++
bool LoadScene(std::string path);
```
> Definition files initiate and define resources for use within the engine.
```c++
bool LoadDefinitions(std::string path);
```
> Locations files place and structure objects within the scene.
```c++
bool LoadLocations(std::string path);
```

