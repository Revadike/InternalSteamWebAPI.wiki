# POST /curator/:clanid/admin/ajaxuploadavatar/

Uploads a new curator avatar/logo.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxuploadavatar/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `avatar` | file | Yes | The avatar image file |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `avatar_full` | string | URL of the full-size avatar |
> | `avatar_medium` | string | URL of the medium avatar |
> | `message` | string | The error message |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxuploadavatar/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
