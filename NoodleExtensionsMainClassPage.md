This is the Main Class page for the Noodle Extensions library.\
This is the heart of this entire library - what allows you to make all your animations. Without it... Well, without it you wouldn't be able to do much really.
# Instance
To create an instance you need to feed it a single `str` value: The `level.dat` path.
```py
import noodleExtensions as NE

lvl = "ExpertPlusStandard.dat" # this is assuming the .py is in the same folder as your level folder

editor = NE.NoodleExtensions(lvl)

# You can name it anything you want. But because in older versions it was called editor, I thought it'd be funny if I named the variable editor too
```
Once an instance is created, you can now use the rest of the functions by doing `editor.[function]`\
