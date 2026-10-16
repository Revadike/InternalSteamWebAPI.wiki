# POST /comment/Recommendation/post/:steamid/:appid

Posts a comment on a user's game recommendation (review).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `POST`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/Recommendation/post/:steamid/:appid`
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
> | `comment` | string | Yes | The comment text |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `count` | number | No | The number of comments per page (page size) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful. `false` when the comment is empty, the user is not logged in, the reviewer's profile is private, or the account lacks Steam Guard. |
> | `error` | string | The error message. Only when the comment could not be posted. |
> | `comments_html` | string | HTML of the comments, re-rendered with the new comment. Only on success. |
> | `total_count` | number | The total number of comments. Only on success. |
> | `pagesize` | number | The page size. Only on success. |
> | `start` | number | The starting offset. Only on success. |

## Example
```
POST https://steamcommunity.com/comment/Recommendation/post/76561198786103331/440 { comment: "Thanks for the review!", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", count: 10 }
```
```json
{
    "success": false
}
```
