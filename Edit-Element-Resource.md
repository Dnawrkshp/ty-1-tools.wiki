# Explained in this page
1. [What is a resource edit element](#what)
2. [How to use a resource edit element](#how)
3. [A working example](#example)

---
## What
A Resource edit element is a way to import a file or folder into the [[PC_External|PC_External]] directory. In most cases, this is a way to replace existing resources the game loads with your own custom ones. So if you'd like to reskin Ty to be a ninja, you'd import the appropriate textures using this edit element.

---
## How
A resource element is one of the more simpler edit elements. The only information it needs is the source directory/file and the destination directory/file.

* The source path is relative to the Mods folder the XML is placed in.
* The destination path is relative to the [[PC_External|PC_External]] directory.
* Do NOT use absolute paths when specifying the source and destination.

## Usage

Name | Type | Description | Usage
--- | --- | --- | ---
source | attribute | The source file or folder | source="my modded ui thunderegg.dds"
dest | attribute | The destination file or folder | dest="prop_common_thunderegg.dds"

---
## Example

[Resource Example](https://github.com/Dnawrkshp/ty-1-tools/blob/master/mod-manager/Examples/single%20mod.xml)
```XML
<root>
	<tymod name="Main Menu Music Override" version="1.0.0" tyversion="" authors="Dnawrkshp" description="Chew Z by ADHDJ (https://soundcloud.com/adhdjklol/chew-z-1)">
		<resource source="SingleMod/Chew_Z_ADHDJ.ogg" dest="music_frontend.ogg"></resource>
	</tymod>
</root>
```

* The `source` attribute points to a relative file.
* The `dest` attribute points to a relative file.

In the provided example, the file located at `$(TyInstallationPath)/Mods/SingleMod/Chew_Z_ADHDJ.ogg` is copied into `$(TyInstallationPath)/PC_External/music_frontend.ogg` and effectively changes the Main Menu music.