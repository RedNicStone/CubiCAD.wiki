---
title: BufferView

---

# BufferView






`#include <bufferview.h>`

Inherits from [VulkanClass< VkBufferView >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[BufferView](Classes/class_buffer_view.md#function-bufferview)**([Buffer](Classes/class_buffer.md) * pBuffer, VkFormat viewFormat, VkDeviceSize offset, VkDeviceSize range) |
| | **[BufferView](Classes/class_buffer_view.md#function-bufferview)**([Buffer](Classes/class_buffer.md) * pBuffer, VkFormat viewFormat) |
| [Buffer](Classes/class_buffer.md) & | **[getBuffer](Classes/class_buffer_view.md#function-getbuffer)**() |
| | **[~BufferView](Classes/class_buffer_view.md#function-~bufferview)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkBufferView >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkBufferView >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function BufferView

```cpp
BufferView(
    Buffer * pBuffer,
    VkFormat viewFormat,
    VkDeviceSize offset,
    VkDeviceSize range
)
```


### function BufferView

```cpp
BufferView(
    Buffer * pBuffer,
    VkFormat viewFormat
)
```


### function getBuffer

```cpp
inline Buffer & getBuffer()
```


### function ~BufferView

```cpp
~BufferView()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000