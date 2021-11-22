---
title: CCAD_OT::Cube

---

# CCAD_OT::Cube






`#include <octreecompiler.h>`

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr static const glm::vec3 | **[vertices](Classes/struct_c_c_a_d___o_t_1_1_cube.md#variable-vertices)**  |
| constexpr static const uint32_t | **[line_indices](Classes/struct_c_c_a_d___o_t_1_1_cube.md#variable-line-indices)**  |
| constexpr static const uint32_t | **[face_indices](Classes/struct_c_c_a_d___o_t_1_1_cube.md#variable-face-indices)**  |

## Public Attributes Documentation

### variable vertices

```cpp
static constexpr static const glm::vec3 vertices =
          {glm::vec3(0, 0, 0), glm::vec3(1, 0, 0), glm::vec3(0, 1, 0), glm::vec3(1, 1, 0), glm::vec3(0, 0, 1),
           glm::vec3(1, 0, 1), glm::vec3(0, 1, 1), glm::vec3(1, 1, 1)};
```


### variable line_indices

```cpp
static constexpr static const uint32_t line_indices = {0, 1, 0, 2, 0, 4, 1, 3, 1, 5, 2, 3, 2, 6, 3, 8, 4, 5, 4, 6, 5, 7, 6, 7};
```


### variable face_indices

```cpp
static constexpr static const uint32_t face_indices =
          {0, 1, 2, 1, 2, 3, 4, 5, 6, 5, 6, 7, 0, 1, 4, 1, 4, 5, 2, 3, 6, 3, 6, 7, 0, 2, 4, 2, 4, 6, 1, 3, 5, 3, 5, 7};
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000