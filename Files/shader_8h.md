---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/shader.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/shader.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[Shader](Classes/class_shader.md)**  |
| class | **[GraphicsShader](Classes/class_graphics_shader.md)**  |
| class | **[NVShader](Classes/class_n_v_shader.md)**  |
| class | **[KHRShader](Classes/class_k_h_r_shader.md)**  |
| class | **[RaytracingShader](Classes/class_raytracing_shader.md)**  |
| class | **[VertexShader](Classes/class_vertex_shader.md)**  |
| class | **[TesselationControlShader](Classes/class_tesselation_control_shader.md)**  |
| class | **[TesselationEvaluationShader](Classes/class_tesselation_evaluation_shader.md)**  |
| class | **[GeometryShader](Classes/class_geometry_shader.md)**  |
| class | **[FragmentShader](Classes/class_fragment_shader.md)**  |
| class | **[ComputeShader](Classes/class_compute_shader.md)**  |
| class | **[NVTaskShader](Classes/class_n_v_task_shader.md)**  |
| class | **[NVMeshShader](Classes/class_n_v_mesh_shader.md)**  |
| class | **[NVRaygenShader](Classes/class_n_v_raygen_shader.md)**  |
| class | **[NVAnyHitShader](Classes/class_n_v_any_hit_shader.md)**  |
| class | **[NVClosestHitShader](Classes/class_n_v_closest_hit_shader.md)**  |
| class | **[NVMissShader](Classes/class_n_v_miss_shader.md)**  |
| class | **[NVCallableShader](Classes/class_n_v_callable_shader.md)**  |
| class | **[KHRRaygenShader](Classes/class_k_h_r_raygen_shader.md)**  |
| class | **[KHRAnyHitShader](Classes/class_k_h_r_any_hit_shader.md)**  |
| class | **[KHRClosestHitShader](Classes/class_k_h_r_closest_hit_shader.md)**  |
| class | **[KHRMissShader](Classes/class_k_h_r_miss_shader.md)**  |
| class | **[KHRCallableShader](Classes/class_k_h_r_callable_shader.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_SHADER_H](Files/shader_8h.md#define-cubicad-shader-h)**  |




## Macros Documentation

### define CUBICAD_SHADER_H

```cpp
#define CUBICAD_SHADER_H 
```


## Source code

```cpp
//
// Created by nic on 21/05/2021.
//

#pragma once

#ifndef CUBICAD_SHADER_H
#define CUBICAD_SHADER_H

#include <vulkan/vulkan.h>

#include <cassert>
#include <stdexcept>
#include <vector>
#include <string>

#include "device.h"
#include "../../utils/utils.h"


class Shader {
  private:
    std::string name;

    VkShaderModule shaderModule{};
    std::vector<char> shaderCode;

    Device *device;

  protected:
    Shader(Device *device, std::string name, const std::string &filename);

    VkShaderStageFlagBits shaderStage = VK_SHADER_STAGE_ALL;
  public:
    void loadModule();

    VkPipelineShaderStageCreateInfo pipelineStageInfo();

    virtual ~Shader();
};

class GraphicsShader : public Shader {
  protected:
    GraphicsShader(Device *device, std::string name, const std::string &filename) : Shader(device,
                                                                                           std::move(name),
                                                                                           filename) {};

};

class NVShader : public Shader {
  protected:
    NVShader(Device *device, std::string name, const std::string &filename) : Shader(device,
                                                                                     std::move(name),
                                                                                     filename) {};

};

class KHRShader : public Shader {
  protected:
    KHRShader(Device *device, std::string name, const std::string &filename) : Shader(device,
                                                                                      std::move(name),
                                                                                      filename) {};

};

class RaytracingShader : public GraphicsShader {
  protected:
    RaytracingShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                     std::move(name),
                                                                                                     filename) {};

};

class VertexShader : public GraphicsShader {
  public:
    VertexShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                 std::move(name),
                                                                                                 filename) {
        shaderStage = VK_SHADER_STAGE_VERTEX_BIT;
    }

};

class TesselationControlShader : public GraphicsShader {
  public:
    TesselationControlShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                             std::move(
                                                                                                                 name),
                                                                                                             filename) {
        shaderStage = VK_SHADER_STAGE_TESSELLATION_CONTROL_BIT;
    }

};

class TesselationEvaluationShader : public GraphicsShader {
  public:
    TesselationEvaluationShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                                std::move(
                                                                                                                    name),
                                                                                                                filename) {
        shaderStage = VK_SHADER_STAGE_TESSELLATION_EVALUATION_BIT;
    }

};

class GeometryShader : public GraphicsShader {
  public:
    GeometryShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                   std::move(name),
                                                                                                   filename) {
        shaderStage = VK_SHADER_STAGE_GEOMETRY_BIT;
    }

};

class FragmentShader : public GraphicsShader {
  public:
    FragmentShader(Device *device, std::string name, const std::string &filename) : GraphicsShader(device,
                                                                                                   std::move(name),
                                                                                                   filename) {
        shaderStage = VK_SHADER_STAGE_FRAGMENT_BIT;
    }

};

class ComputeShader : public Shader {
  public:
    ComputeShader(Device *device, std::string name, const std::string &filename) : Shader(device,
                                                                                          std::move(name),
                                                                                          filename) {
        shaderStage = VK_SHADER_STAGE_COMPUTE_BIT;
    }

};

class NVTaskShader : public NVShader, public ComputeShader {
  public:
    NVTaskShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                           std::move(name),
                                                                                           filename),
                                                                                  ComputeShader(device,
                                                                                                std::move(name),
                                                                                                filename) {
        ComputeShader::shaderStage = VK_SHADER_STAGE_TASK_BIT_NV;
    }

};

class NVMeshShader : public NVShader, public GraphicsShader {
  public:
    NVMeshShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                           std::move(name),
                                                                                           filename),
                                                                                  GraphicsShader(device,
                                                                                                 std::move(name),
                                                                                                 filename) {
        GraphicsShader::shaderStage = VK_SHADER_STAGE_MESH_BIT_NV;
    }

};

class NVRaygenShader : public NVShader, public RaytracingShader {
  public:
    NVRaygenShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                             std::move(name),
                                                                                             filename),
                                                                                    RaytracingShader(device,
                                                                                                     std::move(name),
                                                                                                     filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_RAYGEN_BIT_NV;
    }

};

class NVAnyHitShader : public NVShader, public RaytracingShader {
  public:
    NVAnyHitShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                             std::move(name),
                                                                                             filename),
                                                                                    RaytracingShader(device,
                                                                                                     std::move(name),
                                                                                                     filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_ANY_HIT_BIT_NV;
    }

};

class NVClosestHitShader : public NVShader, public RaytracingShader {
  public:
    NVClosestHitShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                                 std::move(name),
                                                                                                 filename),
                                                                                        RaytracingShader(device,
                                                                                                         std::move(name),
                                                                                                         filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_CLOSEST_HIT_BIT_NV;
    }

};

class NVMissShader : public NVShader, public RaytracingShader {
  public:
    NVMissShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                           std::move(name),
                                                                                           filename),
                                                                                  RaytracingShader(device,
                                                                                                   std::move(name),
                                                                                                   filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_MISS_BIT_NV;
    }

};

class NVCallableShader : public NVShader, public RaytracingShader {
  public:
    NVCallableShader(Device *device, std::string name, const std::string &filename) : NVShader(device,
                                                                                               std::move(name),
                                                                                               filename),
                                                                                      RaytracingShader(device,
                                                                                                       std::move(name),
                                                                                                       filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_CALLABLE_BIT_NV;
    }

};

class KHRRaygenShader : public KHRShader, public RaytracingShader {
  public:
    KHRRaygenShader(Device *device, std::string name, const std::string &filename) : KHRShader(device,
                                                                                               std::move(name),
                                                                                               filename),
                                                                                     RaytracingShader(device,
                                                                                                      std::move(name),
                                                                                                      filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_RAYGEN_BIT_KHR;
    }

};

class KHRAnyHitShader : public KHRShader, public RaytracingShader {
  public:
    KHRAnyHitShader(Device *device, std::string name, const std::string &filename) : KHRShader(device,
                                                                                               std::move(name),
                                                                                               filename),
                                                                                     RaytracingShader(device,
                                                                                                      std::move(name),
                                                                                                      filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_ANY_HIT_BIT_KHR;
    }

};

class KHRClosestHitShader : public KHRShader, public RaytracingShader {
  public:
    KHRClosestHitShader(Device *device, std::string name, const std::string &filename) : KHRShader(device,
                                                                                                   std::move(name),
                                                                                                   filename),
                                                                                         RaytracingShader(device,
                                                                                                          std::move(name),
                                                                                                          filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_CLOSEST_HIT_BIT_KHR;
    }

};

class KHRMissShader : public KHRShader, public RaytracingShader {
  public:
    KHRMissShader(Device *device, std::string name, const std::string &filename) : KHRShader(device,
                                                                                             std::move(name),
                                                                                             filename),
                                                                                   RaytracingShader(device,
                                                                                                    std::move(name),
                                                                                                    filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_MISS_BIT_KHR;
    }

};

class KHRCallableShader : public KHRShader, public RaytracingShader {
  public:
    KHRCallableShader(Device *device, std::string name, const std::string &filename) : KHRShader(device,
                                                                                                 std::move(name),
                                                                                                 filename),
                                                                                       RaytracingShader(device,
                                                                                                        std::move(name),
                                                                                                        filename) {
        RaytracingShader::shaderStage = VK_SHADER_STAGE_CALLABLE_BIT_KHR;
    }

};

#endif //CUBICAD_SHADER_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
