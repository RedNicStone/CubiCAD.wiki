---
title: CommandBuffer

---

# CommandBuffer






`#include <commandbuffer.h>`

Inherits from [VulkanClass< VkCommandBuffer >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[CommandBuffer](Classes/class_command_buffer.md#function-commandbuffer)**([CommandPool](Classes/class_command_pool.md) * pCommandPool, VkCommandBufferLevel level) |
| void | **[submitToQueue](Classes/class_command_buffer.md#function-submittoqueue)**(std::vector< [Semaphore](Classes/class_semaphore.md) * > & signalSemaphores, std::vector< VkPipelineStageFlags > waitStageMask, std::vector< [Semaphore](Classes/class_semaphore.md) * > & waitSemaphores, [Queue](Classes/class_queue.md) * queue, [Fence](Classes/class_fence.md) * triggerFence) |
| void | **[beginCommandBuffer](Classes/class_command_buffer.md#function-begincommandbuffer)**(VkCommandBufferUsageFlags flags =0) |
| void | **[resetCommandBuffer](Classes/class_command_buffer.md#function-resetcommandbuffer)**(VkCommandBufferResetFlags flags =0) |
| void | **[endCommandBuffer](Classes/class_command_buffer.md#function-endcommandbuffer)**() |
| void | **[beginRenderPass](Classes/class_command_buffer.md#function-beginrenderpass)**([RenderPass](Classes/class_render_pass.md) * renderPass, [FrameBuffer](Classes/class_frame_buffer.md) * frameBuffer, std::vector< VkClearValue > & clearValues, uint32_t frameIndex, VkExtent2D extend, VkOffset2D offset, bool secondary =false) |
| void | **[nextSubpass](Classes/class_command_buffer.md#function-nextsubpass)**(VkSubpassContents subpassContents =VK_SUBPASS_CONTENTS_INLINE) |
| void | **[endRenderPass](Classes/class_command_buffer.md#function-endrenderpass)**() |
| void | **[bindPipeline](Classes/class_command_buffer.md#function-bindpipeline)**([GraphicsPipeline](Classes/class_graphics_pipeline.md) * pipeline) |
| void | **[bindDescriptorSets](Classes/class_command_buffer.md#function-binddescriptorsets)**(std::vector< [DescriptorSet](Classes/class_descriptor_set.md) * > & descriptorSets, [PipelineLayout](Classes/class_pipeline_layout.md) * layout, VkPipelineBindPoint bindPoint, std::vector< uint32_t > & offsets) |
| void | **[bindDescriptorSets](Classes/class_command_buffer.md#function-binddescriptorsets)**(std::vector< [DescriptorSet](Classes/class_descriptor_set.md) * > & descriptorSets, [PipelineBase](Classes/class_pipeline_base.md) * pipeline, std::vector< uint32_t > & offsets) |
| void | **[bindVertexBuffer](Classes/class_command_buffer.md#function-bindvertexbuffer)**([Buffer](Classes/class_buffer.md) * buffer, uint32_t slot, VkDeviceSize offset =0) |
| void | **[bindIndexBuffer](Classes/class_command_buffer.md#function-bindindexbuffer)**([Buffer](Classes/class_buffer.md) * buffer, VkIndexType type, VkDeviceSize offset =0) |
| void | **[draw](Classes/class_command_buffer.md#function-draw)**(uint32_t vertexCount, uint32_t instanceCount =1, uint32_t firstVertex =0, uint32_t firstInstance =0) |
| void | **[drawIndexed](Classes/class_command_buffer.md#function-drawindexed)**(uint32_t indexCount, uint32_t instanceCount =0, uint32_t firstIndex =0, int32_t vertexOffset =0, uint32_t firstInstance =0) |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkCommandBuffer >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkCommandBuffer >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function CommandBuffer

```cpp
CommandBuffer(
    CommandPool * pCommandPool,
    VkCommandBufferLevel level
)
```


### function submitToQueue

```cpp
void submitToQueue(
    std::vector< Semaphore * > & signalSemaphores,
    std::vector< VkPipelineStageFlags > waitStageMask,
    std::vector< Semaphore * > & waitSemaphores,
    Queue * queue,
    Fence * triggerFence
)
```


### function beginCommandBuffer

```cpp
void beginCommandBuffer(
    VkCommandBufferUsageFlags flags =0
)
```


### function resetCommandBuffer

```cpp
void resetCommandBuffer(
    VkCommandBufferResetFlags flags =0
)
```


### function endCommandBuffer

```cpp
void endCommandBuffer()
```


### function beginRenderPass

```cpp
void beginRenderPass(
    RenderPass * renderPass,
    FrameBuffer * frameBuffer,
    std::vector< VkClearValue > & clearValues,
    uint32_t frameIndex,
    VkExtent2D extend,
    VkOffset2D offset,
    bool secondary =false
)
```


### function nextSubpass

```cpp
void nextSubpass(
    VkSubpassContents subpassContents =VK_SUBPASS_CONTENTS_INLINE
)
```


### function endRenderPass

```cpp
void endRenderPass()
```


### function bindPipeline

```cpp
void bindPipeline(
    GraphicsPipeline * pipeline
)
```


### function bindDescriptorSets

```cpp
void bindDescriptorSets(
    std::vector< DescriptorSet * > & descriptorSets,
    PipelineLayout * layout,
    VkPipelineBindPoint bindPoint,
    std::vector< uint32_t > & offsets
)
```


### function bindDescriptorSets

```cpp
void bindDescriptorSets(
    std::vector< DescriptorSet * > & descriptorSets,
    PipelineBase * pipeline,
    std::vector< uint32_t > & offsets
)
```


### function bindVertexBuffer

```cpp
void bindVertexBuffer(
    Buffer * buffer,
    uint32_t slot,
    VkDeviceSize offset =0
)
```


### function bindIndexBuffer

```cpp
void bindIndexBuffer(
    Buffer * buffer,
    VkIndexType type,
    VkDeviceSize offset =0
)
```


### function draw

```cpp
void draw(
    uint32_t vertexCount,
    uint32_t instanceCount =1,
    uint32_t firstVertex =0,
    uint32_t firstInstance =0
)
```


### function drawIndexed

```cpp
void drawIndexed(
    uint32_t indexCount,
    uint32_t instanceCount =0,
    uint32_t firstIndex =0,
    int32_t vertexOffset =0,
    uint32_t firstInstance =0
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000