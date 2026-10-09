# GET /api/libraryappdetails

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/libraryappdetails`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `status` | number | `1` do have a store page, `2` do not have a store page|
> | `appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `name` | string| Title of the app |
> | `strFullDescription` | string| ABOUT THIS GAME section of the store page (HTML string), empty string if none. |
> | `strSnippet` | string| Short description, length: 200-300 characters, empty string if none. |
> | `rgDevelopers[]` | array | Array of developers |
> | `rgDevelopers[].name` | string | Name of the developer, `null` if none |
> | `rgDevelopers[].url` | string | Website of the developer, `null` if none |
> | `rgPublishers[]` | array | Array of publishers |
> | `rgPublishers[].name` | string | Name of the publisher, `null` if none |
> | `rgPublishers[].url` | string | Website of the publisher, `null` if none |
> | `rgSocialMedia[]` | array | Array of social media |

## Example
```
GET https://store.steampowered.com/api/libraryappdetails/?appid=730
```
```json
{
    "status": 1,
    "appid": "730",
    "name": "Counter-Strike 2",
    "strFullDescription": "[p][img width=\"1194\" height=\"78\"]https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/extras/87184cdf8045cdc8b7a83be42802e634.avif?t=1789251637[/img][/p][p]  [/p][p]For over two decades, Counter Strike has offered an elite competitive experience, one shaped by millions of players from across the globe. And now the next chapter in the CS story is about to begin. This is Counter Strike 2.  \r\n[/p][p]\r\n[/p][p]A free upgrade to CS:GO, Counter Strike 2 marks the largest technical leap in Counter Strike’s history. Built on the Source 2 engine, Counter Strike 2 is modernized with realistic physically-based rendering, state of the art networking, and upgraded Community Workshop tools.  \r\n[/p][p]\r\n[/p][p]In addition to the classic objective-focused gameplay that Counter Strike pioneered in 1999, Counter Strike 2 features: \r\n[/p][p]\r\n[/p][list][*][p]All-new CS Ratings with the updated Premier mode\r\n[/p][/*][*][p]Global and Regional leaderboards\r\n[/p][/*][*][p]Upgraded and overhauled maps\r\n[/p][/*][*][p]Game-changing dynamic smoke grenades\r\n[/p][/*][*][p]Tick-rate-independent gameplay\r\n[/p][/*][*][p]Redesigned visual effects and audio\r\n[/p][/*][*][p]All items from CS:GO moving forward to CS2[/p][/*][/list]",
    "strSnippet": "For over two decades, Counter-Strike has offered an elite competitive experience, one shaped by millions of players from across the globe. And now the next chapter in the CS story is about to begin. This is Counter-Strike 2.",
    "rgDevelopers": [
        {
            "name": "Valve",
            "url": "https://store.steampowered.com/developer/valve"
        }
    ],
    "rgPublishers": [
        {
            "name": "Valve",
            "url": "https://store.steampowered.com/publisher/valve"
        }
    ],
    "rgSocialMedia": []
}
```