---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/eventbus.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/eventbus.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[RenderEvent](Classes/struct_render_event.md)**  |
| struct | **[PreRenderAcquireFrameEvent](Classes/struct_pre_render_acquire_frame_event.md)**  |
| struct | **[PreRenderUpdateBuffersEvent](Classes/struct_pre_render_update_buffers_event.md)**  |
| struct | **[PreRenderResizeEvent](Classes/struct_pre_render_resize_event.md)**  |
| struct | **[RenderSubmitQueueEvent](Classes/struct_render_submit_queue_event.md)**  |
| struct | **[PostRenderSubmitQueueEvent](Classes/struct_post_render_submit_queue_event.md)**  |
| struct | **[PostRenderPresentImageEvent](Classes/struct_post_render_present_image_event.md)**  |
| struct | **[PostRenderRecreateEvent](Classes/struct_post_render_recreate_event.md)**  |
| class | **[RenderBus](Classes/class_render_bus.md)**  |

## Attributes

|                | Name           |
| -------------- | -------------- |
| [RenderBus](Classes/class_render_bus.md) | **[publicRenderBus](Files/eventbus_8h.md#variable-publicrenderbus)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_EVENTBUS_H](Files/eventbus_8h.md#define-cubicad-eventbus-h)**  |



## Attributes Documentation

### variable publicRenderBus

```cpp
RenderBus publicRenderBus;
```



## Macros Documentation

### define CUBICAD_EVENTBUS_H

```cpp
#define CUBICAD_EVENTBUS_H 
```


## Source code

```cpp
//
// Created by nic on 13/08/2021.
//

#pragma once

#ifndef CUBICAD_EVENTBUS_H
#define CUBICAD_EVENTBUS_H

#include <dexode/EventBus.hpp>

#include "vulkan/device.h"  //todo make device independent


struct RenderEvent {
    Device *device;
};

struct PreRenderAcquireFrameEvent : public RenderEvent {};
struct PreRenderUpdateBuffersEvent : public RenderEvent {};
struct PreRenderResizeEvent : public RenderEvent {};
struct RenderSubmitQueueEvent : public RenderEvent {};
struct PostRenderSubmitQueueEvent : public RenderEvent {};
struct PostRenderPresentImageEvent : public RenderEvent {};
struct PostRenderRecreateEvent : public RenderEvent {};

class RenderBus {
  private:
    std::shared_ptr<dexode::EventBus> eventBus;

  public:
    RenderBus();

    void runRenderLoop(Device *device);

    std::shared_ptr<dexode::EventBus> getBus() { return eventBus; }
};

extern RenderBus publicRenderBus;

#endif //CUBICAD_EVENTBUS_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
