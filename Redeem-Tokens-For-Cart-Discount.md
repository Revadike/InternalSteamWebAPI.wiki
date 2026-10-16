# GET /cart/ajaxredeemtokensforcartdiscount

Redeems one or more tokens for a discount on the current user's cart.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/cart/ajaxredeemtokensforcartdiscount`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `TODO` | `TODO` | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `eresult` | number | The result code (`1` = OK, `8` = invalid parameter) |

## Example
```
GET https://store.steampowered.com/cart/ajaxredeemtokensforcartdiscount?sessionid=a0b1c2d3e4f5g6h7i8j9klmn
```
```json
{
    "eresult": 8
}
```
