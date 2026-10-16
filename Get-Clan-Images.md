# GET /curator/:clanid/admin/ajaxgetclanimages/

Returns the images uploaded to the group, used for the curator header background selector.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxgetclanimages/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `images[]` | array | The uploaded clan images |
> | `success` | number | Whether the request was successful |
> | `rwgrsn` | number | Internal error code, usually `-2` |

## Example
```
GET https://store.steampowered.com/curator/31780023/admin/ajaxgetclanimages/
```
```json
{
  "images": [],
  "success": 1,
  "rwgrsn": -2
}
```
