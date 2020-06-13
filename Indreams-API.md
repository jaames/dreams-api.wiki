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

### GET game/count/players

Returns the current number of users playing Dreams

### GET playlist

Returns the news feed, showcases, etc shown on the [indreams.me](https://indreams.me) homepage

