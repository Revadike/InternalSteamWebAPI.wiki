# GET /market/actions (QueryMyHistory)

Returns the authenticated user's purchase and sale history.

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
> | `q` | string | Yes | Always `QueryMyHistory` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The index of the first event |
> | `[1]` | number | Yes | The number of events to return |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.bMore` | boolean | Whether more events are available |
> | `data.rgEvents[]` | array | The history events |
> | `data.rgEvents[].event_type` | number | The event type (`4` = purchase) |
> | `data.rgEvents[].time_event` | number | Unix timestamp when the event occurred |
> | `data.rgEvents[].time_listing` | number | Unix timestamp when the item was listed |
> | `data.rgEvents[].description` | object | The item description |
> | `data.rgEvents[].purchase` | object | The purchase or sale amounts |
> | `data.rgEvents[].purchase.paid_amount` | number | The paid amount for a purchase |
> | `data.rgEvents[].purchase.paid_fee` | number | The paid fee for a purchase |
> | `data.rgEvents[].purchase.added_tax` | number | The added tax for a purchase |
> | `data.rgEvents[].purchase.currencyid` | number | The currency code of the paid amount |
> | `data.rgEvents[].purchase.received_amount` | number | The received amount for a sale |
> | `data.rgEvents[].purchase.received_currencyid` | number | The currency code of the received amount |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryMyHistory&qp=%5B0%2C50%5D
```
```json
{
    "data": {
        "eResult": 1,
        "bMore": false,
        "rgEvents": []
    }
}
```
