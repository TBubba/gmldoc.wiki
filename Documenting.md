# Documenting

## Format
*Also known as the "General Documentation Format". It is general in the sense that all documentation this program extracts should follow it. It is not directly based on any sort of widespread standard.*

**Starting documentation**  
Typing ``///`` (three forward slashes) starts a *special comment* or *documentation comment* or just *documentation*. Everything that comes after them on the same line will become documentation, just like anything after ``//`` (two forward slashes) becomes a comment.  
```
///This is documentation, the documentation compiler will snap this up.
//And this won't. (this is a comment)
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

**Restrictions**  
There are restrictions on which characters can be used. In the future, UTF-8 (or alike) will be used, but at the moment (7-bit) ASCII is used. This works fine for the most part as long as you are documenting in English.
```
/// Sorry. But 'Å', 'Ä', 'Ö' and the rest of the non-ASCII (7-bit) characters are not supported.
```

--

**Tokens**  
``/// @some_token everything that comes after the token will be used for the tokens purpose``  
Starting a documentation comment with ``@`` indicates that this line will be dedicated to a *token*. Tokens are like functions and will use everything that comes after them (on the same line) as either one or multiple parameters. And just like functions, tokens have "scopes" which means that all tokens can not be user everywhere. Some might work in [scripts](documenting-script#tokens) (like `@param`) while other might in the [game information](documenting-game-information#tokens) (like `@there_is_no_unique_token_here_yet`).

--

**Flags**  
Every script has a collection of flags. Every flag is like a variable and keeps a value. You set the value of a flag by typing its name followed by ``=`` (equals) and then the value. Flags that haven't been changed will keep their default (``def``) value, and flags that are set without ``=`` (and the subsequent value) will be set to their default set (``def-set``) value. Just like the tokens, some flags are specific to [scripts](documenting-script#flags) and some to the [game information](documenting-game-information#flags).  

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