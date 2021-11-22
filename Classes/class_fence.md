---
title: Fence

---

# Fence






`#include <fence.h>`

Inherits from [VulkanClass< VkFence >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Fence](Classes/class_fence.md#function-fence)**([Device](Classes/class_device.md) * pDevice, bool signaled =false) |
| bool | **[getState](Classes/class_fence.md#function-getstate)**() |
| void | **[resetState](Classes/class_fence.md#function-resetstate)**() |
| void | **[waitForSignal](Classes/class_fence.md#function-waitforsignal)**(uint64_t timeout =UINT64_MAX) |
| | **[~Fence](Classes/class_fence.md#function-~fence)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkFence >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkFence >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Fence

```cpp
explicit Fence(
    Device * pDevice,
    bool signaled =false
)
```


### function getState

```cpp
bool getState()
```


### function resetState

```cpp
void resetState()
```


### function waitForSignal

```cpp
void waitForSignal(
    uint64_t timeout =UINT64_MAX
)
```


### function ~Fence

```cpp
~Fence()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000