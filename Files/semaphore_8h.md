---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/semaphore.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/semaphore.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Semaphore](Classes/class_semaphore.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_SEMAPHORE_H](Files/semaphore_8h.md#define-cubicad-semaphore-h)**  |




## Macros Documentation

### define CUBICAD_SEMAPHORE_H

```cpp
#define CUBICAD_SEMAPHORE_H 
```


## Source code

```cpp
//
// Created by nic on 22/08/2021.
//

#pragma once

#ifndef CUBICAD_SEMAPHORE_H
#define CUBICAD_SEMAPHORE_H

#include <vulkan/vulkan.h>
#include <vk_mem_alloc.h>

#include "vulkanclass.h"
#include "device.h"


class Semaphore : public VulkanClass<VkSemaphore> {
  private:
    Device *device;

  public:
    Semaphore(Device *pDevice);

};

#endif //CUBICAD_SEMAPHORE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
