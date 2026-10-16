# POST /ajaxreportproductaction/:appid/

Reports a product page action to the store analytics.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/ajaxreportproductaction/:appid/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `page_action` | string | Yes | The page action to report |
> | `snr` | string | No | The store navigation reference |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/ajaxreportproductaction/440/
```
```json
{
    "success": false
}
```
