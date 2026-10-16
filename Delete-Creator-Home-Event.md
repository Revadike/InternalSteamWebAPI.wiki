# POST /curator/:clanid/admin/ajaxdeletecreatorhomeevent

Deletes a draft or hidden partner event from the creator home.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxdeletecreatorhomeevent`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `gid` | string | Yes | The 64-bit ID of the event to delete |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxdeletecreatorhomeevent { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", gid: "0" }
```
```json
{
    "success": 8
}
```
