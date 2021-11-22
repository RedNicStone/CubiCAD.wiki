---
title: /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecOctreeBase.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecOctreeBase.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[VoxelCodecOctreeBase](Classes/class_voxel_codec_octree_base.md)**  |

## Types

|                | Name           |
| -------------- | -------------- |
| enum uint_fast8_t | **[OctreePosFlag](Files/_voxel_codec_octree_base_8h.md#enum-octreeposflag)** { OCTREE_POS_FLAG_TOP_FRONT_RIGHT = 0b00000001, OCTREE_POS_FLAG_TOP_FRONT_LEFT = 0b00000010, OCTREE_POS_FLAG_TOP_BACK_RIGHT = 0b00000100, OCTREE_POS_FLAG_TOP_BACK_LEFT = 0b00001000, OCTREE_POS_FLAG_BACK_FRONT_RIGHT = 0b00010000, OCTREE_POS_FLAG_BACK_FRONT_LEFT = 0b00100000, OCTREE_POS_FLAG_BACK_BACK_RIGHT = 0b01000000, OCTREE_POS_FLAG_BACK_BACK_LEFT = 0b10000000} |
| enum uint_fast8_t | **[OctreePos](Files/_voxel_codec_octree_base_8h.md#enum-octreepos)** { OCTREE_POS_TOP_FRONT_RIGHT = 0b000, OCTREE_POS_TOP_FRONT_LEFT = 0b001, OCTREE_POS_TOP_BACK_RIGHT = 0b010, OCTREE_POS_TOP_BACK_LEFT = 0b011, OCTREE_POS_BACK_FRONT_RIGHT = 0b100, OCTREE_POS_BACK_FRONT_LEFT = 0b101, OCTREE_POS_BACK_BACK_RIGHT = 0b110, OCTREE_POS_BACK_BACK_LEFT = 0b111} |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_VOXELCODECOCTREEBASE_H_](Files/_voxel_codec_octree_base_8h.md#define-cubicad-voxelcodecoctreebase-h-)**  |

## Types Documentation

### enum OctreePosFlag

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OCTREE_POS_FLAG_TOP_FRONT_RIGHT | 0b00000001| positions of a octree as bitmask   |
| OCTREE_POS_FLAG_TOP_FRONT_LEFT | 0b00000010|   |
| OCTREE_POS_FLAG_TOP_BACK_RIGHT | 0b00000100|   |
| OCTREE_POS_FLAG_TOP_BACK_LEFT | 0b00001000|   |
| OCTREE_POS_FLAG_BACK_FRONT_RIGHT | 0b00010000|   |
| OCTREE_POS_FLAG_BACK_FRONT_LEFT | 0b00100000|   |
| OCTREE_POS_FLAG_BACK_BACK_RIGHT | 0b01000000|   |
| OCTREE_POS_FLAG_BACK_BACK_LEFT | 0b10000000|   |




### enum OctreePos

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| OCTREE_POS_TOP_FRONT_RIGHT | 0b000| positions of a octree as morton code   |
| OCTREE_POS_TOP_FRONT_LEFT | 0b001|   |
| OCTREE_POS_TOP_BACK_RIGHT | 0b010|   |
| OCTREE_POS_TOP_BACK_LEFT | 0b011|   |
| OCTREE_POS_BACK_FRONT_RIGHT | 0b100|   |
| OCTREE_POS_BACK_FRONT_LEFT | 0b101|   |
| OCTREE_POS_BACK_BACK_RIGHT | 0b110|   |
| OCTREE_POS_BACK_BACK_LEFT | 0b111|   |







## Macros Documentation

### define CUBICAD_VOXELCODECOCTREEBASE_H_

```cpp
#define CUBICAD_VOXELCODECOCTREEBASE_H_ 
```


## Source code

```cpp
//
// Created by nic on 18/10/2021.
//

#pragma once

#ifndef CUBICAD_VOXELCODECOCTREEBASE_H_
#define CUBICAD_VOXELCODECOCTREEBASE_H_

#include <stack>

#include "VoxelUtils.h"
#include "VoxelCodecBase.h"
#include "VoxelFragmentTypes.h"


enum OctreePosFlag : uint_fast8_t {                 
    OCTREE_POS_FLAG_TOP_FRONT_RIGHT     = 0b00000001,
    OCTREE_POS_FLAG_TOP_FRONT_LEFT      = 0b00000010,
    OCTREE_POS_FLAG_TOP_BACK_RIGHT      = 0b00000100,
    OCTREE_POS_FLAG_TOP_BACK_LEFT       = 0b00001000,
    OCTREE_POS_FLAG_BACK_FRONT_RIGHT    = 0b00010000,
    OCTREE_POS_FLAG_BACK_FRONT_LEFT     = 0b00100000,
    OCTREE_POS_FLAG_BACK_BACK_RIGHT     = 0b01000000,
    OCTREE_POS_FLAG_BACK_BACK_LEFT      = 0b10000000,
};

enum OctreePos : uint_fast8_t {                     
    OCTREE_POS_TOP_FRONT_RIGHT          = 0b000,
    OCTREE_POS_TOP_FRONT_LEFT           = 0b001,
    OCTREE_POS_TOP_BACK_RIGHT           = 0b010,
    OCTREE_POS_TOP_BACK_LEFT            = 0b011,
    OCTREE_POS_BACK_FRONT_RIGHT         = 0b100,
    OCTREE_POS_BACK_FRONT_LEFT          = 0b101,
    OCTREE_POS_BACK_BACK_RIGHT          = 0b110,
    OCTREE_POS_BACK_BACK_LEFT           = 0b111,
};

template<typename ...Types>
class VoxelCodecOctreeBase : public VoxelCodecBase {
  private:
    const static size_v MEMORY_REALLOCATION_TRIGGER = 0x7FFF8;  

    const static float  MEMORY_REALLOCATION_FACTOR  = 1.5;      

    const static size_v MEMORY_INITIAL_ALLOCATION   = 0x7FFFF8; 

  protected:
    struct NodeStackElement {                       
        void*                       nodePtr           ;     
        OctreePos                   nodePos           ;     
        // previous one
    };

    size_v                          actualSize      {};

    std::stack<NodeStackElement>    nodeStack       {};     

    void            expandAllocation()                ;

  public:
    size_n          getDepth()                      { return nodeStack.size();          }   
    OctreePos       getPos()                        { return nodeStack.top().nodePos;   }   

    virtual bool    isLeaf()                        {};     
    virtual bool    holdsData()                     {};     

    virtual void    enterNode(OctreePos pos)        {};     
    virtual void    leaveNode()                     {};     

    virtual void    makeNode(OctreePos pos)         {};     

    ~VoxelCodecOctreeBase()         override = default;     
};

template<typename... Types>
void VoxelCodecOctreeBase<Types...>::expandAllocation() {
    if (actualSize > size - (VoxelFragment<Types...>::getTotalFragmentSize() - MEMORY_REALLOCATION_TRIGGER)) {
        allocationHandler.
    }
}

#endif //CUBICAD_VOXELCODECOCTREEBASE_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:10 +0000
