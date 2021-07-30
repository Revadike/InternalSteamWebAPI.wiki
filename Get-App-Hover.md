# GET /apphover/:appid

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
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
> | `review_score_preference` | string | `TODO` | `TODO` |
> | `full` | string | No | `TODO` |
> | `u` | string | `TODO` | `TODO` |
> | `pagev6` | string | `TODO` | `TODO` |
> | `json` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `strReleaseDate` | string | `TODO` |
> | `strDescription` | string | `TODO` |
> | `rgScreenshots[]` | array | `TODO` |
> | `rgScreenshots[].appid` | number | `TODO` |
> | `rgScreenshots[].id` | number | `TODO` |
> | `rgScreenshots[].filename` | string | `TODO` |
> | `rgScreenshots[].all_ages` | string | `TODO` |
> | `rgCategories[]` | array | `TODO` |
> | `rgCategories[].strDisplayName` | string | `TODO` |
> | `strGenres` | string | `TODO` |
> | `strMicroTrailerURL` | string | `TODO` |
> | `ReviewSummary` | object | `TODO` |
> | `ReviewSummary.strReviewSummary` | string | `TODO` |
> | `ReviewSummary.cReviews` | number | `TODO` |
> | `ReviewSummary.cRecommendationsPositive` | number | `TODO` |
> | `ReviewSummary.cRecommendationsNegative` | number | `TODO` |
> | `ReviewSummary.nReviewScore` | number | `TODO` |
> | `rgFriendsThatWantGame[]` | array | `TODO` |
> | `rgFriendsThatOwnGame[]` | array | `TODO` |
> | `rgFriendsThatOwnGame[].ulSteamid` | string | `TODO` |
> | `rgFriendsThatOwnGame[].strState` | string | `TODO` |
> | `rgFriendsThatOwnGame[].nPlaytimeTwoWeeks` | number | `TODO` |
> | `rgFriendsThatOwnGame[].nPlaytimeForever` | number | `TODO` |
> | `cTotalFriendRecommendations` | number | `TODO` |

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
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 1,
            "filename": "ss_e3aedb2ab36bba8cfe611b1e0eaa807e4bb2d742.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 2,
            "filename": "ss_ee24a769dc1d81dcbd7b250d16530394adee4264.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 3,
            "filename": "ss_9faaa506d91bf19dbb398e0c06a684b337f85f91.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 4,
            "filename": "ss_7de978f22a7059151c31d0488dc57c5c7703c48b.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 5,
            "filename": "ss_e79f2490af3247b4b0f8d412d437b72c321cfe3b.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 6,
            "filename": "ss_8f28c75172e3d08e65222725202b82f58bfe7df7.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 7,
            "filename": "0000002574.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 8,
            "filename": "0000002575.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 9,
            "filename": "0000002576.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 10,
            "filename": "0000002577.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 11,
            "filename": "0000002578.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 12,
            "filename": "0000002579.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 13,
            "filename": "0000002580.jpg",
            "all_ages": "1"
        },
        {
            "appid": 440,
            "id": 14,
            "filename": "0000002581.jpg",
            "all_ages": "1"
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
    "strGenres": "Action, Free to Play",
    "strMicroTrailerURL": "https://cdn.akamai.steamstatic.com/steam/apps/256698790/microtrailer.webm?t=1519429751",
    "ReviewSummary": {
        "strReviewSummary": "Very Positive",
        "cReviews": 797640,
        "cRecommendationsPositive": 748263,
        "cRecommendationsNegative": 49377,
        "nReviewScore": 8
    },
    "rgFriendsThatWantGame": [],
    "rgFriendsThatOwnGame": [
        {
            "ulSteamid": "76561197963259080",
            "strState": "ingame",
            "nPlaytimeTwoWeeks": 18437,
            "nPlaytimeForever": 1808454
        },
        {
            "ulSteamid": "76561198000836895",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 2,
            "nPlaytimeForever": 45655
        },
        {
            "ulSteamid": "76561198294303838",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 1,
            "nPlaytimeForever": 5890
        },
        {
            "ulSteamid": "76561197963442425",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 148,
            "nPlaytimeForever": 1228
        },
        {
            "ulSteamid": "76561198000076279",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 2,
            "nPlaytimeForever": 2986
        },
        {
            "ulSteamid": "76561197992105918",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 43,
            "nPlaytimeForever": 6497
        },
        {
            "ulSteamid": "76561198138552991",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 27,
            "nPlaytimeForever": 72678
        },
        {
            "ulSteamid": "76561197997674874",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 5,
            "nPlaytimeForever": 7839
        },
        {
            "ulSteamid": "76561198064569539",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 47,
            "nPlaytimeForever": 2452
        },
        {
            "ulSteamid": "76561198269524918",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 640,
            "nPlaytimeForever": 126791
        },
        {
            "ulSteamid": "76561198021086723",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2319
        },
        {
            "ulSteamid": "76561198026489031",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 340
        },
        {
            "ulSteamid": "76561198026562722",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 896
        },
        {
            "ulSteamid": "76561198028037829",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3274
        },
        {
            "ulSteamid": "76561198037011996",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 49
        },
        {
            "ulSteamid": "76561198044797238",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1425
        },
        {
            "ulSteamid": "76561198045870516",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 922
        },
        {
            "ulSteamid": "76561198054913674",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 384
        },
        {
            "ulSteamid": "76561198077381445",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 222
        },
        {
            "ulSteamid": "76561198077667123",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 12
        },
        {
            "ulSteamid": "76561198084254566",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 27000
        },
        {
            "ulSteamid": "76561198088066831",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 132
        },
        {
            "ulSteamid": "76561198095049646",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 53155
        },
        {
            "ulSteamid": "76561198097671494",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 83
        },
        {
            "ulSteamid": "76561198101523563",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3403
        },
        {
            "ulSteamid": "76561198103654291",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 205
        },
        {
            "ulSteamid": "76561198107654171",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 168511
        },
        {
            "ulSteamid": "76561198107827378",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1558
        },
        {
            "ulSteamid": "76561198109083829",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 105
        },
        {
            "ulSteamid": "76561198111406385",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 230
        },
        {
            "ulSteamid": "76561198114805885",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 941
        },
        {
            "ulSteamid": "76561198140270411",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3115
        },
        {
            "ulSteamid": "76561197995008105",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 199
        },
        {
            "ulSteamid": "76561197995243992",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 13653
        },
        {
            "ulSteamid": "76561197996420478",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3745
        },
        {
            "ulSteamid": "76561198001221571",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 17
        },
        {
            "ulSteamid": "76561198001581508",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 16539
        },
        {
            "ulSteamid": "76561198003100316",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1915
        },
        {
            "ulSteamid": "76561198006325591",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2266
        },
        {
            "ulSteamid": "76561198009974971",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 20860
        },
        {
            "ulSteamid": "76561198011161619",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 100
        },
        {
            "ulSteamid": "76561198015153001",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 24214
        },
        {
            "ulSteamid": "76561198154274745",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 174456
        },
        {
            "ulSteamid": "76561198164997231",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1
        },
        {
            "ulSteamid": "76561198175896083",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 203
        },
        {
            "ulSteamid": "76561198209458387",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 748
        },
        {
            "ulSteamid": "76561198219343843",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 498
        },
        {
            "ulSteamid": "76561198253895669",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 782
        },
        {
            "ulSteamid": "76561197978364983",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 36
        },
        {
            "ulSteamid": "76561197981750700",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 18659
        },
        {
            "ulSteamid": "76561197990087627",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 15856
        },
        {
            "ulSteamid": "76561197991909487",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1
        },
        {
            "ulSteamid": "76561197994153029",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 26674
        },
        {
            "ulSteamid": "76561197994552478",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 192739
        },
        {
            "ulSteamid": "76561197971026489",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 564
        },
        {
            "ulSteamid": "76561198324914302",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 31
        },
        {
            "ulSteamid": "76561197962624598",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 168
        },
        {
            "ulSteamid": "76561197962630138",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 276
        },
        {
            "ulSteamid": "76561197963550511",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 13706
        },
        {
            "ulSteamid": "76561197961723476",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 744
        },
        {
            "ulSteamid": "76561198034957967",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 831
        },
        {
            "ulSteamid": "76561198037867621",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 730
        },
        {
            "ulSteamid": "76561198045540632",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1322
        },
        {
            "ulSteamid": "76561198055645326",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 15149
        },
        {
            "ulSteamid": "76561198058926724",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3261
        },
        {
            "ulSteamid": "76561198059180910",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 79476
        },
        {
            "ulSteamid": "76561198093753361",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 12671
        },
        {
            "ulSteamid": "76561198102767019",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 4097
        },
        {
            "ulSteamid": "76561197996986999",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 932
        },
        {
            "ulSteamid": "76561198002422713",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 15122
        },
        {
            "ulSteamid": "76561198008750506",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 211
        },
        {
            "ulSteamid": "76561198020422869",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 4580
        },
        {
            "ulSteamid": "76561198020746864",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 772
        },
        {
            "ulSteamid": "76561198024576537",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2119
        },
        {
            "ulSteamid": "76561198196902306",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 5
        },
        {
            "ulSteamid": "76561197980638659",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 18941
        },
        {
            "ulSteamid": "76561197968410781",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 261
        },
        {
            "ulSteamid": "76561197962357486",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1228
        },
        {
            "ulSteamid": "76561198139364786",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2579
        },
        {
            "ulSteamid": "76561198196273309",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1247
        },
        {
            "ulSteamid": "76561198217979953",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 9823
        },
        {
            "ulSteamid": "76561198283469798",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 184
        },
        {
            "ulSteamid": "76561197989221414",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1014
        },
        {
            "ulSteamid": "76561198076724979",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 29650
        },
        {
            "ulSteamid": "76561198127829609",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 9398
        },
        {
            "ulSteamid": "76561197981111953",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 151
        },
        {
            "ulSteamid": "76561197976751793",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 522
        },
        {
            "ulSteamid": "76561198026039547",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 6887
        },
        {
            "ulSteamid": "76561198155124847",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 12444
        },
        {
            "ulSteamid": "76561197960420697",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 7949
        },
        {
            "ulSteamid": "76561198042511048",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 198091
        },
        {
            "ulSteamid": "76561198049405232",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 7941
        },
        {
            "ulSteamid": "76561198052604375",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2147
        },
        {
            "ulSteamid": "76561198060918057",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 565
        },
        {
            "ulSteamid": "76561198064387541",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 42
        },
        {
            "ulSteamid": "76561198074060955",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 20
        },
        {
            "ulSteamid": "76561198104323854",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2796
        },
        {
            "ulSteamid": "76561198107212373",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 482
        },
        {
            "ulSteamid": "76561198114864980",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 92607
        },
        {
            "ulSteamid": "76561198142652266",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 524
        },
        {
            "ulSteamid": "76561198182950078",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 42380
        },
        {
            "ulSteamid": "76561198186188403",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 280
        },
        {
            "ulSteamid": "76561198214248189",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 13120
        },
        {
            "ulSteamid": "76561198008181611",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2472
        },
        {
            "ulSteamid": "76561198018559441",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3670
        },
        {
            "ulSteamid": "76561198023455525",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 4889
        },
        {
            "ulSteamid": "76561198026221141",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 364
        },
        {
            "ulSteamid": "76561198026949703",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2265
        },
        {
            "ulSteamid": "76561198030804782",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1548
        },
        {
            "ulSteamid": "76561198031911492",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 5212
        },
        {
            "ulSteamid": "76561198038203204",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1769
        },
        {
            "ulSteamid": "76561197979911851",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 7746
        },
        {
            "ulSteamid": "76561198271196151",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1051
        },
        {
            "ulSteamid": "76561198289815275",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1
        },
        {
            "ulSteamid": "76561198357835728",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 758
        },
        {
            "ulSteamid": "76561199103606370",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 46
        },
        {
            "ulSteamid": "76561197969548941",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 22560
        },
        {
            "ulSteamid": "76561197970366868",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 315
        },
        {
            "ulSteamid": "76561197971703525",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1218
        },
        {
            "ulSteamid": "76561197960468849",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 426
        },
        {
            "ulSteamid": "76561197967139303",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 823
        },
        {
            "ulSteamid": "76561198025455318",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 16089
        },
        {
            "ulSteamid": "76561198032591844",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 47863
        },
        {
            "ulSteamid": "76561198073028592",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 565
        },
        {
            "ulSteamid": "76561198083845392",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 4
        },
        {
            "ulSteamid": "76561198094660218",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1343
        },
        {
            "ulSteamid": "76561198124834218",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 75
        },
        {
            "ulSteamid": "76561198164549984",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 60038
        },
        {
            "ulSteamid": "76561198021245859",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 8153
        },
        {
            "ulSteamid": "76561197990398015",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1199
        },
        {
            "ulSteamid": "76561198158905982",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1378
        },
        {
            "ulSteamid": "76561198295203109",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 54644
        },
        {
            "ulSteamid": "76561198300555293",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3081
        },
        {
            "ulSteamid": "76561197996136170",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1106
        },
        {
            "ulSteamid": "76561198050301839",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 7838
        },
        {
            "ulSteamid": "76561198051199956",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2849
        },
        {
            "ulSteamid": "76561197979380932",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 45757
        },
        {
            "ulSteamid": "76561198132246736",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1467
        },
        {
            "ulSteamid": "76561197968343257",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 20643
        },
        {
            "ulSteamid": "76561198029108950",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 18
        },
        {
            "ulSteamid": "76561198031023913",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 12378
        },
        {
            "ulSteamid": "76561198033413863",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 619
        },
        {
            "ulSteamid": "76561198064624212",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 150
        },
        {
            "ulSteamid": "76561198089747812",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 12074
        },
        {
            "ulSteamid": "76561198155034960",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 91808
        },
        {
            "ulSteamid": "76561198218240912",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 159041
        },
        {
            "ulSteamid": "76561198003041763",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 81
        },
        {
            "ulSteamid": "76561198006409530",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 180321
        },
        {
            "ulSteamid": "76561197976261901",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 4222
        },
        {
            "ulSteamid": "76561197979571632",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 130
        },
        {
            "ulSteamid": "76561197970539274",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1710
        },
        {
            "ulSteamid": "76561198008593454",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 643
        },
        {
            "ulSteamid": "76561198039782130",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 30698
        },
        {
            "ulSteamid": "76561198080713530",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 8
        },
        {
            "ulSteamid": "76561198002540544",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 36339
        },
        {
            "ulSteamid": "76561197963251851",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3819
        },
        {
            "ulSteamid": "76561198005847644",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 46206
        },
        {
            "ulSteamid": "76561198015276558",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1
        },
        {
            "ulSteamid": "76561198042785199",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2114
        },
        {
            "ulSteamid": "76561197987614527",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 13236
        },
        {
            "ulSteamid": "76561197992445093",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1752
        },
        {
            "ulSteamid": "76561197974710883",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2734
        },
        {
            "ulSteamid": "76561197971098803",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 765
        },
        {
            "ulSteamid": "76561197997135457",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 6895
        },
        {
            "ulSteamid": "76561198358214162",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 1
        },
        {
            "ulSteamid": "76561198294162856",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 49572
        },
        {
            "ulSteamid": "76561198044235331",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3177
        },
        {
            "ulSteamid": "76561198129608431",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 3019
        },
        {
            "ulSteamid": "76561198023033609",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 6853
        },
        {
            "ulSteamid": "76561198001197660",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 409
        },
        {
            "ulSteamid": "76561198068996662",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 2104
        },
        {
            "ulSteamid": "76561198154832318",
            "strState": "owned",
            "nPlaytimeTwoWeeks": 0,
            "nPlaytimeForever": 44113
        }
    ],
    "cTotalFriendRecommendations": 30
}
```