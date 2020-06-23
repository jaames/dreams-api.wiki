Example: https://cdn.indreams.me/b6d07325ba85e66f72901a4e30d1a209

I have no idea how this format works yet, so this page is just for notes.

Possible header:

| Type | Details |
|:-|:-|
| `byte[2]` | unknown, variable, but first byte is nearly always 0xFF |
| `char[4]` | Magic? constant `pmI_` ("_Imp" backwards) |

Compression:

The main contents seem to use some kind of compression, which I haven't been able to identify yet.

I tried various off-the-shelf compression methods, begining at various offsets in the file (to account for a file header of unknown length):

* zlib - can't decompress from anywhere
* lzma - can't decompress from anywhere
* bz2 - can't decompress from anywhere
* [lz4](https://github.com/lz4/lz4) - can't decompress from anywhere
* [zstd](https://facebook.github.io/zstd/) - can't decompress from anywhere
* [brotli](https://github.com/google/brotli) - will consistently think that 0x7 is the start of a brotli stream, but won't actually return any data

One thing of interest is the end of the imp file, which always seems to contain emote strings. I guess this is part of a dict or something, since it doesn't really make sence to store these strings sequentially? In https://cdn.indreams.me/439f97985970793471a4dcf7165f24c3 they can be seen in a more simple form:

* byte - data length
* ascii string

In most other files I've looked at so far, they're in a compressed form:

* byte - uncompressed data length (sometimes this seems to be bit-shifted by one place, don't know why)
* byte - pointer to a previous part of the file, incrementing backwards from the current position
* byte - null, maybe indicates end of the pointer?
* byte - unknown, varies quite a lot, possibly flags and somehow contains the length to read from the pointer position?
* data

It's unclear what identifies whether one of these chunks are compressed or not.