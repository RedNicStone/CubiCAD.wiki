---
title: Image

---

# Image






`#include <image.h>`

Inherits from [VulkanClass< VkImage >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[Image](Classes/class_image.md#function-image)**([Device](Classes/class_device.md) * device_, VmaMemoryUsage memoryUsage, VkMemoryPropertyFlags preferredFlags, VkImageCreateInfo & createInfo, std::vector< uint32_t > & accessingQueues) |
| | **[Image](Classes/class_image.md#function-image)**([Device](Classes/class_device.md) * device_, const VkExtent2D & size, uint32_t mip_level, VkFormat format, VkImageUsageFlags usage, std::vector< uint32_t > & accessingQueues) |
| [ImageView](Classes/class_image_view.md) | **[createImageView](Classes/class_image.md#function-createimageview)**(VkImageViewType viewType, VkImageSubresourceRange subresourceRange) |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_image.md#function-getdevice)**() const |
| const VkExtent3D & | **[getExtent](Classes/class_image.md#function-getextent)**() const |
| VkImageType | **[getType](Classes/class_image.md#function-gettype)**() const |
| VkFormat | **[getFormat](Classes/class_image.md#function-getformat)**() const |
| uint32_t | **[getMipLevels](Classes/class_image.md#function-getmiplevels)**() const |
| uint32_t | **[getArrayLayers](Classes/class_image.md#function-getarraylayers)**() const |
| | **[~Image](Classes/class_image.md#function-~image)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkImage >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkImage >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function Image

```cpp
Image(
    Device * device_,
    VmaMemoryUsage memoryUsage,
    VkMemoryPropertyFlags preferredFlags,
    VkImageCreateInfo & createInfo,
    std::vector< uint32_t > & accessingQueues
)
```


### function Image

```cpp
Image(
    Device * device_,
    const VkExtent2D & size,
    uint32_t mip_level,
    VkFormat format,
    VkImageUsageFlags usage,
    std::vector< uint32_t > & accessingQueues
)
```


### function createImageView

```cpp
ImageView createImageView(
    VkImageViewType viewType,
    VkImageSubresourceRange subresourceRange
)
```


### function getDevice

```cpp
inline Device & getDevice() const
```


### function getExtent

```cpp
inline const VkExtent3D & getExtent() const
```


### function getType

```cpp
inline VkImageType getType() const
```


### function getFormat

```cpp
inline VkFormat getFormat() const
```


### function getMipLevels

```cpp
inline uint32_t getMipLevels() const
```


### function getArrayLayers

```cpp
inline uint32_t getArrayLayers() const
```


### function ~Image

```cpp
~Image()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000