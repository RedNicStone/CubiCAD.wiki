---
title: VoxelCodecShuffle

---

# VoxelCodecShuffle



 [More...](#detailed-description)


`#include <VoxelCodecShuffle.h>`

Inherits from [VoxelCodecBase](Classes/class_voxel_codec_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| std::shared_ptr< [VoxelCodecShuffle](Classes/class_voxel_codec_shuffle.md)< Types... > > | **[Allocate](Classes/class_voxel_codec_shuffle.md#function-allocate)**(AllocationHandler * handler, [VoxelRegion](Classes/struct_voxel_region.md) region) |
| | **[~VoxelCodecShuffle](Classes/class_voxel_codec_shuffle.md#function-~voxelcodecshuffle)**() override |
| virtual void | **[skipVoxel](Classes/class_voxel_codec_shuffle.md#function-skipvoxel)**() override |
| virtual void | **[skipVoxels](Classes/class_voxel_codec_shuffle.md#function-skipvoxels)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) count) override<br>proceeds to the next voxel  |
| virtual void | **[jumpToVoxel](Classes/class_voxel_codec_shuffle.md#function-jumptovoxel)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) index) override<br>skips n voxels  |
| virtual void * | **[getElementPtr](Classes/class_voxel_codec_shuffle.md#function-getelementptr)**() override |
| virtual void | **[copyElementToPtr](Classes/class_voxel_codec_shuffle.md#function-copyelementtoptr)**(void * dst) override<br>returns pointer to the current element  |
| virtual void | **[copyElementFromPtr](Classes/class_voxel_codec_shuffle.md#function-copyelementfromptr)**(void * src) override<br>copies the current element to the given destination  |

## Additional inherited members

**Public Functions inherited from [VoxelCodecBase](Classes/class_voxel_codec_base.md)**

|                | Name           |
| -------------- | -------------- |
| void * | **[getDataPtr](Classes/class_voxel_codec_base.md#function-getdataptr)**()<br>returns the raw storage pointer  |
| void * | **[getReadWritePtr](Classes/class_voxel_codec_base.md#function-getreadwriteptr)**()<br>returns the read write pointer  |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getCurrentVoxelIndex](Classes/class_voxel_codec_base.md#function-getcurrentvoxelindex)**() const<br>returns the current voxel index  |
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
class VoxelCodecShuffle;
```

## Public Functions Documentation

### function Allocate

```cpp
static std::shared_ptr< VoxelCodecShuffle< Types... > > Allocate(
    AllocationHandler * handler,
    VoxelRegion region
)
```


### function ~VoxelCodecShuffle

```cpp
~VoxelCodecShuffle() override
```


### function skipVoxel

```cpp
virtual void skipVoxel() override
```


**Reimplements**: [VoxelCodecBase::skipVoxel](Classes/class_voxel_codec_base.md#function-skipvoxel)


### function skipVoxels

```cpp
virtual void skipVoxels(
    size_v count
) override
```

proceeds to the next voxel 

**Reimplements**: [VoxelCodecBase::skipVoxels](Classes/class_voxel_codec_base.md#function-skipvoxels)


### function jumpToVoxel

```cpp
virtual void jumpToVoxel(
    size_v index
) override
```

skips n voxels 

**Reimplements**: [VoxelCodecBase::jumpToVoxel](Classes/class_voxel_codec_base.md#function-jumptovoxel)


### function getElementPtr

```cpp
virtual void * getElementPtr() override
```


**Reimplements**: [VoxelCodecBase::getElementPtr](Classes/class_voxel_codec_base.md#function-getelementptr)


### function copyElementToPtr

```cpp
virtual void copyElementToPtr(
    void * dst
) override
```

returns pointer to the current element 

**Reimplements**: [VoxelCodecBase::copyElementToPtr](Classes/class_voxel_codec_base.md#function-copyelementtoptr)


### function copyElementFromPtr

```cpp
virtual void copyElementFromPtr(
    void * src
) override
```

copies the current element to the given destination 

**Reimplements**: [VoxelCodecBase::copyElementFromPtr](Classes/class_voxel_codec_base.md#function-copyelementfromptr)


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000