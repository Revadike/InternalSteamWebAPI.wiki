# GET /actions/ajaxlistfriends

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/ajaxlistfriends`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `friends[]` | array | The friends |
> | `friends[].steamid` | string | The 64-bit SteamID |
> | `friends[].persona_name` | string | The persona name |
> | `friends[].avatar_url` | string | URL of the avatar |

## Example
```
GET https://steamcommunity.com/actions/ajaxlistfriends
```
```json
{
    "success": 1,
    "friends": [
        {
            "steamid": "76561198042965266",
            "persona_name": "Revadike",
            "avatar_url": "https:\/\/avatars.fastly.steamstatic.com\/4ab3db0761bdfb0b02c32de00e0924e1270cf81a.jpg"
        }
    ]
}
```