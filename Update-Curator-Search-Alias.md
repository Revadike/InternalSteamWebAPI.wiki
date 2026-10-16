# POST /curator/:clanid/admin/ajaxupdatecuratorsearchalias/

Updates the curator's search alias.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxupdatecuratorsearchalias/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `search_alias` | string | Yes | The search alias for the curator |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `async` | number | No | Whether to run asynchronously |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxupdatecuratorsearchalias/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", search_alias: "alias" }
```
`TODO`
