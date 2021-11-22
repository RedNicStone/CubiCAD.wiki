---
title: NVTaskShader

---

# NVTaskShader






`#include <shader.h>`

Inherits from [NVShader](Classes/class_n_v_shader.md), [ComputeShader](Classes/class_compute_shader.md), [Shader](Classes/class_shader.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NVTaskShader](Classes/class_n_v_task_shader.md#function-nvtaskshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Additional inherited members

**Protected Functions inherited from [NVShader](Classes/class_n_v_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NVShader](Classes/class_n_v_shader.md#function-nvshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

**Public Functions inherited from [ComputeShader](Classes/class_compute_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[ComputeShader](Classes/class_compute_shader.md#function-computeshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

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


## Public Functions Documentation

### function NVTaskShader

```cpp
inline NVTaskShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000