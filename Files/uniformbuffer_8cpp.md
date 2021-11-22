---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/uniformbuffer.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/uniformbuffer.cpp






## Source code

```cpp
//
// Created by nic on 25/09/2021.
//

#include "uniformbuffer.h"



template<class type>
void UniformBuffer<type>::updateBufferContents() {
    void* mapDst = buffer.map();
    memcpy(mapDst, &data, sizeof(type));
    buffer.unmap();
}
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
