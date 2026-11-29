# GET /market/actions (QueryMyBuyOrders)

Returns the authenticated user's buy orders.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/actions`
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `x-valve-request-type` | Yes | Always `queryAction` |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `q` | string | Yes | Always `QueryMyBuyOrders` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The index of the first buy order |
> | `[1]` | number | Yes | The number of buy orders to return |
> | `[2]` | boolean | Yes | Whether to return all buy order data |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.bMore` | boolean | Whether more buy orders are available |
> | `data.rgBuyOrders[]` | array | The buy orders |
> | `data.rgBuyOrders[].order` | object | The buy order |
> | `data.rgBuyOrders[].order.buy_orderid` | string | The buy order ID |
> | `data.rgBuyOrders[].order.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data.rgBuyOrders[].order.hash_name` | string | The market hash name of the item |
> | `data.rgBuyOrders[].order.price` | number | The bid price in the minor currency unit |
> | `data.rgBuyOrders[].order.quantity` | number | The quantity |
> | `data.rgBuyOrders[].order.quantity_remaining` | number | The remaining quantity |
> | `data.rgBuyOrders[].order.wallet_currency` | number | The currency code |
> | `data.rgBuyOrders[].description` | object | The item description |
> | `data.rgBuyOrders[].recent_price` | number | The recent sale price in the minor currency unit |
> | `data.rgBuyOrders[].recent_price_currency` | number | The currency code of `recent_price` |
> | `data.cTotalBuyOrders` | number | The total number of buy orders |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryMyBuyOrders&qp=%5B0%2C50%2Ctrue%5D
```
```json
{
    "data": {
        "eResult": 1,
        "bMore": false,
        "rgBuyOrders": [],
        "cTotalBuyOrders": 0
    }
}
```
