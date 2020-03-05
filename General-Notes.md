## Fonts

* OpenSceneryX font (for header, 'X', 'Enhanced By…' etc.) is [Book Antiqua](https://docs.microsoft.com/en-us/typography/font-list/book-antiqua) Bold

## Website Homepage editing

1. Editing the home page, or switching between visual and text editing, will usually strip out the spans around the `<h2>` text alongside the glass numbers. It should be:

    ```html
    <h2><img class="icon" src="https://www.opensceneryx.com/doc/glass_numbers_x.png" alt="1" /><span>Title Goes Here</span></h2>
    ```

2. Editing the home page, or switching between visual and text editing, can sometimes strip out the extra carriage returns in the first PayPal donation block  It should be:

    ```html
    If you like the library,
    please consider supporting it

    <input alt="PayPal – The safer, easier way to pay online!" name="submit" …
    ```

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

## Fixing DDS Textures that don't Load in X-Plane

Some DDS textures, though valid, fail to load in X-Plane throwing an error. Although [xptools](https://github.com/X-Plane/xptools) ought to work, DDSTool sometimes throws a png load error, so a more reliable method is to use [ImageMagick](https://imagemagick.org).

1. Install ImageMagick if not already present.
2. Use the following ImageMagick command to convert the PNG to DDS:

    ```bash
    $ convert -format dds -define dds:compression=dxt5 <source.png> <destination.dds>
    ```

## Incorporating changes from SAM Seasons SDK Library

The [SAM Seasons SDK Library](https://dev.stairport-sceneries.com/sam/sam_seasons_sdk) is managed in a Git repo, we therefore pull changes into a local repo. However, this library is not fully incorporated into OpenSceneryX, so we pick and choose what we want.  It's therefore useful to be able to extract a set of changed files between two of their commits so we can select what we want from those changes. [This article](https://stackoverflow.com/a/28501957) gives a very useful command to do this:

```bash
$ git diff-tree -r --no-commit-id --name-only <first-commit-SHA> <second-commit-SHA> | xargs tar -rf test.tar
``` 
