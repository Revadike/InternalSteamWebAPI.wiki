# POST /market/actions (UpdateSellListingPrice)

Updates the price of a sell listing.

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
> | `m` | string | Yes | Always `UpdateSellListingPrice` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | string | Yes | The listing ID |
> | `[1]` | number | Yes | The new price in the minor currency unit |
> | `[2]` | number | Yes | The currency code |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.eUpdateResult` | number | The update result code |
> | `data.strError` | string | The error message |
> | `data.bRequiresConfirmation` | boolean | Whether the price change requires confirmation |
> | `data.eConfirmationMethod` | number | The confirmation method |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "UpdateSellListingPrice", "mp": ["0",100,1] }
```
```json
{
    "data": {
        "eResult": 80,
        "eUpdateResult": 80,
        "strError": "eresult 80"
    }
}
```
