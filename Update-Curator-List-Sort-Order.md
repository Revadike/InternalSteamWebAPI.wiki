# POST /curator/:clanid/admin/ajaxupdatesortorder/

Reorders the apps within a curator review list.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatesortorder/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `listid` | string | Yes | The unique identifier of the list |
> | `appids` | array | Yes | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs), in the new order |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatesortorder/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", listid: "0" }
```
`TODO`
