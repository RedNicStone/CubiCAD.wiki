---
title: CCAD_OT::OtNodeInfoRendered

---

# CCAD_OT::OtNodeInfoRendered






`#include <octree.h>`

Inherits from [CCAD_OT::OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[OtNodeInfoRendered](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md#function-otnodeinforendered)**() =default |
| | **[OtNodeInfoRendered](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md#function-otnodeinforendered)**(const [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) & info) |
| virtual [OtFlagInfoType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otflaginfotype) | **[getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md#function-gettype)**() override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [OtSurfaceInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_surface_info.md) * | **[surfaceInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md#variable-surfaceinfo)**  |
| constexpr [OtFlagInfoType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otflaginfotype) | **[type](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md#variable-type)**  |

## Public Functions Documentation

### function OtNodeInfoRendered

```cpp
OtNodeInfoRendered() =default
```


### function OtNodeInfoRendered

```cpp
inline explicit OtNodeInfoRendered(
    const OtNodeInfo & info
)
```


### function getType

```cpp
virtual OtFlagInfoType getType() override
```


**Reimplements**: [CCAD_OT::OtNodeInfo::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md#function-gettype)


## Public Attributes Documentation

### variable surfaceInfo

```cpp
OtSurfaceInfo * surfaceInfo {};
```


### variable type

```cpp
static constexpr OtFlagInfoType type = OT_FLAG_INFO_TYPE_RENDERED;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000