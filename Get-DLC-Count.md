# GET /dlc/:appid/ajaxgetdlccount

Returns the number of DLC a game has.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/dlc/:appid/ajaxgetdlccount`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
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
> | `count` | number | The number of items |

## Example
```
GET https://store.steampowered.com/dlc/440/ajaxgetdlccount
```
```json
{
    "success": 1,
    "count": 1
}
```
