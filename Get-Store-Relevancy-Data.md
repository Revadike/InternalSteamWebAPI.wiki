# GET /explore/ajaxgetstorerelevancedata

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/explore/ajaxgetstorerelevancedata`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | string | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `results` | object | The results |
> | `results.similar_played_apps[]` | array | Apps similar to the played apps |
> | `results.similar_played_apps[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `results.similar_played_apps[].name` | string | The name |
> | `results.similar_played_apps[].playtime_2weeks` | number | Playtime in the last 2 weeks (minutes) |
> | `results.similar_played_apps[].playtime_forever` | number | Total playtime (minutes) |
> | `results.similar_played_apps[].img_icon_url` | string | URL of the icon image |
> | `results.similar_played_apps[].friendly_name` | string | The friendly name |
> | `results.similar_played_apps[].last_playtime` | number | Unix timestamp of the last playtime |
> | `results.similar_played_apps[].community_visible_stats` | boolean | Whether community stats are visible |
> | `results.similar_played_apps[].in_game` | number | Whether the user is currently in-game |
> | `results.similar_played_apps[].type` | string | The type |
> | `results.similar_played_apps[].rolled_up_to_parent` | boolean | Whether the app's playtime is rolled up to its parent |
> | `results.similar_played_apps[].playtime_since_requested_date` | number | Playtime since the requested date (minutes) |
> | `results.similar_played_apps[].playtime_windows_forever` | number | Total Windows playtime (minutes) |
> | `results.similar_played_apps[].playtime_mac_forever` | number | Total macOS playtime (minutes) |
> | `results.similar_played_apps[].playtime_linux_forever` | number | Total Linux playtime (minutes) |
> | `results.similar_played_apps[].last_windows_playtime` | number | Unix timestamp of the last Windows playtime |
> | `results.similar_played_apps[].last_mac_playtime` | number | Unix timestamp of the last macOS playtime |
> | `results.similar_played_apps[].last_linux_playtime` | number | Unix timestamp of the last Linux playtime |
> | `results.similar_played_apps[].last_playtime_after_gap` | number | Unix timestamp of the last playtime after a gap |
> | `results.similar_played_apps[].first_playtime` | number | Unix timestamp of the first playtime |
> | `results.similar_played_apps[].first_windows_playtime` | number | Unix timestamp of the first Windows playtime |
> | `results.similar_played_apps[].first_mac_playtime` | number | Unix timestamp of the first macOS playtime |
> | `results.similar_played_apps[].first_linux_playtime` | number | Unix timestamp of the first Linux playtime |

## Example
```
GET https://store.steampowered.com/explore/ajaxgetstorerelevancedata?appid=440
```
```json
{
    "success": 1,
    "results": {
        "similar_played_apps": [
            {
                "appid": 1085660,
                "name": null,
                "playtime_2weeks": 4301,
                "playtime_forever": 703937,
                "img_icon_url": null,
                "friendly_name": null,
                "last_playtime": 1791504792,
                "community_visible_stats": null,
                "in_game": null,
                "type": null,
                "rolled_up_to_parent": null,
                "playtime_since_requested_date": null,
                "playtime_windows_forever": 702241,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "playtime_deck_forever": 0,
                "last_windows_playtime": 1791504792,
                "last_mac_playtime": 0,
                "last_linux_playtime": 0,
                "last_deck_playtime": null,
                "last_playtime_after_gap": 1645135903,
                "first_playtime": 1570199020,
                "first_windows_playtime": 1570199020,
                "first_mac_playtime": 0,
                "first_linux_playtime": 0,
                "first_deck_playtime": null,
                "playtime_disconnected": 500
            },
            {
                "appid": 1237970,
                "name": null,
                "playtime_2weeks": 0,
                "playtime_forever": 28829,
                "img_icon_url": null,
                "friendly_name": null,
                "last_playtime": 1667924469,
                "community_visible_stats": null,
                "in_game": null,
                "type": null,
                "rolled_up_to_parent": null,
                "playtime_since_requested_date": null,
                "playtime_windows_forever": 28829,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "playtime_deck_forever": 0,
                "last_windows_playtime": 1667924469,
                "last_mac_playtime": 0,
                "last_linux_playtime": 0,
                "last_deck_playtime": null,
                "last_playtime_after_gap": 1664842728,
                "first_playtime": 1592534007,
                "first_windows_playtime": 1592534007,
                "first_mac_playtime": 0,
                "first_linux_playtime": 0,
                "first_deck_playtime": null,
                "playtime_disconnected": 0
            },
            {
                "appid": 1172470,
                "name": null,
                "playtime_2weeks": 0,
                "playtime_forever": 294,
                "img_icon_url": null,
                "friendly_name": null,
                "last_playtime": 1620757826,
                "community_visible_stats": null,
                "in_game": null,
                "type": null,
                "rolled_up_to_parent": null,
                "playtime_since_requested_date": null,
                "playtime_windows_forever": 294,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "playtime_deck_forever": 0,
                "last_windows_playtime": 1620757826,
                "last_mac_playtime": 0,
                "last_linux_playtime": 0,
                "last_deck_playtime": null,
                "last_playtime_after_gap": 0,
                "first_playtime": 1620400578,
                "first_windows_playtime": 1620400578,
                "first_mac_playtime": 0,
                "first_linux_playtime": 0,
                "first_deck_playtime": null,
                "playtime_disconnected": 0
            }
        ]
    }
}
```