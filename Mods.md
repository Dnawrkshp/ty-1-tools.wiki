# Contents
 * [Creating your XML file](#creating-your-xml-file)
 * [Setting up your new XML mod](#setting-up-your-new-xml-mod)
 * [Defining the mod](#defining-the-mod)
 * [Next Steps](#next-steps)

---
## Creating your XML file
Open your file browser to your installation of Ty. Create the directory `Mods` in this directory if it does not already exist. Open the new `Mods` directory and create a new XML file.

* On Windows, in order to create an XML file, you may have to disable the Hide Extensions option for File Explorer.
* When choosing a name for your XML file, please choose something unique (not `mod.xml`) so it doesn't replace a different mod.
* All XML files must be placed within the `Mods` folder. They will not be read from any subdirectories.

---
## Setting up your new XML mod
After creating your XML file, we need to open it up and add a root element and a tymod element.

* You may only have one root element in your XML mod, but you can have multiple tymod elements.
```XML
<root>
  <tymod>

  </tymod>
</root>
```

---
## Defining the mod
Next we must add attributes for a name, authors, a mod version, a ty version dependency, and a description.

* Only the name is required, but all are advised.
* For more information on version dependencies, refer to the [[Version Dependency wiki page|Version-Dependency]]
```XML
<root>
  <tymod name="My Mod" authors="Me, Me, and Me" version="1.0.0" tyversion="[]" description="The bestest ever">

  </tymod>
</root>
```

---
## Next Steps
That's a basic implementation. It doesn't do anything, and it won't show up in the manager until it does.

Now you can add [[Edit Elements|Edit-Elements]] to make your new mod actually do something.