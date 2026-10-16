# POST /comment/ClanEvent/post/:clanid/:eventid

Posts a comment on a clan event.

## Rate limits
> Posting is rate limited — `429` with an error body when posting too frequently.

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/ClanEvent/post/:clanid/:eventid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | string | The 64-bit SteamID of the group |
> | `:eventid` | string | The 64-bit ID of the event |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `comment` | string | Yes | The comment text |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | number | No | The number of comments per page (page size) |
> | `feature2` | number | No | The secondary feature ID. `-1` for clan event comments. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful. `false` when the comment is empty, the user is not logged in, or the account lacks Steam Guard. |
> | `error` | string | The error message. Only when the comment could not be posted. e.g. `To post this comment, your account must have Steam Guard enabled.` |
> | `comments_html` | string | HTML of the comments, re-rendered with the new comment. Only on success. |
> | `total_count` | number | The total number of comments. Only on success. |
> | `pagesize` | number | The page size. Only on success. |
> | `start` | number | The starting offset. Only on success. |

## Example
```
POST https://steamcommunity.com/comment/ClanEvent/post/103582791461301431/714540659097207473/ { comment: "Thanks for hosting this event!", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", count: 10, feature2: -1 }
```
```json
{
    "success": false,
    "error": "To post this comment, your account must have Steam Guard enabled."
}
```
