# `<text>`

Displays plain text

## properties
| property | description | value | example |
| --- | --- | --- | --- |
| text | A string containing plain text to display directly | any text |  ```<text text="hello world" />``` |
| endl | Add line-break (`\n`) in the end of component | `true`, `false`| ```<text endl="true">line</text>``` |
| bold | Whether to render the content in bold | `true`, `false` | ```<text bold="true">bold text</text>``` |
| italic | Whether to render the content in italics | `true`, `false` | ```<text italic="true">italic text</text>``` |
| underlined | Whether to underline the contents | `true`, `false` | ```<text underlined="true">underlined text</text>``` |
| strikethrough | Whether to strikethrough the content | `true`, `false` | ```<text strikethrough="true">strike</text>``` |
| obfuscated | Whether to render the content obfuscated | `true`, `false` | ```<text obfuscated="true">You can not read this</text>``` |
| color | The color to render the content in | `black`, `dark_blue`, `dark_green`, `dark_aqua`, `dark_red`, `dark_purple`, `gold`, `gray`, `dark_gray`, `blue`, `green`, `aqua`, `red`, `light_purple`, `yellow`, `white`, `reset`, or 6-digit hexadecimal color format `#<hex>` | ```<text color="#FF0000">this color is red</text>``` |
| font | Text font. See https://minecraft.fandom.com/wiki/Resource_Pack#Fonts | `minecraft:default`,`minecraft:alt` | `<text font="minecraft:alt">alt font</text>` |
| insertion | When the text is shift-clicked by a player, this string is inserted in their chat input. It does not overwrite any existing text the player was writing. This only works in chat messages. | any text | `Player <text insertion="DPOHVAR">DPOHVAR</text> left the game` |
| onclick | Allows for events to occur when the player clicks on text | `run:<command>`, `url:<url to open>`, `suggest:<command>`, `page:<page number>`, `copy:<text>`, empty | `<text onclick="run:/reload">[reload the server]</text>` |

## components
| property | description |
| --- | --- |
| raw text | |
| `<text>` | another text component | 