---
title: optional

---

# optional



 [More...](#detailed-description)


`#include <types.h>`

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[optional](Classes/structoptional.md#function-optional)**() |
| | **[optional](Classes/structoptional.md#function-optional)**(T tData) |
| bool | **[has_value](Classes/structoptional.md#function-has-value)**() const |
| T & | **[value](Classes/structoptional.md#function-value)**() |
| [optional](Classes/structoptional.md)< T > & | **[operator=](Classes/structoptional.md#function-operator=)**(T & tData) |

## Detailed Description

```cpp
template <class T >
struct optional;
```

## Public Functions Documentation

### function optional

```cpp
inline optional()
```


### function optional

```cpp
inline explicit optional(
    T tData
)
```


### function has_value

```cpp
inline bool has_value() const
```


### function value

```cpp
inline T & value()
```


### function operator=

```cpp
inline optional< T > & operator=(
    T & tData
)
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000