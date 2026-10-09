# GET /api/trailerslideshow

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/trailerslideshow/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `status` | number | The status code |
> | `movies[]` | array | The videos |
> | `movies[].name` | string | The name |
> | `movies[].thumbnail` | string | URL of the thumbnail |
> | `movies[].webm` | object | The webm video URLs |
> | `movies[].webm.480` | string | The webm video URLs |
> | `movies[].webm.max` | string | `TODO` |
> | `movies[].target` | object | `TODO` |
> | `movies[].target.id` | number | The unique identifier |
> | `movies[].target.type` | number | The type |
> | `movies[].target.name` | string | The name |
> | `movies[].target.discounted` | boolean | Whether the item is discounted |
> | `movies[].target.discount_percent` | number | The discount percentage |
> | `movies[].target.original_price` | number | The original price |
> | `movies[].target.final_price` | number | The final price |
> | `movies[].target.currency` | string | The currency code |
> | `movies[].target.large_capsule_image` | string | URL of the large capsule image |
> | `movies[].target.small_capsule_image` | string | URL of the small capsule image |
> | `movies[].target.windows_available` | boolean | Whether it is available on Windows |
> | `movies[].target.mac_available` | boolean | Whether it is available on macOS |
> | `movies[].target.linux_available` | boolean | Whether it is available on Linux |
> | `movies[].target.streamingvideo_available` | boolean | Whether streaming video is available |
> | `movies[].target.header_image` | string | URL of the header image |

