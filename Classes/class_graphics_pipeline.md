---
title: GraphicsPipeline

---

# GraphicsPipeline






`#include <graphicspipeline.h>`

Inherits from [PipelineBase](Classes/class_pipeline_base.md), [VulkanClass< VkPipeline >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[GraphicsPipeline](Classes/class_graphics_pipeline.md#function-graphicspipeline)**([Device](Classes/class_device.md) * device, [PipelineLayout](Classes/class_pipeline_layout.md) * layout, std::vector< [GraphicsShader](Classes/class_graphics_shader.md) * > & shaders, const [RenderPass](Classes/class_render_pass.md) & renderPass, VkExtent2D extent) |
| virtual VkPipelineBindPoint | **[getBindPoint](Classes/class_graphics_pipeline.md#function-getbindpoint)**() |

## Additional inherited members

**Public Functions inherited from [PipelineBase](Classes/class_pipeline_base.md)**

|                | Name           |
| -------------- | -------------- |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_pipeline_base.md#function-getdevice)**() |
| [PipelineLayout](Classes/class_pipeline_layout.md) * | **[getLayout](Classes/class_pipeline_base.md#function-getlayout)**() |

**Protected Functions inherited from [PipelineBase](Classes/class_pipeline_base.md)**

|                | Name           |
| -------------- | -------------- |
| | **[PipelineBase](Classes/class_pipeline_base.md#function-pipelinebase)**([Device](Classes/class_device.md) * device, [PipelineLayout](Classes/class_pipeline_layout.md) * layout) |

**Protected Attributes inherited from [PipelineBase](Classes/class_pipeline_base.md)**

|                | Name           |
| -------------- | -------------- |
| [Device](Classes/class_device.md) * | **[device](Classes/class_pipeline_base.md#variable-device)**  |
| [PipelineLayout](Classes/class_pipeline_layout.md) * | **[layout](Classes/class_pipeline_base.md#variable-layout)**  |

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

### function GraphicsPipeline

```cpp
GraphicsPipeline(
    Device * device,
    PipelineLayout * layout,
    std::vector< GraphicsShader * > & shaders,
    const RenderPass & renderPass,
    VkExtent2D extent
)
```


### function getBindPoint

```cpp
inline virtual VkPipelineBindPoint getBindPoint()
```


**Reimplements**: [PipelineBase::getBindPoint](Classes/class_pipeline_base.md#function-getbindpoint)


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000