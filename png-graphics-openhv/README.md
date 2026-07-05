# Adding a new building with custom graphics to OpenHV

Why OpenHV? 
- Because it aleady has png graphics 
- A future guide might show how to add graphics to other mods

# Background information

## Prerequisites

You're going to need OpenRA.Utility in PATH
- If you are a linux user, check out [linux-portable-install](../linux-portable-install)


## How OpenRA works with png images

Unlike some other engines, OpenRA uses "sprite sheets" containing multiple frames in a single image file

Here's a sample of one of these images from OpenHV:

![](https://raw.githubusercontent.com/jwaffe75/OpenHV/refs/heads/new-building/mods/hv/bits/sprites/buildings/module2.png)

So there's a lot of different frames here, that means the engine needs to know
- how big each frame is
- how many frames there are

It encodes this information into a png file from a yaml file, you can see this functionality in the source code at
- https://github.com/jwaffe75/OpenRA/blob/bleed/OpenRA.Mods.Common/UtilityCommands/PngSheetImportMetadataCommand.cs
- Conversely, you can see where it exports this data from png to yaml here: 
- https://github.com/jwaffe75/OpenRA/blob/bleed/OpenRA.Mods.Common/UtilityCommands/PngSheetExportMetadataCommand.cs

Meaning, it *imports* data from yaml to the png file being modified, and it *exports* data from the png file to a yaml file

## How can you see what fields are in the png file?

Well, you can use a site like this: https://www.nayuki.io/page/png-file-chunk-inspector

The fields are stored as text fields, the wikipedia page for png covers more about this chunk format: https://en.wikipedia.org/wiki/PNG#Ancillary_chunks

You can see it in a hex editor too, pretty cool, eh?

![A screenshot of the fields shown in a hex editor](img/text_chunks_hex_editor.png)

So it looks like OpenHV puts the yaml file with the png file that it accompanies, but if you don't have this yaml file, or if you want to check the actual offsets in the png file, you can export the current offsets using --png-sheet-export

The format of this command is

```bash
OpenRA.Utility <mod> --png-sheet-export <path to png file>
```

Example: (I'm assuming you're running this in the root of the OpenHV repository directory

```bash
OpenRA.Utility cnc --png-sheet-export mods/hv/bits/sprites/buildings/module2.png
```

For this particular command, it really doesn't seem to matter what mod you select

When you run this command, OpenRA.Utility will create (or overwrite) a file with the same name, but with the yaml extension
- So that means that the example command above will write the offsets to OpenHV/mods/hv/bits/sprites/buildings/module2.yaml

Hey, let's try it out.
1. Delete `OpenHV/mods/hv/bits/sprites/buildings/module2.yaml`
2. Run `OpenRA.Utility cnc --png-sheet-export mods/hv/bits/sprites/buildings/module2.png`
3. You should see a new module.yaml file created in `OpenHV/mods/hv/bits/sprites/buildings/`

Let's take a look at what that file has in it

```yaml
FrameSize: 35,44
FrameAmount: 18
Offset: 0,0
Author: SiegeSpud
License: CC-BY-SA-4.0
```

Looks pretty familiar to the screenshot from the hex editor right?

Let's think about what these values mean

As a reference, I selected a 35 x 44 rectangle of pixels in the screenshot below:

![](img/frame_size.png)

As the yaml says, there are 18 frames in the image, two rows of 9
- The frames seem to be numbered from left to right, then down. So that means the first frame on the top left is frame 0, and the first frame of the 2nd row is frame 9.
- TODO: I'm not sure if there's any particular way the engine expects frames to be laid out in the image, like could it have been 3 rows of six? 

## Writing offsets into a png file

If you want to e.g. add a new building to an openra based game, or if you even just want to modify an existing png file in a graphics editor, you're going to have to set these fields for yourself

You can do that with this command

```bash
OpenRA.Utility cnc --png-sheet-import mods/hv/bits/sprites/buildings/module2.png
```

This will look for a file named module2.yaml in the same folder as module2.png, and apply the offsets from the yaml file to the png file.
