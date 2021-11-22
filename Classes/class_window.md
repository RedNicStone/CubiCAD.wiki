---
title: Window

---

# Window






`#include <window.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Window](Classes/class_window.md#function-window)**([Instance](Classes/class_instance.md) * pInstance, const std::string & title, int width, int height) |
| bool | **[getResized](Classes/class_window.md#function-getresized)**() const |
| void | **[setResized](Classes/class_window.md#function-setresized)**(bool resized_) |
| void | **[resetResizeFence](Classes/class_window.md#function-resetresizefence)**() |
| VkSurfaceKHR | **[getSurface](Classes/class_window.md#function-getsurface)**() |
| GLFWwindow * | **[getWindow](Classes/class_window.md#function-getwindow)**() |
| VkExtent2D | **[getSurfaceExtend](Classes/class_window.md#function-getsurfaceextend)**() |
| | **[~Window](Classes/class_window.md#function-~window)**() |
| void | **[initWindows](Classes/class_window.md#function-initwindows)**() |

## Public Functions Documentation

### function Window

```cpp
Window(
    Instance * pInstance,
    const std::string & title,
    int width,
    int height
)
```


### function getResized

```cpp
inline bool getResized() const
```


### function setResized

```cpp
inline void setResized(
    bool resized_
)
```


### function resetResizeFence

```cpp
inline void resetResizeFence()
```


### function getSurface

```cpp
inline VkSurfaceKHR getSurface()
```


### function getWindow

```cpp
inline GLFWwindow * getWindow()
```


### function getSurfaceExtend

```cpp
inline VkExtent2D getSurfaceExtend()
```


### function ~Window

```cpp
~Window()
```


### function initWindows

```cpp
static void initWindows()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000