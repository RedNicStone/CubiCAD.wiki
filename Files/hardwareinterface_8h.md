---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/hardwareinterface.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/hardwareinterface.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[HardwareInterface](Classes/class_hardware_interface.md)**  |




## Source code

```cpp
//
// Created by nic on 08/03/2021.
//

#ifndef CUBICAD_HARDWAREINTERFACE_H
#define CUBICAD_HARDWAREINTERFACE_H

#include <vulkan/vulkan.h>

#include <vector>


class HardwareInterface {
    std::vector<VkPhysicalDevice> listPhysicalDevices();
};

#endif //CUBICAD_HARDWAREINTERFACE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
