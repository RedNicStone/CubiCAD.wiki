---
title: DescriptorSet

---

# DescriptorSet






`#include <descriptorset.h>`

Inherits from [VulkanClass< VkDescriptorSet >](Classes/class_vulkan_class.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[DescriptorSet](Classes/class_descriptor_set.md#function-descriptorset)**([DescriptorSetLayout](Classes/class_descriptor_set_layout.md) * pLayout, [DescriptorPool](Classes/class_descriptor_pool.md) * pPool) |
| template <class type \> <br>void | **[updateUniformBuffer](Classes/class_descriptor_set.md#function-updateuniformbuffer)**([UniformBuffer](Classes/class_uniform_buffer.md)< type > * buffer, uint32_t binding, VkDeviceSize offset =0, uint32_t arrayElement =0) |
| void | **[updateStorageBuffer](Classes/class_descriptor_set.md#function-updatestoragebuffer)**([Buffer](Classes/class_buffer.md) * buffer, uint32_t binding, uint32_t arrayElement =0, VkDeviceSize offset =0, VkDeviceSize range =VK_WHOLE_SIZE) |
| void | **[updateStorageImage](Classes/class_descriptor_set.md#function-updatestorageimage)**([ImageView](Classes/class_image_view.md) * imageView, uint32_t binding, uint32_t arrayElement =0) |
| [Device](Classes/class_device.md) * | **[getDevice](Classes/class_descriptor_set.md#function-getdevice)**() |
| [DescriptorPool](Classes/class_descriptor_pool.md) * | **[getPool](Classes/class_descriptor_set.md#function-getpool)**() |
| [DescriptorSetLayout](Classes/class_descriptor_set_layout.md) * | **[getLayout](Classes/class_descriptor_set.md#function-getlayout)**() |
| | **[~DescriptorSet](Classes/class_descriptor_set.md#function-~descriptorset)**() |

## Additional inherited members

**Public Functions inherited from [VulkanClass< VkDescriptorSet >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[getHandle](Classes/class_vulkan_class.md#function-gethandle)**() const |
| T * | **[getHandlePtr](Classes/class_vulkan_class.md#function-gethandleptr)**() |

**Protected Attributes inherited from [VulkanClass< VkDescriptorSet >](Classes/class_vulkan_class.md)**

|                | Name           |
| -------------- | -------------- |
| T | **[handle](Classes/class_vulkan_class.md#variable-handle)**  |


## Public Functions Documentation

### function DescriptorSet

```cpp
DescriptorSet(
    DescriptorSetLayout * pLayout,
    DescriptorPool * pPool
)
```


### function updateUniformBuffer

```cpp
template <class type >
inline void updateUniformBuffer(
    UniformBuffer< type > * buffer,
    uint32_t binding,
    VkDeviceSize offset =0,
    uint32_t arrayElement =0
)
```


### function updateStorageBuffer

```cpp
void updateStorageBuffer(
    Buffer * buffer,
    uint32_t binding,
    uint32_t arrayElement =0,
    VkDeviceSize offset =0,
    VkDeviceSize range =VK_WHOLE_SIZE
)
```


### function updateStorageImage

```cpp
void updateStorageImage(
    ImageView * imageView,
    uint32_t binding,
    uint32_t arrayElement =0
)
```


### function getDevice

```cpp
inline Device * getDevice()
```


### function getPool

```cpp
inline DescriptorPool * getPool()
```


### function getLayout

```cpp
inline DescriptorSetLayout * getLayout()
```


### function ~DescriptorSet

```cpp
~DescriptorSet()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000