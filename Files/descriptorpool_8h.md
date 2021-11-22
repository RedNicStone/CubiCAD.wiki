---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/descriptorpool.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/descriptorpool.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[DescriptorPool](Classes/class_descriptor_pool.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_DESCRIPTORPOOL_H](Files/descriptorpool_8h.md#define-cubicad-descriptorpool-h)**  |




## Macros Documentation

### define CUBICAD_DESCRIPTORPOOL_H

```cpp
#define CUBICAD_DESCRIPTORPOOL_H 
```


## Source code

```cpp
//
// Created by nic on 23/08/2021.
//

#pragma once

#ifndef CUBICAD_DESCRIPTORPOOL_H
#define CUBICAD_DESCRIPTORPOOL_H

#include <vulkan/vulkan.h>

#include <stdexcept>
#include <vector>

#include "vulkanclass.h"
#include "device.h"


class DescriptorPool : public VulkanClass<VkDescriptorPool> {
  private:
    Device *device;

  public:
    DescriptorPool(Device *pDevice, std::vector<VkDescriptorPoolSize> &sizes, uint32_t maxSets = 0);

    Device *getDevice() { return device; }

    ~DescriptorPool();
};

#endif //CUBICAD_DESCRIPTORPOOL_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
