## Setup

1. Download and unzip the [latest MphRead release](https://github.com/NoneGiven/MphRead/releases).
2. Obtain a Metroid Prime Hunters ROM.
3. Use a program such as [Tinke](https://github.com/pleonex/tinke) to start extracting files from the ROM into a directory. The file paths should match those of the ROM. For example, if your root directory is named `root`, then you should have a `root\models` folder. Note: It is recommended to extract the entire file system, which can be done with Tinke by simply extracting the root folder.
4. Edit the `paths.txt` file in the MphRead folder. The first line should be a path to the root directory of your extracted MPH files, the second line should be a path to the root of your First Hunt files (or blank if you don't have any), and the third line should be a path where you want your exported files to be placed.
5. Run MphRead once with the command `MphRead -setup`. This will extract all archived files into separate directories so they can be accessed by the viewer and exporter.

## Viewer

To view a model, run MphRead from a command prompt and provide arguments. Examples are provided below. For a guide to viewer controls, see [here](https://github.com/NoneGiven/MphRead/wiki/Viewer-Controls).

```
MphRead -model PickUp_EnergyExp
```

* Loads the PickUp_EnergyExp model. See the [model gallery](https://github.com/NoneGiven/MphRead/wiki/Images:-MPH-Models) or [model list](https://github.com/NoneGiven/MphRead/wiki/Models) for valid model names.

```
MphRead -model TraceGun 5
```

* Loads the TraceGun model with its 6th recolor (green team). See the [recolor list](https://github.com/NoneGiven/MphRead/wiki/Models#recolors) for valid recolor indices.

```
MphRead -room UNIT1_LAND
MphRead -room 27
```

* Both of these commands load the UNIT1_LAND room. See the [room list](https://github.com/NoneGiven/MphRead/wiki/Rooms) for valid room names and indices.

```
MphRead -room "MP3 PROVING GROUND" -model Samus_lod0 2 -model Spire_lod0 3
```

* Loads the MP3 PROVING GROUND room, as well as with both the Samus_lod0 and Spire_lod0 models with different recolors.

## Exporter

Models can be exported with the `-export` argument. There is no recolor index, and either a model name or room name may be passed. Examples:

```
MphRead -export Trace_lod0
MphRead -export Gorea1A_lod0
MphRead -export UNIT3_RM4
MphRead -export "Gorea Prison"
```

The exported files are as follows:

* One texture folder per recolor
* One COLLADA (.dae) file per recolor
* One Python Blender script

Each COLLADA file can be used along with its corresponding textures, but not all exported information is contained in the COLLADA export. The COLLADA file contains mesh, texture, and vertex color information. Material parameters, bone positions, and animation data are all contained in the Python script. It is strongly recommended that the Python script be used to import the models into Blender, from which they can be manipulated and exported as desired.

## Blender Import

### Setup

1. Download and install [Blender](https://www.blender.org/).
2. Locate the `Modules\mph_common.py` file in the MphRead directory and copy it to a directory for Blender scripts.
3. In Blender, open Edit > Preferences and ensure the Data > Scripts path points to the folder with the Python script.

Note: New versions of MphRead will come with new versions of `mph_common.py`. When upgrading to a new version, replace the file in the Blender scripts directory as well.

### Import

After exporting a model, the output files will include a Python script (e.g. `import_Trace_lod0.py`). Drag this file into Blender's Scripting tab.

Before executing the script, observe the variables at the top.

#### Recolor

```python
# recolors: pal_01, pal_02, pal_03, pal_04, pal_Team01, pal_Team02
recolor = 'pal_01'
```

* The comment on the first line provides a list of available recolor names. The variable value should be the name of the recolor you wish to import.

#### Animation

```python
# uv anims: 0, mat anims: 0, node anims: 26, tex anims: 0
uv_index = -1
mat_index = -1
node_index = 0
tex_index = -1
```

* These variables control which animation to import. The comment on the first line provides the total number of available animations of each type. If there are 0 animations, then the only valid index is -1, which indicates no animation. If there are 26 animations, then valid indices are -1 and 0-25.
  * `uv_index` controls the animation of UVs (texture coordinates).
  * `mat_index` controls the animation of material color and alpha.
  * `node_index` controls the animation of bones.
  * `tex_index` controls the animation of texture and palette choice (only used by First Hunt models).
* Currently, there is no way to import multiple animations of one type at once. To import a different animation, open Blender and execute the script with different animation index values.