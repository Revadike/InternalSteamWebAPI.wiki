# GET /saleaction/ajaxgetsoundtracksonsale

Returns the Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of soundtracks currently on sale.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetsoundtracksonsale`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of soundtracks currently on sale |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message (`Access denied, not logged into store.steampowered.com.`) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetsoundtracksonsale
```
```json
{
    "success": 1,
    "appids": []
}
```
