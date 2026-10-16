# POST /comment/Recommendation/delete/:steamid/:appid

Deletes (or restores) a comment on a user's game recommendation (review).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/Recommendation/delete/:steamid/:appid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID of the reviewer |
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> 
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `gidcomment` | string | Yes | The 64-bit ID of the comment to delete |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `start` | number | No | The starting offset (page position) |
> | `count` | number | No | The number of comments per page (page size) |
> | `undelete` | number | No | When `1`, restores the comment instead of deleting it |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful. `false` when the comment does not exist or the user is not logged in. |
> | `error` | string | The error message. Only when the comment could not be deleted. |
> | `comments_html` | string | HTML of the comments, re-rendered without the deleted comment. Only on success. |
> | `total_count` | number | The total number of comments. Only on success. |
> | `pagesize` | number | The page size. Only on success. |
> | `start` | number | The starting offset. Only on success. |

## Example
```
POST https://steamcommunity.com/comment/Recommendation/delete/76561198786103331/440 { gidcomment: "0", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", count: 10 }
```
```json
{
    "success": false
}
```
