---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/descriptorlayout.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/descriptorlayout.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[DescriptorSetLayout](Classes/class_descriptor_set_layout.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_DESCRIPTORLAYOUT_H](Files/descriptorlayout_8h.md#define-cubicad-descriptorlayout-h)**  |




## Macros Documentation

### define CUBICAD_DESCRIPTORLAYOUT_H

```cpp
#define CUBICAD_DESCRIPTORLAYOUT_H 
```


## Source code

```cpp
//
// Created by nic on 22/05/2021.
//

#pragma once

#ifndef CUBICAD_DESCRIPTORLAYOUT_H
#define CUBICAD_DESCRIPTORLAYOUT_H

#include <vulkan/vulkan.h>

#include <stdexcept>
#include <vector>

#include "vulkanclass.h"
#include "device.h"


class DescriptorSetLayout : public VulkanClass<VkDescriptorSetLayout> {
  private:
    Device *device;

  public:
    explicit DescriptorSetLayout(Device *device, std::vector<VkDescriptorSetLayoutBinding> &bindings_);

    ~DescriptorSetLayout();
};

#endif //CUBICAD_DESCRIPTORLAYOUT_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
