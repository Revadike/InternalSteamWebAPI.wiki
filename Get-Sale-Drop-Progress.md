# GET /cart/ajaxsaledropprogress

Returns the progress of the current sale drop for the authenticated user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/cart/ajaxsaledropprogress`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `eresult` | number | The result code (`1` = OK) |

## Example
```
GET https://store.steampowered.com/cart/ajaxsaledropprogress
```
```json
{
    "eresult": 1
}
```
