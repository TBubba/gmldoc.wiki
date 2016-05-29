# Script
[**Scripts**](http://docs.yoyogames.com/index.html?page=source/dadiospice/001_advanced use/006_scripts.html) are functions written in Game Maker Language (GML). You all know what they are, so there is no point in describing them any further.

# Format
The scripts documentation format follows the [general documentation format](documenting#format).  

**Syntax line**  
If the first line of a script starts with ```///```, it is assumed to be the scripts *syntax*. Here you should type the function name followed by ``(`` and the names of all arguments separated by ``,`` and with a ``)`` at the end. Game Maker already checks for this and displays it in the "Completion Options", we are only taking advantage of that.  
In the scenario below, the first line (``some_script`` and not ``another_script``) will become the syntax given that there are no lines above it. The `syntax` property will be a copy of this.

```
///some_script(and,some,parameters)
///another_script(with,other,parameters,and,all,that)
```
--

# Tokens
| Token Name | Format | Description |
|:---------- |:-------|:----------- |
| `@param`   | `<name> <type> description` | Set the type and description of the named parameter |
| `@return`  | `<type> description` | Sets the type and description of the return value |
| `@flags`   | `(<flag>(=<value>) )...` | Sets one or multiple flags to a specific, or set-def, value |

**@params**  
Example: `@param amount real The amount of seeds in the watermelon`    

**@return**  
Example: `@return string The name of the watermelon`  

### Flags
| Flag Name | def | set-def | Description |
|:--------- |:---:|:-------:| :---------- |
| `private` | `0` | `1` | If the script should not be included in the documentation. |

# Object Structure
Scripts are represented by the `Method` class. Which inherits from the `ProjectItem` type. The `Method` class has the following properties:  

| Property Name | Type |
|:------------- |:----------------- |
| `name`        | `(string)`        |
| `params`      | `(MethodParam[])` |
| `syntax`      | `(string)`        |
| `description` | `(string)`        |
| `ret`         | `(MethodReturn)`  |