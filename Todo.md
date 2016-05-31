#Todo

This page will be dedicated to ideas of possible changes or new features. I more or less scribble ideas and sometimes vague descriptions of them. They might not be grammatically correct, or even use the correct terms.

### New features

- **Add type information to parameters and returns**  
Create a new "target" for each parameter (and return) in a script that can be used to set their return value in the documentation. Such as "Real", "String", "1D Array" and "2D Array". And also "Sub-types" such as "ds_*whatever* indices" and "instance indices". Also, allow the user to create their own sub-types and set their description (with a "@sub-type" token or something). Also, create a documentation page dedicated to types and sub-types.

- **Write the front page in the "Game Information"**
Make the compiler read through the "Game Information" and add all non-token lines become text on the front page. Just like the scripts does with documentation comments.

- **Show file structure in sidebar**
Allow the user to choose between the current sidebar style (listing all scripts in a long list) or in a structured style (copying the file-structure from the project file). The latter should be the default, however, a flag should be able to choose between these. `sidebar_structured` (default `'1'`) maybe?