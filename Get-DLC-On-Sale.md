# GET /saleaction/ajaxgetdlconsale

Returns the Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of DLC that are currently on sale.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/saleaction/ajaxgetdlconsale`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appids[]` | array | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of DLC that are on sale |
>
> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `err_msg` | string | The error message |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetdlconsale
```
```json
{
    "success": 1,
    "appids": []
}
```
