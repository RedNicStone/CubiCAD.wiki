---
title: VoxelCodecOctreeBase

---

# VoxelCodecOctreeBase



 [More...](#detailed-description)


`#include <VoxelCodecOctreeBase.h>`

Inherits from [VoxelCodecBase](Classes/class_voxel_codec_base.md)

Inherited by [VoxelCodecSparseOctree< Types >](Classes/class_voxel_codec_sparse_octree.md)

## Protected Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[NodeStackElement](Classes/struct_voxel_codec_octree_base_1_1_node_stack_element.md)**  |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| [size_n](Files/_voxel_utils_8h.md#typedef-size-n) | **[getDepth](Classes/class_voxel_codec_octree_base.md#function-getdepth)**()<br>get the current depth  |
| [OctreePos](Files/_voxel_codec_octree_base_8h.md#enum-octreepos) | **[getPos](Classes/class_voxel_codec_octree_base.md#function-getpos)**()<br>get the current pos  |
| virtual bool | **[isLeaf](Classes/class_voxel_codec_octree_base.md#function-isleaf)**() |
| virtual bool | **[holdsData](Classes/class_voxel_codec_octree_base.md#function-holdsdata)**()<br>is the current voxel a leaf (has no children)?  |
| virtual void | **[enterNode](Classes/class_voxel_codec_octree_base.md#function-enternode)**([OctreePos](Files/_voxel_codec_octree_base_8h.md#enum-octreepos) pos)<br>does the current voxel hold data?  |
| virtual void | **[leaveNode](Classes/class_voxel_codec_octree_base.md#function-leavenode)**()<br>enter node at relative position  |
| virtual void | **[makeNode](Classes/class_voxel_codec_octree_base.md#function-makenode)**([OctreePos](Files/_voxel_codec_octree_base_8h.md#enum-octreepos) pos)<br>leave current node  |
| | **[~VoxelCodecOctreeBase](Classes/class_voxel_codec_octree_base.md#function-~voxelcodecoctreebase)**() override =default<br>make current leaf a node  |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[expandAllocation](Classes/class_voxel_codec_octree_base.md#function-expandallocation)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[actualSize](Classes/class_voxel_codec_octree_base.md#variable-actualsize)**  |
| std::stack< [NodeStackElement](Classes/struct_voxel_codec_octree_base_1_1_node_stack_element.md) > | **[nodeStack](Classes/class_voxel_codec_octree_base.md#variable-nodestack)** <br>stack containing all previously visited nodes  |

## Additional inherited members

**Public Functions inherited from [VoxelCodecBase](Classes/class_voxel_codec_base.md)**

|                | Name           |
| -------------- | -------------- |
| void * | **[getDataPtr](Classes/class_voxel_codec_base.md#function-getdataptr)**()<br>returns the raw storage pointer  |
| void * | **[getReadWritePtr](Classes/class_voxel_codec_base.md#function-getreadwriteptr)**()<br>returns the read write pointer  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getCurrentVoxelIndex](Classes/class_voxel_codec_base.md#function-getcurrentvoxelindex)**() const<br>returns the current voxel index  |
| virtual void | **[skipVoxel](Classes/class_voxel_codec_base.md#function-skipvoxel)**() |
| virtual void | **[skipVoxels](Classes/class_voxel_codec_base.md#function-skipvoxels)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) count)<br>proceeds to the next voxel  |
| virtual void | **[jumpToVoxel](Classes/class_voxel_codec_base.md#function-jumptovoxel)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) index)<br>skips n voxels  |
| virtual void | **[jumpToVoxel](Classes/class_voxel_codec_base.md#function-jumptovoxel)**([VoxelPosition](Classes/struct_voxel_position.md) pos)<br>jumps to voxel with specified index  |
| virtual void * | **[getElementPtr](Classes/class_voxel_codec_base.md#function-getelementptr)**() |
| virtual void | **[copyElementToPtr](Classes/class_voxel_codec_base.md#function-copyelementtoptr)**(void * dst)<br>returns pointer to the current element  |
| virtual void | **[copyElementFromPtr](Classes/class_voxel_codec_base.md#function-copyelementfromptr)**(void * src)<br>copies the current element to the given destination  |
| virtual | **[~VoxelCodecBase](Classes/class_voxel_codec_base.md#function-~voxelcodecbase)**() =default<br>copies data from pointer to current element  |

**Protected Attributes inherited from [VoxelCodecBase](Classes/class_voxel_codec_base.md)**

|                | Name           |
| -------------- | -------------- |
| [VoxelRegion](Classes/struct_voxel_region.md) | **[allocationSize](Classes/class_voxel_codec_base.md#variable-allocationsize)** <br>base for all voxel codecs, this represents voxels stored in some way  |
| AllocationHandler * | **[allocationHandler](Classes/class_voxel_codec_base.md#variable-allocationhandler)**  |
| void * | **[allocationPtr](Classes/class_voxel_codec_base.md#variable-allocationptr)** <br>pointer to the storage allocation  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[size](Classes/class_voxel_codec_base.md#variable-size)** <br>size of the storage allocation  |
| void * | **[readWritePtr](Classes/class_voxel_codec_base.md#variable-readwriteptr)** <br>pointer to the point in memory that is being read  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[voxelIndex](Classes/class_voxel_codec_base.md#variable-voxelindex)** <br>index of the current voxel  |


## Detailed Description

```cpp
template <typename ... Types>
class VoxelCodecOctreeBase;
```

## Public Functions Documentation

### function getDepth

```cpp
inline size_n getDepth()
```

get the current depth 

### function getPos

```cpp
inline OctreePos getPos()
```

get the current pos 

### function isLeaf

```cpp
inline virtual bool isLeaf()
```


**Reimplemented by**: [VoxelCodecSparseOctree::isLeaf](Classes/class_voxel_codec_sparse_octree.md#function-isleaf)


### function holdsData

```cpp
inline virtual bool holdsData()
```

is the current voxel a leaf (has no children)? 

### function enterNode

```cpp
inline virtual void enterNode(
    OctreePos pos
)
```

does the current voxel hold data? 

### function leaveNode

```cpp
inline virtual void leaveNode()
```

enter node at relative position 

### function makeNode

```cpp
inline virtual void makeNode(
    OctreePos pos
)
```

leave current node 

### function ~VoxelCodecOctreeBase

```cpp
~VoxelCodecOctreeBase() override =default
```

make current leaf a node 

virtual destructor 


## Protected Functions Documentation

### function expandAllocation

```cpp
void expandAllocation()
```


## Protected Attributes Documentation

### variable actualSize

```cpp
size_v actualSize {};
```


### variable nodeStack

```cpp
std::stack< NodeStackElement > nodeStack {};
```

stack containing all previously visited nodes 

-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000