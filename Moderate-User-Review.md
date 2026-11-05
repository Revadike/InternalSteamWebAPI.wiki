# POST /userreviews/moderate/:recommendationid

Moderates a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/moderate/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `clear_reports` | number | No | Set to `1` to clear all reports of the review |
> | `force_hidden` | boolean | No | Whether the review is forced hidden |
> | `moderation_note` | string | No | The moderation note |
> | `flagged_by_developer` | boolean | No | Whether the review is flagged by the developer |
> | `review_qualities[]` | array | No | Array of review qualities |
> | `update_review_qualities` | number | No | Set to `1` together with `review_qualities[]` to update the review qualities |
> | `vote_ban_users` | number | No | Set to `1` to vote ban the users who upvoted the review |
> | `language` | string | No | The language of the review (e.g. `english`) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the account lacks moderator privileges</li><li>`21` = not logged in</li><li>`24` = the account does not meet the requirements</li></ul> |

## Example
```
POST https://steamcommunity.com/userreviews/moderate/236692607 { clear_reports: 1, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 24
}
```
