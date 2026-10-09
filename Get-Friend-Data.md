# GET /friends/frienddata

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/friends/frienddata`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `u` | number | No | Steam account ID |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `:appid[].steamid` | string | The 64-bit SteamID |
> | `:appid[].minutes_played` | number | `TODO` |
> | `:appid[].type` | number | The type |

## Example
```
GET https://store.steampowered.com/friends/frienddata
```
```json
{
    "1085660": [
        {
            "steamid": "76561198042965266",
            "type": 3
        },
        {
            "steamid": "76561198042965266",
            "minutes_played": 4275,
            "type": 1
        }
    ],
    "1875830": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 473,
            "type": 1
        }
    ],
    "1430190": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 301,
            "type": 1
        }
    ],
    "2356560": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 293,
            "type": 1
        }
    ],
    "3623530": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 220,
            "type": 1
        }
    ],
    "1545560": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 210,
            "type": 1
        }
    ],
    "795040": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 208,
            "type": 1
        }
    ],
    "861540": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 165,
            "type": 1
        }
    ],
    "1601580": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 148,
            "type": 1
        }
    ],
    "1659420": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 91,
            "type": 1
        }
    ],
    "789260": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 90,
            "type": 1
        }
    ],
    "4962300": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 34,
            "type": 1
        }
    ],
    "649950": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "2321470": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "3061810": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "743900": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "2022670": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "1361510": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ],
    "1159560": [
        {
            "steamid": "76561198042965266",
            "minutes_played": 3,
            "type": 1
        }
    ]
}
```