## Overview
Light objects provide a source of lighting on a dimmer scene with lower ambient lighting.

<br><br/>

### Transform
> A light can be transformed through the light`s transform.
```c++
Transform Light::transform;
```

### Attenuation
> 
```c++
Color Light::color;
```

### Attenuation
> The amount of light produced can be set directly by setting the intensity value. The default intensity is 100.
```c++
float Light::intensity;
```
> The maximum range to which the light will stop rendering to surfaces. The default range is 300.
```c++
float Light::range;
```
> The attenuation drop off value is calculated against the intensity to reduce light over distance. The default attenuation is 0.008.
```c++
float Light::attenuation;
```
