# POST /curator/:clanid/admin/ajaxextendoffer

Extends the response window for a pending publisher offer.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxextendoffer`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanid` | number | Yes | The 32-bit account ID of the group |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1` = handled) |
> | `message` | string | The error/status message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxextendoffer { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", clanid: 31780023 }
```
`TODO`
