# POST /curator/:clanid/admin/ajaxgetassociatedappslist/

Returns the apps the curator is associated with, for the list and review editors.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/admin/ajaxgetassociatedappslist/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:clanid` | number | The 32-bit account ID of the group |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | number | No | The number of items |
> | `term` | string | No | The search term |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `recommendations[]` | array | The associated apps |
> | `total_count` | number | The total number of items |
> | `start` | number | The starting offset |
> | `success` | number | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/curator/31780023/admin/ajaxgetassociatedappslist/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", count: 25 }
```
```json
{
  "recommendations": [],
  "total_count": 0,
  "start": 0,
  "success": 1
}
```
