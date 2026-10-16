# GET /comment/Recommendation/render/:steamid/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/comment/Recommendation/render/:steamid/:appid`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID of the reviewer |
> | `:appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting comment to use for pagination |
> | `totalcount` | number | No | The total number of comments |
> | `count` | number | No | The number of comments to return |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful. `false` when the reviewer's profile is private. |
> | `error` | string | The error message. Only when the request failed. |
> | `name` | string | The name of the section, combining `Recommendation_` with the `:steamid` and `:appid` |
> | `start` | number | The starting number of the page |
> | `pagesize` | number | The size of the page |
> | `total_count` | number | The total number of comments |
> | `upvotes` | number | The number of upvotes the comment thread has. Always `0` for recommendation comments. |
> | `has_upvoted` | number | Whether the current user has upvoted the comment thread |
> | `comments_html` | string | HTML of the comments |
> | `timelastpost` | number | Unix timestamp when the last comment was posted |

## Example
```
GET https://steamcommunity.com/comment/Recommendation/render/76561198658032412/440
```
```json
{
    "success": true,
    "name": "Recommendation_76561198658032412_440",
    "start": 0,
    "pagesize": 10,
    "total_count": 1,
    "upvotes": 0,
    "has_upvoted": 0,
    "comments_html": "\t\t\n\t\n\t<div data-panel=\"{&quot;flow-children&quot;:&quot;row&quot;,&quot;type&quot;:&quot;PanelGroup&quot;}\" class=\"commentthread_comment responsive_body_text   \" id=\"comment_589566229677698186\" style=\"\">\n\n\t\t<div class=\"commentthread_comment_content\">\n\t\t\t<div data-panel=\"{&quot;flow-children&quot;:&quot;row&quot;}\" class=\"commentthread_comment_author\">\n\t\t\t\t\t\t\t\t<div class=\"commentthread_comment_avatar playerAvatar in-game\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<a href=\"https://steamcommunity.com/profiles/76561199055348888\" data-miniprofile=\"1095083160\">\n\t\t\t\t\t\t\t\t\t\t\t\t\t<img src=\"https://avatars.fastly.steamstatic.com/d473fddc38f6d7914b2ca7bef51a91ce49db8afd.jpg\" srcset=\"https://avatars.fastly.steamstatic.com/d473fddc38f6d7914b2ca7bef51a91ce49db8afd.jpg 1x, https://avatars.fastly.steamstatic.com/d473fddc38f6d7914b2ca7bef51a91ce49db8afd_medium.jpg 2x\">\t\t\t\t\t\t\t\t\t\t\t</a>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"author_name_group\">\n\t\t\t\t\t<div class=\"flex_row\">\n\t\t\t\t\t\t<a class=\"hoverunderline commentthread_author_link\" href=\"https://steamcommunity.com/profiles/76561199055348888\"  data-miniprofile=\"1095083160\">\n\t\t\t\t\t\t\t<bdi>Tyrone Basketball</bdi></a>\n\n\t\t\t\t\t\t\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\n\t\t\t\t\t\t\n\t\t\t\t\t</div>\n\t\t\t\t\t<div class=\"commentthread_comment_timestamp\">\n\t\t\t\t\t\t\t\t\t\t\t</div>\n\t\t\t\t\t<div class=\"commentthread_comment_timestamp\" title=\"12 October, 2026 @ 5:03:48 pm PDT\" data-timestamp=\"1791849828\">\n\t\t\t\t\t\t12 Oct @ 5:03pm&nbsp;\n\t\t\t\t\t</div>\n\t\t\t\t</div>\n\n\t\t\t\t\n\t\t\t\t<div class=\"commentthread_comment_actions\" >\n\t\t\t\t\t\t\t\t\t\t\t\t\t<a class=\"actionlink report_and_hide\" href=\"javascript:void(0)\" data-tooltip-text=\"Hide and report this comment\" onclick=\"CCommentThread.ShowReportDialog( 'Recommendation_76561198658032412_440', '589566229677698186' )\">\n\t\t\t\t<img src=\"https://community.fastly.steamstatic.com/public/images/skin_1/notification_icon_flag_light.png?v=1\">\n\t\t\t</a>\n\t\t\t\t\t\t\t</div>\n\t\t\t</div>\n\t\t\t<div class=\"commentthread_comment_text\" id=\"comment_content_589566229677698186\">\n\t\t\t\thaha how random and chungus reddit...",
    "timelastpost": 1791849828
}
```
