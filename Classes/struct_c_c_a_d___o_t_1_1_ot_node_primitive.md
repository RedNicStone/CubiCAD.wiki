---
title: CCAD_OT::OtNodePrimitive

---

# CCAD_OT::OtNodePrimitive






`#include <octree.h>`

Inherited by [CCAD_OT::OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md), [CCAD_OT::OtNodeLeaf](Classes/struct_c_c_a_d___o_t_1_1_ot_node_leaf.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos) |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)**(uint8_t pos) |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)**(uint8_t pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) |
| const [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) & | **[getInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getinfo)**() const |
| void | **[setInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setinfo)**([CCAD_OT::OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) info) |
| virtual [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-gettype)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) | **[nodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#variable-nodeinfo)**  |
| constexpr [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[type](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#variable-type)**  |

## Public Functions Documentation

### function getChild

```cpp
virtual OtNodePrimitive * getChild(
    OtPos pos
)
```


**Reimplemented by**: [CCAD_OT::OtNode::getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)


### function getChild

```cpp
virtual OtNodePrimitive * getChild(
    uint8_t pos
)
```


**Reimplemented by**: [CCAD_OT::OtNode::getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)


### function setChild

```cpp
inline virtual void setChild(
    OtPos pos,
    OtNodePrimitive * node
)
```


**Reimplemented by**: [CCAD_OT::OtNode::setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)


### function setChild

```cpp
inline virtual void setChild(
    uint8_t pos,
    OtNodePrimitive * node
)
```


**Reimplemented by**: [CCAD_OT::OtNode::setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)


### function getInfo

```cpp
const OtNodeInfo & getInfo() const
```


### function setInfo

```cpp
void setInfo(
    CCAD_OT::OtNodeInfo info
)
```


### function getType

```cpp
virtual OtNodeType getType()
```


**Reimplemented by**: [CCAD_OT::OtNode::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-gettype), [CCAD_OT::OtNodeRoot::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md#function-gettype), [CCAD_OT::OtNodeLeaf::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_leaf.md#function-gettype)


## Public Attributes Documentation

### variable nodeInfo

```cpp
OtNodeInfo nodeInfo;
```


### variable type

```cpp
static constexpr OtNodeType type = OT_NODE_TYPE_INVALID;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000