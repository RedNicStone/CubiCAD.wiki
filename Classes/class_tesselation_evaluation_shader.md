---
title: TesselationEvaluationShader

---

# TesselationEvaluationShader






`#include <shader.h>`

Inherits from [GraphicsShader](Classes/class_graphics_shader.md), [Shader](Classes/class_shader.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[TesselationEvaluationShader](Classes/class_tesselation_evaluation_shader.md#function-tesselationevaluationshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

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


## Public Functions Documentation

### function TesselationEvaluationShader

```cpp
inline TesselationEvaluationShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000