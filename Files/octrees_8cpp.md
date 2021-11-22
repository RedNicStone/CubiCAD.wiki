---
title: /home/nic/CLionProjects/CubiCADEngine/src/tests/octrees.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/tests/octrees.cpp



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files/octrees_8cpp.md#function-main)**() |


## Functions Documentation

### function main

```cpp
int main()
```




## Source code

```cpp
//
// Created by nic on 07/05/2021.
//

#include "../Math/Octree/octree.h"


int main() {
    CCAD_OT::OtOctree octree = CCAD_OT::OtOctree();

    //CCAD_OT::OtConstructOctreeInfo constructOctreeInfo{};
    //constructOctreeInfo.construction_depth = 4;
    //constructOctreeInfo.use_custom_node_template = false;
    //octree.ot_construct_full_octree(constructOctreeInfo);

    octree.ot_create_leaf(0.2, 0.3, 0.4, 5);
    octree.ot_create_leaf(0.5, 0.7, 0.2, 4);
    octree.ot_create_leaf(0.8, 0.9, 0.5, 3);

    octree.ot_erase_recursive();
}
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
