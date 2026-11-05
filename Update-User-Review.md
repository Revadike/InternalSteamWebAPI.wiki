# POST /userreviews/update/:recommendationid

Updates the current user's own review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`, `store.steampowered.com`
>
> **Path**: `/userreviews/update/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `is_public` | boolean | No | Whether the review is public |
> | `language` | string | No | The language of the review (e.g. `english`) |
> | `comments_disabled` | boolean | No | Whether comments on the review are disabled |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the request was denied (e.g. the review does not belong to the authenticated user)</li><li>`21` = not logged in</li></ul> |

## Example
```
POST https://steamcommunity.com/userreviews/update/94916226 { is_public: true, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 15
}
```
