# GET /market/actions (QueryMyWatchlistLookup)

Returns the authenticated user's watchlist entries used for item lookup.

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
> | `q` | string | Yes | Always `QueryMyWatchlistLookup` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.items[]` | array | The watchlist entries |
> | `data.items[].type` | string | The entry type (`listing` or `bucket`) |
> | `data.items[].id` | string | The watchlist entry ID |
> | `data.items[].listingid` | string | The listing ID (for `listing` entries) |
> | `data.items[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) (for `bucket` entries) |
> | `data.items[].strItemName` | string | The market hash name of the item (for `bucket` entries) |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryMyWatchlistLookup&qp=%5B%5D
```
```json
{
    "data": {
        "items": []
    }
}
```
