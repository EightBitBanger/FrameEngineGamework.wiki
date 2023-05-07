## Overview
The resource manager loads and allocates memory for assets used by other systems. Files will be loaded in and organized as resource tags. Each tag has a name and can be identified by the name that was provided when loading. Duplicate resource names are not permitted unless the resource types are different.

> The resource manager can be accessed though the following singleton.
```c++
extern ResourceManager Resources;

Resources.
```


<br><br/>

## Load a resource from a file.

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

<br><br/>
## Find a resource by name.

> Find a mesh resource by its resource tag name.
```c++
MeshTag* ResourceManager::FindMeshTag(std::string resourceName);
```
> Find a texture resource by its resource tag name.
```c++
TextureTag* ResourceManager::FindTextureTag(std::string resourceName);
```
> Find a shader resource by its resource tag name.
```c++
ShaderTag* ResourceManager::FindShaderTag(std::string resourceName);
```
> Find a resource by its resource tag name.
```c++
ColliderTag* ResourceManager::FindColliderTag(std::string resourceName);
```

<br><br/>
## Free a loaded resource.

> Destroy and deallocate a mesh model resource by its resource tag name.
```c++
bool ResourceManager::UnloadMeshTag(std::string resourceName);
```
> Destroy and deallocate a texture image resource by its resource tag name.
```c++
bool ResourceManager::UnloadTextureTag(std::string resourceName);
```
> Destroy and deallocate a shader program resource by its resource tag name.
```c++
bool ResourceManager::UnloadShaderTag(std::string resourceName);
```
> Purge all assets loaded in the resource system.
```c++
void ResourceManager::DestroyAssets(void);
```

<br><br/>
## Create a component from a loaded resource.

> Create a render mesh object from a mesh resource tag.
```c++
Mesh* ResourceManager::CreateMeshFromTag(std::string resourceName);
```
> Create a material object from a texture image resource tag.
```c++
Material* ResourceManager::CreateMaterialFromTag(std::string resourceName);
```
> Create a shader object from a GLSL shader resource tag.
```c++
Shader* ResourceManager::CreateShaderFromTag(std::string resourceName);
```
> Get a physics collision shape from a collider resource tag.
```c++
rp3d::BoxShape* ResourceManager::GetColliderFromTag(std::string resourceName);
```

<br><br/>
## Load a scene from a ".scene" file.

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
