# GET /updated/ajaxgetmyappsraw

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/updated/ajaxgetmyappsraw`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `page` | number | No | Index of the page |
> | `numPerPage` | number | No | The amount of items per page |
> | `includeAnnouncements` | boolean | No | Whether to include announcements (not working?) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `1` if successful, see [steam errors](https://steamerrors.com/) |
> | `apps[]` | array | Array of apps |
> | `apps[].appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `apps[].date` | number | Timestamp when it was updated |
> | `apps[].can_play` | bool | Indicates it can be played? |
> | `apps[].playtime` | number | Total playtime of the app |
> | `apps[].announcementid` | number | ID of the announcement |

## Example
```
GET https://store.steampowered.com/updated/ajaxgetmyappsraw?page=1&numPerPage=500&includeAnnouncements=true
```
```json
{
    "success": 1,
    "apps": [
        {
            "appid": 3218710,
            "date": 1791566980,
            "can_play": true,
            "playtime": 0,
            "announcementid": "670630562731395667"
        },
        // ...
    ]
}
```