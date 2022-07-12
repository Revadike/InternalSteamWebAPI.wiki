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
> | `appid` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `results` | object | `TODO` |
> | `results.similar_played_apps[]` | array | `TODO` |
> | `results.similar_played_apps[].appid` | number | `TODO` |
> | `results.similar_played_apps[].name` | object | `TODO` |
> | `results.similar_played_apps[].playtime_2weeks` | number | `TODO` |
> | `results.similar_played_apps[].playtime_forever` | number | `TODO` |
> | `results.similar_played_apps[].img_icon_url` | object | `TODO` |
> | `results.similar_played_apps[].friendly_name` | object | `TODO` |
> | `results.similar_played_apps[].last_playtime` | number | `TODO` |
> | `results.similar_played_apps[].community_visible_stats` | object | `TODO` |
> | `results.similar_played_apps[].in_game` | object | `TODO` |
> | `results.similar_played_apps[].type` | object | `TODO` |
> | `results.similar_played_apps[].rolled_up_to_parent` | object | `TODO` |
> | `results.similar_played_apps[].playtime_since_requested_date` | object | `TODO` |
> | `results.similar_played_apps[].playtime_windows_forever` | number | `TODO` |
> | `results.similar_played_apps[].playtime_mac_forever` | number | `TODO` |
> | `results.similar_played_apps[].playtime_linux_forever` | number | `TODO` |
> | `results.similar_played_apps[].last_windows_playtime` | number | `TODO` |
> | `results.similar_played_apps[].last_mac_playtime` | number | `TODO` |
> | `results.similar_played_apps[].last_linux_playtime` | number | `TODO` |
> | `results.similar_played_apps[].last_playtime_after_gap` | number | `TODO` |
> | `results.similar_played_apps[].first_playtime` | number | `TODO` |
> | `results.similar_played_apps[].first_windows_playtime` | number | `TODO` |
> | `results.similar_played_apps[].first_mac_playtime` | number | `TODO` |
> | `results.similar_played_apps[].first_linux_playtime` | number | `TODO` |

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
                "playtime_2weeks": 661,
                "playtime_forever": 196191,
                "img_icon_url": null,
                "friendly_name": null,
                "last_playtime": 1657546772,
                "community_visible_stats": null,
                "in_game": null,
                "type": null,
                "rolled_up_to_parent": null,
                "playtime_since_requested_date": null,
                "playtime_windows_forever": 194496,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "last_windows_playtime": 1657546772,
                "last_mac_playtime": 0,
                "last_linux_playtime": 0,
                "last_playtime_after_gap": 1645135903,
                "first_playtime": 1570199020,
                "first_windows_playtime": 1570199020,
                "first_mac_playtime": 0,
                "first_linux_playtime": 0
            },
            {
                "appid": 578080,
                "name": null,
                "playtime_2weeks": 28,
                "playtime_forever": 93307,
                "img_icon_url": null,
                "friendly_name": null,
                "last_playtime": 1657032631,
                "community_visible_stats": null,
                "in_game": null,
                "type": null,
                "rolled_up_to_parent": null,
                "playtime_since_requested_date": null,
                "playtime_windows_forever": 11641,
                "playtime_mac_forever": 0,
                "playtime_linux_forever": 0,
                "last_windows_playtime": 1657032631,
                "last_mac_playtime": 0,
                "last_linux_playtime": 0,
                "last_playtime_after_gap": 1642455988,
                "first_playtime": 1498170770,
                "first_windows_playtime": 1578094737,
                "first_mac_playtime": 0,
                "first_linux_playtime": 0
            }
        ]
    }
}
```