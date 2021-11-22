---
title: UniformBuffer

---

# UniformBuffer



 [More...](#detailed-description)


`#include <uniformbuffer.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[UniformBuffer](Classes/class_uniform_buffer.md#function-uniformbuffer)**([Device](Classes/class_device.md) * pDevice, [Queue](Classes/class_queue.md) * pTransferQueue) |
| void | **[updateBufferContents](Classes/class_uniform_buffer.md#function-updatebuffercontents)**() |
| type * | **[getDataHandle](Classes/class_uniform_buffer.md#function-getdatahandle)**() |
| [Buffer](Classes/class_buffer.md) * | **[getBuffer](Classes/class_uniform_buffer.md#function-getbuffer)**() |
| [Device](Classes/class_device.md) * | **[getDevice](Classes/class_uniform_buffer.md#function-getdevice)**() |
| [Queue](Classes/class_queue.md) * | **[getTransferQueue](Classes/class_uniform_buffer.md#function-gettransferqueue)**() |

## Detailed Description

```cpp
template <class type >
class UniformBuffer;
```

## Public Functions Documentation

### function UniformBuffer

```cpp
inline UniformBuffer(
    Device * pDevice,
    Queue * pTransferQueue
)
```


### function updateBufferContents

```cpp
void updateBufferContents()
```


### function getDataHandle

```cpp
inline type * getDataHandle()
```


### function getBuffer

```cpp
inline Buffer * getBuffer()
```


### function getDevice

```cpp
inline Device * getDevice()
```


### function getTransferQueue

```cpp
inline Queue * getTransferQueue()
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000