---
title: VoxelFragmentStreamBuffered

---

# VoxelFragmentStreamBuffered



 [More...](#detailed-description)


`#include <VoxelFragmentStream.h>`

Inherits from [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual void * | **[getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getcurrentvoxelfragment)**() override |
| virtual void * | **[getNextVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getnextvoxelfragment)**() override |
| virtual void * | **[refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_buffered.md#function-refreshcurrentvoxelfragmentdata)**() override |

## Additional inherited members

**Public Functions inherited from [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)**

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getVoxelIndex](Classes/class_voxel_fragment_stream_base.md#function-getvoxelindex)**() const |
| void | **[setVoxelIndex](Classes/class_voxel_fragment_stream_base.md#function-setvoxelindex)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) index) |
| void | **[skipVoxel](Classes/class_voxel_fragment_stream_base.md#function-skipvoxel)**() |
| void | **[skipVoxels](Classes/class_voxel_fragment_stream_base.md#function-skipvoxels)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) count) |
| virtual | **[~VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md#function-~voxelfragmentstreambase)**() =default |

**Protected Attributes inherited from [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)**

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[voxelIndex](Classes/class_voxel_fragment_stream_base.md#variable-voxelindex)**  |
| [VoxelCodecBase](Classes/class_voxel_codec_base.md) | **[codec](Classes/class_voxel_fragment_stream_base.md#variable-codec)**  |


## Detailed Description

```cpp
template <class FragmentType >
class VoxelFragmentStreamBuffered;
```

## Public Functions Documentation

### function getCurrentVoxelFragment

```cpp
inline virtual void * getCurrentVoxelFragment() override
```


**Reimplements**: [VoxelFragmentStreamBase::getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_base.md#function-getcurrentvoxelfragment)


### function getNextVoxelFragment

```cpp
virtual void * getNextVoxelFragment() override
```


**Reimplements**: [VoxelFragmentStreamBase::getNextVoxelFragment](Classes/class_voxel_fragment_stream_base.md#function-getnextvoxelfragment)


### function refreshCurrentVoxelFragmentData

```cpp
virtual void * refreshCurrentVoxelFragmentData() override
```


**Reimplements**: [VoxelFragmentStreamBase::refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_base.md#function-refreshcurrentvoxelfragmentdata)


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000