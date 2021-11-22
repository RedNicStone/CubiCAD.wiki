---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pipelinelayout.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pipelinelayout.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PipelineLayout](Classes/class_pipeline_layout.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_PIPELINELAYOUT_H](Files/pipelinelayout_8h.md#define-cubicad-pipelinelayout-h)**  |




## Macros Documentation

### define CUBICAD_PIPELINELAYOUT_H

```cpp
#define CUBICAD_PIPELINELAYOUT_H 
```


## Source code

```cpp
//
// Created by nic on 22/05/2021.
//

#pragma once

#ifndef CUBICAD_PIPELINELAYOUT_H
#define CUBICAD_PIPELINELAYOUT_H

#include <vulkan/vulkan.h>

#include <stdexcept>
#include <vector>
#include <functional>

#include "descriptorlayout.h"
#include "pushconstant.h"
#include "device.h"
#include "vulkanclass.h"


class PipelineLayout : public VulkanClass<VkPipelineLayout> {
  private:
    Device *device;

    std::vector<DescriptorSetLayout> descriptorSetLayouts;
    std::vector<PushConstantRange> pushConstantRanges;

  public:
    PipelineLayout(Device *pDevice,
                   std::vector<DescriptorSetLayout> &descriptorLayouts,
                   std::vector<PushConstantRange> &pushConstants);

    PipelineLayout(Device *pDevice, std::vector<DescriptorSetLayout> &descriptorLayouts);

    PipelineLayout(Device *pDevice, std::vector<PushConstantRange> &pushConstants);

    explicit PipelineLayout(Device *pDevice);

    Device &getDevice() const { return *device; }

    ~PipelineLayout();
};

#endif //CUBICAD_PIPELINELAYOUT_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
