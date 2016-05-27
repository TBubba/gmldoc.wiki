#Todo

This page will be dedicated to ideas of possible changes or new features. I more or less scribble ideas and sometimes vague descriptions of them. Since this is a rather new project, the vocabulary is still in progress, making it even more vague.

### New features

- **Add type information to parameters and returns**  
Create a new "target" for each parameter (and return) in a script that can be used to set their return value in the documentation. Such as "Real", "String", "1D Array" and "2D Array". And also "Sub-types" such as "ds_*whatever* indices" and "instance indices". Also, allow the user to create their own sub-types and set their description (with a "@sub-type" token or something). Also, create a documentation page dedicated to types and sub-types.

- **Allow additional docs through game information**  
Make the document compiler look through the "help.rtf" file in the Game Maker project root. This file can be opened and edited through the Game Maker editor, allowing the user to easily change non-script-specific settings or data for the documentation. And since the "game information" no longer gets put into the game after compilation, only the developer will see the it.