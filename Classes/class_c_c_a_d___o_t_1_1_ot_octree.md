---
title: CCAD_OT::OtOctree

---

# CCAD_OT::OtOctree






`#include <octree.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[ot_construct_full_octree](Classes/class_c_c_a_d___o_t_1_1_ot_octree.md#function-ot-construct-full-octree)**(const [OtConstructOctreeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_construct_octree_info.md) & info) |
| void | **[ot_erase_recursive](Classes/class_c_c_a_d___o_t_1_1_ot_octree.md#function-ot-erase-recursive)**() |
| const [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[ot_find_closest](Classes/class_c_c_a_d___o_t_1_1_ot_octree.md#function-ot-find-closest)**(double x, double y, double z) |
| const [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[ot_create_leaf](Classes/class_c_c_a_d___o_t_1_1_ot_octree.md#function-ot-create-leaf)**(double x, double y, double z, uint32_t depth) |

## Public Functions Documentation

### function ot_construct_full_octree

```cpp
void ot_construct_full_octree(
    const OtConstructOctreeInfo & info
)
```


### function ot_erase_recursive

```cpp
void ot_erase_recursive()
```


### function ot_find_closest

```cpp
const OtNodePrimitive * ot_find_closest(
    double x,
    double y,
    double z
)
```


### function ot_create_leaf

```cpp
const OtNodePrimitive * ot_create_leaf(
    double x,
    double y,
    double z,
    uint32_t depth
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000