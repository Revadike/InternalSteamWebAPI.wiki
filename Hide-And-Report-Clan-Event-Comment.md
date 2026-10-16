# POST /comment/ClanEvent/hideandreport/:clanid/:eventid

Hides and reports a comment on a clan event.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/ClanEvent/hideandreport/:clanid/:eventid`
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
> | `gidcomment` | string | Yes | The 64-bit ID of the comment to hide and report |
> | `hide` | number | Yes | When `1`, hides the comment |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `start` | number | No | The starting offset (page position) |
> | `count` | number | No | The number of comments per page (page size) |
> | `feature2` | number | No | The secondary feature ID. `-1` for clan event comments. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful. `false` when the comment does not exist or the user is not logged in. |
> | `error` | string | The error message. Only when the comment could not be hidden. |
> | `comments_html` | string | HTML of the comments, re-rendered without the hidden comment. Only on success. |
> | `total_count` | number | The total number of comments. Only on success. |
> | `pagesize` | number | The page size. Only on success. |
> | `start` | number | The starting offset. Only on success. |

## Example
```
POST https://steamcommunity.com/comment/ClanEvent/hideandreport/103582791461301431/714540659097207473/ { gidcomment: "0", hide: 1, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", count: 10, feature2: -1 }
```
```json
{
    "success": false
}
```
