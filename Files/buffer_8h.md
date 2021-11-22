---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/buffer.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/buffer.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Buffer](Classes/class_buffer.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_BUFFER_H](Files/buffer_8h.md#define-cubicad-buffer-h)**  |




## Macros Documentation

### define CUBICAD_BUFFER_H

```cpp
#define CUBICAD_BUFFER_H 
```


## Source code

```cpp
//
// Created by nic on 12/07/2021.
//

#pragma once

#ifndef CUBICAD_BUFFER_H
#define CUBICAD_BUFFER_H

#include <vulkan/vulkan_core.h>
#include <vk_mem_alloc.h>

#include "device.h"
#include "vulkanclass.h"
#include "queues.h"

#include <vector>


class Buffer : public VulkanClass<VkBuffer> {
  private:
    Device *device;
    VmaAllocation allocation;
    VmaAllocationInfo allocationInfo{};

    VkDeviceSize deviceSize;

  public:
    Buffer(Device *device_,
           VkDeviceSize size,
           VmaMemoryUsage memoryUsage,
           VkMemoryPropertyFlags preferredFlags,
           VkBufferUsageFlagBits bufferUsage,
           std::vector<uint32_t> accessingQueues);

    static Buffer createHostStagingBuffer(Device *device_, VkDeviceSize size, std::vector<uint32_t> &accessingQueues);

    Device &getDevice() const { return *device; }

    VkDeviceSize getSize() const { return deviceSize; }

    void *map();
    void unmap();

    ~Buffer();  // TODO is this object destructed when it goes out of scope?
};

#endif //CUBICAD_BUFFER_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
