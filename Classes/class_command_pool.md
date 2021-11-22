---
title: CommandPool

---

# CommandPool






`#include <commandpool.h>`

Inherits from [VulkanClass< VkCommandPool >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CommandPool](Classes/class_command_pool.md#function-commandpool)**([Device](Classes/class_device.md) * pDevice, [Queue](Classes/class_queue.md) * pQueue, VkCommandPoolCreateFlags flags) |
| [Queue](Classes/class_queue.md) * | **[getQueue](Classes/class_command_pool.md#function-getqueue)**() |
| [Device](Classes/class_device.md) * | **[getDevice](Classes/class_command_pool.md#function-getdevice)**() |
| [QueueFamily](Classes/class_queue_family.md) * | **[getQueueFamily](Classes/class_command_pool.md#function-getqueuefamily)**() |
| | **[~CommandPool](Classes/class_command_pool.md#function-~commandpool)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkCommandPool >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkCommandPool >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function CommandPool

```cpp
CommandPool(
    Device * pDevice,
    Queue * pQueue,
    VkCommandPoolCreateFlags flags
)
```


### function getQueue

```cpp
inline Queue * getQueue()
```


### function getDevice

```cpp
inline Device * getDevice()
```


### function getQueueFamily

```cpp
inline QueueFamily * getQueueFamily()
```


### function ~CommandPool

```cpp
~CommandPool()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000