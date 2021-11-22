---
title: /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/imageview.h

---

# /home/nic/CLionProjects/CubiCADEngine/src/renderer/vulkan/imageview.h



## Classes

|                | Name           |
| -------------- | -------------- |
| class | **[ImageView](Classes/class_image_view.md)**  |

## Defines

|                | Name           |
| -------------- | -------------- |
|  | **[CUBICAD_IMAGEVIEW_H](Files/imageview_8h.md#define-cubicad-imageview-h)**  |




## Macros Documentation

### define CUBICAD_IMAGEVIEW_H

```cpp
#define CUBICAD_IMAGEVIEW_H 
```


## Source code

```cpp
//
// Created by nic on 20/04/2021.
//

#pragma once

#ifndef CUBICAD_IMAGEVIEW_H
#define CUBICAD_IMAGEVIEW_H

#include <vulkan/vulkan.h>

#include "image.h"

#include <iostream>


class Image;

class ImageView : public VulkanClass<VkImageView> {
  private:
    Image *image;

  public:
    ImageView(Image *pImage, VkImageViewType viewType, VkImageSubresourceRange &subresourceRange);
    ImageView(Image *pImage, VkImageViewType viewType, VkImageAspectFlags aspectFlags);

    Image &getImage() { return *image; }

    ~ImageView();
};

#endif //CUBICAD_IMAGEVIEW_H
```


-------------------------------

Updated on 2021-11-22 at 12:13:09 +0000
