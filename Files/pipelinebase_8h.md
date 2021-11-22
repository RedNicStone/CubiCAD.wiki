---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pipelinebase.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pipelinebase.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PipelineBase](Classes/class_pipeline_base.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_PIPELINEBASE_H](Files/pipelinebase_8h.md#define-cubicad-pipelinebase-h)**  |




## Macros Documentation

### define CUBICAD_PIPELINEBASE_H

```cpp
#define CUBICAD_PIPELINEBASE_H 
```


## Source code

```cpp
//
// Created by nic on 18/07/2021.
//

#pragma once

#ifndef CUBICAD_PIPELINEBASE_H
#define CUBICAD_PIPELINEBASE_H

#include <vulkan/vulkan_core.h>

#include "device.h"
#include "vulkanclass.h"
#include "pipelinelayout.h"
#include "descriptorlayout.h"

#include <vector>


class PipelineBase : public VulkanClass<VkPipeline> {
  protected:
    Device *device;

    PipelineLayout *layout;

    PipelineBase(Device *device, PipelineLayout *layout) : device(device), layout(layout) {};

  public:
    Device &getDevice() { return *device; }

    PipelineLayout *getLayout() { return layout; }

    virtual VkPipelineBindPoint getBindPoint() = 0;
};

#endif //CUBICAD_PIPELINEBASE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
