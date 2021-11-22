---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/commandpool.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/commandpool.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[CommandPool](Classes/class_command_pool.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_](Files/commandpool_8h.md#define-cubicad-src-renderer-vulkan-commandpool-h-)**  |




## Macros Documentation

### define CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_

```cpp
#define CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_ 
```


## Source code

```cpp
//
// Created by nic on 03/07/2021.
//

#pragma once

#ifndef CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_
#define CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_

#include <vulkan/vulkan_core.h>

#include "vulkanclass.h"
#include "queues.h"


class CommandPool : public VulkanClass<VkCommandPool> {
  private:
    Device *device;
    Queue *queue;

  public:
    CommandPool(Device *pDevice, Queue *pQueue, VkCommandPoolCreateFlags flags);

    Queue *getQueue() { return queue; }

    Device *getDevice() { return device; }

    QueueFamily *getQueueFamily() { return queue->getQueueFamily(); }

    ~CommandPool();
};

#endif //CUBICAD_SRC_RENDERER_VULKAN_COMMANDPOOL_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
