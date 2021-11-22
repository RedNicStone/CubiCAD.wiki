---
title: FrameBuffer

---

# FrameBuffer






`#include <framebuffer.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[FrameBuffer](Classes/class_frame_buffer.md#function-framebuffer)**([Device](Classes/class_device.md) * device, [RenderPass](Classes/class_render_pass.md) * renderPass, VkExtent2D extent, std::vector< std::vector< [ImageView](Classes/class_image_view.md) >> & imageViews) |
| | **[FrameBuffer](Classes/class_frame_buffer.md#function-framebuffer)**([Device](Classes/class_device.md) * device, [RenderPass](Classes/class_render_pass.md) * renderPass, [SwapChain](Classes/class_swap_chain.md) * swapChain, std::vector< std::vector< [ImageView](Classes/class_image_view.md) >> & imageViews) |
| VkFramebuffer | **[getFramebuffer](Classes/class_frame_buffer.md#function-getframebuffer)**(uint32_t i) |
| | **[~FrameBuffer](Classes/class_frame_buffer.md#function-~framebuffer)**() |

## Public Functions Documentation

### function FrameBuffer

```cpp
FrameBuffer(
    Device * device,
    RenderPass * renderPass,
    VkExtent2D extent,
    std::vector< std::vector< ImageView >> & imageViews
)
```


### function FrameBuffer

```cpp
FrameBuffer(
    Device * device,
    RenderPass * renderPass,
    SwapChain * swapChain,
    std::vector< std::vector< ImageView >> & imageViews
)
```


### function getFramebuffer

```cpp
inline VkFramebuffer getFramebuffer(
    uint32_t i
)
```


### function ~FrameBuffer

```cpp
~FrameBuffer()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000