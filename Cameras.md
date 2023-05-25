# Camera
Obsidion provides Orthographic Camera and Perspective Camera for drawing 2D and 3D scenes repectively

## Orthographic Camera
Orthographic cameras are used for 2D renderings(sprites and fonts)

Usage:
```
#include <obs/orthographic_camera.h>
```

Initialise your `OrthographicCamera` class as thus:

```
    ortho_camera = OrthographicCamera(0, SCREEN_WIDTH, 0, SCREEN_HEIGHT);
```

After initialising a 2D object, call the `setProjection` method to ensure it uses the orthographic camera's projection matrix:
```
    rect = Rectangle(0.0f, 1.0f, 1.0f);
    rect.setProjection(ortho_camera.getProjectionMatrix());
```

When drawing an object, pass the `OrthographicCamera` to the draw method:
```
    rect.draw(ortho_camera);
```



## Perspective Camera
The `Camera` class provide functionalities of a Perspective(3D) camera.

Usage:
```
#include <obs/camera.h>
```

Initialisation:
```
    projection = glm::perspective(glm::radians(fov, aspectRatio, nearPlane, farPlane);
```

Set the projection matrix for each model:
```
    model.setProjection(projection);
```

Render:
```
    model.draw(camera);
```