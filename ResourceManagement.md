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

