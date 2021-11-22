---
title: VulkanClass

---

# VulkanClass



 [More...](#detailed-description)


`#include <vulkanclass.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |

## Detailed Description

```cpp
template <typename T >
class VulkanClass;
```

## Public Functions Documentation

### function getHandle

```cpp
inline T getHandle() const
```


### function getHandlePtr

```cpp
inline T * getHandlePtr()
```


## Protected Attributes Documentation

### variable handle

```cpp
T handle = VK_NULL_HANDLE;
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000