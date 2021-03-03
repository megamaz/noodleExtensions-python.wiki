This is the AssignTrackParent class. It serves as a data container for AssignTrackParent events.
# Create Instance
> The event does not have to exist inside the `level.dat` for an instance to be created.
```py
import noodleExtensions as NE

NE.AssignTrackParent(
    beat=10, # the beat at which the event happens
    tracks=["ExampleTrack01", "ExampleTrack02"], # The tracks to assign
    parentTrack="ExampleParentTrack"
)
```
# Functions
- [`fromDict`](#fromdict)

# Variables
- [`event`](#event)
- [`_time`](#_time)
- [`_tracks`](#_tracks)
- [`_parentTrack`](#_parentTrack)
## fromDict
Creates a new `AssignTrackParent` event from dict data.
> `classmethod` fromdict
- Parameters
  - `data` (dict)
## event
The event in dict form
> `dict` event
## _time
The beat at which the event will happen
> `float` _time
## _tracks
The children tracks
> `list[str]` _tracks
## _parentTrack
The parent track
> `str` _parentTrack
