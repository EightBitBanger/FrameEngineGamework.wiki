## Overview
Texture tags contain pixel data from a texture image file.

<br><br/>

## Texture tag properties

> Texture resource name.
```c++
std::string TextureTag::name;
```

### Image scale/channels

> Width of the image in pixels.
```c++
int TextureTag::width;
```
> Height of the image in pixels.
```c++
int TextureTag::height;
```
> Color channels used by the image.
```c++
int TextureTag::channels;
```

### Bitmap data

> Pointer to the data held by the image loading program.
```c++
unsigned char* TextureTag::buffer;
```
