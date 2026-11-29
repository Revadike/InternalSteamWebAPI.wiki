# POST /market/actions (DiscardSellListingPriceChange)

Discards a pending sell listing price change.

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
> | `m` | string | Yes | Always `DiscardSellListingPriceChange` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | string | Yes | The listing ID |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data` | number | The result code (`1` = success) |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "DiscardSellListingPriceChange", "mp": ["0"] }
```
```json
{
    "data": 8
}
```
