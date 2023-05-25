# Application class
A game project consists of an `Application.cpp` and `Application.h` pair which you will typically write all your game code.

## Init():
In the `Init()` method, you initialise all your declared variables.

## Update(float dt, float time_passed):
In the `Update()` method, you update all you game variables that need updating. You can use the `dt` and `time_passed` variables which hold the time passed since previous frame and the time passed since game initialisation, all in milliseconds.

## Render(float dt, float time_passed):
Call your draw functions to render your sprites and models. Before you call any method her be sure to call the OpenGL functions to Clear color and Depth buffers as thus:
```
    glClearColor(1.0f, 0.0f, 0.0f, 0.0f);
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
```
This will clear the screen with a Red color.
You can use the `dt` and `time_passed` variables which hold the time passed since previous frame and the time passed since game initialisation, all in milliseconds.