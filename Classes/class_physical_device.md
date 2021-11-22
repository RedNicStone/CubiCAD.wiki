---
title: PhysicalDevice

---

# PhysicalDevice






`#include <physicaldevice.h>`

Inherits from [VulkanClass< VkPhysicalDevice >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PhysicalDevice](Classes/class_physical_device.md#function-physicaldevice)**([Instance](Classes/class_instance.md) * callingInstance, VkPhysicalDevice device) |
| [QueueFamilyHandler](Classes/class_queue_family_handler.md) * | **[getQueueFamilyHandler](Classes/class_physical_device.md#function-getqueuefamilyhandler)**() |
| [Instance](Classes/class_instance.md) * | **[getInstance](Classes/class_physical_device.md#function-getinstance)**() |
| bool | **[hasRequiredExtensions](Classes/class_physical_device.md#function-hasrequiredextensions)**(const std::vector< std::string > & requiredExtensions) |
| std::vector< VkExtensionProperties > | **[getSupportedExtensions](Classes/class_physical_device.md#function-getsupportedextensions)**() |
| void | **[queryDeviceProperties](Classes/class_physical_device.md#function-querydeviceproperties)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkPhysicalDevice >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkPhysicalDevice >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function PhysicalDevice

```cpp
explicit PhysicalDevice(
    Instance * callingInstance,
    VkPhysicalDevice device
)
```


### function getQueueFamilyHandler

```cpp
inline QueueFamilyHandler * getQueueFamilyHandler()
```


### function getInstance

```cpp
Instance * getInstance()
```


### function hasRequiredExtensions

```cpp
bool hasRequiredExtensions(
    const std::vector< std::string > & requiredExtensions
)
```


### function getSupportedExtensions

```cpp
std::vector< VkExtensionProperties > getSupportedExtensions()
```


### function queryDeviceProperties

```cpp
void queryDeviceProperties()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000