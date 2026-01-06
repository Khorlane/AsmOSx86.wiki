# Overview
For organizational and readability reasons AsmOSx86 has a standard set of prefixes and abbreviations. 

# Prefixes
As one might suspect, these are placed first, in order to indicate a type or a group of tightly couple components.
| Prefix    | Meaning              |
| ----------| ---------------------|
| Cn        | Console              |
| Kb        | Keyboard Driver      |
| Tv        | Text Video Driver    |
| Mm        | Memory Management    |
| Ts        | Task Scheduler       |
| p         | Pointer (an address) |
# Abbreviations 
The preference is to NOT abbreviate, but instead spell it out. For example, `HeadsPerCylinder` instead of `HdCyl` or the like. But some names or parts of a name are used so often that it makes sense to have a standard abbreviation. An example of this case is `Message` which is always abbreviated as `Msg`. As much as possible, avoid abbreviating a word sometimes and other times spelling it out. Consistency is a good thing.
| Abbreviation | Spelled Out |
| -------------| ------------|
| Adr          | Address     |
| Attr         | Attribute   |
| Calc         | Calculate   |
| Char         | Character   |
| Col          | Column      |
| Desc         | Description |
| Dir          | Directory   |
| Fore         | Foreground  |
| Hex          | Hexidecimal |
| Mem          | Memory      |
| Msg          | Message     |
| Ofs          | Offset      |
| Str          | String      |
| Sz           | Size        |
| Tot          | Total       |
| Vid          | Video       |
| Xlate        | Translate   |
