---
title: KHRClosestHitShader

---

# KHRClosestHitShader






`#include <shader.h>`

Inherits from [KHRShader](Classes/class_k_h_r_shader.md), [RaytracingShader](Classes/class_raytracing_shader.md), [Shader](Classes/class_shader.md), [GraphicsShader](Classes/class_graphics_shader.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[KHRClosestHitShader](Classes/class_k_h_r_closest_hit_shader.md#function-khrclosesthitshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Additional inherited members

**Protected Functions inherited from [KHRShader](Classes/class_k_h_r_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[KHRShader](Classes/class_k_h_r_shader.md#function-khrshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

**Protected Functions inherited from [RaytracingShader](Classes/class_raytracing_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[RaytracingShader](Classes/class_raytracing_shader.md#function-raytracingshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

**Public Functions inherited from [Shader](Classes/class_shader.md)**

|                | Name           |
| -------------- | -------------- |
| void | **[loadModule](Classes/class_shader.md#function-loadmodule)**() |
| VkPipelineShaderStageCreateInfo | **[pipelineStageInfo](Classes/class_shader.md#function-pipelinestageinfo)**() |
| virtual | **[~Shader](Classes/class_shader.md#function-~shader)**() |

**Protected Functions inherited from [Shader](Classes/class_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[Shader](Classes/class_shader.md#function-shader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

**Protected Attributes inherited from [Shader](Classes/class_shader.md)**

|                | Name           |
| -------------- | -------------- |
| VkShaderStageFlagBits | **[shaderStage](Classes/class_shader.md#variable-shaderstage)**  |

**Protected Functions inherited from [GraphicsShader](Classes/class_graphics_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[GraphicsShader](Classes/class_graphics_shader.md#function-graphicsshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |


## Public Functions Documentation

### function KHRClosestHitShader

```cpp
inline KHRClosestHitShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000