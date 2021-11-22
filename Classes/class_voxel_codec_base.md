---
title: VoxelCodecBase

---

# VoxelCodecBase






`#include <VoxelCodecBase.h>`

Inherited by [VoxelCodecLinear< Types >](Classes/class_voxel_codec_linear.md), [VoxelCodecOctreeBase< Types >](Classes/class_voxel_codec_octree_base.md), [VoxelCodecShuffle< Types >](Classes/class_voxel_codec_shuffle.md)

## Public Functions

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

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [VoxelRegion](Classes/struct_voxel_region.md) | **[allocationSize](Classes/class_voxel_codec_base.md#variable-allocationsize)** <br>base for all voxel codecs, this represents voxels stored in some way  |
| AllocationHandler * | **[allocationHandler](Classes/class_voxel_codec_base.md#variable-allocationhandler)**  |
| void * | **[allocationPtr](Classes/class_voxel_codec_base.md#variable-allocationptr)** <br>pointer to the storage allocation  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[size](Classes/class_voxel_codec_base.md#variable-size)** <br>size of the storage allocation  |
| void * | **[readWritePtr](Classes/class_voxel_codec_base.md#variable-readwriteptr)** <br>pointer to the point in memory that is being read  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[voxelIndex](Classes/class_voxel_codec_base.md#variable-voxelindex)** <br>index of the current voxel  |

## Public Functions Documentation

### function getDataPtr

```cpp
inline void * getDataPtr()
```

returns the raw storage pointer 

### function getReadWritePtr

```cpp
inline void * getReadWritePtr()
```

returns the read write pointer 

### function getCurrentVoxelIndex

```cpp
inline size_v getCurrentVoxelIndex() const
```

returns the current voxel index 

### function skipVoxel

```cpp
inline virtual void skipVoxel()
```


**Reimplemented by**: [VoxelCodecLinear::skipVoxel](Classes/class_voxel_codec_linear.md#function-skipvoxel), [VoxelCodecShuffle::skipVoxel](Classes/class_voxel_codec_shuffle.md#function-skipvoxel)


### function skipVoxels

```cpp
inline virtual void skipVoxels(
    size_v count
)
```

proceeds to the next voxel 

**Reimplemented by**: [VoxelCodecLinear::skipVoxels](Classes/class_voxel_codec_linear.md#function-skipvoxels), [VoxelCodecShuffle::skipVoxels](Classes/class_voxel_codec_shuffle.md#function-skipvoxels)


### function jumpToVoxel

```cpp
inline virtual void jumpToVoxel(
    size_v index
)
```

skips n voxels 

**Reimplemented by**: [VoxelCodecLinear::jumpToVoxel](Classes/class_voxel_codec_linear.md#function-jumptovoxel), [VoxelCodecShuffle::jumpToVoxel](Classes/class_voxel_codec_shuffle.md#function-jumptovoxel)


### function jumpToVoxel

```cpp
virtual void jumpToVoxel(
    VoxelPosition pos
)
```

jumps to voxel with specified index 

jumps to voxel at position pos 


### function getElementPtr

```cpp
inline virtual void * getElementPtr()
```


**Reimplemented by**: [VoxelCodecLinear::getElementPtr](Classes/class_voxel_codec_linear.md#function-getelementptr), [VoxelCodecShuffle::getElementPtr](Classes/class_voxel_codec_shuffle.md#function-getelementptr)


### function copyElementToPtr

```cpp
inline virtual void copyElementToPtr(
    void * dst
)
```

returns pointer to the current element 

**Reimplemented by**: [VoxelCodecLinear::copyElementToPtr](Classes/class_voxel_codec_linear.md#function-copyelementtoptr), [VoxelCodecShuffle::copyElementToPtr](Classes/class_voxel_codec_shuffle.md#function-copyelementtoptr)


### function copyElementFromPtr

```cpp
inline virtual void copyElementFromPtr(
    void * src
)
```

copies the current element to the given destination 

**Reimplemented by**: [VoxelCodecLinear::copyElementFromPtr](Classes/class_voxel_codec_linear.md#function-copyelementfromptr), [VoxelCodecShuffle::copyElementFromPtr](Classes/class_voxel_codec_shuffle.md#function-copyelementfromptr)


### function ~VoxelCodecBase

```cpp
virtual ~VoxelCodecBase() =default
```

copies data from pointer to current element 

virtual destructor 


## Protected Attributes Documentation

### variable allocationSize

```cpp
VoxelRegion allocationSize {};
```

base for all voxel codecs, this represents voxels stored in some way 

region of voxels stored 


### variable allocationHandler

```cpp
AllocationHandler * allocationHandler {};
```


pointer to AllocationHandler that handles allocations 


### variable allocationPtr

```cpp
void * allocationPtr {};
```

pointer to the storage allocation 

### variable size

```cpp
size_v size {};
```

size of the storage allocation 

### variable readWritePtr

```cpp
void * readWritePtr {};
```

pointer to the point in memory that is being read 

### variable voxelIndex

```cpp
size_v voxelIndex {};
```

index of the current voxel 

-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000