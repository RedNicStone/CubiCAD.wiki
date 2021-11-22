---
title: VirtualAllocation

---

# VirtualAllocation






`#include <AllocationHandler.h>`

Inherited by [VirtualStackAllocation](Classes/class_virtual_stack_allocation.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| size_t | **[getSize](Classes/class_virtual_allocation.md#function-getsize)**() const |
| virtual char * | **[getData](Classes/class_virtual_allocation.md#function-getdata)**(size_t address) |
| virtual void | **[resize](Classes/class_virtual_allocation.md#function-resize)**(size_t newSize) |
| char * | **[operator+](Classes/class_virtual_allocation.md#function-operator+)**(size_t address) |
| | **[operator size_t](Classes/class_virtual_allocation.md#function-operator-size-t)**() const |
| virtual | **[~VirtualAllocation](Classes/class_virtual_allocation.md#function-~virtualallocation)**() =default |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| size_t | **[size](Classes/class_virtual_allocation.md#variable-size)**  |
| [Allocator](Classes/class_allocator.md) * | **[pAllocator](Classes/class_virtual_allocation.md#variable-pallocator)**  |

## Public Functions Documentation

### function getSize

```cpp
inline size_t getSize() const
```


### function getData

```cpp
inline virtual char * getData(
    size_t address
)
```


**Reimplemented by**: [VirtualStackAllocation::getData](Classes/class_virtual_stack_allocation.md#function-getdata)


### function resize

```cpp
inline virtual void resize(
    size_t newSize
)
```


**Reimplemented by**: [VirtualStackAllocation::resize](Classes/class_virtual_stack_allocation.md#function-resize)


### function operator+

```cpp
inline char * operator+(
    size_t address
)
```


### function operator size_t

```cpp
inline explicit operator size_t() const
```


### function ~VirtualAllocation

```cpp
virtual ~VirtualAllocation() =default
```


## Protected Attributes Documentation

### variable size

```cpp
size_t size {};
```


### variable pAllocator

```cpp
Allocator * pAllocator {};
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000