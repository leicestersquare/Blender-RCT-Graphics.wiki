## General

To create a park object with the Blender RCT-Graphics-Helper v0.4.6. add-on, you need to become familiar with the way the add-on expects your file structure to be.

The pipeline is based on the idea that each scenery object is created in its own `.blend` file.
The `.blend` file needs to be saved at least once for you to be able to create a useful output.

When rendering, the directory containing your `.blend' file will be used as the default output path for your render results. 
Therefore, to avoid conflicts with other objects, you should always create a separate project directory for each scenery object.
It is possible to store incremental versions of your object in this directory.

## Generating a simple sprite set
> At this stage you need to uncheck "Generate GX" and "Generate .parkobj file" for this to work without warnings.

Using the Render button in the Graphics-Helper tab of the Blender Tool panel will now create a folder called "output" in the same directory as the `.blend` file. This folder will contain your raw sprite set in a subfolder called "sprites".

## Generating a functional parkobject
After checking "Generate .parkobj file" you need to provide an _object description_ in order to render and export the `.parkobj` file. 
The _object description_ comes in the form of a `.json` file, which you will need to modify to suit your needs.
> This `.json` defines the core functionality of your object in-game and contains general variables such as the in-game object id, name and sprite positions, as well as properties such as price and recolourability.


The file is expected to be placed in the "output" folder in the same directory as the .blend file. To be recognised by the plugin it must be named "object.json". You can either create this file from scratch or base it on an existing object description.
> Existing object descriptions are stored under `OpenRCT2\data\object`.
The documetation for OpenRCT2's JSON Objects can be found [here](https://github.com/OpenRCT2/OpenGraphics/wiki/OpenRCT2-JSON-Objects)

## Generating a GX file
This option is used to create an optimised file for the official repository, and can be unchecked for all other purposes.