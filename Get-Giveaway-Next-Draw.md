# GET /prizes/nextdraw/:giveaway_id

Returns the next draw information of a giveaway.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/prizes/nextdraw/:giveaway_id`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:giveaway_id` | number | The giveaway ID |
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `origin` | string | No | The origin URL |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `giveaway_id` | string | The giveaway ID (`0` when it is not a valid number) |
> | `seconds_until_drawing` | number | The number of seconds until the drawing (`-1` when there is none) |
> | `rtime_start` | number | Unix timestamp when the giveaway starts (`null` when not set) |
> | `rtime_end` | number | Unix timestamp when the giveaway ends (`null` when not set) |
> | `closed` | boolean | Whether the giveaway is closed |
> | `winner_count` | number | The number of winners |
>
> ### 404 Not Found
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `9` |

## Example
```
GET https://store.steampowered.com/prizes/nextdraw/123456?origin=https://store.steampowered.com
```
```json
{
    "success": 1,
    "giveaway_id": "123456",
    "seconds_until_drawing": -1,
    "rtime_start": null,
    "rtime_end": null,
    "closed": true,
    "winner_count": 0
}
```
