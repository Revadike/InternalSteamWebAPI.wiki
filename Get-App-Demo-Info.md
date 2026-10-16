# GET /demos/ajaxgetappdemoinfo

Returns the demos associated with the given app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/demos/ajaxgetappdemoinfo`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `demos[]` | array | Array of demo objects (empty for apps without demos) |
>
> ### 500 Internal Server Error
> Returned when the `appid` parameter is missing or invalid.
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `2` |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/demos/ajaxgetappdemoinfo?appid=440
```
```json
{
    "demos": [],
    "success": 1
}
```
