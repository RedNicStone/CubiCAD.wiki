---
title: /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecBase.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecBase.h



## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **[VoxelRegion](Classes/struct_voxel_region.md)**  |
| struct | **[VoxelPosition](Classes/struct_voxel_position.md)**  |
| class | **[VoxelCodecBase](Classes/class_voxel_codec_base.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_VOXELCODECBASE_H_](Files/_voxel_codec_base_8h.md#define-cubicad-voxelcodecbase-h-)**  |




## Macros Documentation

### define CUBICAD_VOXELCODECBASE_H_

```cpp
#define CUBICAD_VOXELCODECBASE_H_ 
```


## Source code

```cpp
//
// Created by nic on 04/10/2021.
//

#pragma once

#ifndef CUBICAD_VOXELCODECBASE_H_
#define CUBICAD_VOXELCODECBASE_H_

#include <memory>

#include "VoxelUtils.h"
#include "AllocationHandler.h"


struct VoxelRegion {    
    size_n x;             
    size_n y;             
    size_n z;             
};

struct VoxelPosition {    
    size_n x;             
    size_n y;             
    size_n z;             
};

class VoxelCodecBase {  
  protected:
    VoxelRegion         allocationSize                  {};     
    AllocationHandler * allocationHandler               {};     

    void *              allocationPtr                   {};     
    size_v              size                            {};     

    void *              readWritePtr                    {};     
    size_v              voxelIndex                      {};     

  public:
    void *              getDataPtr()                    { return allocationPtr;  }  
    void *              getReadWritePtr()               { return readWritePtr;   }  

    [[nodiscard]]
    size_v              getCurrentVoxelIndex() const    { return voxelIndex;     }  

    virtual void        skipVoxel()                     {};     
    virtual void        skipVoxels(size_v count)        {};     
    virtual void        jumpToVoxel(size_v index)       {};     
    virtual void        jumpToVoxel(VoxelPosition pos)    ;     

    virtual void *      getElementPtr()                 {};     
    virtual void        copyElementToPtr(void * dst)    {};     

    virtual void        copyElementFromPtr(void * src)  {};     

    virtual             ~VoxelCodecBase()        = default;     
};

void VoxelCodecBase::jumpToVoxel(VoxelPosition pos) {
    jumpToVoxel(libmorton::morton3D_encode(pos.x, pos.y, pos.z));
}

#endif //CUBICADVOXELTYPES__VOXELCODECBASE_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
