This is the Obstacle class. It is a simple data container for Wall objects.
# Create Instance
> The Wall does not need to exist inside the `level.dat` for the instance to exist.
```py
import noodleExtensions as NE

note = NE.Obstacle(
    beat=1, # the start beat of the wall
    index=1, # The left side of the wall
    type=0, # Crouch/Height wall
    duration=10, # how many beats the wall lasts
    width=0, # How many tiles wide the wall is
    # you can insert custom data as [property]=[data]
    _track="WallTrack",
    _fake=True # this will not kill the player if they stand inside of it
)
```
# Functions
- [`fromDict`](#fromdict)
# Variables
> Any changes made to any of these variables will not affect the note.
- [`obstacle`](#note)
- [`_time`](#_time)
- [`_lineIndex`](#_lineindex)
- [`_type`](#_type)
- [`_duration`](#_duration)
- [`_width`](#_width)
- [`_customData`](_#customdata)
# Usage
### fromDict
Create a new Obstacle object from a Wall data dictionary. `ClassMethod` - no instances are needed to use this.
- **Parameters**: `data` (dict)
### obstacle
The wall's `dict` data.
### _time
The beat at which the wall starts. (also accessible using `Obstacle.obstacle["_time"]`)
### _lineIndex
The left side of the wall. (also accessible using `Obstacle.obstacle["_lineIndex"]`)
### _type
The wall type. (also accessible using `Obstacle.obstacle["_type"]`)
### _duration
The amount of beats the wall lasts. (also accessible using `Obstacle.obstacle["_duration"]`)
### _width
> Width is only accessible through `Obstacle.obstacle["_width"]`)
<!---->
How many tiles wide the wall is.
### _customData
The wall's customData as a `dict`. (also accessible using `Obstacle.obstacle["_customData"]`)