## Example
```
GET https://store.steampowered.com/api/trailerslideshow/?cc=us&l=english
```
```json
{
    "status": 1,
    "movies": [
        {
            "name": "EA Launch Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256850989/movie.293x165.jpg?t=1632243761",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256850989/movie480_vp9.webm?t=1632243761",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256850989/movie_max_vp9.webm?t=1632243761"
            },
            "target": {
                "id": 877010,
                "type": 0,
                "name": "Beyond Contact",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1499,
                "final_price": 1499,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/877010/capsule_616x353.jpg?t=1632243765",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/877010/capsule_184x69.jpg?t=1632243765",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/877010/header.jpg?t=1632243765",
                "controller_support": "full"
            }
        },
        {
            "name": "Gamedec - Narrative Branching Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256841088/movie.293x165.jpg?t=1625070647",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256841088/movie480_vp9.webm?t=1625070647",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256841088/movie_max_vp9.webm?t=1625070647"
            },
            "target": {
                "id": 917720,
                "type": 0,
                "name": "Gamedec",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2999,
                "final_price": 2699,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_616x353.jpg?t=1632325132",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_184x69.jpg?t=1632325132",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416412,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/header.jpg?t=1632325132"
            }
        },
        {
            "name": "Minecraft Dungeons Ultimate Edition ESRB",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256846364/movie.293x165.jpg?t=1629725709",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256846364/movie480_vp9.webm?t=1629725709",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256846364/movie_max_vp9.webm?t=1629725709"
            },
            "target": {
                "id": 1672970,
                "type": 0,
                "name": "Minecraft Dungeons",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/capsule_616x353.jpg?t=1632342002",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/capsule_184x69.jpg?t=1632342002",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/header.jpg?t=1632342002",
                "controller_support": "full"
            }
        },
        {
            "name": "Celebrating 10 Years of Black Ops",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256785837/movie.293x165.jpg?t=1589836574",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256785837/movie480_vp9.webm?t=1589836574",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256785837/movie_max_vp9.webm?t=1589836574"
            },
            "target": {
                "id": 311210,
                "type": 0,
                "name": "Call of Duty®: Black Ops III",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 5999,
                "final_price": 3599,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_616x353.jpg?t=1624408705",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_184x69.jpg?t=1624408705",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/header.jpg?t=1624408705",
                "controller_support": "full"
            }
        },
        {
            "name": "Early Access Release Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256852510/movie.293x165.jpg?t=1632246172",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256852510/movie480_vp9.webm?t=1632246172",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256852510/movie_max_vp9.webm?t=1632246172"
            },
            "target": {
                "id": 1210320,
                "type": 0,
                "name": "Potion Craft: Alchemist Simulator",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1499,
                "final_price": 1349,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_616x353.jpg?t=1632246176",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_184x69.jpg?t=1632246176",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632848408,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/header.jpg?t=1632246176"
            }
        },
        {
            "name": "Entrenched",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256852718/movie.293x165.jpg?t=1632346103",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256852718/movie480_vp9.webm?t=1632346103",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256852718/movie_max_vp9.webm?t=1632346103"
            },
            "target": {
                "id": 505460,
                "type": 0,
                "name": "Foxhole",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 1999,
                "final_price": 1399,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_616x353_alt_assets_5.jpg?t=1632354826",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_184x69_alt_assets_5.jpg?t=1632354826",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/header_alt_assets_5.jpg?t=1632354826"
            }
        },
        {
            "name": "Gamedec - Official Cinematic Release Date Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256827587/movie.293x165.jpg?t=1622026853",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256827587/movie480_vp9.webm?t=1622026853",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256827587/movie_max_vp9.webm?t=1622026853"
            },
            "target": {
                "id": 917720,
                "type": 0,
                "name": "Gamedec",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2999,
                "final_price": 2699,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_616x353.jpg?t=1632325132",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_184x69.jpg?t=1632325132",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416412,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/header.jpg?t=1632325132"
            }
        },
        {
            "name": "RDR2 60 FPS Trailer (US)",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256767971/movie.293x165.jpg?t=1574881973",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256767971/movie480.webm?t=1574881973",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256767971/movie_max.webm?t=1574881973"
            },
            "target": {
                "id": 1174180,
                "type": 0,
                "name": "Red Dead Redemption 2",
                "discounted": true,
                "discount_percent": 33,
                "original_price": 5999,
                "final_price": 4019,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/capsule_616x353.jpg?t=1618851907",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/capsule_184x69.jpg?t=1618851907",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/header.jpg?t=1618851907"
            }
        },
        {
            "name": "Source of Madness Teaser trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256836901/movie.293x165.jpg?t=1622882162",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256836901/movie480_vp9.webm?t=1622882162",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256836901/movie_max_vp9.webm?t=1622882162"
            },
            "target": {
                "id": 1315610,
                "type": 0,
                "name": "Source of Madness",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1699,
                "final_price": 1699,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/capsule_616x353.jpg?t=1632326414",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/capsule_184x69.jpg?t=1632326414",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/header.jpg?t=1632326414",
                "controller_support": "full"
            }
        },
        {
            "name": "Gameplay Overview",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256848931/movie.293x165.jpg?t=1632129452",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256848931/movie480_vp9.webm?t=1632129452",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256848931/movie_max_vp9.webm?t=1632129452"
            },
            "target": {
                "id": 1283410,
                "type": 0,
                "name": "Tails of Iron",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2499,
                "final_price": 2249,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/capsule_616x353.jpg?t=1632299808",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/capsule_184x69.jpg?t=1632299808",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632502804,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/header.jpg?t=1632299808"
            }
        },
        {
            "name": "Potion Craft Early Access Announcement Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256850135/movie.293x165.jpg?t=1630673972",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256850135/movie480_vp9.webm?t=1630673972",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256850135/movie_max_vp9.webm?t=1630673972"
            },
            "target": {
                "id": 1210320,
                "type": 0,
                "name": "Potion Craft: Alchemist Simulator",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1499,
                "final_price": 1349,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_616x353.jpg?t=1632246176",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_184x69.jpg?t=1632246176",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632848408,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/header.jpg?t=1632246176"
            }
        },
        {
            "name": "Season 5 Gameplay Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256843619/movie.293x165.jpg?t=1626803194",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256843619/movie480_vp9.webm?t=1626803194",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256843619/movie_max_vp9.webm?t=1626803194"
            },
            "target": {
                "id": 1097150,
                "type": 0,
                "name": "Fall Guys: Ultimate Knockout",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 1999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_616x353.jpg?t=1630144986",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_184x69.jpg?t=1630144986",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632931200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/header.jpg?t=1630144986",
                "controller_support": "full"
            }
        },
        {
            "name": "RDR2 Launch Trailer (US)",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256767979/movie.293x165.jpg?t=1574881964",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256767979/movie480.webm?t=1574881964",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256767979/movie_max.webm?t=1574881964"
            },
            "target": {
                "id": 1174180,
                "type": 0,
                "name": "Red Dead Redemption 2",
                "discounted": true,
                "discount_percent": 33,
                "original_price": 5999,
                "final_price": 4019,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/capsule_616x353.jpg?t=1618851907",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/capsule_184x69.jpg?t=1618851907",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1174180/header.jpg?t=1618851907"
            }
        },
        {
            "name": "Update 37 Arms Race",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256796116/movie.293x165.jpg?t=1597251602",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256796116/movie480_vp9.webm?t=1597251602",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256796116/movie_max_vp9.webm?t=1597251602"
            },
            "target": {
                "id": 505460,
                "type": 0,
                "name": "Foxhole",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 1999,
                "final_price": 1399,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_616x353_alt_assets_5.jpg?t=1632354826",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_184x69_alt_assets_5.jpg?t=1632354826",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/header_alt_assets_5.jpg?t=1632354826"
            }
        },
        {
            "name": "NSUNS4 - Opening Animation Trailer - ESRB",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256660474/movie.293x165.jpg?t=1454603684",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256660474/movie480.webm?t=1454603684",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256660474/movie_max.webm?t=1454603684"
            },
            "target": {
                "id": 349040,
                "type": 0,
                "name": "NARUTO SHIPPUDEN: Ultimate Ninja STORM 4",
                "discounted": true,
                "discount_percent": 77,
                "original_price": 2999,
                "final_price": 689,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/capsule_616x353.jpg?t=1611701005",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/capsule_184x69.jpg?t=1611701005",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/header.jpg?t=1611701005",
                "controller_support": "full"
            }
        },
        {
            "name": "Reveal",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256786657/movie.293x165.jpg?t=1591282841",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256786657/movie480_vp9.webm?t=1591282841",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256786657/movie_max_vp9.webm?t=1591282841"
            },
            "target": {
                "id": 1222680,
                "type": 0,
                "name": "Need for Speed™ Heat",
                "discounted": true,
                "discount_percent": 86,
                "original_price": 6999,
                "final_price": 979,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/capsule_616x353.jpg?t=1620488613",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/capsule_184x69.jpg?t=1620488613",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1633366800,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/header.jpg?t=1620488613",
                "controller_support": "full"
            }
        },
        {
            "name": "TWQ CG - EN-US",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256847812/movie.293x165.jpg?t=1629822825",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256847812/movie480_vp9.webm?t=1629822825",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256847812/movie_max_vp9.webm?t=1629822825"
            },
            "target": {
                "id": 1656360,
                "type": 0,
                "name": "Destiny 2: The Witch Queen Deluxe + Bungie 30th Anniversary Bundle",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 9999,
                "final_price": 9999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/capsule_616x353.jpg?t=1631895572",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/capsule_184x69.jpg?t=1631895572",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/header.jpg?t=1631895572",
                "controller_support": "full"
            }
        },
        {
            "name": "GSS_DEMO_Steam_60fps",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256803938/movie.293x165.jpg?t=1602081714",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256803938/movie480_vp9.webm?t=1602081714",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256803938/movie_max_vp9.webm?t=1602081714"
            },
            "target": {
                "id": 1149620,
                "type": 0,
                "name": "Gas Station Simulator",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/capsule_616x353.jpg?t=1632242382",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/capsule_184x69.jpg?t=1632242382",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/header.jpg?t=1632242382"
            }
        },
        {
            "name": "Minecraft Dungeons",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256845359/movie.293x165.jpg?t=1629725726",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256845359/movie480_vp9.webm?t=1629725726",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256845359/movie_max_vp9.webm?t=1629725726"
            },
            "target": {
                "id": 1672970,
                "type": 0,
                "name": "Minecraft Dungeons",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/capsule_616x353.jpg?t=1632342002",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/capsule_184x69.jpg?t=1632342002",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1672970/header.jpg?t=1632342002",
                "controller_support": "full"
            }
        },
        {
            "name": "GamePlay Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256823664/movie.293x165.jpg?t=1614187437",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256823664/movie480_vp9.webm?t=1614187437",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256823664/movie_max_vp9.webm?t=1614187437"
            },
            "target": {
                "id": 1222680,
                "type": 0,
                "name": "Need for Speed™ Heat",
                "discounted": true,
                "discount_percent": 86,
                "original_price": 6999,
                "final_price": 979,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/capsule_616x353.jpg?t=1620488613",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/capsule_184x69.jpg?t=1620488613",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1633366800,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1222680/header.jpg?t=1620488613",
                "controller_support": "full"
            }
        },
        {
            "name": "Source of Madness Early Access Gameplay Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256852445/movie.293x165.jpg?t=1632318423",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256852445/movie480_vp9.webm?t=1632318423",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256852445/movie_max_vp9.webm?t=1632318423"
            },
            "target": {
                "id": 1315610,
                "type": 0,
                "name": "Source of Madness",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1699,
                "final_price": 1699,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/capsule_616x353.jpg?t=1632326414",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/capsule_184x69.jpg?t=1632326414",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1315610/header.jpg?t=1632326414",
                "controller_support": "full"
            }
        },
        {
            "name": "TWQ Gameplay - EN-US",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256847784/movie.293x165.jpg?t=1629822415",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256847784/movie480_vp9.webm?t=1629822415",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256847784/movie_max_vp9.webm?t=1629822415"
            },
            "target": {
                "id": 1656360,
                "type": 0,
                "name": "Destiny 2: The Witch Queen Deluxe + Bungie 30th Anniversary Bundle",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 9999,
                "final_price": 9999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/capsule_616x353.jpg?t=1631895572",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/capsule_184x69.jpg?t=1631895572",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1656360/header.jpg?t=1631895572",
                "controller_support": "full"
            }
        },
        {
            "name": "Winter Army",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256823686/movie.293x165.jpg?t=1614194504",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256823686/movie480_vp9.webm?t=1614194504",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256823686/movie_max_vp9.webm?t=1614194504"
            },
            "target": {
                "id": 505460,
                "type": 0,
                "name": "Foxhole",
                "discounted": true,
                "discount_percent": 30,
                "original_price": 1999,
                "final_price": 1399,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_616x353_alt_assets_5.jpg?t=1632354826",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/capsule_184x69_alt_assets_5.jpg?t=1632354826",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/505460/header_alt_assets_5.jpg?t=1632354826"
            }
        },
        {
            "name": "Season 5 out now! Cinematic Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256843582/movie.293x165.jpg?t=1626803187",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256843582/movie480_vp9.webm?t=1626803187",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256843582/movie_max_vp9.webm?t=1626803187"
            },
            "target": {
                "id": 1097150,
                "type": 0,
                "name": "Fall Guys: Ultimate Knockout",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 1999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_616x353.jpg?t=1630144986",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_184x69.jpg?t=1630144986",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632931200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/header.jpg?t=1630144986",
                "controller_support": "full"
            }
        },
        {
            "name": "Call of Duty®: Black Ops III - 10/18 Black Market Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256672764/movie.293x165.jpg?t=1476830888",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256672764/movie480.webm?t=1476830888",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256672764/movie_max.webm?t=1476830888"
            },
            "target": {
                "id": 311210,
                "type": 0,
                "name": "Call of Duty®: Black Ops III",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 5999,
                "final_price": 3599,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_616x353.jpg?t=1624408705",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_184x69.jpg?t=1624408705",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/header.jpg?t=1624408705",
                "controller_support": "full"
            }
        },
        {
            "name": "MW5Mercs - Legend of the Kestrel Lancers Feature Preview",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256851882/movie.293x165.jpg?t=1632259786",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256851882/movie480_vp9.webm?t=1632259786",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256851882/movie_max_vp9.webm?t=1632259786"
            },
            "target": {
                "id": 1705820,
                "type": 0,
                "name": "MechWarrior 5: Mercenaries - Legend of the Kestrel Lancers",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1705820/capsule_616x353.jpg?t=1632355224",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1705820/capsule_184x69.jpg?t=1632355224",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1705820/header.jpg?t=1632355224"
            }
        },
        {
            "name": "NSUNS4 : E3 Gameplay Trailer ESRB",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256655471/movie.293x165.jpg?t=1447797436",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256655471/movie480.webm?t=1447797436",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256655471/movie_max.webm?t=1447797436"
            },
            "target": {
                "id": 349040,
                "type": 0,
                "name": "NARUTO SHIPPUDEN: Ultimate Ninja STORM 4",
                "discounted": true,
                "discount_percent": 77,
                "original_price": 2999,
                "final_price": 689,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/capsule_616x353.jpg?t=1611701005",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/capsule_184x69.jpg?t=1611701005",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416400,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/349040/header.jpg?t=1611701005",
                "controller_support": "full"
            }
        },
        {
            "name": "Call of Duty®: Black Ops III - 3/22 Black Market Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256662080/movie.293x165.jpg?t=1476830898",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256662080/movie480.webm?t=1476830898",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256662080/movie_max.webm?t=1476830898"
            },
            "target": {
                "id": 311210,
                "type": 0,
                "name": "Call of Duty®: Black Ops III",
                "discounted": true,
                "discount_percent": 40,
                "original_price": 5999,
                "final_price": 3599,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_616x353.jpg?t=1624408705",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/capsule_184x69.jpg?t=1624408705",
                "windows_available": true,
                "mac_available": true,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632762000,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/311210/header.jpg?t=1624408705",
                "controller_support": "full"
            }
        },
        {
            "name": "Gamedec - Launch Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256851692/movie.293x165.jpg?t=1631847777",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256851692/movie480_vp9.webm?t=1631847777",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256851692/movie_max_vp9.webm?t=1631847777"
            },
            "target": {
                "id": 917720,
                "type": 0,
                "name": "Gamedec",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2999,
                "final_price": 2699,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_616x353.jpg?t=1632325132",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/capsule_184x69.jpg?t=1632325132",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632416412,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/917720/header.jpg?t=1632325132"
            }
        },
        {
            "name": "Narrative Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256846372/movie.293x165.jpg?t=1632131142",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256846372/movie480_vp9.webm?t=1632131142",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256846372/movie_max_vp9.webm?t=1632131142"
            },
            "target": {
                "id": 1283410,
                "type": 0,
                "name": "Tails of Iron",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 2499,
                "final_price": 2249,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/capsule_616x353.jpg?t=1632299808",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/capsule_184x69.jpg?t=1632299808",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632502804,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1283410/header.jpg?t=1632299808"
            }
        },
        {
            "name": "Season 4.5 out now!",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256834561/movie.293x165.jpg?t=1620920693",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256834561/movie480_vp9.webm?t=1620920693",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256834561/movie_max_vp9.webm?t=1620920693"
            },
            "target": {
                "id": 1097150,
                "type": 0,
                "name": "Fall Guys: Ultimate Knockout",
                "discounted": true,
                "discount_percent": 50,
                "original_price": 1999,
                "final_price": 999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_616x353.jpg?t=1630144986",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/capsule_184x69.jpg?t=1630144986",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632931200,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1097150/header.jpg?t=1630144986",
                "controller_support": "full"
            }
        },
        {
            "name": "Gameplay Overview Trailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256844822/movie.293x165.jpg?t=1627664586",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256844822/movie480_vp9.webm?t=1627664586",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256844822/movie_max_vp9.webm?t=1627664586"
            },
            "target": {
                "id": 1210320,
                "type": 0,
                "name": "Potion Craft: Alchemist Simulator",
                "discounted": true,
                "discount_percent": 10,
                "original_price": 1499,
                "final_price": 1349,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_616x353.jpg?t=1632246176",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/capsule_184x69.jpg?t=1632246176",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "discount_expiration": 1632848408,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1210320/header.jpg?t=1632246176"
            }
        },
        {
            "name": "GSS_SteamReleaseDateRevealTrailer",
            "thumbnail": "https://cdn.akamai.steamstatic.com/steam/apps/256846349/movie.293x165.jpg?t=1628681995",
            "webm": {
                "480": "http://cdn.akamai.steamstatic.com/steam/apps/256846349/movie480_vp9.webm?t=1628681995",
                "max": "http://cdn.akamai.steamstatic.com/steam/apps/256846349/movie_max_vp9.webm?t=1628681995"
            },
            "target": {
                "id": 1149620,
                "type": 0,
                "name": "Gas Station Simulator",
                "discounted": false,
                "discount_percent": 0,
                "original_price": 1999,
                "final_price": 1999,
                "currency": "USD",
                "large_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/capsule_616x353.jpg?t=1632242382",
                "small_capsule_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/capsule_184x69.jpg?t=1632242382",
                "windows_available": true,
                "mac_available": false,
                "linux_available": false,
                "streamingvideo_available": false,
                "header_image": "https://cdn.akamai.steamstatic.com/steam/apps/1149620/header.jpg?t=1632242382"
            }
        }
    ]
}
```