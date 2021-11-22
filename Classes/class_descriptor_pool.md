---
title: DescriptorPool

---

# DescriptorPool






`#include <descriptorpool.h>`

Inherits from [VulkanClass< VkDescriptorPool >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DescriptorPool](Classes/class_descriptor_pool.md#function-descriptorpool)**([Device](Classes/class_device.md) * pDevice, std::vector< VkDescriptorPoolSize > & sizes, uint32_t maxSets =0) |
| [Device](Classes/class_device.md) * | **[getDevice](Classes/class_descriptor_pool.md#function-getdevice)**() |
| | **[~DescriptorPool](Classes/class_descriptor_pool.md#function-~descriptorpool)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkDescriptorPool >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkDescriptorPool >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function DescriptorPool

```cpp
DescriptorPool(
    Device * pDevice,
    std::vector< VkDescriptorPoolSize > & sizes,
    uint32_t maxSets =0
)
```


### function getDevice

```cpp
inline Device * getDevice()
```


### function ~DescriptorPool

```cpp
~DescriptorPool()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000