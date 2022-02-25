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
> | `[]` | array | `TODO` |
> | `[]steamid` | string | `TODO` |
> | `[]persona_name` | string | `TODO` |
> | `[]avatar_url` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/actions/ajaxlistfriends
```
```json
[
    {
        "steamid": "76561198034957967",
        "persona_name": "MalikQayum",
        "avatar_url": "https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/bc/bc7c8dbc3e6ffb7c6d07066c1024fb26182035ff.jpg"
    },
    {
        "steamid": "76561198003100316",
        "persona_name": "Madjoki",
        "avatar_url": "https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/c8/c8b5e1a4320376939e8577053646d5ff4f045df5.jpg"
    },
    {
        "steamid": "76561198006409530",
        "persona_name": "McKay",
        "avatar_url": "https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/12/12c81cc43c27d3cda02c4228d0a848adf36cda2c.jpg"
    },
    {
        "steamid": "76561197972494985",
        "persona_name": "xPaw",
        "avatar_url": "https://cdn.cloudflare.steamstatic.com/steamcommunity/public/images/avatars/d1/d1fa48a34fbc17b250850ef253f7eba1ce61e68d.jpg"
    }
]
```