---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/fence.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/fence.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Fence](Classes/class_fence.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_FENCE_H](Files/fence_8h.md#define-cubicad-fence-h)**  |




## Macros Documentation

### define CUBICAD_FENCE_H

```cpp
#define CUBICAD_FENCE_H 
```


## Source code

```cpp
//
// Created by nic on 20/09/2021.
//

#pragma once

#ifndef CUBICAD_FENCE_H
#define CUBICAD_FENCE_H

#include <vulkan/vulkan.h>
#include <vk_mem_alloc.h>

#include "vulkanclass.h"
#include "device.h"

class Device;

class Fence : public VulkanClass<VkFence> {
  private:
    Device* device;

  public:
    explicit Fence(Device* pDevice, bool signaled = false);

    bool getState();
    void resetState();
    void waitForSignal(uint64_t timeout = UINT64_MAX);

    ~Fence();
};

#endif //CUBICAD_FENCE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
