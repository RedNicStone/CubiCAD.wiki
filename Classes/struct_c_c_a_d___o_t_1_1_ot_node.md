---
title: CCAD_OT::OtNode

---

# CCAD_OT::OtNode






`#include <octree.h>`

Inherits from [CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)

Inherited by [CCAD_OT::OtNodeRoot](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-otnode)**() =default |
| | **[OtNode](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-otnode)**(const [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) & node) |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos) override |
| virtual [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-getchild)**(uint8_t pos) override |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)**([OtPos](Namespaces/namespace_c_c_a_d___o_t.md#enum-otpos) pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) override |
| virtual void | **[setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-setchild)**(uint8_t pos, [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * node) override |
| virtual [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#function-gettype)**() override |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md) * | **[children](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#variable-children)**  |
| [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) | **[nodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#variable-nodeinfo)**  |
| constexpr [OtNodeType](Namespaces/namespace_c_c_a_d___o_t.md#enum-otnodetype) | **[type](Classes/struct_c_c_a_d___o_t_1_1_ot_node.md#variable-type)**  |

## Additional inherited members

**Public Functions inherited from [CCAD_OT::OtNodePrimitive](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md)**

|                | Name           |
| -------------- | -------------- |
| const [OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) & | **[getInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getinfo)**() const |
| void | **[setInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setinfo)**([CCAD_OT::OtNodeInfo](Classes/struct_c_c_a_d___o_t_1_1_ot_node_info.md) info) |


## Public Functions Documentation

### function OtNode

```cpp
OtNode() =default
```


### function OtNode

```cpp
inline explicit OtNode(
    const OtNodePrimitive & node
)
```


### function getChild

```cpp
virtual OtNodePrimitive * getChild(
    OtPos pos
) override
```


**Reimplements**: [CCAD_OT::OtNodePrimitive::getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)


### function getChild

```cpp
virtual OtNodePrimitive * getChild(
    uint8_t pos
) override
```


**Reimplements**: [CCAD_OT::OtNodePrimitive::getChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-getchild)


### function setChild

```cpp
virtual void setChild(
    OtPos pos,
    OtNodePrimitive * node
) override
```


**Reimplements**: [CCAD_OT::OtNodePrimitive::setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)


### function setChild

```cpp
virtual void setChild(
    uint8_t pos,
    OtNodePrimitive * node
) override
```


**Reimplements**: [CCAD_OT::OtNodePrimitive::setChild](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-setchild)


### function getType

```cpp
virtual OtNodeType getType() override
```


**Reimplements**: [CCAD_OT::OtNodePrimitive::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_primitive.md#function-gettype)


**Reimplemented by**: [CCAD_OT::OtNodeRoot::getType](Classes/struct_c_c_a_d___o_t_1_1_ot_node_root.md#function-gettype)


## Public Attributes Documentation

### variable children

```cpp
OtNodePrimitive * children {};
```


### variable nodeInfo

```cpp
OtNodeInfo nodeInfo;
```


### variable type

```cpp
static constexpr OtNodeType type = OT_NODE_TYPE_NODE;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000