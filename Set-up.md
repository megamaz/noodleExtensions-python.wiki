# Setup
How to setup your python file correctly.
##
Be sure that you have your map ready to play without NE first. (Is it playable?) After that, go to your level's directory (when using MMA2, click `Open Song Folder` in the edit tab)\
## The Python File
Your python file is what you'll be running to edit your level. Here's what it should look like:
```py
import noodleExtensions as NE # the as isn't needed but it makes the code cleaner

level = "level.dat" # replace with the level.dat (not info.dat!)

editor = NE.NoodleExtensions(level)

# animation code goes here

editor.pushChanges() # without this line, all changes you made are essentially never pushed to your level.
```
**What am I looking at??**\
This is the python file. It currently does no animation. Let me explain what's going on;
- `import noodleExtensions as NE` Imports the script into your python file. Otherwise, you can't use it.
- `level = "level.dat"` Specify which level you want to edit.
- `editor = NE.NoodleExtensions(level)` You now have a variable named `editor` -- this variable is what you'll be using the entire script!
- `editor.pushChanges()` puts all the changes you made into your `level.dat` so it's ready to play in-game!