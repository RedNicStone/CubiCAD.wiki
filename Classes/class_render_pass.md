---
title: RenderPass

---

# RenderPass






`#include <renderpass.h>`

Inherits from [VulkanClass< VkRenderPass >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[RenderPass](Classes/class_render_pass.md#function-renderpass)**([Device](Classes/class_device.md) * pDevice) |
| [Device](Classes/class_device.md) & | **[getDevice](Classes/class_render_pass.md#function-getdevice)**() |
| uint32_t | **[submitImageAttachment](Classes/class_render_pass.md#function-submitimageattachment)**(VkFormat format, VkSampleCountFlagBits sampleCount, VkAttachmentLoadOp loadOp, VkAttachmentStoreOp storeOp, VkAttachmentLoadOp stencilLoadOp, VkAttachmentStoreOp stencilStoreOp, VkImageLayout initialLayout, VkImageLayout finalLayout) |
| uint32_t | **[submitSwapChainAttachment](Classes/class_render_pass.md#function-submitswapchainattachment)**([SwapChain](Classes/class_swap_chain.md) * swapChain, bool clearImage) |
| uint32_t | **[submitSubpass](Classes/class_render_pass.md#function-submitsubpass)**(VkPipelineBindPoint bindPoint, std::vector< VkAttachmentReference > & colorAttachments, VkAttachmentReference * depthAttachment, VkPipelineStageFlags stage) |
| void | **[submitDependency](Classes/class_render_pass.md#function-submitdependency)**(uint32_t src, uint32_t dst, VkAccessFlags srcAccess, VkAccessFlags dstAccess) |
| void | **[build](Classes/class_render_pass.md#function-build)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkRenderPass >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkRenderPass >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function RenderPass

```cpp
inline explicit RenderPass(
    Device * pDevice
)
```


### function getDevice

```cpp
inline Device & getDevice()
```


### function submitImageAttachment

```cpp
uint32_t submitImageAttachment(
    VkFormat format,
    VkSampleCountFlagBits sampleCount,
    VkAttachmentLoadOp loadOp,
    VkAttachmentStoreOp storeOp,
    VkAttachmentLoadOp stencilLoadOp,
    VkAttachmentStoreOp stencilStoreOp,
    VkImageLayout initialLayout,
    VkImageLayout finalLayout
)
```


### function submitSwapChainAttachment

```cpp
uint32_t submitSwapChainAttachment(
    SwapChain * swapChain,
    bool clearImage
)
```


### function submitSubpass

```cpp
uint32_t submitSubpass(
    VkPipelineBindPoint bindPoint,
    std::vector< VkAttachmentReference > & colorAttachments,
    VkAttachmentReference * depthAttachment,
    VkPipelineStageFlags stage
)
```


### function submitDependency

```cpp
void submitDependency(
    uint32_t src,
    uint32_t dst,
    VkAccessFlags srcAccess,
    VkAccessFlags dstAccess
)
```


### function build

```cpp
void build()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000