---
title: CCAD_OT

---

# CCAD_OT



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[CCAD_OT::OtMatInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_mat_info.md)**  |
| struct | **[CCAD_OT::OtMatInfoSolid](Classes/struct_c_c_a_d___o_t_1_1_ot_mat_info_solid.md)**  |
| struct | **[CCAD_OT::OtMatInfoTextured](Classes/struct_c_c_a_d___o_t_1_1_ot_mat_info_textured.md)**  |
| struct | **[CCAD_OT::OtMatInfoShaded](Classes/struct_c_c_a_d___o_t_1_1_ot_mat_info_shaded.md)**  |
| struct | **[CCAD_OT::OtMatInfoDebug](Classes/struct_c_c_a_d___o_t_1_1_ot_mat_info_debug.md)**  |
| union | **[CCAD_OT::OtMatInfoUnion](Classes/union_c_c_a_d___o_t_1_1_ot_mat_info_union.md)**  |
| struct | **[CCAD_OT::OtSurfaceInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_surface_info.md)**  |
| struct | **[CCAD_OT::OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md)**  |
| struct | **[CCAD_OT::OtNodeInfoRendered](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info_rendered.md)**  |
| struct | **[CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)**  |
| struct | **[CCAD_OT::OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md)**  |
| struct | **[CCAD_OT::OtNodeRoot](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md)**  |
| struct | **[CCAD_OT::OtNodeLeaf](Classes/struct_c_c_a_d___o_t_1_1_ot_node_leaf.md)**  |
| struct | **[CCAD_OT::OtConstructOctreeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_construct_octree_info.md)**  |
| class | **[CCAD_OT::OtOctree](Classes/class_c_c_a_d___o_t_1_1_ot_octree.md)**  |
| struct | **[CCAD_OT::Cube](Classes/struct_c_c_a_d___o_t_1_1_cube.md)**  |
| struct | **[CCAD_OT::SFINAECheck](Classes/struct_c_c_a_d___o_t_1_1_s_f_i_n_a_e_check.md)**  |
| struct | **[CCAD_OT::VertexDataType](Classes/struct_c_c_a_d___o_t_1_1_vertex_data_type.md)**  |
| struct | **[CCAD_OT::VertexMemberCheck](Classes/struct_c_c_a_d___o_t_1_1_vertex_member_check.md)**  |
| class | **[CCAD_OT::OtGeometryCompiler](Classes/class_c_c_a_d___o_t_1_1_ot_geometry_compiler.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum unsigned char | **[OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype)** { OT_NODE_TYPE_NODE = 0, OT_NODE_TYPE_ROOT = 1, OT_NODE_TYPE_LEAF = 2, OT_NODE_TYPE_INVALID = 3} |
| enum unsigned char | **[OtFlagPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otflagpos)** { OT_FLAG_POS_LEFT_FRONT_TOP = 0b00000001, OT_FLAG_POS_RIGHT_FRONT_TOP = 0b00000010, OT_FLAG_POS_LEFT_BACK_TOP = 0b00000100, OT_FLAG_POS_RIGHT_BACK_TOP = 0b00001000, OT_FLAG_POS_LEFT_FRONT_BOTTOM = 0b00010000, OT_FLAG_POS_RIGHT_FRONT_BOTTOM = 0b00100000, OT_FLAG_POS_LEFT_BACK_BOTTOM = 0b01000000, OT_FLAG_POS_RIGHT_BACK_BOTTOM = 0b10000000} |
| enum uint8_t | **[OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos)** { OT_POS_LEFT_FRONT_TOP = 0, OT_POS_RIGHT_FRONT_TOP = 1, OT_POS_LEFT_BACK_TOP = 2, OT_POS_RIGHT_BACK_TOP = 3, OT_POS_LEFT_FRONT_BOTTOM = 4, OT_POS_RIGHT_FRONT_BOTTOM = 5, OT_POS_LEFT_BACK_BOTTOM = 6, OT_POS_RIGHT_BACK_BOTTOM = 7} |
| enum uint8_t | **[OtDrawMode](Namespaces/namespace_c_c_a_d___o_t.md#enum-otdrawmode)** { OT_DRAW_MODE_NO_DRAW = 0, OT_DRAW_MODE_DOT = 1, OT_DRAW_MODE_WIREFRAME = 2, OT_DRAW_MODE_SOLID = 3, OT_DRAW_MODE_TEXTURED = 4, OT_DRAW_MODE_SHADED = 5, OT_DRAW_MODE_DEBUG = 6} |
| enum unsigned char | **[OtFlagInfoType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otflaginfotype)** { OT_FLAG_INFO_TYPE_NONE = 0, OT_FLAG_INFO_TYPE_RENDERED = 1} |

## Attributes

|                | Name           |
| -------------- | -------------- |
| concept | **[IndexType](Namespaces/namespace_c_c_a_d___o_t.md#variable-indextype)**  |

## Types Documentation

### enum OtNodeType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OT_NODE_TYPE_NODE | 0|   |
| OT_NODE_TYPE_ROOT | 1|   |
| OT_NODE_TYPE_LEAF | 2|   |
| OT_NODE_TYPE_INVALID | 3|   |




### enum OtFlagPos

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OT_FLAG_POS_LEFT_FRONT_TOP | 0b00000001|   |
| OT_FLAG_POS_RIGHT_FRONT_TOP | 0b00000010|   |
| OT_FLAG_POS_LEFT_BACK_TOP | 0b00000100|   |
| OT_FLAG_POS_RIGHT_BACK_TOP | 0b00001000|   |
| OT_FLAG_POS_LEFT_FRONT_BOTTOM | 0b00010000|   |
| OT_FLAG_POS_RIGHT_FRONT_BOTTOM | 0b00100000|   |
| OT_FLAG_POS_LEFT_BACK_BOTTOM | 0b01000000|   |
| OT_FLAG_POS_RIGHT_BACK_BOTTOM | 0b10000000|   |




### enum OtPos

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OT_POS_LEFT_FRONT_TOP | 0|   |
| OT_POS_RIGHT_FRONT_TOP | 1|   |
| OT_POS_LEFT_BACK_TOP | 2|   |
| OT_POS_RIGHT_BACK_TOP | 3|   |
| OT_POS_LEFT_FRONT_BOTTOM | 4|   |
| OT_POS_RIGHT_FRONT_BOTTOM | 5|   |
| OT_POS_LEFT_BACK_BOTTOM | 6|   |
| OT_POS_RIGHT_BACK_BOTTOM | 7|   |




### enum OtDrawMode

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OT_DRAW_MODE_NO_DRAW | 0|   |
| OT_DRAW_MODE_DOT | 1|   |
| OT_DRAW_MODE_WIREFRAME | 2|   |
| OT_DRAW_MODE_SOLID | 3|   |
| OT_DRAW_MODE_TEXTURED | 4|   |
| OT_DRAW_MODE_SHADED | 5|   |
| OT_DRAW_MODE_DEBUG | 6|   |




### enum OtFlagInfoType

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OT_FLAG_INFO_TYPE_NONE | 0|   |
| OT_FLAG_INFO_TYPE_RENDERED | 1|   |






## Attributes Documentation

### variable IndexType

```cpp
concept IndexType = std::is_base_of_v<uint8_t, T>    
      || std::is_base_of_v<uint16_t, T>   
      || std::is_base_of_v<uint32_t, T>;
```





-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000