# POST /curator/:clanid/admin/ajaxclonelist/

Clones a review list from another curator.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxclonelist/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `origclan` | string | Yes | The 32-bit account ID of the group to clone from |
> | `listid` | string | Yes | The unique identifier of the list to clone |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxclonelist/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", origclan: "31780023", listid: "0" }
```
`TODO`
