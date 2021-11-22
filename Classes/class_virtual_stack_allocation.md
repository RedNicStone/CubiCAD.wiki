---
title: VirtualStackAllocation

---

# VirtualStackAllocation






`#include <AllocationHandler.h>`

Inherits from [VirtualAllocation](Classes/class_virtual_allocation.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[VirtualStackAllocation](Classes/class_virtual_stack_allocation.md#function-virtualstackallocation)**([StackAllocator](Classes/class_stack_allocator.md) * allocator, size_t size_, const std::vector< char * > & pages, uint8_t page_size) |
| virtual char * | **[getData](Classes/class_virtual_stack_allocation.md#function-getdata)**(size_t address) override |
| virtual void | **[resize](Classes/class_virtual_stack_allocation.md#function-resize)**(size_t newSize) override |

## Additional inherited members

**Public Functions inherited from [VirtualAllocation](Classes/class_virtual_allocation.md)**

|                | Name           |
| -------------- | -------------- |
| size_t | **[getSize](Classes/class_virtual_allocation.md#function-getsize)**() const |
| char * | **[operator+](Classes/class_virtual_allocation.md#function-operator+)**(size_t address) |
| | **[operator size_t](Classes/class_virtual_allocation.md#function-operator-size-t)**() const |
| virtual | **[~VirtualAllocation](Classes/class_virtual_allocation.md#function-~virtualallocation)**() =default |

**Protected Attributes inherited from [VirtualAllocation](Classes/class_virtual_allocation.md)**

|                | Name           |
| -------------- | -------------- |
| size_t | **[size](Classes/class_virtual_allocation.md#variable-size)**  |
| [Allocator](Classes/class_allocator.md) * | **[pAllocator](Classes/class_virtual_allocation.md#variable-pallocator)**  |


## Public Functions Documentation

### function VirtualStackAllocation

```cpp
VirtualStackAllocation(
    StackAllocator * allocator,
    size_t size_,
    const std::vector< char * > & pages,
    uint8_t page_size
)
```


### function getData

```cpp
virtual char * getData(
    size_t address
) override
```


**Reimplements**: [VirtualAllocation::getData](Classes/class_virtual_allocation.md#function-getdata)


### function resize

```cpp
virtual void resize(
    size_t newSize
) override
```


**Reimplements**: [VirtualAllocation::resize](Classes/class_virtual_allocation.md#function-resize)


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000