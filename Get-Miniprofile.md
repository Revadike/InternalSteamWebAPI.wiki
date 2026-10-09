# GET /miniprofile/:accountid/json/

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steam-chat.com`, `steamcommunity.com`, or `community.cloudflare.steamstatic.com`
> 
> **Path**: `/miniprofile/:accountid/json/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:accountid` | number | The Steam account number (["W"-part in SteamID3](https://developer.valvesoftware.com/wiki/SteamID#Steam_ID_as_a_Steam_Community_ID)) |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `level` | number | The level |
> | `level_class` | string | The CSS class for the level |
> | `avatar_url` | string | URL of the avatar |
> | `persona_name` | string | `persona name (display name)` |
> | `favorite_badge` | object | The favorite badge |
> | `favorite_badge.name` | string | The name |
> | `favorite_badge.xp` | string | The badge experience points |
> | `favorite_badge.level` | number | The level |
> | `favorite_badge.description` | string | The description |
> | `favorite_badge.icon` | string | URL of the icon |
> | `profile_background` | object | The profile background |
> | `profile_background.video/webm` | string | `TODO` |
> | `profile_background.video/mp4` | string | `TODO` |
> | `avatar_frame` | string | URL of the avatar frame |

## Example
```
GET https://steam-chat.com/miniprofile/110644573/json/?l=english&origin=https://steam-chat.com/
```
```json
{
    "level": 212,
    "level_class": "friendPlayerLevel lvl_200 lvl_plus_10",
    "avatar_url": "https://avatars.fastly.steamstatic.com/732b19889ee7af3d17aae92e60e4421a5e2f93f3_full.jpg",
    "persona_name": "Calamity",
    "favorite_badge": {
        "name": "Years of Service",
        "xp": "700",
        "level": 14,
        "description": "Member since 4 September, 2012.",
        "icon": "https://community.fastly.steamstatic.com/public/images/badges/02_years/steamyears14_80.png"
    },
    "profile_background": {
        "video/webm": "https://shared.fastly.steamstatic.com/community_assets/images/items/1902490/0840ca15050ac442f57292cf9c626852be56c709.webm",
        "video/mp4": "https://shared.fastly.steamstatic.com/community_assets/images/items/1902490/324bc475bb8517be3bce4a8059cc73f291d075b3.mp4"
    },
    "avatar_frame": "https://shared.fastly.steamstatic.com/community_assets/images/items/860950/6e1b5f5977036a189465f5455f2c54722c12883d.png"
}
```