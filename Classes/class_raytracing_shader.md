---
title: RaytracingShader

---

# RaytracingShader






`#include <shader.h>`

Inherits from [GraphicsShader](Classes/class_graphics_shader.md), [Shader](Classes/class_shader.md)

Inherited by [KHRAnyHitShader](Classes/class_k_h_r_any_hit_shader.md), [KHRCallableShader](Classes/class_k_h_r_callable_shader.md), [KHRClosestHitShader](Classes/class_k_h_r_closest_hit_shader.md), [KHRMissShader](Classes/class_k_h_r_miss_shader.md), [KHRRaygenShader](Classes/class_k_h_r_raygen_shader.md), [NVAnyHitShader](Classes/class_n_v_any_hit_shader.md), [NVCallableShader](Classes/class_n_v_callable_shader.md), [NVClosestHitShader](Classes/class_n_v_closest_hit_shader.md), [NVMissShader](Classes/class_n_v_miss_shader.md), [NVRaygenShader](Classes/class_n_v_raygen_shader.md)

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[RaytracingShader](Classes/class_raytracing_shader.md#function-raytracingshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Additional inherited members

**Protected Functions inherited from [GraphicsShader](Classes/class_graphics_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[GraphicsShader](Classes/class_graphics_shader.md#function-graphicsshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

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


## Protected Functions Documentation

### function RaytracingShader

```cpp
inline RaytracingShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000