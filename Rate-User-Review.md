# POST /userreviews/rate/:recommendationid

Rates a review as helpful or not helpful.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`, `store.steampowered.com`
>
> **Path**: `/userreviews/rate/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `rateup` | boolean | Yes | `true` to upvote the review, `false` to downvote it |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the account does not have sufficient privileges</li><li>`21` = not logged in</li><li>`24` = the account does not meet the feature requirements</li></ul> |
> | `nSaleTaskCompleted` | number | The sale task completed by the request, `null` when no sale task was completed (store host only) |

## Example
```
POST https://steamcommunity.com/userreviews/rate/238981399 { rateup: true, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 1
}
```
