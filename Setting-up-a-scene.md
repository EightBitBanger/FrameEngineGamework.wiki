### Setting up the player character

The player character allows the player to interact with the world. The camera is setup to allow for mouse looking to look around the world.

```c++
// The position of the player in the world.
Vector3 playerPosition = Vector3(0, 0, 0);

// Create a new camera controller object
cameraController = Engine.CreateCameraController(playerPosition);

// Assign the camera controller's camera for rendering scene main.
Engine.sceneMain->camera = cameraController->GetComponent<Camera>();

// Use the mouse to look around.
Engine.sceneMain->camera->EnableMouseLook();

// Create a box collider for the player.
rp3d::BoxShape* boxShape = Physics.CreateColliderBox(1, 1, 1);

// Add the collider to the camera controller game object.
cameraController->AddColliderBox(boxShape, 0, 0, 0);
```

<br>


### Creating a directional light

A directional light will light up the scene allowing objects to be seen by the camera.

```c++
// Create a new game object.
GameObject* lightObject = Engine.Create<GameObject>();

// Add a new light component to the game object.
lightObject->AddComponent( Engine.CreateComponent<Light>() );

// Point the game object downward. This will cause 
// the light component to point toward the ground.
lightObject->GetComponent<Transform>()->RotateAxis(1, Vector3(0.0, -1.0, 0.0));

// Get a pointer to the newly created light component.
Light* directionalLight = lightObject->GetComponent<Light>();

// Setup the parameters for a directional light
directionalLight->type       = LIGHT_TYPE_DIRECTIONAL;
directionalLight->intensity  = 0.3;
directionalLight->color      = Colors.white;

// Add the light to the main scene.
Engine.sceneMain->AddLightToSceneRoot( directionalLight );
```

<br>


### Generating a sky

A sky can be generated using two colors and a bias amount to control how much one color will fade into the next. This will cause the sky's color to start at `colorLow` at the lowest point in the sky and fade into `colorHigh` at the highest point in the sky creating a gradient between the two.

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
