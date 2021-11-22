---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pushconstant.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pushconstant.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[PushConstantRange](Classes/class_push_constant_range.md)**  |




## Source code

```cpp
//
// Created by nic on 29/05/2021.
//

#ifndef CUBICAD_RENDER_VULKAN_PUSHCONSTANT_H_
#define CUBICAD_RENDER_VULKAN_PUSHCONSTANT_H_

#include <vulkan/vulkan.h>

#include "vulkanclass.h"


class PushConstantRange : public VulkanClass<VkPushConstantRange> {
  public:
    template<class type>
    PushConstantRange();
};

#endif //CUBICAD_RENDER_VULKAN_PUSHCONSTANT_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
