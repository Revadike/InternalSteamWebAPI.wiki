# POST /api/addwalletcredittocart

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/addwalletcredittocart`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `amount` | number | Yes | The wallet credit amount (in the smallest currency unit) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/api/addwalletcredittocart { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", amount: 5000 }
```
```json
{
    "success": false
}
```
