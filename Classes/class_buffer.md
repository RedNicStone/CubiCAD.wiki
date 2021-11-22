---
title: Buffer

---

# Buffer






`#include <buffer.h>`

Inherits from [VulkanClass< VkBuffer >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Buffer](Classes/class_buffer.md#function-buffer)**([Device](Classes/class_device.md) * device_, VkDeviceSize size, VmaMemoryUsage memoryUsage, VkMemoryPropertyFlags preferredFlags, VkBufferUsageFlagBits bufferUsage, std::vector< uint32_t > accessingQueues) |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_buffer.md#function-getdevice)**() const |
| VkDeviceSize | **[getSize](Classes/class_buffer.md#function-getsize)**() const |
| void * | **[map](Classes/class_buffer.md#function-map)**() |
| void | **[unmap](Classes/class_buffer.md#function-unmap)**() |
| | **[~Buffer](Classes/class_buffer.md#function-~buffer)**() |
| [Buffer](Classes/class_buffer.md) | **[createHostStagingBuffer](Classes/class_buffer.md#function-createhoststagingbuffer)**([Device](Classes/class_device.md) * device_, VkDeviceSize size, std::vector< uint32_t > & accessingQueues) |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkBuffer >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkBuffer >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Buffer

```cpp
Buffer(
    Device * device_,
    VkDeviceSize size,
    VmaMemoryUsage memoryUsage,
    VkMemoryPropertyFlags preferredFlags,
    VkBufferUsageFlagBits bufferUsage,
    std::vector< uint32_t > accessingQueues
)
```


### function getDevice

```cpp
inline Device & getDevice() const
```


### function getSize

```cpp
inline VkDeviceSize getSize() const
```


### function map

```cpp
void * map()
```


### function unmap

```cpp
void unmap()
```


### function ~Buffer

```cpp
~Buffer()
```


### function createHostStagingBuffer

```cpp
static Buffer createHostStagingBuffer(
    Device * device_,
    VkDeviceSize size,
    std::vector< uint32_t > & accessingQueues
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000