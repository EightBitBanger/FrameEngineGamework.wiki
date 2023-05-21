The render system will allocate and manage objects associated with the rendering pipeline. Objects including meshes, materials, cameras and many others provide the user with complete control over the render scene.

<br><br/>

> The render system can be accessed though the following singleton.
```c++
extern RenderSystem Renderer;

Renderer.
```


<br><br/>
## Setting up the renderer

> Set the target render context window to which the renderer will draw.
```c++
GLenum Renderer.SetRenderTarget(HWND wHndl);
```
> Free the target render context.
```c++
void Renderer.ReleaseRenderTarget(void);
```

> Set the render area within the display.
```c++
void Renderer.SetViewport(unsigned int x, unsigned int y, unsigned int w, unsigned int h);
```


<br><br/>
## Components

> Entity objects provide a transformation for attached render objects.
```c++
Entity* Renderer.CreateEntity(void);
bool    Renderer.DestroyEntity(Entity* entityPtr);
```

> Mesh objects contain vertex buffer and sub mesh data.
```c++
Mesh* Renderer.CreateMesh(void);
bool  Renderer.DestroyMesh(Mesh* meshPtr);
```

> Shader objects handle vertex and fragment scripts and shader program compilation.
```c++
Shader* Renderer.CreateShader(void);
bool    Renderer.DestroyShader(Shader* shaderPtr);
```

> Camera object provide a projection angle and view for rendering. Note the camera must be assigned to the render system`s "cameraMain" pointer.
```c++
Camera* Renderer.CreateCamera(void);
bool    Renderer.DestroyCamera(Camera* cameraPtr);
```

> Materials contain texture and color data for mesh rendering.
```c++
Material* Renderer.CreateMaterial(void);
bool      Renderer.DestroyMaterial(Material* materialPtr);
```

> Sky objects provide a background for rendering. Note the object must be assigned to the render system`s "skyMain" pointer.
```c++
Sky* Renderer.CreateSky(void);
bool Renderer.DestroySky(Sky* skyPtr);
```

> Light objects provide a point of light in a scene.
```c++
Light* Renderer.CreateLight(void);
bool   Renderer.DestroyLight(Light* lightPtr);
```

> Script objects are function pointers to a "Create" and "Run" functions provided by the user.
```c++
Script* Renderer.CreateScript(void);
bool    Renderer.DestroyScript(Script* scriptPtr);
```



<br><br/>
## Scene system

> Create a scene object and return its pointer.
```c++
Scene* Renderer.CreateScene(void);
bool   Renderer.DestroyScene(Scene* scenePtr);
```
> The render queue is a list of scenes that the renderer will draw to the render context.
```c++
void Renderer.AddSceneToRenderQueue(Scene* scene);
bool Renderer.RemoveSceneFromRenderQueue(Scene* scene);
```
> Return the number of scene objects in the render queue.
```c++
unsigned int Renderer.GetRenderQueueSize(void);
```
> Return a scene object from the render queue at the position in the index. 
```c++
Scene* Renderer.GetRenderQueueScene(unsigned int index);
```



<br><br/>
## Attachments

> Pointer to the current sky object used during rendering.
```c++
Sky* Renderer.skyMain;
```
> Pointer to the current camera object used during rendering.
```c++
Camera* Renderer.cameraMain;
```



<br><br/>
## Default components

> Pointer to a default material object.
```c++
Material* Renderer.defaultMaterial;
```
> Pointer to a default GLSL shader object.
```c++
Shader* Renderer.defaultShader;
```


<br><br/>
## Drawing a frame

> Draw the current frame as it stands in the scene. This is called internally and generally should not be called from the application layer.
```c++
void Renderer.RenderFrame(float deltaTime);
```

<br><br/>
## Check openGL errors

> Return a list of any and all openGL error codes.
```c++
std::vector<std::string> Renderer.GetGLErrorCodes(std::string errorLocationString);
```
