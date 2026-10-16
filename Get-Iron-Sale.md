# GET /saleaction/ajaxgetironsale

Returns the Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the games included in the current Iron Sale.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetironsale`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) included in the Iron Sale |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message (`Access denied, not logged into store.steampowered.com.`) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetironsale
```
```json
{
    "success": 1,
    "appids": [
        990080,
        3240220,
        1623730,
        1363080,
        1794680,
        2567870,
        2385530,
        513710
    ]
}
```
