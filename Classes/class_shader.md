---
title: Shader

---

# Shader






`#include <shader.h>`

Inherited by [ComputeShader](Classes/class_compute_shader.md), [GraphicsShader](Classes/class_graphics_shader.md), [KHRShader](Classes/class_k_h_r_shader.md), [NVShader](Classes/class_n_v_shader.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[loadModule](Classes/class_shader.md#function-loadmodule)**() |
| VkPipelineShaderStageCreateInfo | **[pipelineStageInfo](Classes/class_shader.md#function-pipelinestageinfo)**() |
| virtual | **[~Shader](Classes/class_shader.md#function-~shader)**() |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| | **[Shader](Classes/class_shader.md#function-shader)**([Device](Classes/class_device.md) * device, std::string name, const std::string & filename) |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| VkShaderStageFlagBits | **[shaderStage](Classes/class_shader.md#variable-shaderstage)**  |

## Public Functions Documentation

### function loadModule

```cpp
void loadModule()
```


### function pipelineStageInfo

```cpp
VkPipelineShaderStageCreateInfo pipelineStageInfo()
```


### function ~Shader

```cpp
virtual ~Shader()
```


## Protected Functions Documentation

### function Shader

```cpp
Shader(
    Device * device,
    std::string name,
    const std::string & filename
)
```


## Protected Attributes Documentation

### variable shaderStage

```cpp
VkShaderStageFlagBits shaderStage = VK_SHADER_STAGE_ALL;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000