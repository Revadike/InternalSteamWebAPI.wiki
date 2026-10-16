# POST /comment/Clan/post/:clanid

Posts a comment on a group.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/Clan/post/:clanid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | string | The 64-bit SteamID of the group |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `comment` | string | Yes | The comment text |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | number | No | The number of comments per page (page size) |
> | `feature2` | number | No | The secondary feature ID. `-1` for group comments. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `error` | string | The error message. Only when the request failed. |
> | `comments_html` | string | HTML of the comments, re-rendered. Only on success. |
> | `total_count` | number | The total number of comments |
> | `pagesize` | number | The page size |
> | `start` | number | The starting offset (page position) |

## Example
```
POST https://steamcommunity.com/comment/Clan/post/103582791461301431/-1/ { comment: "test", count: 6, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", feature2: -1 }
```
```json
{
    "success": false,
    "error": "The settings on this account do not allow you to add comments."
}
```

