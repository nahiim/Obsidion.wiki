Obsidion provides 2D image rendering on orthographic camera.

Usage:
```
#include <obs/sprite.h>
```

Initialisation:
The constructor takes the path to the image file.
```
Sprite ball = Sprite("res/smile.jpg");
ball.setProjection(ortho_camera.getProjectionMatrix());
ball.scale(100.0f, 100.0f);
```
Note: You need scale the sprite on initialisation otherwise it is only one unit big and you won't see it.

You can transform the sprite with `translate`, `rotate` and `scale` methods:
```
    ball.rotate(1.10f);
    ball.scale(100.0f, 100.0f);
    ball.translate(50.0f, 0.0f);
```


Render:
```
    rect.draw(ortho_camera);
```
Note: Rendered sprites are stacked from the front of the screen(ie the first sprite to be drawn is at the topmost)