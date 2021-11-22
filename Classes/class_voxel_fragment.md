---
title: VoxelFragment

---

# VoxelFragment



 [More...](#detailed-description)


`#include <VoxelFragmentTypes.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| constexpr [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getFragmentTotalSize](Classes/class_voxel_fragment.md#function-getfragmenttotalsize)**() |
| constexpr [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getFragmentCount](Classes/class_voxel_fragment.md#function-getfragmentcount)**() |
| template <size_t nFragment\> <br>constexpr [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getFragmentSize](Classes/class_voxel_fragment.md#function-getfragmentsize)**() |
| template <size_t nFragment\> <br>constexpr [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[getFragmentOffset](Classes/class_voxel_fragment.md#function-getfragmentoffset)**() |
| template <size_t nFragment\> <br>constexpr decltype(auto) | **[getFragmentType](Classes/class_voxel_fragment.md#function-getfragmenttype)**() |

## Detailed Description

```cpp
template <typename ... Types>
class VoxelFragment;
```

## Public Functions Documentation

### function getFragmentTotalSize

```cpp
static constexpr size_v getFragmentTotalSize()
```


### function getFragmentCount

```cpp
static constexpr size_v getFragmentCount()
```


### function getFragmentSize

```cpp
template <size_t nFragment>
static constexpr size_v getFragmentSize()
```


### function getFragmentOffset

```cpp
template <size_t nFragment>
static constexpr size_v getFragmentOffset()
```


### function getFragmentType

```cpp
template <size_t nFragment>
static constexpr decltype(auto) getFragmentType()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000