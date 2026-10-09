# GET /actions/SearchApps/:query

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/SearchApps/:query`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:query` | string | The search term |
> 

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `[]` | array | The items |
> | `[]appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[]name` | string | The name |
> | `[]icon` | string | URL of the icon |
> | `[]logo` | string | URL of the logo |

## Example
```
GET https://steamcommunity.com/actions/SearchApps/team%20fortress%202
```
```json
[
    {
        "appid": "440",
        "name": "Team Fortress 2",
        "icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/440/f568912870a4684f9ec76277a1a404dda6bab213.jpg",
        "logo": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/440/capsule_184x69.jpg?t=1757348372"
    }
]
```