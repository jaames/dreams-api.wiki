This API is used by the frontend of the official [indreams.me](https://indreams.me) website, and is available under `https://indreams.me/api/`. Luckily not all of the endpoints require PSN auth, so it's possible to scrape some metadata for users/dreams/collections/etc from here.

## HMAC Auth Headers

These headers must be sent with every request, or the server will get very angry and spit an error at you:

| Header | Value |
|:-|:-|
| `X-Auth` | Hash digest as a hex string |
| `X-TS` | Current time in seconds |

The hash is an sha-256 HMAC using the key `gUkXp2s5v8y/B?E(H+MbQeThWmYq3t6w`. It's calculated from the following data, in order:
 - The request body (only if the request method is POST)
 - The request path (not including the domain but including the query string)
 - The current time (in seconds, as a string)

## Endpoints

The following methods are available with only HMAC auth headers:

| Method | Path |
|:-|:-|
| `GET` | [`game/count/players`](#get-gamecountplayers) |
| `GET` | [`playlist`](#get-playlist) |
| `GET` | [`playlist/search`](#get-playlistsearch) |
| `GET` | [`user/profile`](#get-userprofile) |
| `GET` | [`user/creations`](#get-usercreations) |
| `GET` | [`user/photos`](#get-userphotos) |
| `GET` | [`user/streamed`](#get-userstreamed) |
| `GET` | [`user/followers`](#get-userfollowers) |
| `GET` | [`user/following/users`](#get-userfollowingusers) |
| `GET` | [`user/following/creations`](#get-userfollowingcreations) |

### GET game/count/players

Returns the current number of users playing Dreams

### GET playlist

Returns the news feed, showcase playlists, etc shown on the [indreams.me](https://indreams.me) homepage

### GET playlist/search

Returns 

| Query param | Optional | Details |
|:-|:-|:-|
| `filter` | Yes | TODO |
| `sort` | Yes | Values documented below |
| `start` | Yes | Pagination start offset, max is `999` |

`sort` values:

| Value |
|:-|
| `Busiest` |
| `RecentlyAddedGraphEdge` |
| `MostLiked` |
| `MostPlayed` |
| `MostRecent` |
| `MostUsed` |
| `MostVotes` |
| `Recommended` |
| `ReleaseDate` |
| `Trending` |
| `User_Level` |
| `User_OnlineStatus` |

### GET user/profile

| Query param | Optional | Details |
|:-|:-|:-|
| `userId` | No | User's indreamsID |

### GET user/creations

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |
| `categories` | Yes | Array of categories |
| `tags` | Yes | Array of tag IDs |
| `type` | Yes | [CreationType](#creationtype) |
| `sort` | Yes | Values documented below |

`sort` values:

| Value |
|:-|
| `recommended` |
| `trending` |
| `releasedate` |
| `mostrecent` |
| `mostliked` |
| `mostplayed` |
| `mostused` |

### GET user/photos

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |

### GET user/streamed

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |
| `categories` | Yes | Array of categories |
| `tags` | Yes | Array of tag IDs |
| `type` | Yes | [CreationType](#creationtype) |
| `sort` | Yes | Values documented below |

`sort` values:

| Value |
|:-|
| `recommended` |
| `trending` |
| `releasedate` |
| `mostrecent` |
| `mostliked` |
| `mostplayed` |
| `mostused` |

### GET user/followers

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |
| `sort` | Yes | Values documented below |
| `persona` | Yes |Values documented below |

`sort` values:

| Value |
|:-|
| `recommended` |
| `trending` |
| `useronline` |
| `userlevel` |
| `mostliked` |

`persona` values:

| Value |
|:-|
| `player` |
| `designer` |
| `artist` |
| `animator` |
| `audio` |
| `curator` |

### GET user/following/users

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |
| `sort` | Yes | Values documented below |
| `persona` | Yes |Values documented below |

`sort` values:

| Value |
|:-|
| `recommended` |
| `trending` |
| `useronline` |
| `userlevel` |
| `mostliked` |

`persona` values:

| Value |
|:-|
| `player` |
| `designer` |
| `artist` |
| `animator` |
| `audio` |
| `curator` |

### GET user/following/creations

| Query param | Optional | Details |
|:-|:-|:-|
| `id` | No | User's indreamsID |
| `start` | Yes | Pagination offset |
| `categories` | Yes | Array of categories |
| `tags` | Yes | Array of tag IDs |
| `type` | Yes | [CreationType](#creationtype) |
| `sort` | Yes | Values documented below |

`sort` values:

| Value |
|:-|
| `recommended` |
| `trending` |
| `releasedate` |
| `mostrecent` |
| `mostliked` |
| `mostplayed` |
| `mostused` |

## Types

### CreationType

| Value |
|:-|
| `dreams` |
| `scenes` |
| `elements` |
| `collections` |

### PersonaType

| Key | Value |
|:-|:-|
| `e` | `EXPLORER` |
| `c` | `CREATOR` |
| `a` | `ARTIST` |
| `n` | `ANIMATOR` |
| `m` | `MAESTRO` |
| `u` | `CURATOR` |
