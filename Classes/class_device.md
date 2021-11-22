---
title: Device

---

# Device






`#include <device.h>`

Inherits from [VulkanClass< VkDevice >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Device](Classes/class_device.md#function-device)**([PhysicalDevice](Classes/class_physical_device.md) * physicalDevice, std::vector< const char * > deviceExtensions, const VkPhysicalDeviceFeatures & deviceFeatures) |
| [PhysicalDevice](Classes/class_physical_device.md) & | **[getPhysicalDevice](Classes/class_device.md#function-getphysicaldevice)**() const |
| VmaAllocator | **[getAllocator](Classes/class_device.md#function-getallocator)**() |
| void | **[cleanup](Classes/class_device.md#function-cleanup)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkDevice >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkDevice >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Device

```cpp
Device(
    PhysicalDevice * physicalDevice,
    std::vector< const char * > deviceExtensions,
    const VkPhysicalDeviceFeatures & deviceFeatures
)
```


### function getPhysicalDevice

```cpp
inline PhysicalDevice & getPhysicalDevice() const
```


### function getAllocator

```cpp
inline VmaAllocator getAllocator()
```


### function cleanup

```cpp
void cleanup()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000