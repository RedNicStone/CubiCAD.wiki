---
title: Instance

---

# Instance






`#include <instance.h>`

Inherits from [VulkanClass< VkInstance >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Instance](Classes/class_instance.md#function-instance)**(const char * appName, uint32_t appVersion, bool shouldEnableValidationLayers) |
| std::vector< [PhysicalDevice](Classes/class_physical_device.md) > & | **[getPhysicalDevice](Classes/class_instance.md#function-getphysicaldevice)**() |
| std::vector< char * > | **[getValidationLayers](Classes/class_instance.md#function-getvalidationlayers)**() |
| std::vector< const char * > | **[getExtensions](Classes/class_instance.md#function-getextensions)**() const |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkInstance >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkInstance >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Instance

```cpp
Instance(
    const char * appName,
    uint32_t appVersion,
    bool shouldEnableValidationLayers
)
```


### function getPhysicalDevice

```cpp
inline std::vector< PhysicalDevice > & getPhysicalDevice()
```


### function getValidationLayers

```cpp
inline std::vector< char * > getValidationLayers()
```


### function getExtensions

```cpp
inline std::vector< const char * > getExtensions() const
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000