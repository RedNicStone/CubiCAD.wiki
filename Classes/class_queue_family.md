---
title: QueueFamily

---

# QueueFamily






`#include <queues.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[QueueFamily](Classes/class_queue_family.md#function-queuefamily)**([QueueFamilyHandler](Classes/class_queue_family_handler.md) * pFamilyHandler, uint32_t family, uint32_t count) |
| uint32_t | **[getQueueFamilyIndex](Classes/class_queue_family.md#function-getqueuefamilyindex)**() const |
| VkDeviceQueueCreateInfo | **[getCreateInfo](Classes/class_queue_family.md#function-getcreateinfo)**() const |
| void | **[getQueues](Classes/class_queue_family.md#function-getqueues)**([Device](Classes/class_device.md) * pDevice) |
| [QueueFamilyHandler](Classes/class_queue_family_handler.md) * | **[getHandler](Classes/class_queue_family.md#function-gethandler)**() |
| [Queue](Classes/class_queue.md) * | **[getQueue](Classes/class_queue_family.md#function-getqueue)**(uint32_t id) |

## Public Functions Documentation

### function QueueFamily

```cpp
QueueFamily(
    QueueFamilyHandler * pFamilyHandler,
    uint32_t family,
    uint32_t count
)
```


### function getQueueFamilyIndex

```cpp
inline uint32_t getQueueFamilyIndex() const
```


### function getCreateInfo

```cpp
VkDeviceQueueCreateInfo getCreateInfo() const
```


### function getQueues

```cpp
void getQueues(
    Device * pDevice
)
```


### function getHandler

```cpp
inline QueueFamilyHandler * getHandler()
```


### function getQueue

```cpp
inline Queue * getQueue(
    uint32_t id
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000