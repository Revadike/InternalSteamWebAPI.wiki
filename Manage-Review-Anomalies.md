# POST /handlereviewanomaly/:appid/

Adds, updates or removes a review anomaly period of an app.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/handlereviewanomaly/:appid/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `action` | enum (`add`/`update`/`remove`) | Yes | The action to perform |
> | `id` | string | No | The ID of the review anomaly period to update or remove (required for `update` and `remove`) |
> | `start_date` | string | No | The start date of the period (`YYYY-MM-DD`) (required for `add` and `update`) |
> | `end_date` | string | No | The end date of the period (`YYYY-MM-DD`), empty for no end (required for `add` and `update`) |
> | `internal_comment` | string | No | The internal comment (required for `add` and `update`) |
> | `type` | number | No | The type of the period: `TODO` = Off-topic, `TODO` = Pending Internal Valve Review, `TODO` = Testing Only (required for `add` and `update`) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
POST https://store.steampowered.com/handlereviewanomaly/440/ { action: "add", start_date: "2026-10-30", end_date: "", internal_comment: "...", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
`TODO`
