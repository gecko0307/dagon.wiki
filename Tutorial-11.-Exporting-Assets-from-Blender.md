**Dagon version: >=0.12**

Since Dagon 0.12, the recommended asset format for using with Dagon is [glTF](https://www.khronos.org/gltf/), a JSON-based scene description accompained by a binary file that stores raw data such as vertex buffers.

glTF feature support in Dagon:
* ✔️ Scenes and nodes (interpreted as `Entity` hierarchy)
* ✔️ Meshes (Dagon implements a separate mesh system for glTF models, optimized for fast loading and rendering)
* ✔️ Materials and textures (Dagon's PBR materials are directly compatible with glTF)
* ❌ Skins and animations (WIP)
