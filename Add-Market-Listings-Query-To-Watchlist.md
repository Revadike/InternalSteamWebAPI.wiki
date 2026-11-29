# POST /market/actions (AddListingsQueryToMarketWatchlist)

Adds a listings query to the authenticated user's watchlist.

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
> | `m` | string | Yes | Always `AddListingsQueryToMarketWatchlist` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | object | Yes | The listings query |
> | `[0].appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[0].strItemName` | string | Yes | The market hash name of the item |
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
> | `data.data.item.bucket` | object | The listings query |
> | `data.data.item.bucket.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.data.item.bucket.bucket_id` | string | The market bucket ID |
> | `data.data.item.bucket.price_filter` | object | The price filter |
> | `data.data.item.bucket.tag_filters[]` | array | The tag filters |
> | `data.data.item.bucket.asset_property_filters[]` | array | The asset property filters |
> | `data.data.item.bucket.asset_accessory_filters[]` | array | The asset accessory filters |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "AddListingsQueryToMarketWatchlist", "mp": [{"appid":440,"strItemName":"Mann Co. Supply Crate Key"},"test"] }
```
```json
{
    "data": {
        "eResult": 1,
        "data": {
            "item": {
                "id": "316770",
                "name": "test",
                "type": 2,
                "priority": 0,
                "bucket": {
                    "appid": 440,
                    "bucket_id": "Mann Co. Supply Crate Key",
                    "price_filter": {},
                    "tag_filters": [],
                    "asset_property_filters": [],
                    "asset_accessory_filters": []
                }
            }
        }
    }
}
```
