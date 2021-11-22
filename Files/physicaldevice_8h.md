---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/physicaldevice.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/physicaldevice.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PhysicalDevice](Classes/class_physical_device.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_](Files/physicaldevice_8h.md#define-cubicad-render-vulkan-physicaldevice-h-)**  |




## Macros Documentation

### define CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_

```cpp
#define CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_ 
```


## Source code

```cpp
//
// Created by nic on 14/06/2021.
//

#pragma once

#ifndef CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_
#define CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_

#include <vulkan/vulkan_core.h>

#include <string>
#include <set>
#include <iostream>
#include <bitset>
#include <vector>
#include <memory>

#include "types.h"
#include "vulkanclass.h"
#include "instance.h"
#include "queues.h"


class Instance;

class QueueFamilyHandler;

class PhysicalDevice : public VulkanClass<VkPhysicalDevice> {
  private:
    Instance *instance;
    std::shared_ptr<QueueFamilyHandler> queueFamilyHandler;

  public:
    explicit PhysicalDevice(Instance *callingInstance, VkPhysicalDevice device);

    QueueFamilyHandler *getQueueFamilyHandler() { return queueFamilyHandler.get(); }

    Instance *getInstance();

    bool hasRequiredExtensions(const std::vector<std::string> &requiredExtensions);
    std::vector<VkExtensionProperties> getSupportedExtensions();

    void queryDeviceProperties();

};

#endif //CUBICAD_RENDER_VULKAN_PHYSICALDEVICE_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
