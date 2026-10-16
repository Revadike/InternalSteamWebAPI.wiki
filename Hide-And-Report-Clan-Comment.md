# POST /comment/Clan/hideandreport/:clanid

Hides and reports a comment on a group.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/Clan/hideandreport/:clanid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | string | The 64-bit SteamID of the group |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `gidcomment` | string | Yes | The 64-bit ID of the comment |
> | `hide` | number | Yes | When `1`, hides the comment from view |
> | `start` | number | No | The starting offset (page position) |
> | `count` | number | No | The number of comments per page (page size) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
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
POST https://steamcommunity.com/comment/Clan/hideandreport/103582791461301431/-1/ { gidcomment: "0", hide: 1, count: 6, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", feature2: -1 }
```
```json
{
    "success": false
}
```

