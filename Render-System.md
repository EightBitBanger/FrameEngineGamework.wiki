## Overview
The render system will allocate and manage objects associated with the rendering pipeline. Objects including meshes, materials, cameras and many others provide the user with complete control over the render state.

<br><br/>
## Setting up the renderer

> Set the target render context window to which the renderer will draw.
```c++
GLenum RenderSystem::SetRenderTarget(HWND wHndl);
```
> Free the target render context.
```c++
void RenderSystem::ReleaseRenderTarget(void);
```

> Set the render area within the display.
```c++
void RenderSystem::SetViewport(unsigned int x, unsigned int y, unsigned int w, unsigned int h);
```

<br><br/>
## Render system components

> Entity objects provide a transformation for attached render objects.
```c++
Entity* RenderSystem::CreateEntity(void);
bool    RenderSystem::DestroyEntity(Entity* entityPtr);
```

> Mesh objects contain vertex buffer and sub mesh data.
```c++
Mesh* RenderSystem::CreateMesh(void);
bool  RenderSystem::DestroyMesh(Mesh* meshPtr);
```

> Shader objects handle vertex and fragment scripts and shader program compilation.
```c++
Shader* RenderSystem::CreateShader(void);
bool    RenderSystem::DestroyShader(Shader* shaderPtr);
```

> Camera object provide a projection angle and view for rendering. Note the camera must be assigned to the render system`s "cameraMain" pointer.
```c++
Camera* RenderSystem::CreateCamera(void);
bool    RenderSystem::DestroyCamera(Camera* cameraPtr);
```

> Materials contain texture and color data for mesh rendering.
```c++
Material* RenderSystem::CreateMaterial(void);
bool      RenderSystem::DestroyMaterial(Material* materialPtr);
```

> Sky objects provide a background for rendering. Note the object must be assigned to the render system`s "skyMain" pointer.
```c++
Sky* RenderSystem::CreateSky(void);
bool RenderSystem::DestroySky(Sky* skyPtr);
```

> Script objects are function pointers to a "Create" and "Run" functions provided by the user.
```c++
Script* RenderSystem::CreateScript(void);
bool    RenderSystem::DestroyScript(Script* scriptPtr);
```

<br><br/>
## Scene system

> Create a scene object and return its pointer.
```c++
Scene* RenderSystem::CreateScene(void);
bool   RenderSystem::DestroyScene(Scene* scenePtr);
```

> Get a scene object currently in the render queue.
```c++
Scene* RenderSystem::GetScene(unsigned int index);
```
> Get the number of scenes in the render queue.
```c++
unsigned int RenderSystem::GetSceneCount(void);
```

> The render queue is a list of scenes that the renderer will draw to the render context.
```c++
void RenderSystem::AddToRenderQueue(Scene* scene);
bool RenderSystem::RemoveFromRenderQueue(Scene* scene);
```

<br><br/>
## Accessing a render scene

> Return the number of scene objects in the render queue.
```c++
unsigned int RenderSystem::GetRenderQueueSize(void);
```
> Return a scene object from the render queue. 
```c++
Scene*       RenderSystem::GetRenderQueueScene(unsigned int index);
```

<br><br/>
## Check openGL errors

> Return a list of any and all openGL error codes.
```c++
std::vector<std::string> RenderSystem::GetGLErrorCodes(std::string errorLocationString);
```

<br><br/>
## Default rendering objects

> Pointer to a default material object.
```c++
Material* RenderSystem::defaultMaterial;
```
> Pointer to a default GLSL shader object.
```c++
Shader* RenderSystem::defaultShader;
```

<br><br/>
## Currently used asset pointers

> Pointer to the current sky object used during rendering.
```c++
Sky* RenderSystem::skyMain;
```
> Pointer to the current camera object used during rendering.
```c++
Camera* RenderSystem::cameraMain;
```

<br><br/>
## Render the current frame.

> Draw the current frame as it stands.
```c++
void RenderSystem::RenderFrame(float deltaTime);
```

