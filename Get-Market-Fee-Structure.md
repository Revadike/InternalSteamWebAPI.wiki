# GET /market/actions (QueryFeeStructure)

Returns the Steam and publisher fee rates for an app and currency.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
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
> | `q` | string | Yes | Always `QueryFeeStructure` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `[1]` | number | Yes | The currency code |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.steam_fee` | object | The Steam fee |
> | `data.steam_fee.ecurrency` | number | The currency code |
> | `data.steam_fee.fee_rate` | number | The fee rate (`0.05` = 5%) |
> | `data.steam_fee.fee_cap` | string | The fee cap in the minor currency unit |
> | `data.steam_fee.fee_cap_usd` | string | The fee cap in USD cents |
> | `data.publisher_fee` | object | The publisher fee |
> | `data.publisher_fee.ecurrency` | number | The currency code |
> | `data.publisher_fee.fee_rate` | number | The fee rate |
> | `data.publisher_fee.fee_cap` | string | The fee cap in the minor currency unit |
> | `data.publisher_fee.fee_cap_usd` | string | The fee cap in USD cents |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryFeeStructure&qp=%5B440%2C1%5D
```
```json
{
    "data": {
        "steam_fee": {
            "ecurrency": 1,
            "fee_rate": 0.05,
            "fee_cap": "0",
            "fee_cap_usd": "0"
        },
        "publisher_fee": {
            "ecurrency": 1,
            "fee_rate": 0.10000000149011612,
            "fee_cap": "0",
            "fee_cap_usd": "0"
        }
    }
}
```
