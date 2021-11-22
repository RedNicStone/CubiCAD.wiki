---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/framebuffer.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/framebuffer.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[FrameBuffer](Classes/class_frame_buffer.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_FRAMEBUFFER_H](Files/framebuffer_8h.md#define-cubicad-framebuffer-h)**  |




## Macros Documentation

### define CUBICAD_FRAMEBUFFER_H

```cpp
#define CUBICAD_FRAMEBUFFER_H 
```


## Source code

```cpp
//
// Created by nic on 03/08/2021.
//

#pragma once

#ifndef CUBICAD_FRAMEBUFFER_H
#define CUBICAD_FRAMEBUFFER_H

#include <vulkan/vulkan.h>

#include <vector>

#include "vulkanclass.h"
#include "device.h"
#include "renderpass.h"
#include "imageview.h"
#include "swapchain.h"
#include "semaphore.h"


class RenderPass;

class SwapChain;

class FrameBuffer {
  private:
    Device *device;

    std::vector<VkFramebuffer> framebuffers;

  public:
    FrameBuffer(Device *device,
                RenderPass *renderPass,
                VkExtent2D extent,
                std::vector<std::vector<ImageView>> &imageViews);

    FrameBuffer(Device *device,
                RenderPass *renderPass,
                SwapChain *swapChain,
                std::vector<std::vector<ImageView>> &imageViews);

    VkFramebuffer getFramebuffer(uint32_t i) { return framebuffers[i]; }

    ~FrameBuffer();
};

#endif //CUBICAD_FRAMEBUFFER_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
