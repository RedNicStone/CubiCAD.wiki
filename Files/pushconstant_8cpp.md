---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pushconstant.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/pushconstant.cpp






## Source code

```cpp
//
// Created by nic on 29/05/2021.
//

#include "pushconstant.h"


template<class type>
PushConstantRange::PushConstantRange() {
    static_assert(sizeof(type) % 4 == 0);
    handle.size = sizeof(type);
    handle.offset = 0;
}
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
