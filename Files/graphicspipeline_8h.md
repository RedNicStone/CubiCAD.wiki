---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/graphicspipeline.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/graphicspipeline.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[GraphicsPipeline](Classes/class_graphics_pipeline.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_GRAPHICSPIPELINE_H](Files/graphicspipeline_8h.md#define-cubicad-graphicspipeline-h)**  |




## Macros Documentation

### define CUBICAD_GRAPHICSPIPELINE_H

```cpp
#define CUBICAD_GRAPHICSPIPELINE_H 
```


## Source code

```cpp
//
// Created by nic on 08/03/2021.
//

#pragma once

#ifndef CUBICAD_GRAPHICSPIPELINE_H
#define CUBICAD_GRAPHICSPIPELINE_H

#include "device.h"
#include "pipelinebase.h"
#include "shader.h"
#include "swapchain.h"
#include "renderpass.h"

#include <vulkan/vulkan.h>

#include <vector>


class GraphicsPipeline : public PipelineBase {
  private:
    VkQueue graphicsQueue;

  public:
    GraphicsPipeline(Device *device,
                     PipelineLayout *layout,
                     std::vector<GraphicsShader *> &shaders,
                     const RenderPass &renderPass,
                     VkExtent2D extent);

    VkPipelineBindPoint getBindPoint() final { return VK_PIPELINE_BIND_POINT_GRAPHICS; }
};

#endif //CUBICAD_GRAPHICSPIPELINE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
