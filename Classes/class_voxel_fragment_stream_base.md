---
title: VoxelFragmentStreamBase

---

# VoxelFragmentStreamBase






`#include <VoxelFragmentStream.h>`

Inherited by [VoxelFragmentStreamBuffered< FragmentTypeOut >](Classes/class_voxel_fragment_stream_buffered.md), [VoxelFragmentStreamBuffered< FragmentType >](Classes/class_voxel_fragment_stream_buffered.md)

## Public Functions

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

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[voxelIndex](Classes/class_voxel_fragment_stream_base.md#variable-voxelindex)**  |
| [VoxelCodecBase](Classes/class_voxel_codec_base.md) | **[codec](Classes/class_voxel_fragment_stream_base.md#variable-codec)**  |

## Public Functions Documentation

### function getVoxelIndex

```cpp
inline size_v getVoxelIndex() const
```


### function setVoxelIndex

```cpp
inline void setVoxelIndex(
    size_v index
)
```


### function skipVoxel

```cpp
inline void skipVoxel()
```


### function skipVoxels

```cpp
inline void skipVoxels(
    size_v count
)
```


### function getCurrentVoxelFragment

```cpp
inline virtual void * getCurrentVoxelFragment()
```


**Reimplemented by**: [VoxelFragmentStreamBuffered::getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getcurrentvoxelfragment), [VoxelFragmentStreamBuffered::getCurrentVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getcurrentvoxelfragment)


### function getNextVoxelFragment

```cpp
inline virtual void * getNextVoxelFragment()
```


**Reimplemented by**: [VoxelFragmentStreamBuffered::getNextVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getnextvoxelfragment), [VoxelFragmentStreamBuffered::getNextVoxelFragment](Classes/class_voxel_fragment_stream_buffered.md#function-getnextvoxelfragment)


### function refreshCurrentVoxelFragmentData

```cpp
inline virtual void * refreshCurrentVoxelFragmentData()
```


**Reimplemented by**: [VoxelFragmentStreamBuffered::refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_buffered.md#function-refreshcurrentvoxelfragmentdata), [VoxelFragmentStreamBuffered::refreshCurrentVoxelFragmentData](Classes/class_voxel_fragment_stream_buffered.md#function-refreshcurrentvoxelfragmentdata)


### function ~VoxelFragmentStreamBase

```cpp
virtual ~VoxelFragmentStreamBase() =default
```


## Protected Attributes Documentation

### variable voxelIndex

```cpp
size_v voxelIndex {};
```


### variable codec

```cpp
VoxelCodecBase codec {};
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000