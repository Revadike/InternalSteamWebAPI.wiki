# GET /market/priceoverview

## Rate limits
> 20 / Per minute
>
> 1000 / Per day
## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/priceoverview/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `country` | string | No | The country code of the region (e.g. `US`) |
> | `currency` | string | No | Currency (default: $) |
> | `appid` | string | Yes | Steam App ID |
> | `market_hash_name` | string | Yes | Item Name |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether or not the request was successful |
> | `lowest_price` | string | The current lowest price at which the item is listed |
> | `volume` | string | The number of items that has been sold in the last 24 hours (does not exist if `volume` = 0) |
> | `median_price` | string | The current median price of current listings |

## Example
```
GET https://steamcommunity.com/market/priceoverview/?country=NL&currency=3&appid=578080&market_hash_name=Raglan%20T-shirt%20%28Red-White%29
```
```json
{
    "success": true,
    "lowest_price": "0,03€",
    "volume": "8",
    "median_price": "0,03€"
}
```