---
title: QueueFamilyHandler

---

# QueueFamilyHandler






`#include <queues.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[QueueFamilyHandler](Classes/class_queue_family_handler.md#function-queuefamilyhandler)**([PhysicalDevice](Classes/class_physical_device.md) * pDevice) |
| void | **[createQueues](Classes/class_queue_family_handler.md#function-createqueues)**() |
| void | **[getQueues](Classes/class_queue_family_handler.md#function-getqueues)**([Device](Classes/class_device.md) * pDevice) |
| [PhysicalDevice](Classes/class_physical_device.md) * | **[getPhysicalDevice](Classes/class_queue_family_handler.md#function-getphysicaldevice)**() |
| [optional](Classes/structoptional.md)< uint32_t > | **[getOptimalPresentQueue](Classes/class_queue_family_handler.md#function-getoptimalpresentqueue)**([Window](Classes/class_window.md) * window) |
| [optional](Classes/structoptional.md)< uint32_t > | **[getOptimalQueueFamily](Classes/class_queue_family_handler.md#function-getoptimalqueuefamily)**(VkQueueFlagBits flag) |
| uint32_t | **[getMaximumQueueCount](Classes/class_queue_family_handler.md#function-getmaximumqueuecount)**(uint32_t queueFamily) |
| bool | **[queryQueueFamilySupport](Classes/class_queue_family_handler.md#function-queryqueuefamilysupport)**(VkQueueFlagBits flag) |
| bool | **[queryPresetSupport](Classes/class_queue_family_handler.md#function-querypresetsupport)**([Window](Classes/class_window.md) * window, uint32_t queueFamily) |
| uint32_t | **[registerQueueFamilyAllocation](Classes/class_queue_family_handler.md#function-registerqueuefamilyallocation)**(uint32_t queueFamily, uint32_t queue_count) |
| void | **[appendQueueFamilyAllocations](Classes/class_queue_family_handler.md#function-appendqueuefamilyallocations)**(uint32_t queueFamily, uint32_t queue_count) |
| bool | **[getRegisteredQueueFamilyAllocationCount](Classes/class_queue_family_handler.md#function-getregisteredqueuefamilyallocationcount)**(uint32_t queueFamily) |
| std::vector< uint32_t > | **[getRegisteredQueueFamilies](Classes/class_queue_family_handler.md#function-getregisteredqueuefamilies)**() |
| uint32_t | **[getEnablesQueueFamilyCount](Classes/class_queue_family_handler.md#function-getenablesqueuefamilycount)**() |
| std::vector< VkDeviceQueueCreateInfo > | **[getCreateInfo](Classes/class_queue_family_handler.md#function-getcreateinfo)**() |
| [QueueFamily](Classes/class_queue_family.md) * | **[getQueueFamily](Classes/class_queue_family_handler.md#function-getqueuefamily)**(uint32_t queueFamily) |

## Public Functions Documentation

### function QueueFamilyHandler

```cpp
explicit QueueFamilyHandler(
    PhysicalDevice * pDevice
)
```


### function createQueues

```cpp
void createQueues()
```


### function getQueues

```cpp
void getQueues(
    Device * pDevice
)
```


### function getPhysicalDevice

```cpp
inline PhysicalDevice * getPhysicalDevice()
```


### function getOptimalPresentQueue

```cpp
optional< uint32_t > getOptimalPresentQueue(
    Window * window
)
```


### function getOptimalQueueFamily

```cpp
optional< uint32_t > getOptimalQueueFamily(
    VkQueueFlagBits flag
)
```


### function getMaximumQueueCount

```cpp
uint32_t getMaximumQueueCount(
    uint32_t queueFamily
)
```


### function queryQueueFamilySupport

```cpp
bool queryQueueFamilySupport(
    VkQueueFlagBits flag
)
```


### function queryPresetSupport

```cpp
bool queryPresetSupport(
    Window * window,
    uint32_t queueFamily
)
```


### function registerQueueFamilyAllocation

```cpp
uint32_t registerQueueFamilyAllocation(
    uint32_t queueFamily,
    uint32_t queue_count
)
```


### function appendQueueFamilyAllocations

```cpp
void appendQueueFamilyAllocations(
    uint32_t queueFamily,
    uint32_t queue_count
)
```


### function getRegisteredQueueFamilyAllocationCount

```cpp
bool getRegisteredQueueFamilyAllocationCount(
    uint32_t queueFamily
)
```


### function getRegisteredQueueFamilies

```cpp
std::vector< uint32_t > getRegisteredQueueFamilies()
```


### function getEnablesQueueFamilyCount

```cpp
uint32_t getEnablesQueueFamilyCount()
```


### function getCreateInfo

```cpp
std::vector< VkDeviceQueueCreateInfo > getCreateInfo()
```


### function getQueueFamily

```cpp
inline QueueFamily * getQueueFamily(
    uint32_t queueFamily
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000