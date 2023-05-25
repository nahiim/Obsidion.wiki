Obsidion provides text rendering on orthographic camera via the Freetype library.

Usage:
```
#include <obs/text.h>
```

Initialisation:
The constructor takes the path to the ttf file of the font
```
Text text = Text("res/Antonio-Bold.ttf");
text.setProjection(ortho_camera.getProjectionMatrix());
```

Render:
```
text.render("TEXT TO RENDER", xpos, ypos, scale, color);
```
`xpos`, `ypos`, and `scale` are of `float` types while `color` is of `glm::vec3` type.