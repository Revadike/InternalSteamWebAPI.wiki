# POST /market/actions (UpdateMarketWatchlistPriorities)

Updates the priorities of the authenticated user's watchlist entries.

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
> | `m` | string | Yes | Always `UpdateMarketWatchlistPriorities` |
> | `mp` | array | Yes | The positional action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | array | Yes | The watchlist entries to update |
> | `[0][].itemid` | string | Yes | The watchlist entry ID |
> | `[0][].priority` | number | Yes | The new priority |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data` | number | The result code (`1` = success) |

> ### 400 Bad Request
> The response body is empty.

## Example
```
POST https://steamcommunity.com/market/actions { "m": "UpdateMarketWatchlistPriorities", "mp": [[{"itemid":"315976","priority":0}]] }
```
```json
{
    "data": 1
}
```
