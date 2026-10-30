# POST /communityrecommendations/ajaxsavetrendingreviewspreferences/

Saves the user's trending reviews filter preferences.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/communityrecommendations/ajaxsavetrendingreviewspreferences/`
>
> **Form Data**:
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
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `preferences_last_updated` | string | The localized message stating when the preferences were last saved |

## Example
```
POST https://store.steampowered.com/communityrecommendations/ajaxsavetrendingreviewspreferences/ { review_filter: "helpful", playtime_filter_min: 1, playtime_filter_max: 0, review_language: "all", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 1,
    "preferences_last_updated": "Preferences Last Saved: 30 Oct @ 3:43pm"
}
```
