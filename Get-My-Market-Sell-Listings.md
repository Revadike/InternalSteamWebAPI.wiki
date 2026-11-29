# GET /market/actions (QueryMyListings)

Returns the authenticated user's sell listings.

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
> | `q` | string | Yes | Always `QueryMyListings` |
> | `qp` | string | Yes | URL-encoded JSON array of the action arguments |
>
> **Action Arguments**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `[0]` | number | Yes | The index of the first listing |
> | `[1]` | number | Yes | The number of listings to return |
> | `[2]` | object | Yes | The query options |
> | `[2].bGetAllData` | boolean | Yes | Whether to return all listing data |
> | `[2].category` | string | Yes | The listing category (`active`, `onhold` or `pendingconfirmation`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `data.eResult` | number | The result code (`1` = success) |
> | `data.bMore` | boolean | Whether more listings are available |
> | `data.rgListings[]` | array | The sell listings |
> | `data.rgListings[].listing` | object | The listing |
> | `data.rgListings[].listing.listingid` | string | The listing ID |
> | `data.rgListings[].listing.price` | number | The asking price in the minor currency unit |
> | `data.rgListings[].listing.steam_fee` | number | The Steam fee in the minor currency unit |
> | `data.rgListings[].listing.publisher_fee` | number | The publisher fee in the minor currency unit |
> | `data.rgListings[].listing.currencyid` | number | The currency code |
> | `data.rgListings[].listing.has_pending_price_change` | boolean | Whether the listing has a pending price change |
> | `data.rgListings[].listing.status` | number | The listing status |
> | `data.rgListings[].listing.time_created` | number | Unix timestamp when the listing was created |
> | `data.rgListings[].listing.original_price_per_unit` | number | The original price per unit in the minor currency unit |
> | `data.rgListings[].listing.steam_fee_per_unit` | number | The Steam fee per unit in the minor currency unit |
> | `data.rgListings[].listing.publisher_fee_per_unit` | number | The publisher fee per unit in the minor currency unit |
> | `data.rgListings[].listing.asset` | object | The asset |
> | `data.rgListings[].listing.asset.amount` | number | The quantity |
> | `data.rgListings[].listing.asset.asset_properties[]` | array | The asset properties |
> | `data.rgListings[].description` | object | The item description |
> | `data.rgListings[].recent_price` | number | The recent sale price in the minor currency unit |
> | `data.rgListings[].recent_price_currency` | number | The currency code of `recent_price` |
> | `data.rgListings[].market_low` | number | The current lowest listing price in the minor currency unit |
> | `data.cTotalListings` | number | The total number of listings |

> ### 400 Bad Request
> The response body is empty.

## Example
```
GET https://steamcommunity.com/market/actions?q=QueryMyListings&qp=%5B0%2C50%2C%7B%22bGetAllData%22%3Atrue%2C%22category%22%3A%22active%22%7D%5D
```
```json
{
    "data": {
        "eResult": 1,
        "bMore": false,
        "rgListings": [],
        "cTotalListings": 0
    }
}
```
