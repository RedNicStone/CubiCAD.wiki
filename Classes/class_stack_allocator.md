---
title: StackAllocator

---

# StackAllocator






`#include <AllocationHandler.h>`

Inherits from [Allocator](Classes/class_allocator.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[StackAllocator](Classes/class_stack_allocator.md#function-stackallocator)**(uint8_t page_size) |
| virtual [VirtualStackAllocation](Classes/class_virtual_stack_allocation.md) * | **[makeAllocation](Classes/class_stack_allocator.md#function-makeallocation)**(size_t size) override |
| std::vector< char * > | **[findOrCreatePages](Classes/class_stack_allocator.md#function-findorcreatepages)**(size_t numberOfPages) |
| | **[~StackAllocator](Classes/class_stack_allocator.md#function-~stackallocator)**() override |

## Additional inherited members

**Public Functions inherited from [Allocator](Classes/class_allocator.md)**

|                | Name           |
| -------------- | -------------- |
| virtual | **[~Allocator](Classes/class_allocator.md#function-~allocator)**() =default |


## Public Functions Documentation

### function StackAllocator

```cpp
explicit StackAllocator(
    uint8_t page_size
)
```


### function makeAllocation

```cpp
virtual VirtualStackAllocation * makeAllocation(
    size_t size
) override
```


**Reimplements**: [Allocator::makeAllocation](Classes/class_allocator.md#function-makeallocation)


### function findOrCreatePages

```cpp
std::vector< char * > findOrCreatePages(
    size_t numberOfPages
)
```


### function ~StackAllocator

```cpp
~StackAllocator() override
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000