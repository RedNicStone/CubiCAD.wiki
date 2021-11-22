---
title: NVMeshShader

---

# NVMeshShader






`#include <shader.h>`

Inherits from [NVShader](Classes/class_n_v_shader.md), [GraphicsShader](Classes/class_graphics_shader.md), [Shader](Classes/class_shader.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[NVMeshShader](Classes/class_n_v_mesh_shader.md#function-nvmeshshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Additional inherited members

**Protected Functions inherited from [NVShader](Classes/class_n_v_shader.md)**

|                | Name           |
| -------------- | -------------- |
| | **[NVShader](Classes/class_n_v_shader.md#function-nvshader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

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

### function NVMeshShader

```cpp
inline NVMeshShader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000