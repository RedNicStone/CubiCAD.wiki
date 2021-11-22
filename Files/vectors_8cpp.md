---
title: /home/nic/CLionProjects/CubiCADEngine/src/tests/vectors.cpp

---

# /home/nic/CLionProjects/CubiCADEngine/src/tests/vectors.cpp



## Functions

|                | Name           |
| -------------- | -------------- |
| int | **[main](Files/vectors_8cpp.md#function-main)**() |


## Functions Documentation

### function main

```cpp
int main()
```




## Source code

```cpp
//
// Created by nic on 23/04/2021.
//

#include "Math/vec_abs.h"
#include <array>


int main() {
    vec_abs<int, 3> veci3_0{};

    vec_abs<int, 3> veci3_1(1, 2, 3);

    std::array<int, 3> arr{1, 2, 3};
    vec_abs<int, 3> veci3_2(arr);

    vec_abs<int, 3> veci3_3(veci3_2);
}
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
