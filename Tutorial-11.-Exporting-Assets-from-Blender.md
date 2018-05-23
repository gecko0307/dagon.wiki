Although most games usually utulize their own asset formats, specifically designed to fullfill their needs, Dagon provides a simple native solution for exporting game resources from 3D modeling software. This is *.asset file format. You can find its specification [[here|Asset File Format]]. We provide a reference [asset exporter for Blender 2.70+](https://github.com/gecko0307/dagon/blob/master/tools/io_export_dagon_asset.py).

An asset file contains entities, meshes, materials and textures. After you enable the addon, your objects and materials will get new properties specific to Dagon - they are the same properties that you can set programmatically in D.

Add some meshes to your scene, unwrap them (meshes without an UV map will render incorrectly, and Dagon will print a warning about them) and export the scene to an *.asset file using usual export menu. The addon will also create a directory with all exported data so that you can easily examine an asset file contents if something doesn't work as you expected.

Now put the asset file somewhere your game can access it and add the following to your scene class:
```d
PackageAsset myAsset;

override void onAssetsRequest()
{
    myAsset = New!PackageAsset(this, assetManager);
    addAsset(myAsset, "data/scene.asset");
}
```
Now you can access the asset using `entity` property of `myAsset`. It returns a root entity of the asset - that is, an entity that is a parent for all root level objects in the Blender scene. You can use root entity as a drawable for other entities:
```d
Entity myAssetInstance = createEntity3D();
myAssetInstance.drawable = myAsset.entity;
```
This is a neat way to have multiple instances of the same asset in your game. If the asset is meant to be used directly (like a level geometry), it would be better to just append its root entity to the scene:
```d
addEntity3D(myAsset.entity);
```