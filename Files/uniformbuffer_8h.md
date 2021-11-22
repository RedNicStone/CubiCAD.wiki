---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/uniformbuffer.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/uniformbuffer.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[UniformBuffer](Classes/class_uniform_buffer.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_UNIFORMBUFFER_H](Files/uniformbuffer_8h.md#define-cubicad-uniformbuffer-h)**  |




## Macros Documentation

### define CUBICAD_UNIFORMBUFFER_H

```cpp
#define CUBICAD_UNIFORMBUFFER_H 
```


## Source code

```cpp
//
// Created by nic on 25/09/2021.
//

#pragma once

#ifndef CUBICAD_UNIFORMBUFFER_H
#define CUBICAD_UNIFORMBUFFER_H

#include <vulkan/vulkan.h>
#include <vk_mem_alloc.h>

#include "device.h"
#include "buffer.h"
#include "queues.h"

template<class type>
class UniformBuffer {
  private:
    type data;

    Buffer buffer;

    Device* device;
    Queue* transferQueue;

  public:
    UniformBuffer(Device* pDevice, Queue* pTransferQueue) : buffer(pDevice, sizeof(type),
                                                                   VMA_MEMORY_USAGE_GPU_ONLY,
                                                                   VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT | VK_MEMORY_PROPERTY_HOST_COHERENT_BIT,
                                                                   VK_BUFFER_USAGE_UNIFORM_BUFFER_BIT,
                                                                   { pTransferQueue->getQueueFamilyIndex() }){
        device = pDevice;
        transferQueue = pTransferQueue;
    }

    void updateBufferContents();

    type* getDataHandle() { return &data; }

    Buffer* getBuffer() { return &buffer; }
    Device* getDevice() { return device; }
    Queue* getTransferQueue() { return transferQueue; }
};

#endif //CUBICAD_UNIFORMBUFFER_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
