# GET /actions/ajaxgetbadgeinfo

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/actions/ajaxgetbadgeinfo`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | string | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `badgeid` | string | Yes | The ID of the badge we are interested in |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `badgeid` | number | The badge ID |
> | `level` | number | The level |
> | `xp` | number | The badge experience points |
> | `completion_time` | number | `TODO` |


## Example
```
GET https://steamcommunity.com/actions/ajaxgetbadgeinfo?appid=440&badgeid=1
```
```json
{
    "success": 1,
    "badgeid": 1,
    "level": 15,
    "xp": 750,
    "completion_time": 1307467453
}
```