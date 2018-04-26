Environment Maps
----------------
HDR environment maps are essential for realistic rendering. In Dagon, they are also easy to use:
```d
TextureAsset aTexEnvmap;

override void onAssetsRequest()
{  
    aTexEnvmap = addTextureAsset("data/envmap.hdr");

    // Other stuff...
}

override void onAllocate()
{
    super.onAllocate();
        
    environment.environmentMap = aTexEnvmap.texture;

    // Other stuff...
}
```
This code assumes `data/envmap.hdr` is an equirectangular environment map in Radiance RGBE (HDR) format.

![](https://www.dropbox.com/s/i7k9mzdllyva3qh/envmap.jpg?raw=1)

To actually see the map at the background, you should create a sky. Dagon curently doesn't have a built-in sky object, but it provides a material backend for it:
```d
auto skyMatBackend = New!SkyBackend(assetManager);
auto matSky = createMaterial(skyMatBackend);
matSky.depthWrite = false;
        
auto eSky = createEntity3D();
eSky.attach = Attach.Camera;
eSky.castShadow = false;
eSky.material = matSky;
eSky.drawable = aSkySphere.mesh;
eSky.scaling = Vector3f(100.0f, 100.0f, 100.0f);
```
![](https://www.dropbox.com/s/i4366d7owda1abp/hdr.jpg?raw=1)