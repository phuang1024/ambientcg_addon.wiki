## User Manual

Start here to install and use the Add-on.

### Installation

Download the latest release zip file
[here](https://github.com/phuang1024/ambientcg_addon/releases/latest/download/ambientcg.zip).
Save it somewhere, and install from Blender's preferences:

1. Open preferences: Edit > Preferences.
2. Click "Install".
3. Find the downloaded zip file and select it.
4. Check the box to enable the add-on.
5. Save preferences (if auto-save is off).

Next, we need to choose an archive directory. The archive directory is where the add-on will
store and search for all textures. More about this later.

Choose a folder to be the archive. You can do this by expanding the add-on's box in preferences.
Keep in mind that the archive folder can get quite large and will contain many textures.

### Installing to the Archive

The archive is empty to start with. First, download textures from [AmbientCG](https://ambientcg.com).
Make sure you download PBR textures, not decals, models, or HDRIs. Save the downloaded zip files
somewhere. Do not rename the files, as the add-on uses the file name.

The add-on's UI can be found in Properties > Material > AmbientCG. Click on the button "Install Files
to Archive" and locate the downloaded zip files. Repeat for each zip file.

![image](https://user-images.githubusercontent.com/64878874/176035930-167e347c-0b99-4073-a8d8-22ce0e7d3446.png)

After installing, click "Refresh" and you should see the installed materials show up.

### Using Materials

Select a material in the box. There are a few options available:

Action: What to do with the selected material?
- Create Node Group: Creates a node group but not a material datablock.
- Create Material: Creates both node group and material datablock. Does not apply the material.
- Apply to Active Slot: Sets active object's active material slot to the material.
- Apply to New Slot: Creates new material slot and applies the material.