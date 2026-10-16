# GET /curator/:clanid/ajaxgetcuratorrecommendations/

Returns the recommendation feed shown on a curator's store page.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/curator/:clanid/ajaxgetcuratorrecommendations/`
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

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of items |
> | `start` | number | The starting offset |
> | `results_html` | string | HTML of the results |

## Example
```
GET https://store.steampowered.com/curator/31780023/ajaxgetcuratorrecommendations/
```
```json
{
  "success": 1,
  "pagesize": 10,
  "total_count": 238,
  "start": 0,
  "results_html": "<div>\n\t\t\t\t<div class=\"recommendation\" data-ds-appid=\"1535290\" ...>...</div>\n\t\t\t</div>\n\t\t\t\t ..."
}
```
