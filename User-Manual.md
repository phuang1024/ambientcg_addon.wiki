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

Create a new folder to be the archive. You can do this by expanding the add-on's box in
preferences and choosing a directory. Keep in mind that the archive folder can get quite
large and will contain many textures.

### Installing to the Archive

The archive is empty to start with. First, download textures from [AmbientCG](https://ambientcg.com).
Make sure you download PBR textures, not decals, models, or HDRIs. Save the downloaded zip files
somewhere **not in the archive**. Do not rename the files, as the add-on uses the file name.

The add-on's UI can be found in Properties > Material > AmbientCG. Click on the button "Install Files
to Archive" and locate the downloaded zip files. Repeat for each zip file.

![image](https://user-images.githubusercontent.com/64878874/176035930-167e347c-0b99-4073-a8d8-22ce0e7d3446.png)

After installing, click "Refresh" and you should see the installed materials show up.

### Archive Directory vs Project Directory

The archive is a local database of textures stored somewhere on your computer. It starts out empty,
and grows as you add more materials to it.

The project folder is specific to one project or blend file. This is where you save the blend file.
It is usually separate from the archive. When you use the add-on, textures are either copied or
linked (see below) from the archive to the project directory.

If you don't save the blend file (e.g. for a 1 minute project), the project directory is your home
directory (`C:\Users\username` on Windows and `/home/username` on Linux).

### Using Materials

Select a material in the box. There are a few options available:

Action: What to do with the selected material?

- Create Node Group: Creates a node group but not a material datablock.
- Create Material: Creates both node group and material datablock. Does not apply the material.
- Apply to Active Slot: Sets active object's active material slot to the material.
- Apply to New Slot: Creates new material slot and applies the material.

File Action: How to handle the texture files?

- Symlink to Project: Create a symbolic link (kind of like a link on a website) from the blend file's
  project directory linking to the archive directory. This saves disk space and is safe, because
  the blend file's location can be moved with the symlink. Symlinks are not available on Windows.
- Copy to Project: Copies texture files to blend file's directory. Similar to a symlink, the blend
  file can be moved with the texture files. This uses more disk space.
- Reference Archive: Don't copy files, and image textures load directly from the archive. This is
  not safe, because Blender uses relative paths. Blender will not be able to read the textures if the
  blend file is moved. However, this option is useful for small projects where you don't want to create
  a folder for textures.

You can change where textures are copied or symlinked from the Folder property. For example, setting
the folder to "//textures" will result in this folder structure:

```
Project
|__ textures
|   |__ Wood001
|   ...
|
|__ project.blend
```

If your blend file is not saved, the default path is your home directory. In cases where you don't
save the blend, it may be better to choose "Reference Archive" to avoid putting textures in your
home directory.

After adjusting the choices, click "Load Material" to load the material.