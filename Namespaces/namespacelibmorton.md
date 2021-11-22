---
title: libmorton

---

# libmorton



## Functions

|                | Name           |
| -------------- | -------------- |
| uint_fast32_t | **[morton2D_32_encode](Namespaces/namespacelibmorton.md#function-morton2d-32-encode)**(const uint_fast16_t x, const uint_fast16_t y) |
| uint_fast64_t | **[morton2D_64_encode](Namespaces/namespacelibmorton.md#function-morton2d-64-encode)**(const uint_fast32_t x, const uint_fast32_t y) |
| uint_fast32_t | **[morton3D_32_encode](Namespaces/namespacelibmorton.md#function-morton3d-32-encode)**(const uint_fast16_t x, const uint_fast16_t y, const uint_fast16_t z) |
| uint_fast64_t | **[morton3D_64_encode](Namespaces/namespacelibmorton.md#function-morton3d-64-encode)**(const uint_fast32_t x, const uint_fast32_t y, const uint_fast32_t z) |
| void | **[morton2D_32_decode](Namespaces/namespacelibmorton.md#function-morton2d-32-decode)**(const uint_fast32_t morton, uint_fast16_t & x, uint_fast16_t & y) |
| void | **[morton2D_64_decode](Namespaces/namespacelibmorton.md#function-morton2d-64-decode)**(const uint_fast64_t morton, uint_fast32_t & x, uint_fast32_t & y) |
| void | **[morton3D_32_decode](Namespaces/namespacelibmorton.md#function-morton3d-32-decode)**(const uint_fast32_t morton, uint_fast16_t & x, uint_fast16_t & y, uint_fast16_t & z) |
| void | **[morton3D_64_decode](Namespaces/namespacelibmorton.md#function-morton3d-64-decode)**(const uint_fast64_t morton, uint_fast32_t & x, uint_fast32_t & y, uint_fast32_t & z) |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[morton2D_encode](Namespaces/namespacelibmorton.md#function-morton2d-encode)**(const [size_n](Files/_voxel_utils_8h.md#typedef-size-n) x, const [size_n](Files/_voxel_utils_8h.md#typedef-size-n) y) |
| [size_v](Files/_voxel_utils_8h.md#typedef-size-v) | **[morton3D_encode](Namespaces/namespacelibmorton.md#function-morton3d-encode)**(const [size_n](Files/_voxel_utils_8h.md#typedef-size-n) x, const [size_n](Files/_voxel_utils_8h.md#typedef-size-n) y, const [size_n](Files/_voxel_utils_8h.md#typedef-size-n) z) |
| void | **[morton2D_decode](Namespaces/namespacelibmorton.md#function-morton2d-decode)**(const [size_v](Files/_voxel_utils_8h.md#typedef-size-v) morton, [size_n](Files/_voxel_utils_8h.md#typedef-size-n) & x, [size_n](Files/_voxel_utils_8h.md#typedef-size-n) & y) |
| void | **[morton3D_decode](Namespaces/namespacelibmorton.md#function-morton3d-decode)**(const [size_v](Files/_voxel_utils_8h.md#typedef-size-v) morton, [size_n](Files/_voxel_utils_8h.md#typedef-size-n) & x, [size_n](Files/_voxel_utils_8h.md#typedef-size-n) & y, [size_n](Files/_voxel_utils_8h.md#typedef-size-n) & z) |


## Functions Documentation

### function morton2D_32_encode

```cpp
inline uint_fast32_t morton2D_32_encode(
    const uint_fast16_t x,
    const uint_fast16_t y
)
```


### function morton2D_64_encode

```cpp
inline uint_fast64_t morton2D_64_encode(
    const uint_fast32_t x,
    const uint_fast32_t y
)
```


### function morton3D_32_encode

```cpp
inline uint_fast32_t morton3D_32_encode(
    const uint_fast16_t x,
    const uint_fast16_t y,
    const uint_fast16_t z
)
```


### function morton3D_64_encode

```cpp
inline uint_fast64_t morton3D_64_encode(
    const uint_fast32_t x,
    const uint_fast32_t y,
    const uint_fast32_t z
)
```


### function morton2D_32_decode

```cpp
inline void morton2D_32_decode(
    const uint_fast32_t morton,
    uint_fast16_t & x,
    uint_fast16_t & y
)
```


### function morton2D_64_decode

```cpp
inline void morton2D_64_decode(
    const uint_fast64_t morton,
    uint_fast32_t & x,
    uint_fast32_t & y
)
```


### function morton3D_32_decode

```cpp
inline void morton3D_32_decode(
    const uint_fast32_t morton,
    uint_fast16_t & x,
    uint_fast16_t & y,
    uint_fast16_t & z
)
```


### function morton3D_64_decode

```cpp
inline void morton3D_64_decode(
    const uint_fast64_t morton,
    uint_fast32_t & x,
    uint_fast32_t & y,
    uint_fast32_t & z
)
```


### function morton2D_encode

```cpp
inline size_v morton2D_encode(
    const size_n x,
    const size_n y
)
```


### function morton3D_encode

```cpp
inline size_v morton3D_encode(
    const size_n x,
    const size_n y,
    const size_n z
)
```


### function morton2D_decode

```cpp
inline void morton2D_decode(
    const size_v morton,
    size_n & x,
    size_n & y
)
```


### function morton3D_decode

```cpp
inline void morton3D_decode(
    const size_v morton,
    size_n & x,
    size_n & y,
    size_n & z
)
```






-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000