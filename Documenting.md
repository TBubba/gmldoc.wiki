# Documenting

## Format
**Creating documentation**  
Typing ``///`` (three forward slashes) starts a *special comment*, *documentation comment* or just *documentation*. Everything that comes after them on the same row will become documentation, just like anything after ``//`` (two forward slashes) becomes a comment.  
```
///This will show up in the documentation, under the current scripts description. (this is documentation)
//And this won't. (this is a comment)
```
--

**Syntax line**  
If the first line of a script starts with ```///```, it is assumed to be the scripts *syntax*. Here you should type the function name followed by ``(`` and the names of all arguments separated by ``,`` and with a ``)`` at the end. Game Maker already checks for this and displays it in the "Completion Options", we are only taking advantage of that.  
In the scenario below, the first line (``some_script`` and not ``another_script``) will become the syntax given that there are no lines above it.

```
///some_script(and,some,parameters)
///another_script(with,other,parameters,and,all,that)
```
--

**Blank spaces**  
Any blank spaces that comes directly after ``///`` will be discarded, no matter how many. This lets you space all your text to suit your preference.  
```
///All these lines will show up
///              without any spaces at the start
///                                                                      in the documentation
```

--

**HTML and tags**  
You can write HTML tags in the documentation. They work just like you would expect HTML to work.  
```
///<a href="google.com">This is a link to google</a>
///<b>And this is some lousy bold text</b>
///<script>alert("Even JavaScript works!")</script>
```

--

**Tokens and targets**  
``/// @some_token everything that comes after the token goes to it's target``  
Starting a documentation comment with ``@`` indicates that this line will be dedicated to a *token*. Tokens are used to select the target of the following text on same line. Targets are the different places in the documentation the text can be placed, like a script parameter or the return value. Or somewhere hidden like the flags.

There are several types of targets:
* **Syntax** One target per script, accessed with the syntax line.
* **Description** One target per script, accessed with any non-token documentation line (except the syntax line).
* **Parameters** 0-15 targets per script, accessed with the ``@param argument`` token, where ``argument`` determines the target.
* **Return** One target per script, accessed with the ``@return`` token.
* **Flags** Accessed with the ``@flags`` token, read more about it in the following section.

--

**Flags**  
Every script has a collection of flags. Every flag is like a variable and keeps a value. You set the value of a flag by typing its name followed by ``=`` (equals) and then the value. Flags that haven't been changed will keep their default (``def``) value, and flags that are set without ``=`` (and the subsequent value) will be set to their default set (``def-set``) value.  

Flags:  
* **private** ``def: False`` ``def-set: True`` If true, the script will not be included in the documentation.
* more to come...

--

### Examples:
```
/// my_cool_script(arg0,arg1)
/// Simply adds the two arguments together.
/// @param arg0 The first argument to the function
/// @param arg1 The second argument to the function
/// @return An awesome value that you probably want to deal with

return argument0 + argument1
```

```
/*
** another_cool_script()
** I prefer stars in my docs
** @return Another value
*/

// This comment is ignored
return 5;
```
You can also use markup in your comments to give headings, bold text and code examples like so;

```
/// my_super_well_documented_function()
/// <p>This is an awesome function that doesn't do very much, but has 
/// awesome documentation.</p>
/// <p>We can add some extra spacing using line breaks and paragraph tags.<p>
/// </br>
/// <h5>Example</h5>
/// <p>Here is an example of how to use this function.</p>
/// <pre>
/// var greeting = my_super_well_documented_function();
/// show_debug_message(greeting);
/// </pre>
/// <b>This will be bold</b>

return "Hello World";
```

## Warnings
**3rd party scripts**  
Since you can use HTML in your scripts documentation, importing 3rd party scripts opens up the possibility for them to spread malicious code, written in languages like JavaScript. Even though the amount of damage such code can make is minimal (as far as I know) and it is **very** unlikely, keep an eye out. And as always, I'm not responsible if that happens.