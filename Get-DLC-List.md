# GET /dlc/:appid/ajaxgetdlclist

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/dlc/:appid/ajaxgetdlclist`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `dlcs[]` | array | The DLC |
> | `dlcs[].appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `dlcs[].name` | string | The name |
> | `dlcs[].is_released_somewhere` | boolean | Whether the DLC has been released somewhere |
> | `soundtracks[]` | array | The soundtracks |

## Example
```
GET https://store.steampowered.com/dlc/440/ajaxgetdlclist?cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "success": 1,
    "dlcs": [
        {
            "appid": "629330",
            "name": "Fight Songs: The Music Of Team Fortress 2",
            "is_released_somewhere": true
        }
    ],
    "soundtracks": []
}
```