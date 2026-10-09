# GET /apphover/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/apphover/:appid`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `review_score_preference` | string | No | `TODO` |
> | `full` | string | No | `TODO` |
> | `u` | string | No | `TODO` |
> | `pagev6` | string | No | `TODO` |
> | `json` | string | No | Whether to return JSON (`1`) instead of HTML |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `strReleaseDate` | string | The release date (formatted) |
> | `strDescription` | string | The description |
> | `rgScreenshots[]` | array | The screenshots |
> | `rgScreenshots[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgScreenshots[].id` | number | The unique identifier |
> | `rgScreenshots[].filename` | string | The file name |
> | `rgScreenshots[].all_ages` | string | Whether it is for all ages |
> | `rgCategories[]` | array | The categories |
> | `rgCategories[].strDisplayName` | string | The display name |
> | `strGenres` | string | The genres (as a string) |
> | `strMicroTrailerURL` | string | URL of the micro trailer |
> | `ReviewSummary` | object | The review summary |
> | `ReviewSummary.strReviewSummary` | string | The review summary |
> | `ReviewSummary.cReviews` | number | The number of reviews |
> | `ReviewSummary.cRecommendationsPositive` | number | The number of positive recommendations |
> | `ReviewSummary.cRecommendationsNegative` | number | The number of negative recommendations |
> | `ReviewSummary.nReviewScore` | number | The review score |
> | `rgFriendsThatWantGame[]` | array | Friends that want the game |
> | `rgFriendsThatOwnGame[]` | array | Friends that own the game |
> | `rgFriendsThatOwnGame[].ulSteamid` | string | The 64-bit SteamID |
> | `rgFriendsThatOwnGame[].strState` | string | The state |
> | `rgFriendsThatOwnGame[].nPlaytimeTwoWeeks` | number | Playtime in the last 2 weeks (minutes) |
> | `rgFriendsThatOwnGame[].nPlaytimeForever` | number | Total playtime (minutes) |
> | `cTotalFriendRecommendations` | number | The total number of friend recommendations |

## Example
```
GET https://store.steampowered.com/apphover/440?review_score_preference=1&u=82699538&pagev6=true&json=1
```
```json
{
    "strReleaseDate": "Released: 10 Oct, 2007",
    "strDescription": "Nine distinct classes provide a broad range of tactical abilities and personalities. Constantly updated with new game modes, maps, equipment and, most importantly, hats!",
    "rgScreenshots": [
        {
            "appid": 440,
            "id": 0,
            "filename": "ss_ea21f7bbf4f79bada4554df5108d04b6889d3453.jpg",
            "all_ages": "1",
            "normalized_name": "ss_ea21f7bbf4f79bada4554df5108d04b6889d3453.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 1,
            "filename": "ss_e3aedb2ab36bba8cfe611b1e0eaa807e4bb2d742.jpg",
            "all_ages": "1",
            "normalized_name": "ss_e3aedb2ab36bba8cfe611b1e0eaa807e4bb2d742.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 2,
            "filename": "ss_ee24a769dc1d81dcbd7b250d16530394adee4264.jpg",
            "all_ages": "1",
            "normalized_name": "ss_ee24a769dc1d81dcbd7b250d16530394adee4264.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 3,
            "filename": "ss_9faaa506d91bf19dbb398e0c06a684b337f85f91.jpg",
            "all_ages": "1",
            "normalized_name": "ss_9faaa506d91bf19dbb398e0c06a684b337f85f91.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 4,
            "filename": "ss_7de978f22a7059151c31d0488dc57c5c7703c48b.jpg",
            "all_ages": "1",
            "normalized_name": "ss_7de978f22a7059151c31d0488dc57c5c7703c48b.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 5,
            "filename": "ss_e79f2490af3247b4b0f8d412d437b72c321cfe3b.jpg",
            "all_ages": "1",
            "normalized_name": "ss_e79f2490af3247b4b0f8d412d437b72c321cfe3b.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 6,
            "filename": "ss_8f28c75172e3d08e65222725202b82f58bfe7df7.jpg",
            "all_ages": "1",
            "normalized_name": "ss_8f28c75172e3d08e65222725202b82f58bfe7df7.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 7,
            "filename": "0000002574.jpg",
            "all_ages": "1",
            "normalized_name": "0000002574.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 8,
            "filename": "0000002575.jpg",
            "all_ages": "1",
            "normalized_name": "0000002575.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 9,
            "filename": "0000002576.jpg",
            "all_ages": "1",
            "normalized_name": "0000002576.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 10,
            "filename": "0000002577.jpg",
            "all_ages": "1",
            "normalized_name": "0000002577.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 11,
            "filename": "0000002578.jpg",
            "all_ages": "1",
            "normalized_name": "0000002578.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 12,
            "filename": "0000002579.jpg",
            "all_ages": "1",
            "normalized_name": "0000002579.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 13,
            "filename": "0000002580.jpg",
            "all_ages": "1",
            "normalized_name": "0000002580.jpg",
            "alt_text": null
        },
        {
            "appid": 440,
            "id": 14,
            "filename": "0000002581.jpg",
            "all_ages": "1",
            "normalized_name": "0000002581.jpg",
            "alt_text": null
        }
    ],
    "rgCategories": [
        {
            "strDisplayName": "Multi-player"
        },
        {
            "strDisplayName": "Cross-Platform Multiplayer"
        }
    ],
    "strGenres": "Action, Free To Play",
    "strMicroTrailerURL": "https://video.fastly.steamstatic.com/store_trailers/440/129304/a9d97ffaf28cac468369400c12abe442a7b688b2/1749861261/microtrailer.webm?t=1682961253",
    "ReviewSummary": {
        "strReviewSummary": "Very Positive",
        "cReviews": 1253992,
        "cRecommendationsPositive": 1141886,
        "cRecommendationsNegative": 112106,
        "nReviewScore": 8
    }
}
```