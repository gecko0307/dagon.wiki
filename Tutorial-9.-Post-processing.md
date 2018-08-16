Post-processing stack is a part of `Scene` class. You only have to enable and configure any filters you wish.
```d
hdr.autoExposure = true;

ssao.enabled = true;

motionBlur.enabled = true;

glow.enabled = true;
glow.brightness = 0.6;
glow.radius = 5;

lensDistortion.enabled = true;
lensDistortion.dispersion = 0.2;

antiAliasing.enabled = true;
```
This is how the game may look with all filters on:

![](https://www.dropbox.com/s/v1asklo9tialmm8/postprocessing.jpg?raw=1)