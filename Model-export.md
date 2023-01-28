### Supported types

Decima Workshop can export the following types:

|Game|Type|
|---|---|
|Death Stranding|<ul><li>`AnimatedStaticMeshResource`</li><li>`ArtPartsDataResource`</li><li>`ArtPartsSubModelResource`</li><li>`BlendedMeshResource`</li><li>`HairResource`</li><li>`LodMeshResource`</li><li>`MeshResourceBase`</li><li>`MultiMeshResource`</li><li>`ObjectCollection`</li><li>`RegularSkinnedMeshResourceBase`</li><li>`RegularSkinnedMeshResource`</li><li>`SkinnedMeshResource`</li><li>`StaticMeshResource`</li></ul>|

For data exchange, we use an in-house format called `DMF` (Decima Model Format) that has a counterpart addon for [Blender](https://www.blender.org/), a free 3D computer graphics software tool.

### Installing the addon

1. Download the latest addon version from [here](https://github.com/REDxEYE/decima-dmf), or [click here](https://github.com/REDxEYE/decima-dmf/archive/refs/heads/master.zip) for a direct download link
1. Open Blender, go to <kbd>Edit</kbd> &rArr; <kbd>Preferences</kbd> &rArr; <kbd>Add-ons</kbd> &rArr; <kbd>Install</kbd> and choose the zip file you've downloaded 

### Exporting models

1. In Decima Workshop, choose an entry of type among [supported types](#supported-types). A panel on the right will pop up
1. Choose appropriate options and click <kbd>Export</kbd> and save the file somewhere
1. Open Blender, go to <kbd>File</kbd> &rArr; <kbd>Import</kbd> &rArr; <kbd>Decima Model (.dmf)</kbd> and choose the file you've exported