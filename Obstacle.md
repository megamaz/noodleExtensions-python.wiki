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
- [`obstacle`](#note)
- [`_time`](#_time)
- [`_lineIndex`](#_lineindex)
- [`_type`](#_type)
- [`_duration`](#_duration)
- [`_width`](#_width)
- [`_customData`](_#customdata)
## fromDict
Create a new Obstacle object from a Wall data dictionary.
> `classmethod` fromDict
- Parameters
  - `data` (dict)
## obstacle
The wall's data.
> `dict` obstacle
## _time
The beat at which the wall starts.
> `float` _time
## _lineIndex
The left side of the wall.
> `int` _lineIndex
## _type
The wall type.
> `int` _type
## _duration
The amount of beats the wall lasts.
> `float` _duration
## _width
How many tiles wide the wall is.
> `int` _width\
> The `_width` property is only accessible through `Obstacle.obstacle["_width"]`
## _customData
The wall's customData property.
> `dict` _customData