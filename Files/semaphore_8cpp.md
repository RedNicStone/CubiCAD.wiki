---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/semaphore.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/semaphore.cpp






## Source code

```cpp
//
// Created by nic on 22/08/2021.
//

#include "semaphore.h"


Semaphore::Semaphore(Device *pDevice) : device(pDevice) {
    VkSemaphoreCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_SEMAPHORE_CREATE_INFO;

    vkCreateSemaphore(device->getHandle(), &createInfo, nullptr, &handle);
}
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
