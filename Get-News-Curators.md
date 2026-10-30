# GET /events/ajaxgetnewscurators

Returns the list of Steam News curators (press groups with RSS feeds) and the vanity info of their groups, used to populate the Steam News Hub.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/events/ajaxgetnewscurators`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `newscuratorinfo[]` | array | Array of news curator entries |
> | `newscuratorinfo[].clanAccountID` | number | The 32-bit account ID of the group |
> | `newscuratorinfo[].followers` | number | The number of followers |
> | `groupvanityinfo[]` | array | Array of group vanity info objects |
> | `groupvanityinfo[].success` | number | Whether the request was successful |
> | `groupvanityinfo[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) (`null` for news curators) |
> | `groupvanityinfo[].clanAccountID` | number | The 32-bit account ID of the group |
> | `groupvanityinfo[].clanSteamIDString` | string | The 64-bit SteamID of the group |
> | `groupvanityinfo[].member_count` | number | The number of group members |
> | `groupvanityinfo[].vanity_url` | string | The vanity URL of the group |
> | `groupvanityinfo[].is_ogg` | boolean | Whether the group is an Official Game Group |
> | `groupvanityinfo[].is_creator_home` | boolean | Whether the group is a creator home |
> | `groupvanityinfo[].is_curator` | boolean | Whether the group is a curator |
> | `groupvanityinfo[].has_rss_feed` | boolean | Whether the group has an RSS feed |
> | `groupvanityinfo[].rss_language` | number | Language of the RSS feed |
> | `groupvanityinfo[].avatar_full_url` | string | URL of the avatar |
> | `groupvanityinfo[].avatar_medium_url` | string | URL of the medium-sized avatar |
> | `groupvanityinfo[].group_name` | string | The name of the group |
> | `groupvanityinfo[].creator_page_bg_url` | string | URL of the creator page background image |
> | `groupvanityinfo[].partner_events_enabled` | boolean | Whether partner events are enabled |

## Example
```
GET https://store.steampowered.com/events/ajaxgetnewscurators?origin=https:%2F%2Fstore.steampowered.com%2F
```
```json
{
    "success": 1,
    "newscuratorinfo": [
        {
            "clanAccountID": 1850,
            "followers": 730521
        },
        {
            "clanAccountID": 33526,
            "followers": 314387
        },
        // ...
    ],
    "groupvanityinfo": [
        {
            "success": 1,
            "appid": null,
            "clanAccountID": 1850,
            "clanSteamIDString": "103582791429523258",
            "member_count": 730522,
            "vanity_url": "pcgamer",
            "is_ogg": false,
            "is_creator_home": false,
            "is_curator": true,
            "has_rss_feed": true,
            "rss_language": 0,
            "avatar_full_url": "https://avatars.fastly.steamstatic.com/34d4bab3b6498bb01628743690073644276faa4a_full.jpg",
            "avatar_medium_url": "https://avatars.fastly.steamstatic.com/34d4bab3b6498bb01628743690073644276faa4a_medium.jpg",
            "group_name": "PC Gamer",
            "creator_page_bg_url": "https://clan.fastly.steamstatic.com/images/1850/a0ee410874be6c84accf59a7e3dcdf09edcaafd7.jpg",
            "partner_events_enabled": true
        },
        // ...
    ]
}
```
