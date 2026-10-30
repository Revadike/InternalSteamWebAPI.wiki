# GET /communityrecommendations/ajaxgetrecentreviews

Returns the recent reviews of the trending reviews feed.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/communityrecommendations/ajaxgetrecentreviews`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `review_filter` | enum (`helpful`/`helpful_week`/`helpful_month`) | No | The time range of the reviews: `helpful` (written in the last day), `helpful_week` (last week) or `helpful_month` (last month) |
> | `playtime_filter_min` | number | No | The minimum playtime in hours |
> | `playtime_filter_max` | number | No | The maximum playtime in hours (`0` = no maximum) |
> | `tag_filters[]` | array | No | Array of tag IDs the reviews must be tagged with |
> | `tag_exclusions[]` | array | No | Array of tag IDs the reviews must not be tagged with |
> | `hide_owned_games` | number | No | `1` to hide reviews of games the user owns, otherwise `0` |
> | `hide_wishlisted_games` | number | No | `1` to hide reviews of games on the user's wishlist, otherwise `0` |
> | `use_review_quality` | number | No | `1` to use the new helpfulness system, otherwise `0` |
> | `review_language` | enum (`all`/`my_languages`) | No | Whether to include reviews in all languages (`all`) or only in the user's languages (`my_languages`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `html` | string | HTML of the reviews |

## Example
```
GET https://store.steampowered.com/communityrecommendations/ajaxgetrecentreviews?review_filter=helpful&playtime_filter_min=1&playtime_filter_max=0&review_language=all
```
```json
{
    "success": 1,
    "html": "<div id=\"RecentReviewsTemp\">\n\t\t\t<div class=\"review_box\" id=\"Review238890634\" data-recommendationid=\"238890634\" data-appid=\"3884860\">\n\t\t\t<div class=\"content\">\n                <span class=\"reviewCopy\">First time ever playing the wolf among us and tbh i was missing out. I’ve played a few telltale games over the years like the walking dead, borderlands and game of thrones but somehow never got the...</span>\n\t\t\t\t<div class=\"gradient\"></div>\n\t\t\t</div>\n\t\t\t<div class=\"view_more\"><a data-panel=\"[]\" href=\"https://steamcommunity.com/profiles/76561198309210217/recommended/3884860/\" target=\"_blank\">Read Entire Review</a></div>\n\t\t\t<div class=\"author_block\">\n\t\t\t\t<div class=\"avatar\">\n\t\t\t\t\t<a href=\"https://steamcommunity.com/profiles/76561198309210217/\">\n\t\t\t\t\t\t<div class=\"playerAvatar offline\" data-miniprofile=\"348944489\">\n\t\t\t\t\t\t\t<img src=\"https://avatars.akamai.steamstatic.com/14f55189ff6bf5d0eee13b822757e02edbcd0b9c.jpg\" srcset=\"https://avatars.akamai.steamstatic.com/14f55189ff6bf5d0eee13b822757e02edbcd0b9c.jpg 1x, https://avatars.akamai.steamstatic.com/14f55189ff6bf5d0eee13b822757e02edbcd0b9c_medium.jpg 2x\" alt=\"Mickey\">\t\t\t\t\t\t</div>\n\t\t\t\t\t</a>\n\t\t\t\t</div>\n\t\t\t\t<div>\n\t\t\t\t\t<div class=\"persona_name\"><a href=\"https://steamcommunity.com/profiles/76561198309210217/\" data-miniprofile=\"348944489\">Mickey</a></div>\n\t\t\t\t\t\t\t\t\t\t\t<div class=\"hours ellipsis\">Played 14.1 hrs at review time</div>\n\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t\t<div class=\"vote_info\">\n\t\t\t\t\t\t\t148 people found this review helpful\t\t\t\t\t\t</div>\n\t\t\t\t\t\t\t\t\t</div>\n\t\t\t</div>\n\t\t</div>\n..."
}
```
