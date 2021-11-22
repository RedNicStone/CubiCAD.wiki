---
title: Queue

---

# Queue






`#include <queues.h>`

Inherits from [VulkanClass< VkQueue >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Queue](Classes/class_queue.md#function-queue)**([QueueFamily](Classes/class_queue_family.md) * family) |
| [QueueFamily](Classes/class_queue_family.md) * | **[getQueueFamily](Classes/class_queue.md#function-getqueuefamily)**() |
| uint32_t | **[getQueueFamilyIndex](Classes/class_queue.md#function-getqueuefamilyindex)**() |
| void | **[submitCommandBuffer](Classes/class_queue.md#function-submitcommandbuffer)**(std::vector< VkSubmitInfo > submitInfos, [Fence](Classes/class_fence.md) * fence) |
| bool | **[hasWorkSubmitted](Classes/class_queue.md#function-hasworksubmitted)**() const |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkQueue >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkQueue >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Queue

```cpp
explicit Queue(
    QueueFamily * family
)
```


### function getQueueFamily

```cpp
inline QueueFamily * getQueueFamily()
```


### function getQueueFamilyIndex

```cpp
inline uint32_t getQueueFamilyIndex()
```


### function submitCommandBuffer

```cpp
void submitCommandBuffer(
    std::vector< VkSubmitInfo > submitInfos,
    Fence * fence
)
```


### function hasWorkSubmitted

```cpp
bool hasWorkSubmitted() const
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000