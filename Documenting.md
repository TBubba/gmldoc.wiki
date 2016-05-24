# Documenting
Each script has four components;

* **Usage** eg. my_cool_script(arg0,arg1)
* **Description** eg. Simply adds the two arguments together.
* **Parameters** in the format eg. arg0 The first argument to the function
* **Return Statement** eg. An awesome value that you probably want to deal with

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

Documentation like this is useful because it easy to do and your users can simply look at your scripts to get all the information that's available in the API reference. It's about not having to make documentation a separate, pain-staking task, it should all just come together.