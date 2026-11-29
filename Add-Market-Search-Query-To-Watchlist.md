# POST /market/actions (AddSearchQueryToMarketWatchlist)

Adds a search query to the authenticated user's watchlist.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Content-Type` | Yes | Always `application/json; charset=utf-8` |
> | `x-valve-request-type` | Yes | Always `mutationAction` |
>
> **JSON Body**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `m` | string | Yes | Always `AddSearchQueryToMarketWatchlist` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | string | Yes | The search query |
> | `[1]` | string | No | The watchlist entry name |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.data.item` | object | The watchlist entry |
> | `data.data.item.id` | string | The watchlist entry ID |
> | `data.data.item.name` | string | The watchlist entry name |
> | `data.data.item.type` | number | The watchlist entry type |
> | `data.data.item.priority` | number | The watchlist entry priority |
> | `data.data.item.search` | object | The search query |
> | `data.data.item.search.price_filter` | object | The price filter |
> | `data.data.item.search.tag_filters[]` | array | The tag filters |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "AddSearchQueryToMarketWatchlist", "mp": ["mann co supply crate key","test"] }
```
```json
{
    "data": {
        "eResult": 1,
        "data": {
            "item": {
                "id": "315978",
                "name": "",
                "type": 3,
                "priority": 1,
                "search": {
                    "price_filter": {},
                    "tag_filters": []
                }
            }
        }
    }
}
```
