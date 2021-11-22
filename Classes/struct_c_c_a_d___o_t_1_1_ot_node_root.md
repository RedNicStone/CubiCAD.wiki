---
title: CCAD_OT::OtNodeRoot

---

# CCAD_OT::OtNodeRoot






`#include <octree.h>`

Inherits from [CCAD_OT::OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md), [CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md#function-gettype)**() override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| constexpr [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[type](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md#variable-type)**  |

## Additional inherited members

**Public Functions inherited from [CCAD_OT::OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md)**

|                | Name           |
| -------------- | -------------- |
| | **[OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-otnode)**() =default |
| | **[OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-otnode)**(const [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) & node) |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos) override |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)**(uint8_t pos) override |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) override |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)**(uint8_t pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) override |

**Public Attributes inherited from [CCAD_OT::OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md)**

|                | Name           |
| -------------- | -------------- |
| [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[children](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#variable-children)**  |
| [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) | **[nodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#variable-nodeinfo)**  |

**Public Functions inherited from [CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)**

|                | Name           |
| -------------- | -------------- |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos) |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)**(uint8_t pos) |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)**(uint8_t pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) |
| const [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) & | **[getInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getinfo)**() const |
| void | **[setInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setinfo)**([CCAD_OT::OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) info) |

**Public Attributes inherited from [CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)**

|                | Name           |
| -------------- | -------------- |
| [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) | **[nodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#variable-nodeinfo)**  |


## Public Functions Documentation

### function getType

```cpp
virtual OtNodeType getType() override
```


**Reimplements**: [CCAD_OT::OtNode::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-gettype)


## Public Attributes Documentation

### variable type

```cpp
static constexpr OtNodeType type = OT_NODE_TYPE_ROOT;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000