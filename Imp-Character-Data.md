Example: https://cdn.indreams.me/b6d07325ba85e66f72901a4e30d1a209

Imp data is compressed as an lz4 stream, once decompressed the file header structure seems to be:

| Type | Details |
|:-|:-|
| `char[4]` | Magic `pmI_` ("_Imp" backwards) |
| `uint32`  | Format revision |