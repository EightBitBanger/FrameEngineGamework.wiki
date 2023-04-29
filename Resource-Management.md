## Load a resource from a file.
***

> Load a wavefront model file and assign it a resource tag name.
```c++
bool ResourceManager::LoadWaveFront(std::string path, std::string resourceName);
```
> Load a texture image file and assign it a resource tag name.
```c++
bool ResourceManager::LoadTexture(std::string path, std::string resourceName);
```
> Load a GLSL shader file and assign it a resource tag name.
```c++
bool ResourceManager::LoadShaderGLSL(std::string path, std::string resourceName);
```

## Find a resource by name.
***

> Find a mesh resource by its resource tag name.
```c++
MeshTag* ResourceManager::FindMeshTag(std::string name);
```
> Find a texture resource by its resource tag name.
```c++
TextureTag* ResourceManager::FindTextureTag(std::string name);
```
> Find a shader resource by its resource tag name.
```c++
ShaderTag* ResourceManager::FindShaderTag(std::string name);
```
> Find a resource by its resource tag name.
```c++
ColliderTag* ResourceManager::FindColliderTag(std::string name);
```

## Free a loaded resource.
***

> Destroy and deallocate a mesh model resource by its name.
```c++
bool ResourceManager::UnloadMeshTag(std::string name);
```
> Destroy and deallocate a texture image resource by its name.
```c++
bool ResourceManager::UnloadTextureTag(std::string name);
```
> Destroy and deallocate a shader program resource by its name.
```c++
bool ResourceManager::UnloadShaderTag(std::string name);
```
> Purge all assets loaded in the resource system.
```c++
void ResourceManager::DestroyAssets(void);
```

## Create an object from a loaded resource.
***

> Create a render mesh object from a mesh resource tag.
```c++
Mesh* ResourceManager::CreateMeshFromTag(std::string name);
```
> Create a material object from a texture image resource tag.
```c++
Material* ResourceManager::CreateMaterialFromTag(std::string name);
```
> Create a shader object from a GLSL shader resource tag.
```c++
Shader* ResourceManager::CreateShaderFromTag(std::string name);
```
> Get a physics collision shape from a collider resource tag.
```c++
rp3d::BoxShape* ResourceManager::GetColliderFromTag(std::string name);
```

## Load a scene from a ".scene" file.
***

> Load a ".scene" file. Scene files construct scenes on load from definition and location files.
```c++
bool ResourceManager::LoadScene(std::string path);
```
> Definition files initiate and define resources for use within the engine.
```c++
bool ResourceManager::LoadDefinitions(std::string path);
```
> Locations files place and structure objects within the scene.
```c++
bool ResourceManager::LoadLocations(std::string path);
```

