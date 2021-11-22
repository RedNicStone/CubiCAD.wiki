---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/vulkanclass.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/vulkanclass.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[VulkanClass](Classes/class_vulkan_class.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_RENDER_VULKAN_VULKANCLASS_H_](Files/vulkanclass_8h.md#define-cubicad-render-vulkan-vulkanclass-h-)**  |




## Macros Documentation

### define CUBICAD_RENDER_VULKAN_VULKANCLASS_H_

```cpp
#define CUBICAD_RENDER_VULKAN_VULKANCLASS_H_ 
```


## Source code

```cpp
//
// Created by nic on 18/06/2021.
//

#pragma once

#ifndef CUBICAD_RENDER_VULKAN_VULKANCLASS_H_
#define CUBICAD_RENDER_VULKAN_VULKANCLASS_H_

#include <vulkan/vulkan.h>


template<typename T>
class VulkanClass {
  protected:
    T handle = VK_NULL_HANDLE;

  public:
    T getHandle() const { return handle; }

    T *getHandlePtr() { return &handle; }

    //virtual ~VulkanClass() = default;
};

#endif //CUBICAD_RENDER_VULKAN_VULKANCLASS_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
