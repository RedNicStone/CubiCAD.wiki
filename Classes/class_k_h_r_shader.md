---
title: KHRShader

---

# KHRShader






`#include <shader.h>`

Inherits from [Shader](Classes/class_shader.md)

Inherited by [KHRAnyHitShader](Classes/class_k_h_r_any_hit_shader.md), [KHRCallableShader](Classes/class_k_h_r_callable_shader.md), [KHRClosestHitShader](Classes/class_k_h_r_closest_hit_shader.md), [KHRMissShader](Classes/class_k_h_r_miss_shader.md), [KHRRaygenShader](Classes/class_k_h_r_raygen_shader.md)

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[KHRShader](Classes/class_k_h_r_shader.md#function-khrshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Additional inherited members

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

### function KHRShader

```cpp
inline KHRShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000