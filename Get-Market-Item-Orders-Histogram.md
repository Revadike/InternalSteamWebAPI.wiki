# GET /market/itemordershistogram

Returns the legacy buy and sell order histogram.

## Rate limits
> 10 unique items query per hour (can query the same 10 items more that)

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/itemordershistogram`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `norender` | string | No | The request returns JSON only if set to 1 |
> | `country` | string | No | The country code of the region (e.g. `US`) |
> | `language` | string | No | The language in which the response will be displayed |
> | `currency` | string | No | The currency in which the response will be displayed |
> | `item_nameid` | string | Yes | The numeric ID of the item queried. The redesigned market page no longer exposes this value. Use [Get-Market-Order-Book](/Revadike/InternalSteamWebAPI/wiki/Get-Market-Order-Book) for current order-book data. |
> | `two_factor` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `sell_order_count` | number | The number of sell orders |
> | `sell_order_price` | object | The sell order prices |
> | `sell_order_table` | object | The sell order table (HTML) |
> | `buy_order_count` | string | The number of buy orders |
> | `buy_order_price` | string | The buy order prices |
> | `buy_order_table[]` | array | The buy order table (HTML) |
> | `buy_order_table[].price` | string | The price |
> | `buy_order_table[].quantity` | string | `TODO` |
> | `highest_buy_order` | string | `TODO` |
> | `lowest_sell_order` | object | `TODO` |
> | `buy_order_graph[]` | array | `TODO` |
> | `sell_order_graph[]` | array | `TODO` |
> | `graph_max_y` | number | `TODO` |
> | `graph_min_x` | number | `TODO` |
> | `graph_max_x` | number | `TODO` |
> | `price_prefix` | string | The price prefix |
> | `price_suffix` | string | The price suffix |

## Example
```
GET https://steamcommunity.com/market/itemordershistogram?norender=1&country=NL&language=english&currency=3&item_nameid=176000861&two_factor=0
```
```json
{
    "success": 1,
    "sell_order_count": 0,
    "sell_order_price": null,
    "sell_order_table": null,
    "buy_order_count": "2",
    "buy_order_price": "0,03€",
    "buy_order_table": [
        {
            "price": "0,03€",
            "quantity": "2"
        }
    ],
    "highest_buy_order": "3",
    "lowest_sell_order": null,
    "buy_order_graph": [
        [
            0.03,
            2,
            "2 buy orders at 0,03€ or higher"
        ]
    ],
    "sell_order_graph": [],
    "graph_max_y": 2,
    "graph_min_x": 0.03,
    "graph_max_x": 0,
    "price_prefix": "",
    "price_suffix": "€"
}
```