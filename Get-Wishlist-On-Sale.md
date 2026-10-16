# GET /saleaction/ajaxgetwishlistonsale

Returns the Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the games on the current user's wishlist that are currently on sale.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetwishlistonsale`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of wishlisted games currently on sale |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message (`Access denied, not logged into store.steampowered.com.`) |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetwishlistonsale
```
```json
{
    "success": 1,
    "appids": []
}
```
