The render system will allocate and manage objects associated with the rendering pipeline. Objects including meshes, materials, cameras and many others provide you with complete control over the render pipeline and overall scene.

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

> Mesh renderer objects provide a transform for attached mesh and material objects.
```c++
MeshRenderer* Renderer.CreateMeshRenderer(void);
bool          Renderer.DestroyMeshRenderer(MeshRenderer* meshRendererPtr);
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

> Camera objects provide a projection angle and view for rendering.

> Note that a camera must be assigned to the render system`s "cameraMain" pointer in order to be actively rendered.
```c++
Camera* Renderer.CreateCamera(void);
bool    Renderer.DestroyCamera(Camera* cameraPtr);
```

> Materials contain texture and color data for mesh rendering.
```c++
Material* Renderer.CreateMaterial(void);
bool      Renderer.DestroyMaterial(Material* materialPtr);
```

> Light objects provide a point of light in a scene.
```c++
Light* Renderer.CreateLight(void);
bool   Renderer.DestroyLight(Light* lightPtr);
```



<br><br/>
## Scene system

> Create a scene object and return its pointer.
```c++
Scene* Renderer.CreateScene(void);
bool   Renderer.DestroyScene(Scene* scenePtr);
```
> The render queue is a list of scenes that the renderer will draw to the render context.

> Note that scenes must be added to the render queue in order to be rendered.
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
## Rendering a camera

> Assign a camera to the renderer.
```c++
void Renderer.SetCamera(Camera* newCamera);
```
> Get the currently assigned camera from the renderer.
```c++
Camera* Renderer.GetCamera(void);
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

> Draw the current frame from any active scene in the scene queue. This is called internally and generally should not be called from the application layer.
```c++
void Renderer.RenderFrame(float deltaTime);
```

<br><br/>
## Check openGL errors

> Return a list of any and all openGL error codes.
```c++
std::vector<std::string> Renderer.GetGLErrorCodes(std::string errorLocationString);
```
