# GET /cart/getcartstate

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/cart/getcartstate`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `itemcount` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/cart/getcartstate
```
```json
{
    "itemcount": 0
}
```