# GET /comment/PublishedFile_Public/render/:steamid/:sharedfileid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/PublishedFile_Public/render/:steamid/:sharedfileid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID of the file's author |
> | `:sharedfileid` | string | The ID of the shared file |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting offset (page position) |
> | `totalcount` | number | No | The total number of comments |
> | `count` | number | No | The number of comments per page (page size) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `name` | string | The name of the comment thread (`PublishedFile_Public_<steamid>_<sharedfileid>`) |
> | `start` | number | The starting offset (page position) |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of comments |
> | `upvotes` | number | The number of upvotes the comments section has, always 0 |
> | `has_upvoted` | number | `TODO` |
> | `comments_html` | string | HTML of the comments, re-rendered |
> | `timelastpost` | number | The UNIX time that the last comment was posted at |

## Example
```
GET https://steamcommunity.com/comment/PublishedFile_Public/render/76561198002826921/155101824
```
```json
{
    "success": true,
    "name": "PublishedFile_Public_76561198002826921_155101824",
    "start": 0,
    "pagesize": 10,
    "total_count": 359,
    "upvotes": 0,
    "has_upvoted": 0,
    "comments_html": "\t\t\n\t\n\t<div data-panel=\"{&quot;flow-children&quot;:&quot;row&quot;,&quot;type&quot;:&quot;PanelGroup&quot;}\" class=\"commentthread_comment responsive_body_text   \" id=\"comment_4762081064777576092\" style=\"\">\n\n\t\t<div class=\"commentthread_comment_content\">\n\t\t\t<div data-panel=\"{&quot;flow-children&quot;:&quot;row&quot;}\" class=\"commentthread_comment_author\">\n\t\t\t\t\t\t\t\t<div class=\"commentthread_comment_avatar playerAvatar online\">\n\t\t\t\t\t\t\t\t\t\t\t\t<div class=\"profile_avatar_frame\">\n\t\t\t\t\t<picture>\n\t\t\t\t\t\t<source media=\"(prefers-reduced-motion: reduce)\" srcset=\"https://shared.akamai.steamstatic.com/community_assets/images/items/2861720/e3747b76d84b07aebcda3042fa8f211198423a62.png\"></source>\n\t\t\t\t\t\t<source src ...",
    "timelastpost": 1724844004
}
```
