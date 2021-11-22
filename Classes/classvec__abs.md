---
title: vec_abs

---

# vec_abs



 [More...](#detailed-description)


`#include <vec_abs.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[vec_abs](Classes/classvec__abs.md#function-vec-abs)**() |
| | **[vec_abs](Classes/classvec__abs.md#function-vec-abs)**(const [vec_abs](Classes/classvec__abs.md) & vec) |
| | **[vec_abs](Classes/classvec__abs.md#function-vec-abs)**(const std::array< T, N > & arr) |
| template <typename ... Ts\> <br>requires std::conjunction< std::is_convertible< Ts, T >... >::value && | **[sizeof](Classes/classvec__abs.md#function-sizeof)**(Ts ) |

## Detailed Description

```cpp
template <typename T ,
size_t N>
class vec_abs;
```

## Public Functions Documentation

### function vec_abs

```cpp
vec_abs()
```


### function vec_abs

```cpp
vec_abs(
    const vec_abs & vec
)
```


### function vec_abs

```cpp
explicit vec_abs(
    const std::array< T, N > & arr
)
```


### function sizeof

```cpp
template <typename ... Ts>
requires std::conjunction< std::is_convertible< Ts, T >... >::value && sizeof(
    Ts 
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000