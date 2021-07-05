# GET /ogg/:appid/ajaxgetvanityandclanid/

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: no
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com` or `community.cloudflare.steamstatic.com` (no auth)
> 
> **Path**: `/ogg/:appid/ajaxgetvanityandclanid/`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `appid` | number | `TODO` |
> | `clanAccountID` | number | `TODO` |
> | `clanSteamIDString` | string | `TODO` |
> | `member_count` | number | `TODO` |
> | `vanity_url` | string | `TODO` |
> | `is_ogg` | boolean | `TODO` |
> | `is_creator_home` | number | `TODO` |
> | `is_curator` | boolean | `TODO` |
> | `has_visible_store_page` | boolean | `TODO` |
> | `avatar_full_url` | string | `TODO` |
> | `group_name` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/ogg/730/ajaxgetvanityandclanid/
```
```json
{
    "success": 1,
    "appid": 730,
    "clanAccountID": 3381077,
    "clanSteamIDString": "103582791432902485",
    "member_count": 2911025,
    "vanity_url": "CSGO",
    "is_ogg": true,
    "is_creator_home": 0,
    "is_curator": false,
    "has_visible_store_page": true,
    "avatar_full_url": "https://cdn.akamai.steamstatic.com/steamcommunity/public/images/avatars/69/69f7ebe2735c366c65c0b33dae00e12dc40edbe4_full.jpg",
    "group_name": "Counter-Strike: Global Offensive"
}
```