# GET /market/suggestedapps

Returns the suggested apps for the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/suggestedapps`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgPlaytime[]` | array | The apps with playtime |
> | `rgPlaytime[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgPlaytime[].img` | string | URL of the app image |
> | `rgPlaytime[].name` | string | The name |
> | `rgInGame[]` | array | The apps currently being played |
> | `rgInGame[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgInGame[].img` | string | URL of the app image |
> | `rgInGame[].name` | string | The name |

## Example
```
GET https://steamcommunity.com/market/suggestedapps
```
```json
{
    "rgPlaytime": [
        {
            "appid": 730,
            "img": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/library_600x900.jpg?t=1791824795",
            "name": "Counter-Strike 2"
        },
        {
            "appid": 440,
            "img": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/440/library_600x900.jpg?t=1757348372",
            "name": "Team Fortress 2"
        }
    ],
    "rgInGame": [
        {
            "appid": 570,
            "img": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/570/6cddc26cb124bd87d3fbacd58cd83ba33e4cb0e7/library_capsule.jpg?t=1791407503",
            "name": "Dota 2"
        }
    ]
}
```
