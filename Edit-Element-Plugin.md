# Explained in this page
1. [What is a plugin edit element](#what)
2. [How to use a plugin edit element](#how)
3. [A working example](#example)

---
## What
A Plugin edit element is a way to load a plugin (native DLL) into the game. Creating a plugin is complicated and requires knowledge of C/C++. Refer to [[this wiki page|Plugin]] to get started developing a plugin for Ty.

---
## How
A plugin element is a very simple edit elements. The only information it needs is the relative path to the plugin DLL.

* The plugin path is relative to the folder that the XML is placed in.
* Do NOT use absolute paths when specifying the plugin path.

## Usage

`<plugin>value</plugin>`

Type | Name | Required | Description | Usage
--- | --- | --- | --- | ---
value | value | Yes | The relative plugin path | `<plugin>my plugin.dll</plugin>`

---
## Example

[Plugin Example](https://github.com/Dnawrkshp/ty-1-tools/blob/master/example-plugin/example-plugin/resource/example-plugin.xml)

```XML
<root>
  <tymod name="Super Speed" version="1.0.0" authors="Dnawrkshp" tyversion="" description="Hold control to enable.">
    <plugin>example-plugin.dll</plugin>
  </tymod>
</root>
```

* The value points to a relative file.

In the provided example, the dll file located at `$(TyInstallationPath)/Mods/example-plugin.dll` is loaded into the Ty.exe process at start and directly changes memory values.