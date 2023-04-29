## Overview
The render system will allocate and manage object associated with the rendering pipeline. Objects including meshes, materials, cameras and many others provide the user with complete control over the render state.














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


/// Create an entity object and return its pointer.
Entity* CreateEntity(void);
/// Destroy an entity object and return true on success.
bool DestroyEntity(Entity* entityPtr);

/// Create a mesh object and return its pointer.
Mesh* CreateMesh(void);
/// Destroy a mesh object and return true on success.
bool DestroyMesh(Mesh* meshPtr);

/// Create a shader object and return its pointer.
Shader* CreateShader(void);
/// Destroy a shader object and return true on success.
bool DestroyShader(Shader* shaderPtr);

/// Create a camera object and return its pointer.
Camera* CreateCamera(void);
/// Destroy a camera object and return true on success.
bool DestroyCamera(Camera* cameraPtr);

/// Create a material object and return its pointer.
Material* CreateMaterial(void);
/// Destroy a material object and return true on success.
bool DestroyMaterial(Material* materialPtr);

/// Create a sky object and return its pointer.
Sky* CreateSky(void);
/// Destroy a sky object and return true on success.
bool DestroySky(Sky* skyPtr);

/// Create a scene object and return its pointer.
Scene* CreateScene(void);
/// Get a scene object currently in the render queue.
Scene* GetScene(unsigned int index);
/// Get the number of scenes in the render queue.
unsigned int GetSceneCount(void);
/// Destroy a scene object and return true on success.
bool DestroyScene(Scene* scenePtr);

/// Create a script object and return its pointer.
Script* CreateScript(void);
/// Destroy a script object and return true on success.
bool DestroyScript(Script* scriptPtr);




/// Start the render system.
void Initiate(void);

/// Set the target render context.
GLenum  SetRenderTarget(HWND wHndl);
/// Free the target render context.
void    ReleaseRenderTarget(void);

/// Set the render area within the display.
void SetViewport(unsigned int x, unsigned int y, unsigned int w, unsigned int h);
/// Draw the current frame as it stands.
void RenderFrame(float deltaTime);

/// Add a scene to the render queue for drawing.
void AddToRenderQueue(Scene* scene);
/// Remove a scene from the render queue.
bool RemoveFromRenderQueue(Scene* scene);
/// Get the number of scenes in the render queue.
unsigned int GetRenderQueueSize(void);
/// Return a scene pointer at the index position within the render queue.
Scene* GetRenderQueueScene(unsigned int index);

/// Calculate the model matrix from a given transform.
glm::mat4 CalculateModelMatrix(Transform& modelTransform);

/// Return a list of any and all openGL error codes.
std::vector<std::string> GetGLErrorCodes(std::string errorLocationString);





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
