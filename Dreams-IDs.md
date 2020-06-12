There are two possible formats for IDs. The indreams.me site (and its API) uses Indreams IDs, but I think the longer Dreams ID format is perhaps used internally?

## Indreams ID

These are shorter IDs used on https://indreams.me, matching the regex `/[c|k|m|o|g|j|n|p|r|d|t|u|v|w]{1}[a-zA-Z0-9]{10}/`

## Dreams ID

Longer hexadecimal format matching the regex `/[c|k|m|o|g|j|n|p|r|d|t|u|v|w]{1}[a-f0-9]{14}/`

## ID Type

In both formats, the first character of the ID denotes the type of thing it refers to:

| Char | thingType |
|:-|:-|
| `c` | COLLECTION |
| `k` | COMMENT |
| `m` | DREAM |
| `o` | ELEMENT |
| `g` | GREIF |
| `j` | IDENTITY |
| `n` | NEWS |
| `p` | PHOTO |
| `r` | REVISION |
| `d` | SCENE |
| `t` | TAG |
| `u` | USER |
| `v` | VERSION |
| `w` | WEBPAGE |
