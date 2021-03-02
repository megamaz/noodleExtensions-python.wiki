This is the Note class. It is a simple data container for note objects.
# Create Instance
> The note does not need to exist inside the `level.dat` for the instance to exist.
```py
import noodleExtensions as NE

note = NE.Note(
    beat=1, # the beat of the note
    index=1, # The left/right position of the note
    layer=0, # the up/down position of the note
    type=0, # the note type
    cutDirection=0, # The cut direction of the note
    # you can insert custom data as [property]=[data]
    _track="NoteTrack",
    _fake=False
)
```
# Functions
- [`fromDict`](#fromdict)
# Variables
> Any changes made to any of these variables will not affect the note.
- [`note`](#note)
- [`_time`](#_time)
- [`_lineIndex`](#_lineindex)
- [`_lineLayer`](#_linelayer)
- [`_type`](#_type)
- [`_cutDirection`](#_cutdirection)
- [`_customData`](_#customdata)
# Usage
### fromDict
Create a new Note object from a Note data dictionary. `ClassMethod` - no instances are needed to use this.
- **Parameters**: `data` (dict)
### note
The note's `dict` data.
### _time
The note's `_time` property. (Also accessible using `Note.note["_time"]`)
### _lineIndex
The note's `_lineIndex` property. (Also accessible using `Note.note["_lineIndex"]`)
### _lineLayer
The note's `_lineLayer` property. (Also accessible using `Note.note["_lineLayer"]`)
### _type
The note's `_type` property. (Also accessible using `Note.note["_type"]`)
### _cutDirection
The note's `_cutDirection` property. (Also accessible using `Note.note["_cutDirection"]`)
### _customData
The note's `_customData` property. (Also accessible using `Note.note["_customData"]`)