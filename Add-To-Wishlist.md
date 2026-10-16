# POST /api/addtowishlist

Adds an app to the user's wishlist.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/api/addtowishlist`
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `wishlistCount` | number | The total number of items on the wishlist |
> | `saleTaskCompleted` | boolean | Whether adding the app completed a sale task. Only present when `true`. |

## Example
```
POST https://store.steampowered.com/api/addtowishlist { appid: 4986900, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": true,
    "wishlistCount": 6
}
```
