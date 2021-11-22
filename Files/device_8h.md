---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/device.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/device.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Device](Classes/class_device.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_DEVICE_H](Files/device_8h.md#define-cubicad-device-h)**  |




## Macros Documentation

### define CUBICAD_DEVICE_H

```cpp
#define CUBICAD_DEVICE_H 
```


## Source code

```cpp
//
// Created by nic on 08/03/2021.
//

#pragma once

#ifndef CUBICAD_DEVICE_H
#define CUBICAD_DEVICE_H

#include <vulkan/vulkan.h>
#include <vk_mem_alloc.h>

#include <vector>
#include <stdexcept>
#include <string>
#include <set>
#include <cstring>
#include <iostream>
#include <bitset>
#include <memory>

#include "physicaldevice.h"
#include "instance.h"


class PhysicalDevice;

class Device : public VulkanClass<VkDevice> {
  private:
    PhysicalDevice *physicalDevice;
    VmaAllocator allocator;

    void createMemoryAllocator();

  public:
    Device(PhysicalDevice *physicalDevice,
           std::vector<const char *> deviceExtensions,
           const VkPhysicalDeviceFeatures &deviceFeatures);

    PhysicalDevice &getPhysicalDevice() const { return *physicalDevice; }

    VmaAllocator getAllocator() { return allocator; }

    void cleanup();
};

#endif //CUBICAD_DEVICE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
