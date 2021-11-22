---
title: NVShader

---

# NVShader






`#include <shader.h>`

Inherits from [Shader](Classes/class_shader.md)

Inherited by [NVAnyHitShader](Classes/class_n_v_any_hit_shader.md), [NVCallableShader](Classes/class_n_v_callable_shader.md), [NVClosestHitShader](Classes/class_n_v_closest_hit_shader.md), [NVMeshShader](Classes/class_n_v_mesh_shader.md), [NVMissShader](Classes/class_n_v_miss_shader.md), [NVRaygenShader](Classes/class_n_v_raygen_shader.md), [NVTaskShader](Classes/class_n_v_task_shader.md)

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[NVShader](Classes/class_n_v_shader.md#function-nvshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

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

### function NVShader

```cpp
inline NVShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000