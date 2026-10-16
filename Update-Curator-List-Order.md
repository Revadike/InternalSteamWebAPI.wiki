# POST /curator/:clanid/admin/ajaxupdatelistorder/

Reorders the curator's review lists.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatelistorder/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `listids` | array | Yes | Array of list IDs, in the new order |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatelistorder/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
