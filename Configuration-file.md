# Syntax
The configuration file consists of groups of key-value pairs. The same syntax is used by several freedesktop.org specifications like the [Desktop Entry Specification](http://freedesktop.org/wiki/Specifications/desktop-entry-spec/)

## Comments
Lines beginning with a `#` and blank lines are considered comments and will be ignored, however they should be preserved across reads and writes of the desktop entry file.

## Group headers

A group header with name groupname is a line in the format:
`[groupname]`
Group names may contain all ASCII characters except for `[` and `]` and control characters.
Multiple groups may not have the same name.

All {key,value} pairs following a group header until a new group header belong to the group.

The group name `Global` is reserved for global configuration.
All other group names define a block on the status line. `groupname` is not displayed at the moment.



## Entries
Entries in the file are {key,value} pairs in the format: `Key=Value`
Space before and after the equals sign should be ignored; the `=` sign is the actual delimiter.
Key names must contain only the characters A-Za-z0-9-.

As the case is significant, the keys Name and NAME are not equivalent.

Multiple keys in the same group may not have the same name. Keys in different groups may have the same name.

### Possible value types
The value types recognized are string, localestring, boolean, and numeric.
* Values of type string may contain all ASCII characters except for control characters.
* Values of type localestring are user displayable, and are encoded in UTF-8.
* Values of type boolean must either be the string `true` or `false`.
* Values of type numeric must be a valid floating point number as recognized by the %f specifier for scanf. 

The escape sequences `\s`, `\n`, `\t`, `\r`, and `\\` are supported for values of type string and localestring, meaning ASCII space, newline, tab, carriage return, and backslash, respectively.

Some keys can have multiple values. In such a case, the value of the key is specified as a plural: for example, string(s). The multiple values should be separated by a semicolon. Those keys which have several values should have a semicolon as the trailing character. Semicolons in these values need to be escaped using `\;`.

### Recognized Keys
This keys can be used in the `Global` section:

| key | description | Value Type |
|-----|-------------|------------|
| logifle | Path to a logfile | string |
| color | Default text color. This will override the color `statusline` if you have it defined at your bar section at the configuration file of i3. Use hexadezimal format (#rrggbb). | string |
| separator | Default value if separator is displayed between blocks | boolean |

This keys can be used in other sections

| key | description | Value Type |
|-----|-------------|------------|
| text | String to display at this block | string |
| short_text | String to display if statusline is getting to long | string |
| color | Font color for text or short_text. Use hexadezimal format (#rrggbb). | string |
| min_width | Minimal width of the block. This can be specified in pixel or a string representation | numeric or string |
| align | align of text if the text is shorter than min_width | left\|right\|centered |
| separator | Display separator between the next block | boolean |
| separator_block_width | width of space betweet two blocks in pixels. The separator is getting centered. | numeric |
| markup | Markup language to use to interpret text | string |
