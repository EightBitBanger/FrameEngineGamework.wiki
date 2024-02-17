### Setting up a scene


```c++
// Sky colors from hight to low.
Color skyHigh(Colors.blue);
Color skyLow(Colors.blue);

// Ammount of fade bias from the color "skyHigh" to "skyLow".
float colorBias = 1.0f;

// Sky mesh resource name.
// Note: this mesh is loaded by the resource manager.
std::string skyResourceName = "sky";

// Generate the sky which will be returned as a game object.
// This game object will contain a mesh renderer to draw the sky.
GameObject* skyObject = Engine.CreateSky(skyResourceName, Colors.blue, Colors.blue, colorBias);

// Add the sky's mesh renderer to the main scene.
Engine.sceneMain->AddMeshRendererToSceneRoot( skyObject->GetComponent<MeshRenderer>(), RENDER_QUEUE_SKY );
```

