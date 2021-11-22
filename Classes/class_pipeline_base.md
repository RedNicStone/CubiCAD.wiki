---
title: PipelineBase

---

# PipelineBase






`#include <pipelinebase.h>`

Inherits from [VulkanClass< VkPipeline >](Classes/class_vulkan_class.md)

Inherited by [GraphicsPipeline](Classes/class_graphics_pipeline.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_pipeline_base.md#function-getdevice)**() |
| [PipelineLayout](Classes/class_pipeline_layout.md) * | **[getLayout](Classes/class_pipeline_base.md#function-getlayout)**() |
| virtual VkPipelineBindPoint | **[getBindPoint](Classes/class_pipeline_base.md#function-getbindpoint)**() =0 |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[PipelineBase](Classes/class_pipeline_base.md#function-pipelinebase)**([Device](Classes/class_device.md) * device, [PipelineLayout](Classes/class_pipeline_layout.md) * layout) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [Device](Classes/class_device.md) * | **[device](Classes/class_pipeline_base.md#variable-device)**  |
| [PipelineLayout](Classes/class_pipeline_layout.md) * | **[layout](Classes/class_pipeline_base.md#variable-layout)**  |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkPipeline >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkPipeline >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function getDevice

```cpp
inline Device & getDevice()
```


### function getLayout

```cpp
inline PipelineLayout * getLayout()
```


### function getBindPoint

```cpp
virtual VkPipelineBindPoint getBindPoint() =0
```


**Reimplemented by**: [GraphicsPipeline::getBindPoint](Classes/class_graphics_pipeline.md#function-getbindpoint)


## Protected Functions Documentation

### function PipelineBase

```cpp
inline PipelineBase(
    Device * device,
    PipelineLayout * layout
)
```


## Protected Attributes Documentation

### variable device

```cpp
Device * device;
```


### variable layout

```cpp
PipelineLayout * layout;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000