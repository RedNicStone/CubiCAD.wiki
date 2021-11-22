---
title: PipelineLayout

---

# PipelineLayout






`#include <pipelinelayout.h>`

Inherits from [VulkanClass< VkPipelineLayout >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[PipelineLayout](Classes/class_pipeline_layout.md#function-pipelinelayout)**([Device](Classes/class_device.md) * pDevice, std::vector< [DescriptorSetLayout](Classes/class_descriptor_set_layout.md) > & descriptorLayouts, std::vector< [PushConstantRange](Classes/class_push_constant_range.md) > & pushConstants) |
| | **[PipelineLayout](Classes/class_pipeline_layout.md#function-pipelinelayout)**([Device](Classes/class_device.md) * pDevice, std::vector< [DescriptorSetLayout](Classes/class_descriptor_set_layout.md) > & descriptorLayouts) |
| | **[PipelineLayout](Classes/class_pipeline_layout.md#function-pipelinelayout)**([Device](Classes/class_device.md) * pDevice, std::vector< [PushConstantRange](Classes/class_push_constant_range.md) > & pushConstants) |
| | **[PipelineLayout](Classes/class_pipeline_layout.md#function-pipelinelayout)**([Device](Classes/class_device.md) * pDevice) |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_pipeline_layout.md#function-getdevice)**() const |
| | **[~PipelineLayout](Classes/class_pipeline_layout.md#function-~pipelinelayout)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkPipelineLayout >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkPipelineLayout >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function PipelineLayout

```cpp
PipelineLayout(
    Device * pDevice,
    std::vector< DescriptorSetLayout > & descriptorLayouts,
    std::vector< PushConstantRange > & pushConstants
)
```


### function PipelineLayout

```cpp
PipelineLayout(
    Device * pDevice,
    std::vector< DescriptorSetLayout > & descriptorLayouts
)
```


### function PipelineLayout

```cpp
PipelineLayout(
    Device * pDevice,
    std::vector< PushConstantRange > & pushConstants
)
```


### function PipelineLayout

```cpp
explicit PipelineLayout(
    Device * pDevice
)
```


### function getDevice

```cpp
inline Device & getDevice() const
```


### function ~PipelineLayout

```cpp
~PipelineLayout()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000