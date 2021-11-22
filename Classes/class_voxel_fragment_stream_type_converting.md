---
title: VoxelFragmentStreamTypeConverting

---

# VoxelFragmentStreamTypeConverting



 [More...](#detailed-description)


`#include <VoxelFragmentStream.h>`

Inherits from [VoxelFragmentStreamBuffered< FragmentTypeOut >](Classes/class_voxel_fragment_stream_buffered.md), [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)

## Additional inherited members

**Public Functions inherited from [VoxelFragmentStreamBuffered< FragmentTypeOut >](Classes/class_voxel_fragment_stream_buffered.md)**

|                | Name           |
| -------------- | -------------- |
| virtual void * | **[getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getcurrentvoxelfragment)**() override |
| virtual void * | **[getNextVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getnextvoxelfragment)**() override |
| virtual void * | **[refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_buffered.md#function-refreshcurrentvoxelfragmentdata)**() override |

**Public Functions inherited from [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)**

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getVoxelIndex](Classes/class_voxel_fragment_stream_base.md#function-getvoxelindex)**() const |
| void | **[setVoxelIndex](Classes/class_voxel_fragment_stream_base.md#function-setvoxelindex)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) index) |
| void | **[skipVoxel](Classes/class_voxel_fragment_stream_base.md#function-skipvoxel)**() |
| void | **[skipVoxels](Classes/class_voxel_fragment_stream_base.md#function-skipvoxels)**([size_v](Files/_voxel_utils_8h.md#typedef-size-v) count) |
| virtual void * | **[getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_base.md#function-getcurrentvoxelfragment)**() |
| virtual void * | **[getNextVoxelFragment](Classes/class_voxel_fragment_stream_base.md#function-getnextvoxelfragment)**() |
| virtual void * | **[refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_base.md#function-refreshcurrentvoxelfragmentdata)**() |
| virtual | **[~VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md#function-~voxelfragmentstreambase)**() =default |

**Protected Attributes inherited from [VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)**

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[voxelIndex](Classes/class_voxel_fragment_stream_base.md#variable-voxelindex)**  |
| [VoxelCodecBase](Classes/class_voxel_codec_base.md) | **[codec](Classes/class_voxel_fragment_stream_base.md#variable-codec)**  |


## Detailed Description

```cpp
template <class FragmentTypeIn ,
class FragmentTypeOut >
class VoxelFragmentStreamTypeConverting;
```

-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000