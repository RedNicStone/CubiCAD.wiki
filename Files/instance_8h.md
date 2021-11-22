---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/instance.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/instance.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Instance](Classes/class_instance.md)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| VKAPI_ATTR VKAPI_CALL VkBool32 | **[debugCallback](Files/instance_8h.md#function-debugcallback)**(VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity, VkDebugUtilsMessageTypeFlagsEXT messageType, const VkDebugUtilsMessengerCallbackDataEXT * pCallbackData, void * pUserData) |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_INSTANCE_H](Files/instance_8h.md#define-cubicad-instance-h)**  |


## Functions Documentation

### function debugCallback

```cpp
static VKAPI_ATTR VKAPI_CALL VkBool32 debugCallback(
    VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity,
    VkDebugUtilsMessageTypeFlagsEXT messageType,
    const VkDebugUtilsMessengerCallbackDataEXT * pCallbackData,
    void * pUserData
)
```




## Macros Documentation

### define CUBICAD_INSTANCE_H

```cpp
#define CUBICAD_INSTANCE_H 
```


## Source code

```cpp
//
// Created by nic on 21/03/2021.
//

#pragma once

#ifndef CUBICAD_INSTANCE_H
#define CUBICAD_INSTANCE_H

#include <vulkan/vulkan.h>
#include <GLFW/glfw3.h>

#include <vector>
#include <cstring>
#include <iostream>

#include "physicaldevice.h"


static VKAPI_ATTR VKAPI_CALL VkBool32 debugCallback(VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity,
                                                    VkDebugUtilsMessageTypeFlagsEXT messageType,
                                                    const VkDebugUtilsMessengerCallbackDataEXT *pCallbackData,
                                                    void *pUserData) {
    std::cerr << "validation layer: " << pCallbackData->pMessage << std::endl;

    return VK_FALSE;
}

class PhysicalDevice;

class Instance : public VulkanClass<VkInstance> {
  private:
    VkDebugUtilsMessengerEXT debugMessenger = VK_NULL_HANDLE;
    VkApplicationInfo appInfo{};

    std::vector<PhysicalDevice> physicalDevices;
    std::vector<char *, std::allocator<char *>> validationLayers;

    bool enableValidationLayers;

    void createPhysicalDevices();

    static VkResult CreateDebugUtilsMessengerEXT(VkInstance instance,
                                                 const VkDebugUtilsMessengerCreateInfoEXT *pCreateInfo,
                                                 const VkAllocationCallbacks *pAllocator,
                                                 VkDebugUtilsMessengerEXT *pDebugMessenger);

    static void populateDebugMessengerCreateInfo(VkDebugUtilsMessengerCreateInfoEXT &createInfo);
    static bool checkExtensionSupport(bool validationLayerExtensions);

    static std::vector<VkLayerProperties> getSupportedLayers();
    static bool checkValidationLayerSupport(const std::vector<char *> &validationLayers);

    static std::vector<const char *> getRequiredExtensions(bool validationLayerExtensions);

  public:
    Instance(const char *appName, uint32_t appVersion, bool shouldEnableValidationLayers);

    std::vector<PhysicalDevice> &getPhysicalDevice() { return physicalDevices; }

    std::vector<char *> getValidationLayers() { return validationLayers; }

    std::vector<const char *> getExtensions() const { return getRequiredExtensions(enableValidationLayers); }
};

#endif //CUBICAD_INSTANCE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
