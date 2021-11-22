---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/window.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/window.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Window](Classes/class_window.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_WINDOW_H](Files/window_8h.md#define-cubicad-window-h)**  |
|  | **[GLFW_INCLUDE_VULKAN](Files/window_8h.md#define-glfw-include-vulkan)**  |




## Macros Documentation

### define CUBICAD_WINDOW_H

```cpp
#define CUBICAD_WINDOW_H 
```


### define GLFW_INCLUDE_VULKAN

```cpp
#define GLFW_INCLUDE_VULKAN 
```


## Source code

```cpp
//
// Created by nic on 14/03/2021.
//

#pragma once

#ifndef CUBICAD_WINDOW_H
#define CUBICAD_WINDOW_H

#define GLFW_INCLUDE_VULKAN

#include <GLFW/glfw3.h>

#include <string>
#include <stdexcept>

#include "instance.h"


class Instance;

class Window {
  private:
    Instance *instance;

    GLFWwindow *window = nullptr;
    VkSurfaceKHR surface{};
    VkExtent2D extend{};
    bool resized = false;

    static void staticResizeCallback(GLFWwindow *window, int width, int height);
    void dynamicResizeCallback(int width, int height);

  public:
    Window(Instance *pInstance, const std::string &title, int width, int height);

    bool getResized() const { return resized; }

    void setResized(bool resized_) { resized = resized_; }

    void resetResizeFence() { resized = false; }

    VkSurfaceKHR getSurface() { return surface; }

    GLFWwindow *getWindow() { return window; }

    VkExtent2D getSurfaceExtend() { return extend; }

    static void initWindows();

    ~Window();
};

#endif //CUBICAD_WINDOW_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
