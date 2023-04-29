## Overview
The render system will allocate and manage object associated with the rendering pipeline. Objects including meshes, materials, cameras and many others provide the user with complete control over the render state.

<br><br/>
## Setting up the renderer

#### Set the target render context.
```c++
GLenum RenderSystem::SetRenderTarget(HWND wHndl);
```
#### Free the target render context.
```c++
void RenderSystem::ReleaseRenderTarget(void);
```

#### Set the render area within the display.
```c++
void RenderSystem::SetViewport(unsigned int x, unsigned int y, unsigned int w, unsigned int h);
```

<br><br/>
## Render system components

#### Create an entity object and return its pointer.
```c++
Entity* RenderSystem::CreateEntity(void);
```
#### Destroy an entity object and return true on success.
```c++
bool RenderSystem::DestroyEntity(Entity* entityPtr);
```

#### Create a mesh object and return its pointer.
```c++
Mesh* RenderSystem::CreateMesh(void);
```
#### Destroy a mesh object and return true on success.
```c++
bool RenderSystem::DestroyMesh(Mesh* meshPtr);
```

#### Create a shader object and return its pointer.
```c++
Shader* RenderSystem::CreateShader(void);
```
#### Destroy a shader object and return true on success.
```c++
bool RenderSystem::DestroyShader(Shader* shaderPtr);
```

#### Create a camera object and return its pointer.
```c++
Camera* RenderSystem::CreateCamera(void);
```
#### Destroy a camera object and return true on success.
```c++
bool RenderSystem::DestroyCamera(Camera* cameraPtr);
```

#### Create a material object and return its pointer.
```c++
Material* RenderSystem::CreateMaterial(void);
```
#### Destroy a material object and return true on success.
```c++
bool RenderSystem::DestroyMaterial(Material* materialPtr);
```

#### Create a sky object and return its pointer.
```c++
Sky* RenderSystem::CreateSky(void);
```
#### Destroy a sky object and return true on success.
```c++
bool RenderSystem::DestroySky(Sky* skyPtr);
```

#### Create a script object and return its pointer.
```c++
Script* RenderSystem::CreateScript(void);
```
#### Destroy a script object and return true on success.
```c++
bool RenderSystem::DestroyScript(Script* scriptPtr);
```




<br><br/>
## Scene system


#### Create a scene object and return its pointer.
```c++
Scene* RenderSystem::CreateScene(void);
```
#### Get a scene object currently in the render queue.
```c++
Scene* RenderSystem::GetScene(unsigned int index);
```
#### Get the number of scenes in the render queue.
```c++
unsigned int RenderSystem::GetSceneCount(void);
```
#### Destroy a scene object and return true on success.
```c++
bool RenderSystem::DestroyScene(Scene* scenePtr);
```

#### Add a scene to the render queue for drawing.
```c++
void RenderSystem::AddToRenderQueue(Scene* scene);
```
#### Remove a scene from the render queue.
```c++
bool RenderSystem::RemoveFromRenderQueue(Scene* scene);
```
#### Get the number of scenes in the render queue.
```c++
unsigned int RenderSystem::GetRenderQueueSize(void);
```
#### Return a scene pointer at the index position within the render queue.
```c++
Scene* RenderSystem::GetRenderQueueScene(unsigned int index);
```

#### Calculate the model matrix from a given transform.
```c++
glm::mat4 RenderSystem::CalculateModelMatrix(Transform& modelTransform);
```

#### Return a list of any and all openGL error codes.
```c++
std::vector<std::string> RenderSystem::GetGLErrorCodes(std::string errorLocationString);
```





<br><br/>
## Default rendering objects

#### Pointer to a default material object.
```c++
Material* RenderSystem::defaultMaterial;
```
#### Pointer to a default GLSL shader object.
```c++
Shader* RenderSystem::defaultShader;
```

<br><br/>
## Currently used asset pointers

#### Pointer to the current sky object used during rendering.
```c++
Sky* RenderSystem::skyMain;
```
#### Pointer to the current camera object used during rendering.
```c++
Camera* RenderSystem::cameraMain;
```

<br><br/>
## Render the current frame.

#### Draw the current frame as it stands.
```c++
void RenderSystem::RenderFrame(float deltaTime);
```

