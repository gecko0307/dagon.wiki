**Dagon version: >=0.12**

Since Dagon 0.12, the recommended asset format for using with Dagon is [glTF](https://www.khronos.org/gltf/), a JSON-based scene description accompanied by a binary file that stores raw data such as vertex buffers.

glTF feature support in Dagon:
* ✔️ Scenes and nodes (interpreted as `Entity` hierarchy)
* ✔️ Meshes (Dagon implements a separate mesh system for glTF models, optimized for fast loading and rendering)
* ✔️ Materials and textures (Dagon's PBR materials are directly compatible with glTF)
* ❌ Skins and animations (WIP)

To export your models to glTF, you can use [Blender](https://blender.org/). The workflow is straightforward and requires almost no specific actions. A number of compatibility issues exist:
* Dagon currently supports only `.gltf + .bin` form, `.glb` is not supported
* Progressive encoding is not supported for JPEG textures
* EEVEE-next (Blender 4.2) drops support for alpha clipping (`"alphaMode":"MASK"` in glTF). You should add it manually in your shader using nodes; see below.

> TODO: add instructions on alpha clipping.

On the Dagon side, a model is loaded via `GLTFAsset` object:

```d
class Mycene: Scene
{
    GLTFAsset model;

    override void beforeLoad()
    {
        model = addGLTFAsset("assets/model.gltf");
    }
}
```

The model cannot be used directly in the scene because it has its own node hierarchy. You can however choose which entities you want to add to the scene via `useEntity`. The simplest case is to use all of them:

```d
    override void afterLoad()
    {
        model.markTransparentEntities();
        useEntity(model.rootEntity);
        foreach(node; model.nodes)
        {
            useEntity(node.entity);
        }
    }
```