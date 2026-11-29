# POST /market/actions (AddListingToMarketWatchlist)

Adds a listing to the authenticated user's watchlist.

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
> | `m` | string | Yes | Always `AddListingToMarketWatchlist` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | string | Yes | The listing ID |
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
> | `data.data.item.listing` | object | The listing |
> | `data.data.item.listing.listingid` | string | The listing ID |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "AddListingToMarketWatchlist", "mp": ["454519257314515059","test listing"] }
```
```json
{
    "data": {
        "eResult": 1,
        "data": {
            "item": {
                "id": "315994",
                "name": "test listing",
                "type": 1,
                "priority": 2,
                "listing": {
                    "listingid": "454519257314515059"
                }
            }
        }
    }
}
```
