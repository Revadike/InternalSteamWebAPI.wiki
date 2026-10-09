# GET /workshop/ajaxfindworkshops

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/workshop/ajaxfindworkshops`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `searchText` | string | Yes | The search term |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[]name` | string | The name |
> | `[]icon` | string | URL of the icon |
> | `[]logo` | string | URL of the logo |

## Example
```
GET https://steamcommunity.com/workshop/ajaxfindworkshops/?searchText=team%20fortress%202
```
```json
[
    {
        "appid": 440,
        "name": "Team Fortress 2",
        "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg",
        "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/440/capsule_184x69.jpg?t=1757348372"
    },
    {
        "appid": 3826520,
        "name": "Team Fortress 2: Gold Rush",
        "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/3826520/8e09492f0503b54ce9f718c0d950dd92f56dfac2.jpg",
        "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3826520/ad71b2b0a88c0d0491cdee300f8b0e7a5b5c01f5/capsule_184x69.jpg?t=1763915699"
    }
]
```