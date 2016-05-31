# Game Information
[**Game Information**](http://docs.yoyogames.com/index.html?page=source/dadiospice/000_using gamemaker/game information.html) is a Rich Text File (RTF) located in every Game Maker project. And since Game Maker: Studio, this file is not packaged with the game on compilation, making it a "scratch pad" for the developer.  

Because the file is only available to the developer, and it follows the project when exported, it is an ideal place to store documentation data.

# Format
The scripts documentation format follows the [general documentation format](documenting#format).

# Tokens
| Token Name | Format                      | Description                                                 |
|:---------- |:----------------------------|:----------------------------------------------------------- |
| `@flags`   | `(<flag>(=<value>) )...`    | Sets one or multiple flags to a specific, or set-def, value |

# Flags
| Flag Name | def | set-def | Description |
|:--------- |:---:|:-------:| :---------- |
| `ignore` | `0` | `1` | If the documentation in "Game Information" should be ignored. |
| `nojs` | `1` | `1` | If JavaScript should not be copied to the final docs. |
| `structsidebar` | `1` | `0` | If the script should not shown in the sidebar. |

**`ignore`**  
TODO (not implemented yet, considering to not add it)  

**`nojs`**  
To enable JavaScript, you have to explicitly set the value to `'0'`. And it can only be set once per project, all but the first attempts to set it will be ignored. This is for security reasons, since malicious JavaScript *could* be dangerous to your system. Settings this to `'0'` at the first row is a good idea if you are compiling someone else's project.

**`structsidebar`**  
Short for "structured sidebar". If `'1'`, the sidebar will be structured like in the project file. Otherwise scripts will be listed in a single list in the sidebar.  

# Object Structure
The *Game Information* is represented by the `ProjectHelp` class.

### `ProjectHelp`
Has class has the following properties:  

| Property Name    | Type             | Description |
|:---------------- |:---------------- |:----------- |
| `plaintext`      | `string`         | **All** text from the help file converted in to plain text. |
| `docs`           | `string`         | The documentation from the help file |
| `docs_split`     | `string[]`       | Same as `docs`, but split on each new line |
| `flags`          | `FlagCollection` | All flags from the documentation comments |