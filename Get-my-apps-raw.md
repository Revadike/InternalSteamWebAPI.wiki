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
> | `origin` | `TODO` | no | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `1` if successful |
> | `apps[]` | array | `array of apps` |
> | `apps[].appid` | string | `The Steam` [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `apps[].date` | number | `timestamp when it was updated` |
> | `apps[].can_play` | bool | `indicates it can be played?` |
> | `apps[].playtime` | number | `total playtime of the app` |
> | `apps[].announcementid` | number | `id of the announcement` |

## Example
```
GET https://store.steampowered.com/updated/ajaxgetmyappsraw
```
```json
{
    "success": 1,
    "apps": [
        {
            "appid": 1201240,
            "date": 1625447633,
            "can_play": true,
            "playtime": 0,
            "announcementid": "5652561542224316798"
        }
    ]
}
```