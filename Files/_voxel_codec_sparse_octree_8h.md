---
title: /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecSparseOctree.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelCodecSparseOctree.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[VoxelCodecSparseOctree](Classes/class_voxel_codec_sparse_octree.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_VOXELCODECSPARSEOCTREE_H](Files/_voxel_codec_sparse_octree_8h.md#define-cubicad-voxelcodecsparseoctree-h)**  |




## Macros Documentation

### define CUBICAD_VOXELCODECSPARSEOCTREE_H

```cpp
#define CUBICAD_VOXELCODECSPARSEOCTREE_H 
```


## Source code

```cpp
//
// Created by nic on 31/10/2021.
//

#pragma once

#ifndef CUBICAD_VOXELCODECSPARSEOCTREE_H
#define CUBICAD_VOXELCODECSPARSEOCTREE_H

#include "VoxelCodecOctreeBase.h"

template<typename ...Types>
class VoxelCodecSparseOctree : public VoxelCodecOctreeBase {

  private:
    bool    isLeaf  {};     

  public:
    bool    isLeaf()    override    { return isLeaf; }

}


#endif //CUBICAD_VOXELCODECSPARSEOCTREE_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:10 +0000
