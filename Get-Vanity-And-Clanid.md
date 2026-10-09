# GET /ogg/:appid/ajaxgetvanityandclanid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com` or `community.cloudflare.steamstatic.com` (no auth)
> 
> **Path**: `/ogg/:appid/ajaxgetvanityandclanid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `clanAccountID` | number | The 32-bit account ID of the group |
> | `clanSteamIDString` | string | The 64-bit SteamID of the group |
> | `member_count` | number | The number of members |
> | `vanity_url` | string | The vanity URL |
> | `is_ogg` | boolean | Whether it is an Official Game Group |
> | `is_creator_home` | number | Whether it has a creator home |
> | `is_curator` | boolean | Whether it is a curator |
> | `has_visible_store_page` | boolean | Whether it has a visible store page |
> | `avatar_full_url` | string | URL of the full-size avatar |
> | `avatar_medium_url` | string | URL of the medium avatar |
> | `partner_events_enabled` | boolean | Whether partner events are enabled |
> | `group_name` | string | The name of the group |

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
    "member_count": 4951119,
    "vanity_url": "CSGO",
    "is_ogg": true,
    "is_creator_home": 0,
    "is_curator": false,
    "has_visible_store_page": true,
    "avatar_full_url": "https://avatars.fastly.steamstatic.com/8dbc71957312bbd3baea65848b545be9eae2a355_full.jpg",
    "avatar_medium_url": "https://avatars.fastly.steamstatic.com/8dbc71957312bbd3baea65848b545be9eae2a355_medium.jpg",
    "group_name": "Counter-Strike 2",
    "partner_events_enabled": true
}
```