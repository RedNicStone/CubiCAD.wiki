---
title: Allocator

---

# Allocator






`#include <AllocationHandler.h>`

Inherited by [StackAllocator](Classes/class_stack_allocator.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual [VirtualAllocation](Classes/class_virtual_allocation.md) * | **[makeAllocation](Classes/class_allocator.md#function-makeallocation)**(size_t size) |
| virtual | **[~Allocator](Classes/class_allocator.md#function-~allocator)**() =default |

## Public Functions Documentation

### function makeAllocation

```cpp
inline virtual VirtualAllocation * makeAllocation(
    size_t size
)
```


**Reimplemented by**: [StackAllocator::makeAllocation](Classes/class_stack_allocator.md#function-makeallocation)


### function ~Allocator

```cpp
virtual ~Allocator() =default
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000