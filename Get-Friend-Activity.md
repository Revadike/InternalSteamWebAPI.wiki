# GET /profiles/:steamid/ajaxgetusernews

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/profiles/:steamid/ajaxgetusernews`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | string | No | The starting offset |
> | `startoffset` | string | No | The starting offset |
> | `myactivity` | number | No | `TODO` |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `timestart` | number | `TODO` |
> | `blotter_html` | string | `TODO` |
> | `next_request` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/id/revadike/ajaxgetusernews/?start=1633730400&startoffset=250&l=dutch
```
```json
{
    "success": true,
    "timestart": 1633644000,
    "blotter_html": "\n<div class=\"blotter_day\" id=\"blotter_day_1633644000\">\n\t\t<div class=\"blotter_day_header\">\n\t\t<div class=\"blotter_day_header_date\">7 okt</div>\n\t\t<div class=\"blotter_day_header_divider\"></div>\n\t</div>\n\t\t\t\t<div class=\"blotter_block\">\n\t\t\t<div class=\"blotter_recommendation\">\n\t<div class=\"blotter_group_announcement_header\" data-appid=\"1678360\" data-snr=\"2_100300_100500__100502\">\n\t\t<div class=\"blotter_rollup_avatar blotter_group_container\">\n\t\t\t<div class=\"mediumHolder_default\">\n\t\t\t\t<div class=\"avatarMedium\">\n\t\t\t\t\t<a href=\"https://store.steampowered.com/curator/39921923-pcgameit-playtest/\"><img src=\"https://avatars.fastly.steamstatic.com/658d999252573b3e8211556b88ecd00e73dbaad1_medium.jpg\"/></a>\n\t\t\t\t</div>\n\t\t\t</div>\n\t\t</div>\n\t\t<div class=\"blotter_group_announcement_header_text\">\n\t\t\t<a href=\"https://store.steampowered.com/curator/39921923-pcgameit-playtest/\">pcgameit playtest</a>\n\t\t\t<br>\n\t\t\t\t\t\trecenseerde <a href=\"https://steamcommunity.com/app/1678360\">TheBlackHouse</a> - Informatief\t\t</div>\n\t</div>\n\n\t<div class=\"blotter_recommendation_content\">\n\t\t<div class=\"apphub_CardContentMain\">\n\t\t\t<div class=\"apphub_UserReviewCardContent\">\n\t\t\t\t<div class=\"vote_header\" style=\"float: left\">\n\t\t\t\t\t<a href=\"https://store.steampowered.com/app/1678360?curator_clanid=39921923&snr=2_100300_100500__1056\">\n\t\t\t\t\t\t<img src=\"https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1678360/capsule_184x69.jpg?t=1637867260\" align=\"left\" height=\"44\">\n\t\t\t\t\t</a>\n\t\t\t\t</div>\n\t\t\t\t<div class=\"blotter_recommendation_content\">\"Playtest was / is enabled for TheBlackHouse Playtest (1679100)\"</div>\n\n\t\t\t\t\n\t\t\t\t\t\t\t\t<div style=\"clear: both\"></div>\n\t\t\t</div>\n\t\t\t<div class=\"UserReviewCardContent_Footer\">\n\t\t\t\t<div class=\"content\">\n\t\t\t\t</div>\n\t\t\t</div>\n\t\t</div>\n\t</div>\n\t<div style=\"clear:left;\"></div>\n\t\t\t\t\t<div style=\"clear:left;\"></div>\n</div>\n\t\t</div>\n\t\t</div>\n\n",
    "next_request": "https://steamcommunity.com/id/revadike/ajaxgetusernews/?start=1633557600"
}
```