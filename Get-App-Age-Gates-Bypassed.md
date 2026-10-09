# GET /profiles/:steamid/ajaxgetappagegatesbypassed

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/profiles/:steamid/ajaxgetappagegatesbypassed`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `v` | string | No | Version, used for cache-control (any other key name would suffice too) |
> | `appids[]` | array | Yes | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `steamid` | string | No | The 64-bit SteamID |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `apps[]` | array | The apps |
> | `apps[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `apps[].bypassed` | number | `TODO` |

## Example
```
GET https://steamcommunity.com/my/ajaxgetappagegatesbypassed?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&appids[0]=440
```
```json
{
    "success": 1,
    "apps": [
        {
            "appid": 440,
            "bypassed": 1
        }
    ]
}
```