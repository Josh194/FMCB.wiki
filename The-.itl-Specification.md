(In progress)

.itl (Item Translation List) files are used by the core server to create mappings between objects in different subsystems. The format uses ISO 8859-1 encoding, and is organized into sections. ITL files also contain a small, human-readable header that describes the file. Leading spaces and empty lines will be ignored when parsing.

Header
---
At the top of the file, ITL files must contain a header formatted as such:<br>
```
{
<name>:<value>
<name>:<value>
<name>:<value>
...
}
```
The opening/closing brackets must be on their own lines, and anything after a `:` is considered a value (spaces are allowed).

Available name/value pairs are:
- **version** (required)<br>
The ITL revision being used, must be `itl-1`.
- **encoding** (required)<br>
Defines the text encoding used by the file. At the moment, the only option is `iso-8859-1`.
- **definition**<br>
Tells the core server to apply a definition list ([[The .def Specification]]) to the current file. Definition lists convert human-readable values to subsystem specific internal id's. The associated value should be the relative path to a .def file, and must be terminated by `.def`.

An basic ITL header might look like this:
```
{
    version:1
    encoding:iso-8859-1
    definition:mc.def
    definition:factorio.def
    definition:mcmods/mekanism.def
}
```

Sections
---
Sections are declared via a leading period, and provide information about the lines scoped to them. Sections scopes begin with their declaration, and end when a new section is declared. The ITL specification defines several predefined options (only one at the current time):
- `.map <subsystem id>,<subsystem id>`<br>
Indicates that the section defines translations between the two subsystems identified in the declaration. Translations are in the form of `<name> <name>`, and must use the same order that the subsystem id's were listed in, though translations go in both directions. The core server will search for each name in all linked .def files; if found, it will instead use the id provided by the file, otherwise, the name will be assumed to be internal.<br><br>
An example .map section might look like this:
```
.map mc,fac
    minecraft:stone 13
    minecraft:cobblestone 14

    minecraft:dirt 37
```

Comments
---
Comments can be written by prefixing a line with a hash. While parsing, any lines marked as comments will be skipped. There is no way to write a multi-line comment other than marking each line individually.

An example comment might look like this:
```
# Missing translations for certain mods,
# can someone add some?
```

Example
---
An complete .itl file might look something like this:
```
{
    version:1
    encoding:iso-8859-1
    definition:mc.def
    definition:factorio.def
    definition:mcmods/mekanism.def
}

.map mc,fac
    minecraft:stone 13
    minecraft:cobblestone 14

    minecraft:dirt 37

.map fac,civ
    23 iron
    26 copper
    # Need to finish metal translations

    45 food
```