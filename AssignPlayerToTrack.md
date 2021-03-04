This is the AssignPlayerToTrack library. It serves as a simple data container for AssignPlayerToTrack event.
# Create Instance
> The event does not have to exist inside the `level.dat` for an instance to be created
```py
import noodleExtensions as NE

NE.AssignPlayerToTrack(10, "ExampleTrack")
```
To remove the player from the track, set the track to `None`
# Functions
- [`fromDict`](#fromdict)
# Variables
- [`event`](#event)
- [`_time`](#_time)
- [`_track`](#_track)
## fromDict
Creates a new AssignPlayerToTrack from a dict event
> `classmethod` fromDict
<!---->
- Parameters
  - `data` (dict)
## event
The event in dict form
> `dict` event
## _time
The beat at which the event happens
> `float` _time
## _track
The track the player is assigned to
> `str` _track
