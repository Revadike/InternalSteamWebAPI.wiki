# GET /broadcast/ajaxgetstreamersforpage

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxgetstreamersforpage`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `promotionName` | string | No | `TODO` |
> | `clanid` | number | No | The 32-bit account ID of the group |
> | `eventid` | number | No | `TODO` |
> | `test` | boolean | No | `TODO` |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `filtered[]` | array | The filtered broadcasts |
> | `filtered[].accountid` | number | The account ID |
> | `filtered[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `filtered[].title` | string | The title |
> | `filtered[].duration` | number | The duration (in seconds) |
> | `filtered[].viewer_count` | number | The number of viewers |
> | `filtered[].has_adult_content` | number | Whether it has adult content |
> | `filtered[].relay_broadcast_id` | string | The relay broadcast ID |
> | `filtered[].thumbnail_http_address` | string | URL of the thumbnail |
> | `filtered[].whitelist_rank` | number | The whitelist rank |
> | `filtered[].rowversion` | string | The row version |
> | `filtered[].default_selection_priority` | number | The default selection priority |
> | `filtered[].snr` | string | The Steam network request ID |
> | `filtered[].app_name` | string | The app name |
> | `filtered[].app_link` | string | The app URL |
> | `filtered[].app_capsule_image` | string | URL of the app capsule image |
> | `filtered[].popular` | boolean | Whether it is popular |
> | `filtered[].hub_popular` | boolean | Whether it is popular in the hub |
> | `filtered[].broadcaststeamid` | string | The 64-bit SteamID of the broadcaster |
> | `filtered[].store_title` | string | The store title |
> | `filtered[].left_panel` | string | The left panel (HTML) |
> | `filtered[].right_panel` | string | The right panel (HTML) |
> | `filtered[].broadcast_chat_visibility` | string | The broadcast chat visibility |
> | `broadcast_chat_visibility` | string | The broadcast chat visibility |
> | `total_count` | number | The total number of items |
> | `err_msg` | string | The error message |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetstreamersforpage?appid=477160&test=false&cc=NL&l=english
```
```json
{
    "success": 1,
    "filtered": [
        {
            "accountid": 1223113806,
            "appid": 477160,
            "title": "",
            "duration": 117671,
            "viewer_count": 1932,
            "has_adult_content": 0,
            "relay_broadcast_id": "7634450557858037410",
            "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199183379534/6866227240220407086/thumbnail/?broadcast_origin=repo-02-lhr1.broadcast.steamcontent.com:443",
            "whitelist_rank": 0,
            "rowversion": "98299183126",
            "default_selection_priority": 0,
            "snr": "1_5_9__broadcasterid76561199183379534",
            "app_name": "Human: Fall Flat",
            "app_link": "https://store.steampowered.com/app/477160/Human_Fall_Flat/",
            "app_capsule_image": "https://cdn.cloudflare.steamstatic.com/steam/apps/477160/header_292x136.jpg?t=1629989571",
            "popular": true,
            "hub_popular": true,
            "broadcaststeamid": "76561199183379534",
            "store_title": "Watch Curve Digital Play Now",
            "left_panel": "https://cdn.cloudflare.steamstatic.com/steam/apps/477160/broadcast_left_panel.jpg?t=1629989571",
            "right_panel": "https://cdn.cloudflare.steamstatic.com/steam/apps/477160/broadcast_right_panel.jpg?t=1629989571",
            "broadcast_chat_visibility": "remove"
        }
    ],
    "broadcast_chat_visibility": "hide",
    "total_count": 1,
    "err_msg": ""
}
```