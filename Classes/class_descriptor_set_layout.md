---
title: DescriptorSetLayout

---

# DescriptorSetLayout






`#include <descriptorlayout.h>`

Inherits from [VulkanClass< VkDescriptorSetLayout >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DescriptorSetLayout](Classes/class_descriptor_set_layout.md#function-descriptorsetlayout)**([Device](Classes/class_device.md) * device, std::vector< VkDescriptorSetLayoutBinding > & bindings_) |
| | **[~DescriptorSetLayout](Classes/class_descriptor_set_layout.md#function-~descriptorsetlayout)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkDescriptorSetLayout >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkDescriptorSetLayout >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function DescriptorSetLayout

```cpp
explicit DescriptorSetLayout(
    Device * device,
    std::vector< VkDescriptorSetLayoutBinding > & bindings_
)
```


### function ~DescriptorSetLayout

```cpp
~DescriptorSetLayout()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000