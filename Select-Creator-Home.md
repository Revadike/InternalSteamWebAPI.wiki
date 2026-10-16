# POST /curator/:clanid/admin/ajaxselectcreatorhome

Selects an event as the creator home's featured (linked) event, or clears the selection.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/curator/:clanid/admin/ajaxselectcreatorhome`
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
> | `gid` | string | Yes | The 64-bit ID of the event to select (`0` to clear the selection) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxselectcreatorhome { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", gid: "0" }
```
`TODO`
