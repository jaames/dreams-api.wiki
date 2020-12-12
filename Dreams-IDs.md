There are two possible formats for IDs. The indreams.me site and API uses Indreams IDs, there is also a longer Dreams ID format that is used internally and in the PS4 game (?). It's possible to convert between the two.

## Indreams ID

These are shorter IDs used on https://indreams.me, matching the regex `/[c|k|m|o|g|j|n|p|r|d|t|u|v|w]{1}[a-zA-Z0-9]{10}/`

## Dreams ID

Longer (internal?) format matching the regex `/[c|k|m|o|g|j|n|p|r|d|t|u|v|w]{1}[a-f0-9]{14}/`

## ID Type

In both formats, the first character of the ID denotes the type of thing it refers to:

| Char | ThingType | notes
|:-|:-|:-|
| `c` | COLLECTION | |
| `k` | COMMENT | |
| `m` | DREAM | Internally called **m**aps |
| `o` | ELEMENT | Internally called **o**bjects |
| `g` | GREIF | |
| `j` | IDENTITY | User identity |
| `n` | NEWS | |
| `p` | PHOTO | |
| `r` | REVISION | |
| `d` | SCENE | Internally called **d**reams |
| `t` | TAG | |
| `u` | USER | |
| `v` | VERSION | |
| `w` | WEBPAGE | what??? |
