# POST /api/setcouponforcartlineitem

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/setcouponforcartlineitem`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `lineitemid` | string | Yes | The ID of the cart line item to apply the coupon to |
> | `couponid` | string | Yes | The ID of the coupon to apply |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/api/setcouponforcartlineitem { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", lineitemid: "1", couponid: "0" }
```
```json
{
    "success": false
}
```
