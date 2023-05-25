# ObjModel

Obsidion provides a class for loading OBJ (Wavefront OBJ) 3D model files

Usage:
```
#include <obs/ObjModel.h>
```

Declaration:
```
    ObjModel *monkey;
```

Initialisation:
```
    monkey = new ObjModel("path_to_obj_file", "path_to_texture_to_wrap_with");
    monkey->setProjection(projection);
```

Render:
```
    monkey->Draw(camera, light, ambience);
```


