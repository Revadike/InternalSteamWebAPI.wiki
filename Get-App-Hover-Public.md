# GET /apphoverpublic/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/apphoverpublic/:appid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `json` | string | No | Whether to return JSON (`1`) instead of HTML |
> | `full` | number | No | If `1`, it will return `strFullDescription` |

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
> | `strFullDescription` | string | The full description |
> | `strMicroTrailerURL` | string | URL of the micro trailer |
> | `ReviewSummary` | object | The review summary |
> | `ReviewSummary.strReviewSummary` | string | The review summary |
> | `ReviewSummary.cReviews` | number | The number of reviews |
> | `ReviewSummary.cRecommendationsPositive` | number | The number of positive recommendations |
> | `ReviewSummary.cRecommendationsNegative` | number | The number of negative recommendations |
> | `ReviewSummary.nReviewScore` | number | The review score |

## Example
```
GET https://store.steampowered.com/apphoverpublic/221910/?l=english&json=1
```
```json
{
    "strReleaseDate": "Released: 17 Oct, 2013",
    "strDescription": "The Stanley Parable is a first person exploration game. You will play as Stanley, and you will not play as Stanley. You will follow a story, you will not follow a story. You will have a choice, you will have no choice. The game will end, the game will never end.",
    "rgScreenshots": [
        {
            "appid": 221910,
            "id": 0,
            "filename": "ss_49e682563292992309e3047f30128f3dba4c39ce.jpg",
            "all_ages": "",
            "normalized_name": "ss_49e682563292992309e3047f30128f3dba4c39ce.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 1,
            "filename": "ss_7b119bfff7ebfbcd86c1af1210bdac8666ab4ae8.jpg",
            "all_ages": "",
            "normalized_name": "ss_7b119bfff7ebfbcd86c1af1210bdac8666ab4ae8.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 2,
            "filename": "ss_523aa042385c6b1c8f6c9870ecffef18627d9064.jpg",
            "all_ages": "",
            "normalized_name": "ss_523aa042385c6b1c8f6c9870ecffef18627d9064.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 3,
            "filename": "ss_0411c36ac2bdc3f22d642ec09d9f417e6902044d.jpg",
            "all_ages": "",
            "normalized_name": "ss_0411c36ac2bdc3f22d642ec09d9f417e6902044d.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 4,
            "filename": "ss_8905426b3f0ec7efd3c07f053d0276ced38a1f8f.jpg",
            "all_ages": "",
            "normalized_name": "ss_8905426b3f0ec7efd3c07f053d0276ced38a1f8f.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 5,
            "filename": "ss_18d2adf006de1720ac744348f4fb3b7e392b4968.jpg",
            "all_ages": "",
            "normalized_name": "ss_18d2adf006de1720ac744348f4fb3b7e392b4968.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 6,
            "filename": "ss_4562a1cb6aa65cbf8746780d65414157f949dcee.jpg",
            "all_ages": "",
            "normalized_name": "ss_4562a1cb6aa65cbf8746780d65414157f949dcee.jpg",
            "alt_text": null
        },
        {
            "appid": 221910,
            "id": 7,
            "filename": "ss_a503d355053ab9547ae30e85313055ced4d589a4.jpg",
            "all_ages": "1",
            "normalized_name": "ss_a503d355053ab9547ae30e85313055ced4d589a4.jpg",
            "alt_text": null
        }
    ],
    "rgCategories": [
        {
            "strDisplayName": "Single-player"
        }
    ],
    "strGenres": "Adventure, Indie",
    "strMicroTrailerURL": "https://video.fastly.steamstatic.com/store_trailers/221910/14506/14b3496beeda9c31d1bd99572cc5c5e142887971/1750481711/microtrailer.webm?t=1447359219",
    "ReviewSummary": {
        "strReviewSummary": "Very Positive",
        "cReviews": 28360,
        "cRecommendationsPositive": 26182,
        "cRecommendationsNegative": 2178,
        "nReviewScore": 8
    }
}
```