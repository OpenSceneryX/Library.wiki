## Fonts

* OpenSceneryX font (for header, 'X', 'Enhanced By…' etc.) is [Book Antiqua](https://docs.microsoft.com/en-us/typography/font-list/book-antiqua) Bold


## Checking colour behind transparent pixels

For textures with transparency, the transparent pixels should not be white or light because this causes a 'halo' effect around objects / forests etc. To check the colour behind transparent pixels in Photoshop:

1. Load PNG
2. _Layers &rarr; Layer Mask &rarr; From Transparency_
3. Right-click layer mask and select _Disable Layer Mask_


## Fixing White Halo in PNG Texture

To fix any white halo effect, the colour stored _behind_ all transparent pixels should be set to black.

### The first method is longer but it's easier to examine what's going on at each stage:

1. Load PNG
2. Duplicate layer
2. In one of the duplicates, select _Layers &rarr; Layer Mask &rarr; From Transparency_ (creates a layer mask for that layer)
3. Create new solid black colour layer, underneath other layers
4. Merge the non layer-masked layer and the solid black layer (gives a layer with black where transparent was)
5. Drag layer mask from its layer to the merged layer
6. _Apply layer mask_ on the merged layer (creates a layer with transparency, but has black pixels beneath the transparent)
7. Delete the unnecessary layer

### The second method is fast and efficient:

1. Load PNG
2. Ensure background colour is set to black
2. _Select &rarr; Load Selection &rarr; Layer 0 Transparency_ (check _Invert_)
3. _Edit &rarr; Fill…_ (choose _Background Colour_ and check _Preserve Transparency_)


## Fixing DDS Textures that don't Load in X-Plane®

Some DDS textures, though valid, fail to load in X-Plane® throwing an error. Although [xptools](https://github.com/X-Plane/xptools) ought to work, DDSTool sometimes throws a png load error, so a more reliable method is to use [ImageMagick](https://imagemagick.org).

1. Install ImageMagick if not already present.
2. Use the following ImageMagick command to convert the PNG to DDS:

    ```bash
    $ convert -format dds -define dds:compression=dxt5 <source.png> <destination.dds>
    ```

## Incorporating changes from SAM Seasons SDK Library

### Finding Differences

The [SAM Seasons SDK Library](https://dev.stairport-sceneries.com/sam/sam_seasons_sdk) is managed in a Git repo, we therefore pull changes into a local repo. However, this library is not fully incorporated into OpenSceneryX, so we pick and choose what we want.  It's therefore useful to be able to extract a set of changed files between two of their commits so we can select what we want from those changes. [This article](https://stackoverflow.com/a/28501957) gives a very useful command to do this:

```bash
$ git diff-tree -r --no-commit-id --name-only <first-commit-SHA> <second-commit-SHA> | xargs tar -rf test.tar
``` 

### Updating Vegetation Changes

Also, a large segment of this library is based on FlyAgi's original Vegetation library. We can therefore use this to automatically update the vegetation content from SAM SDK. Follow these steps:

1. Rename containing folder to `FlyAgi_Vegetation`.
2. Remove everything not in `REGION default` sections (there are multiple).
3. Replace all occurrences of `EXPORT_EXCLUDE` with `EXPORT`.
4. Select all and _sort lines unique ascending_.
5. Remove all lines that don't start `SAM_Library/SAM_Seasons_SDK/Vegetation`, but keep a note of these as they will need updating manually (we can only automatically process stuff that originally appeared in the FlyAgi Vegetation library). These lines will all appear at the top.
6. Replace all occurrences of `SAM_Library/SAM_Seasons_SDK/Vegetation` with `FlyAgi_Vegetation`.
7. Run `update_thirdparty_library.py` using `FlyAgi_Vegetation` as the 3rd party library name.

### Notes on SAM SDK Seasons vs OSX Seasons

* `Season_Winter` &rarr; `winter_no_snow`
* `Season_Deepwinter` &rarr; `winter_snow`
* `Season_Snowytrees` &rarr; `winter_deep_snow`

All **forests** are in `forests/default_replacement_1000`

The only vegetation **objects** are:

* `objects/vegetation/acer/3/*`
* `objects/vegetation/corylus/1/*`
* `objects/vegetation/quercus/16/*`
* `objects/vegetation/quercus/17/*`
    
## Importing `.obj` files into Blender

### Method 1 - The Best Way Via AC3D

The [X-Plane® `.obj` importer for AC3D](http://www.inivis.com/forum/showthread.php?t=7032) is excellent and preserves everything, although AC3D is a commercial product.

To use this method, import to AC3D, then save as native AC3D format, then use the [Blender AC3D importer](https://github.com/NikolaiVChr/Blender-AC3D/) (2.80 branch) to import into Blender.

Once in Blender, follow the [Blender Optimising Workflow](#workflow-for-importing-and-optimising-an-object-via-blender) below.

### Method 2 - A Convoluted Way Without Cost Implications
 
There is no direct way to do this for Blender 2.8, but it can be done via the 3DS file format into Blender 2.7 (the 3DS importer has not yet been updated for Blender 2.8). However, note that this process messes up the axes. To import to 2.7:

1. Run the [xptools](https://github.com/X-Plane/xptools) command-line utility `ObjConverter` on the `.obj` file:
    ```bash
    $ ObjConverter --obj23ds <source_file> <destination_file>
    ```
1. Import the resulting file into Blender 2.7: _File_ &rarr; _Import_ &rarr; _3d Studio (.3ds)_
1. Clear all scaling (_SPACEBAR_ then search for _clear scale_) then apply
1. Select the object
1. Go to texture paint mode
1. Go to _Slots_ in the tools panel
1. Select _Painting Mode_ &rarr; _Image_
1. Select _Open_ below _Canvas Image_
1. Navigate to the PNG or DDS texture

## Finding Door Locations for Aircraft

1. Import into Blender (see above)
1. Position the 3D cursor at the bottom left hand corner of the door and read off the coordinates of the cursor: _N_ &rarr; _3D Cursor_ &rarr; _X_, _Y_ and _Z_
1. As the axes are messed up by the import (if method 2 above was used), the _X_ axis value must be changed to be negative and the _Y_ and _Z_ axis values must be swapped over.

## Extracting Packed Textures from Blender 2.8.x

Most 3rd party Blender models (e.g. from [BlendSwap](https://www.blendswap.com/)) have their textures packed into the `.blend` file.

**NOTE 1: Export using [XPlane2Blender](/X-Plane/XPlane2Blender) only works if you have a single texture in the model. If there are multiples, they need to be combined and some UV editing needs to be done.**

**NOTE 2: Standard material colours are not (currently) exported by [XPlane2Blender](/X-Plane/XPlane2Blender). So to get a textured model, all faces must be UV textured.**

To unpack a texture and use it for exporting an X-Plane® model:

1. Open the _Materials_ panel.
1. Select the material that uses the texture, if not already selected.
1. In the _Surface_ sub-panel, the texture name should be shown in the _Color_ field.
1. Expand the _Color_ field panel (expansion arrow to the left).
1. Click _Unpack Image_ (small box icon) and select _Write file to current directory (overwrite existing file)_. This saves the texture in a `textures` subfolder next to the `.blend` file.
1. If the unpacked image contains spaces: Rename the texture file on disk to remove these and then click _Open Image_ (folder icon) which will have replaced the _Unpack image_ icon. It's worth moving the texture up a folder level out of the `textures` folder at the same time. Browse to the renamed texture and select it.
1. Check whether the object has a bump map texture too in the _Displacement_ sub-panel and perform the same unpack operation if so.

## Workflow for Importing and Optimising an Object via Blender

### Initial Import to Blender

1. Take copy of original and save as `object_legacy.obj`
1. Import `.obj` to AC3D using http://www.inivis.com/forum/showthread.php?t=7032 
1. Save as `.ac` file
1. Import `.ac` to Blender using https://github.com/NikolaiVChr/Blender-AC3D/tree/2.80 
1. Note that X-Plane® named lights are imported as legacy lights (though they are titled with the name), and they will not export correctly. So in the _Light data properties_ &rarr; _X-Plane_, change the type to _Named_ and set the Name to be the same as the imported light title. To apply to multiple lights, select all lights then right click the field you want to replicate and choose _Copy to Selected_.
1. Open the _Scene Properties_ panel.
1. In the _X-Plane_ sub-panel, add the collection to _Exportable Collections_.
1. Set the exportable collection to be either _Instanced Scenery Object_ for non-animated objects or _Scenery Object_ for animated objects.
1. Browse to and select the texture in the _Default_ texture field.
1. Choose other options as required.
1. Delete any lamps that were used to light the scene and are not part of the object.
1. Click _Export OBJs_ at the top of the panel.

### Centering an Object

1. Select the primary object in Object mode
1. Select _Object_ &rarr; _Set Origin_ &rarr; _Origin to Geometry_ and choose _Bounds Centre_ in the options panel for _Origin to Geometry_
1. Select all objects (in case there are separate lights)
1. Rotate all objects appropriately (align N/S)
1. Move the primary object so its origin is at the centre of the axes. If there is just one object, this can be done by setting the _X_ and _Z_ to `0` in _Object Properties_ &rarr; _Transform_ &rarr; _Location_

### Reducing Vertices

1. In _Edit_ mode, select all vertices 
1. _Mesh_ &rarr; _Clean up_ &rarr; _Merge by Distance_. In the settings panel, _Merge Distance_ = `0.1m` works well for most objects, though if there is a lot of fine detail a lower number may be needed.
1. _Mesh_ &rarr; _Clean up_ &rarr; _Limited Dissolve_ can work well for meshes with lots of curved surfaces or strangely split surfaces. In the settings panel, _Delimit_ = `UVs` must be selected.
1. _Select_ &rarr; _Select All By Trait_ &rarr; _Interior Faces_ then delete selected
1. Import can can mess up UV mapping, so carefully review object and re-map if required (the [Magic UV](https://github.com/nutti/Magic-UV) Plugin provides copy/paste UV, which is very useful)
1. It can also mess up normals, most problems are fixed by _Mesh_ &rarr; _Normals_ &rarr; _Recalculate Outside_ (`SHIFT-N`). A visual check can be done by showing the _Face Orientation_ overlay in the _Overlays_ settings. Faces are coloured by their normals.
1. If necessary, add a _Decimate_ modifier to the object and play with the various options and levels

### Exporting to X-Plane®

1. Set the appropriate collection as `Exportable` in _Scene Properties_ &rarr; _X-Plane_
1. Assign texture(s) in the exported Collection
1. Set export type to _Instanced Scenery Object_ unless it has animation, in which case use _Scenery Object_
1. Create LODs if required, with LOD distance levels

### LODs

1. Specify the number of LODS in _Scene Properties_ &rarr; _X-Plane_.
1. For each LOD, define its _Near_ and _Far_ distance in metres.
1. (Optional) For sensible organisation of the model, best create a Collection for each LOD and place these collections inside the master exported Collection. Organise objects into the appropriate Collection based on the complexity of the object.
1. For each object, in _Object Properties_ &rarr; _X-Plane_, click _Override LODs_ and choose the LOD(s) to place the object in. More complex versions should go in lower-numbered LODs.

## General Blender Editing Tricks

1. To extrude some faces, but keeping the original and effectively "solidifying" the extrusion: Select the Faces, `Shift`+`D` (duplicate), `Esc` (cancel), `E` (extrude). Can also select the type of extrusion required in the menu (Extrude Region, Extrude Along Normals, Extrude Individual)