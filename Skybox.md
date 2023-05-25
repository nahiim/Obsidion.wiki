# Skybox
A skybox is a technique used to create the illusion of a sky or distant background in a 3D environment. It is essentially a large cube that surrounds the scene, with different images or textures mapped onto its inner surfaces. When a viewer moves within the 3D environment, the skybox remains fixed relative to the camera, giving the impression of a vast background.

The images or textures used in a skybox typically represent different views of a sky or distant scenery, such as clouds, mountains, or a cityscape. By carefully aligning the edges of the skybox, a seamless and immersive background is created for the 3D scene.


# Usage
```
#include <obs/Skybox.h>
```

To use a skybox in Obsidion, we declare a vector of 6 strings containing the paths to each of the faces of the cube.:
```
    // Images that Make up the Skybox(Order is very important!)
    vector<std::string> faces
    {
        // X-AXIS
        "res/sky/right.jpg",
        "res/sky/left.jpg",

        // Y-AXIS
        "res/sky/top.jpg",
        "res/sky/bottom.jpg",

        // Z-AXIS
        "res/sky/front.jpg",
        "res/sky/back.jpg"
    };
```


Initialisation:
```
    skybox = Skybox(view, projection, faces);
```

Render:
We have to render the skybox as well:
```
    skybox.Draw(camera);
```