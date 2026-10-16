# GET /comment/ClanEvent/render/:clanid/:eventid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/ClanEvent/render/:clanid/:eventid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:clanid` | string | The 64-bit SteamID of the group |
> | `:eventid` | string | The 64-bit ID of the event |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting comment to use for pagination. |
> | `totalcount` | number | No | The total number of comments |
> | `count` | number | No | The total number of comments to return. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | `Whether or not the request succeeded` |
> | `name` | string | `The name of the section, combines "ClanEvent_" with the :clanid and :eventid` |
> | `start` | number | `The starting number of the page` |
> | `pagesize` | number | `The size of the page` |
> | `total_count` | number | `The total number of comments` |
> | `upvotes` | number | `The number of upvotes the comments section has, always 0` |
> | `has_upvoted` | number | `TODO` |
> | `comments_html` | string | `The entirety of the comments section` |
> | `timelastpost` | number | `The UNIX time that the last comment was posted at` |

## Example
```
GET https://steamcommunity.com/comment/ClanEvent/render/103582791461301431/714540659097207473
```
```json
{
    "success": true,
    "name": "ClanEvent_103582791461301431_714540659097207473",
    "start": 0,
    "pagesize": 10,
    "total_count": 0,
    "upvotes": 0,
    "has_upvoted": 0,
    "comments_html": "\n",
    "timelastpost": 0
}
```
