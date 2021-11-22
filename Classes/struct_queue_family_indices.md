---
title: QueueFamilyIndices

---

# QueueFamilyIndices






`#include <types.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[isComplete](Classes/struct_queue_family_indices.md#function-iscomplete)**() const |
| std::vector< uint32_t > | **[getUniqueQueueFamilies](Classes/struct_queue_family_indices.md#function-getuniquequeuefamilies)**() |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| [optional](Classes/structoptional.md)< uint32_t > | **[graphicsFamily](Classes/struct_queue_family_indices.md#variable-graphicsfamily)**  |
| [optional](Classes/structoptional.md)< uint32_t > | **[presentFamily](Classes/struct_queue_family_indices.md#variable-presentfamily)**  |
| [optional](Classes/structoptional.md)< uint32_t > | **[transferFamily](Classes/struct_queue_family_indices.md#variable-transferfamily)**  |

## Public Functions Documentation

### function isComplete

```cpp
bool isComplete() const
```


### function getUniqueQueueFamilies

```cpp
std::vector< uint32_t > getUniqueQueueFamilies()
```


## Public Attributes Documentation

### variable graphicsFamily

```cpp
optional< uint32_t > graphicsFamily;
```


### variable presentFamily

```cpp
optional< uint32_t > presentFamily;
```


### variable transferFamily

```cpp
optional< uint32_t > transferFamily;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000