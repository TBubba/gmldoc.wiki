# Game Information
[**Game Information**](http://docs.yoyogames.com/index.html?page=source/dadiospice/000_using gamemaker/game information.html) is a Rich Text File (RTF) located in every Game Maker project. And since Game Maker: Studio, this file is not packaged with the game on compilation, making it a "scratch pad" for the developer.  

Because the file is only available to the developer, and it follows the project when exported, it is an ideal place to store documentation data.

# Format
The scripts documentation format follows the [general documentation format](documenting#format).

# Tokens
*To be announced.*

### Flags

# Object Structure
The *Game Information* is represented by the `ProjectHelp` class.

### `ProjectHelp`
Has class has the following properties:  

| Property Name    | Type         | Description |
|:---------------- |:-------------|:----------- |
| `plaintext`      | `string`     | All the text from the help file converted in to plain text. Not only comments |
| `docs`           | `string`     | The documentation from the help file |
| `docs_split`     | `string[]`   | Same as `docs`, but split on each new line |