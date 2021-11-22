---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/eventbus.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/eventbus.cpp



## Attributes

|                | Name           |
| -------------- | -------------- |
| [RenderBus](Classes/class_render_bus.md) | **[publicRenderBus](Files/eventbus_8cpp.md#variable-publicrenderbus)**  |



## Attributes Documentation

### variable publicRenderBus

```cpp
RenderBus publicRenderBus = RenderBus();
```



## Source code

```cpp
//
// Created by nic on 13/08/2021.
//

#include "eventbus.h"


void RenderBus::runRenderLoop(Device *device) {
    eventBus->postpone(PreRenderAcquireFrameEvent{{device}});
    eventBus->process();
    eventBus->postpone(PreRenderUpdateBuffersEvent{{device}});
    eventBus->process();
    eventBus->postpone(PreRenderResizeEvent{{device}});
    eventBus->process();
    eventBus->postpone(RenderSubmitQueueEvent{{device}});
    eventBus->process();
    eventBus->postpone(PostRenderSubmitQueueEvent{{device}});
    eventBus->process();
    eventBus->postpone(PostRenderPresentImageEvent{{device}});
    eventBus->process();
    eventBus->postpone(PostRenderRecreateEvent{{device}});
    eventBus->process();
}

RenderBus::RenderBus() {
    eventBus = std::make_shared<dexode::EventBus>();

    dexode::EventBus::Listener listener = dexode::EventBus::Listener{eventBus};

    listener.listen<PreRenderResizeEvent>([this](const auto &event) { std::cout << "test"; });
}

RenderBus publicRenderBus = RenderBus();
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
