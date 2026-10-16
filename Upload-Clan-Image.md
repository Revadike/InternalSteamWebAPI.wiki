# POST /gid/:clanid/uploadimage/

Uploads an image to the group (used for the curator header/background).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/gid/:clanid/uploadimage/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clanimage` | file | Yes | The image file to upload |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `imagename` | string | Yes | The image slot (`header` for the group header image) |
> | `imagegroup` | number | Yes | The image group (`2` for group header images) |
> | `authwgtoken` | string | Yes | The value of the `authwgtoken` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `image_hash` | string | The hash of the uploaded image |
> | `file_type` | number | The file type |
> | `file_name` | string | The file name |
>
> ### 401 Unauthorized
> The response body is `{"success": 15, "message": "Permission denied to upload clan images"}` when the account lacks group image upload permission.

## Example
```
POST https://steamcommunity.com/gid/31780023/uploadimage/
```
`TODO`
