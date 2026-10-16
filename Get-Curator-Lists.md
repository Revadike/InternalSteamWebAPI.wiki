# GET /curator/:clanid/ajaxgetlists/

Returns the curator's review lists (title, blurb, app count, sort order and visibility). Also used by the admin "Manage lists" page with `all=1` to include unlisted lists.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/ajaxgetlists/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting offset |
> | `count` | number | No | The number of items |
> | `all` | number | No | When `1`, includes unlisted/private lists (admin only) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `list_details[]` | array | The curator's lists |
> | `total` | number | The total number of lists |
> | `success` | number | Whether the request was successful |
> | `rwgrsn` | number | Internal error code, usually `-2` |
> | `total_count` | number | The total number of items |
> | `start` | number | The starting offset |

## Example
```
GET https://store.steampowered.com/curator/31780023/ajaxgetlists/
```
```json
{
  "list_details": [],
  "total": 0,
  "success": 1,
  "rwgrsn": -2,
  "total_count": 0,
  "start": 0
}
```
