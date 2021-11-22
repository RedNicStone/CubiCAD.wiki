---
title: /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelFragmentTypes.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/voxel/VoxelFragmentTypes.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[VoxelFragment](Classes/class_voxel_fragment.md)**  |

## Functions

|                | Name           |
| -------------- | -------------- |
| template <std::size_t I,typename ... Types\> <br>constexpr auto | **[get_size_of_n](Files/_voxel_fragment_types_8h.md#function-get-size-of-n)**() |
| template <typename ... Types,std::size_t ... I\> <br>constexpr auto | **[get_size_to_n](Files/_voxel_fragment_types_8h.md#function-get-size-to-n)**(std::index_sequence< I... > ) |
| template <std::size_t N,typename ... Types\> <br>constexpr auto | **[get_size_to_n](Files/_voxel_fragment_types_8h.md#function-get-size-to-n)**() |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_VOXELFRAGMENTTYPES_H_](Files/_voxel_fragment_types_8h.md#define-cubicad-voxelfragmenttypes-h-)**  |


## Functions Documentation

### function get_size_of_n

```cpp
template <std::size_t I,
typename ... Types>
constexpr auto get_size_of_n()
```


### function get_size_to_n

```cpp
template <typename ... Types,
std::size_t ... I>
constexpr auto get_size_to_n(
    std::index_sequence< I... > 
)
```


### function get_size_to_n

```cpp
template <std::size_t N,
typename ... Types>
constexpr auto get_size_to_n()
```




## Macros Documentation

### define CUBICAD_VOXELFRAGMENTTYPES_H_

```cpp
#define CUBICAD_VOXELFRAGMENTTYPES_H_ 
```


## Source code

```cpp
//
// Created by nic on 01/10/2021.
//

#pragma once

#ifndef CUBICAD_VOXELFRAGMENTTYPES_H_
#define CUBICAD_VOXELFRAGMENTTYPES_H_

#include <cstddef>
#include <utility>
#include <tuple>

#include "VoxelUtils.h"


template<typename ...Types>
class VoxelFragment {
  public:
    static constexpr size_v getFragmentTotalSize();
    static constexpr size_v getFragmentCount();
    template<size_t nFragment>
    static constexpr size_v getFragmentSize();
    template<size_t nFragment>
    static constexpr size_v getFragmentOffset();
    template<size_t nFragment>
    static constexpr decltype(auto) getFragmentType();
};


template<typename ...Types>
constexpr size_v VoxelFragment<Types...>::getFragmentTotalSize() {
    return (sizeof(Types) + ...);
}

template<typename ...Types>
constexpr size_v VoxelFragment<Types...>::getFragmentCount() {
    return sizeof...(Types);
}

template<std::size_t I, typename ...Types>
constexpr auto get_size_of_n() {
    return sizeof(std::tuple_element_t<I, std::tuple<Types...>>);
}

template<typename ...Types>
template<size_t nFragment>
constexpr size_v VoxelFragment<Types...>::getFragmentSize() {
    return get_size_of_n<nFragment, Types...>();
}

template<typename ...Types, std::size_t ...I>
constexpr auto get_size_to_n(std::index_sequence<I...>) {
    constexpr size_t values[] = { sizeof(Types)... };
    return (values[I] + ...);
}

template<std::size_t N, typename ...Types>
constexpr auto get_size_to_n() {
    return get_size_to_n<Types...>(std::make_index_sequence<N>());
}

template<typename ...Types>
template<std::size_t nFragment>
constexpr size_v VoxelFragment<Types...>::getFragmentOffset() {
    return get_size_to_n<nFragment + 1, Types...>();
}

template<typename ...Types>
template<std::size_t nFragment>
constexpr decltype(auto) VoxelFragment<Types...>::getFragmentType() {
    return typename std::tuple_element<nFragment, std::tuple<Types...>>::type();
}

#endif //CUBICADVOXELTYPES__VOXELFRAGMENTTYPES_H_
```


-------------------------------

Updated on 2021-11-22 at 12:13:10 +0000
