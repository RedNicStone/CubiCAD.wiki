---
title: /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelFragmentStream.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelFragmentStream.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[VoxelFragmentStreamBase](Classes/class_voxel_fragment_stream_base.md)**  |
| class | **[VoxelFragmentStreamBuffered](Classes/class_voxel_fragment_stream_buffered.md)**  |
| class | **[VoxelFragmentStreamTypeConverting](Classes/class_voxel_fragment_stream_type_converting.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_VOXELFRAGMENTSTREAM_H](Files/_voxel_fragment_stream_8h.md#define-cubicad-voxelfragmentstream-h)**  |




## Macros Documentation

### define CUBICAD_VOXELFRAGMENTSTREAM_H

```cpp
#define CUBICAD_VOXELFRAGMENTSTREAM_H 
```


## Source code

```cpp
//
// Created by nic on 11/10/2021.
//

#pragma once

#ifndef CUBICAD_VOXELFRAGMENTSTREAM_H
#define CUBICAD_VOXELFRAGMENTSTREAM_H

#include <memory>

#include "VoxelUtils.h"


class VoxelFragmentStreamBase {
  protected:
    size_v          voxelIndex                          {};
    VoxelCodecBase  codec                               {};

  public:
    [[nodiscard]]
    size_v          getVoxelIndex() const               { return voxelIndex; }
    void            setVoxelIndex(size_v index)         { voxelIndex = index; }
    void            skipVoxel()                         { voxelIndex++; }
    void            skipVoxels(size_v count)            { voxelIndex += count; }

    virtual void *  getCurrentVoxelFragment()           {};
    virtual void *  getNextVoxelFragment()              {};

    virtual void *  refreshCurrentVoxelFragmentData()   {};

    virtual         ~VoxelFragmentStreamBase()          = default;;
};

template<class FragmentType>
class VoxelFragmentStreamBuffered : public VoxelFragmentStreamBase {
  private:
    void *  data{};

  public:
    void *  getCurrentVoxelFragment() override { return data; }
    void *  getNextVoxelFragment() override;

    void *  refreshCurrentVoxelFragmentData() override;
};

template<class FragmentType>
void *VoxelFragmentStreamBuffered<FragmentType>::getNextVoxelFragment() {
    voxelIndex++;
    refreshCurrentVoxelFragmentData();
    return data;
}

template<class FragmentType>
void *VoxelFragmentStreamBuffered<FragmentType>::refreshCurrentVoxelFragmentData() {

}

template<class FragmentTypeIn, class FragmentTypeOut>
class VoxelFragmentStreamTypeConverting : public VoxelFragmentStreamBuffered<FragmentTypeOut> {
  private:

};

#endif //CUBICADVOXELTYPES_VOXELFRAGMENTSTREAM_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:10 +0000
