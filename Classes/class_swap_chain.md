---
title: SwapChain

---

# SwapChain






`#include <swapchain.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[SwapChain](Classes/class_swap_chain.md#function-swapchain)**([Device](Classes/class_device.md) * pDevice, [Window](Classes/class_window.md) * pWindow, [Queue](Classes/class_queue.md) * pQueue, uint32_t imageCount_v, std::vector< uint32_t > & accessingQueues) |
| VkSurfaceCapabilitiesKHR | **[querySurfaceCapabilities](Classes/class_swap_chain.md#function-querysurfacecapabilities)**(VkPhysicalDevice * physicalDevice) |
| std::vector< VkSurfaceFormatKHR > | **[querySurfaceFormats](Classes/class_swap_chain.md#function-querysurfaceformats)**(VkPhysicalDevice * physicalDevice) |
| std::vector< VkPresentModeKHR > | **[queryPresentModes](Classes/class_swap_chain.md#function-querypresentmodes)**(VkPhysicalDevice * physicalDevice) |
| VkFormat | **[getFormat](Classes/class_swap_chain.md#function-getformat)**() |
| VkImage | **[getSwapChainImage](Classes/class_swap_chain.md#function-getswapchainimage)**(uint32_t i) |
| VkImageView | **[getSwapChainImageView](Classes/class_swap_chain.md#function-getswapchainimageview)**(uint32_t i) |
| VkExtent2D | **[getSwapExtent](Classes/class_swap_chain.md#function-getswapextent)**() |
| uint32_t | **[getImageCount](Classes/class_swap_chain.md#function-getimagecount)**() const |
| uint32_t | **[getCurrentFrame](Classes/class_swap_chain.md#function-getcurrentframe)**() const |
| uint32_t | **[getCurrentImageIndex](Classes/class_swap_chain.md#function-getcurrentimageindex)**() const |
| std::vector< [Semaphore](Classes/class_semaphore.md) * > | **[getRenderSignalSemaphores](Classes/class_swap_chain.md#function-getrendersignalsemaphores)**() |
| std::vector< [Semaphore](Classes/class_semaphore.md) * > | **[getRenderWaitSemaphores](Classes/class_swap_chain.md#function-getrenderwaitsemaphores)**() |
| [Fence](Classes/class_fence.md) * | **[getPresentFence](Classes/class_swap_chain.md#function-getpresentfence)**() |
| | **[~SwapChain](Classes/class_swap_chain.md#function-~swapchain)**() |

## Public Functions Documentation

### function SwapChain

```cpp
SwapChain(
    Device * pDevice,
    Window * pWindow,
    Queue * pQueue,
    uint32_t imageCount_v,
    std::vector< uint32_t > & accessingQueues
)
```


### function querySurfaceCapabilities

```cpp
VkSurfaceCapabilitiesKHR querySurfaceCapabilities(
    VkPhysicalDevice * physicalDevice
)
```


### function querySurfaceFormats

```cpp
std::vector< VkSurfaceFormatKHR > querySurfaceFormats(
    VkPhysicalDevice * physicalDevice
)
```


### function queryPresentModes

```cpp
std::vector< VkPresentModeKHR > queryPresentModes(
    VkPhysicalDevice * physicalDevice
)
```


### function getFormat

```cpp
inline VkFormat getFormat()
```


### function getSwapChainImage

```cpp
inline VkImage getSwapChainImage(
    uint32_t i
)
```


### function getSwapChainImageView

```cpp
inline VkImageView getSwapChainImageView(
    uint32_t i
)
```


### function getSwapExtent

```cpp
VkExtent2D getSwapExtent()
```


### function getImageCount

```cpp
inline uint32_t getImageCount() const
```


### function getCurrentFrame

```cpp
inline uint32_t getCurrentFrame() const
```


### function getCurrentImageIndex

```cpp
inline uint32_t getCurrentImageIndex() const
```


### function getRenderSignalSemaphores

```cpp
inline std::vector< Semaphore * > getRenderSignalSemaphores()
```


### function getRenderWaitSemaphores

```cpp
inline std::vector< Semaphore * > getRenderWaitSemaphores()
```


### function getPresentFence

```cpp
inline Fence * getPresentFence()
```


### function ~SwapChain

```cpp
~SwapChain()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000