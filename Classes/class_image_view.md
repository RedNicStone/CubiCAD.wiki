---
title: ImageView

---

# ImageView






`#include <imageview.h>`

Inherits from [VulkanClass< VkImageView >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[ImageView](Classes/class_image_view.md#function-imageview)**([Image](Classes/class_image.md) * pImage, VkImageViewType viewType, VkImageSubresourceRange & subresourceRange) |
| | **[ImageView](Classes/class_image_view.md#function-imageview)**([Image](Classes/class_image.md) * pImage, VkImageViewType viewType, VkImageAspectFlags aspectFlags) |
| [Image](Classes/class_image.md) & | **[getImage](Classes/class_image_view.md#function-getimage)**() |
| | **[~ImageView](Classes/class_image_view.md#function-~imageview)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkImageView >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkImageView >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function ImageView

```cpp
ImageView(
    Image * pImage,
    VkImageViewType viewType,
    VkImageSubresourceRange & subresourceRange
)
```


### function ImageView

```cpp
ImageView(
    Image * pImage,
    VkImageViewType viewType,
    VkImageAspectFlags aspectFlags
)
```


### function getImage

```cpp
inline Image & getImage()
```


### function ~ImageView

```cpp
~ImageView()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000