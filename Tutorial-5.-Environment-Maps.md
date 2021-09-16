**Dagon version: >=0.11**

HDR environment maps are essential for realistic rendering. In Dagon, they are also easy to use:
```d
TextureAsset aTexEnvmap;

override void beforeLoad()
{  
    aTexEnvmap = addTextureAsset("data/envmap.hdr");

    // Other stuff...
}

override void afterLoad()
{      
    auto cubemap = New!Cubemap(1024, assetManager);
    cubemap.fromEquirectangularMap(aTexEnvmap.texture);
    environment.ambientMap = cubemap;

    // Other stuff...
}
```
This code assumes `data/envmap.hdr` is an equirectangular environment map in Radiance RGBE (HDR) format.

![](https://www.dropbox.com/s/i7k9mzdllyva3qh/envmap.jpg?raw=1)

To actually see the map at the background, you should create a sky:
```d
auto eSky = addEntity();
eSky.layer = EntityLayer.Background;
auto psync = New!PositionSync(eventManager, eSky, camera);
eSky.drawable = New!ShapeBox(Vector3f(1.0f, 1.0f, 1.0f), assetManager);
eSky.scaling = Vector3f(100.0f, 100.0f, 100.0f);
eSky.material = addMaterial();
eSky.material.depthWrite = false;
eSky.material.culling = false;
eSky.material.diffuse = cubemap;
```
![](https://www.dropbox.com/s/i4366d7owda1abp/hdr.jpg?raw=1)

[Browse source code for this tutorial](https://github.com/gecko0307/dagon-tutorials/tree/master/tutorial5)