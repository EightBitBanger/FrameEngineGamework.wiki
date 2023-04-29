# Resource management

Initiate must be called before using the management system.
```c++
void  ResourceManager :: Initiate( void );
```

## Loading a resource from a file.

Load an ".obj" wavefront model file.
```c++
bool  ResourceManager :: LoadWaveFront( std::string filename, std::string resourceName );
```
Load a ".png" texture file.
```c++
bool  ResourceManager :: LoadTexture( std::string filename, std::string resourceName );
```
Load a ".shader" GLSL shader program.
```c++
bool  ResourceManager :: LoadShaderGLSL( std::string path, std::string resourceName );
```

## Finding a loaded resource.

Find and return a loaded mesh resource.
```c++
MeshTag*  ResourceManager :: FindMeshTag( std::string name );
```
Find and return a loaded texture resource.
```c++
TextureTag*  ResourceManager :: FindTextureTag( std::string name );
```
Find and return a loaded GLSL shader resource.
```c++
ShaderTag*  ResourceManager :: FindShaderTag( std::string name );
```
Find and return a loaded collision shape resource.
```c++
ColliderTag*  ResourceManager :: FindColliderTag( std::string name );
```

## Creating components from loaded resources.

Create a mesh component for the renderer from a loaded mesh resource.
```c++
Mesh*  ResourceManager :: CreateMeshFromTag( std::string name );
```
Create a material component for the renderer from a loaded texture resource.
```c++
Material*  ResourceManager :: CreateMaterialFromTag( std::string name );
```
Create a shader component for the renderer from a loaded shader resource.
```c++
Shader*  ResourceManager :: CreateShaderFromTag( std::string name );
```
Get a physics collider from a loaded collision resource.
```c++
rp3d::BoxShape*  ResourceManager :: GetColliderFromTag( std::string name );
```

## Freeing a resource.

Unload and free a loaded mesh resource.
```c++
bool  ResourceManager :: UnloadMeshTag( std::string name );
```
Unload and free a loaded texture resource.
```c++
bool  ResourceManager :: UnloadTextureTag( std::string name );
```
Unload and free a loaded shader resource.
```c++
bool  ResourceManager :: UnloadShaderTag( std::string name );
```
Clear all loaded assets and any memory allocated therein.
```c++
void  ResourceManager :: DestroyAssets( void );
```
