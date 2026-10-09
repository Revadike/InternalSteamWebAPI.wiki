# GET /default/home_additional

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/default/home_additional/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `bNeedRecommendedCurators` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `strCuratorHTML` | string | The curator HTML |
> | `recent_updates[]` | array | The recent updates |
> | `recent_updates[].appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `recent_updates[].description` | string | The description |
> | `recent_updates[].announcementid` | string | The announcement ID |
> | `rgUserNewsFriendsPurchased[]` | array | Games recently purchased by friends |
> | `rgUserNewsFriendsPurchased[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgUserNewsFriendsPurchased[].friends[]` | array | The friends |
> | `rgUserNewsFriendsPurchased[].i` | number | The index |
> | `item_data` | object | The item data |
> | `item_data.rgApps` | object | The apps |
> | `item_data.rgApps.:appid` | object | The apps |
> | `item_data.rgApps.:appid.name` | string | The name |
> | `item_data.rgApps.:appid.url_name` | string | The URL name |
> | `item_data.rgApps.:appid.discount_block` | string | The discount block (HTML) |
> | `item_data.rgApps.:appid.descids[]` | array | Array of description IDs |
> | `item_data.rgApps.:appid.headerv5` | string | The header (HTML) |
> | `item_data.rgApps.:appid.tags[]` | array | The tags |
> | `item_data.rgApps.:appid.tagids[]` | array | Array of tag IDs |
> | `item_data.rgApps.:appid.os_windows` | boolean | Whether it supports Windows |
> | `item_data.rgApps.:appid.os_macos` | boolean | Whether it supports macOS |
> | `item_data.rgApps.:appid.os_linux` | boolean | Whether it supports Linux |
> | `item_data.rgApps.:appid.has_live_broadcast` | boolean | Whether it has a live broadcast |
> | `item_data.rgApps.:appid.localized` | boolean | Whether it is localized |
> | `item_data.rgApps.:appid.early_access` | boolean | Whether the app is in early access |
> | `item_data.rgApps.:appid.status_string` | string | The status string |
> | `item_data.rgApps.:appid.software` | boolean | Whether it is software |
> | `item_data.rgApps.:appid.has_adult_content_violence` | boolean | Whether it has adult content with violence |
> | `item_data.rgApps.:appid.discount` | boolean | Whether the item is discounted |
> | `item_data.rgApps.:appid.vr_htcvive` | boolean | Whether it supports HTC Vive |
> | `item_data.rgApps.:appid.vr_oculusrift` | boolean | Whether it supports Oculus Rift |
> | `item_data.rgApps.:appid.has_adult_content_sex` | boolean | Whether it has adult content with sex |
> | `item_data.rgApps.:appid.vr_windowsmr` | boolean | Whether it supports Windows Mixed Reality |
> | `item_data.rgApps.:appid.free_weekend` | boolean | Whether a free weekend is active |
> | `item_data.rgApps.:appid.free_weekend_status` | string | The free weekend status |
> | `item_data.rgApps.:appid.coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `item_data.rgApps.:appid.virtual_reality` | boolean | Whether it supports virtual reality |
> | `item_data.rgApps.:appid.mastersub_granting_app` | string | `TODO` |
> | `item_data.rgPackages[]` | array | `TODO` |
> | `item_data.rgBundles[]` | array | `TODO` |
> | `account_data[]` | array | `TODO` |
> | `account_data[].accountid` | number | The account ID |
> | `account_data[].type` | number | The type |
> | `account_data[].name` | string | The name |
> | `account_data[].url` | string | The URL |
> | `account_data[].avatar` | string | URL of the avatar |
> | `wishlist_onsale[]` | array | Wishlisted apps that are currently on sale |
> | `wishlist_onsale[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `dlc_onsale[]` | array | DLC of owned apps that is currently on sale |
> | `dlc_onsale[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgRecommendedAppsByCreators[]` | array | Recommended apps from followed creators |
> | `rgRecommendedAppsByCreators[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `rgRecommendedAppsByCreators[].creatorid` | number | The account ID of the creator |
> | `rgRecommendedAppsByCreators[].avatar_sha` | string | The avatar hash of the creator |

## Example
```
GET https://store.steampowered.com/default/home_additional/?bNeedRecommendedCurators=1
```
```json
{
    "recent_updates": [
        {
            "appid": "3218710",
            "description": "Conquest, a new game mode, is here! Command stunning heroines and battle to restore Arcanum!",
            "announcementid": "670630562731395667"
        },
        {
            "appid": "3779810",
            "description": "Undo, better controller and keyboard play, four new skins and Challenge Mode tuning! Live in v1.4.0.",
            "announcementid": "686393161428240186"
        },
        {
            "appid": "3062040",
            "description": "Race online with up to 8 players! Private rooms, shared codes, races, trials, and championships.",
            "announcementid": "705533459844565605"
        },
        {
            "appid": "1191830",
            "description": "From the team behind 4Story, Iverian Wars officially launches on October 13, 2026.",
            "announcementid": "688644326827230113"
        },
        {
            "appid": "2116280",
            "description": "Parallel Worlds is here—your music shapes worlds, missions, and combat in Lady of Dreams. 🌙",
            "announcementid": "715665925076944904"
        },
        {
            "appid": "2983300",
            "description": "Spice Trade gets a major quality-of-life update with faster scenes, bug fixes, and smoother gameplay",
            "announcementid": "694274460775090187"
        },
        {
            "appid": "1280930",
            "description": "Clair Obscur: Expedition 33 - For those who come after collab update available now!",
            "announcementid": "707782088403714706"
        },
        {
            "appid": "1880620",
            "description": "The Paid DLC \"Rolling LIVE Highlights\" is available now!",
            "announcementid": "689770226735122714"
        }
    ],
    "wishlist_onsale": [
        {
            "appid": 1808500
        },
        {
            "appid": 2185060
        },
        {
            "appid": 3940610
        },
        {
            "appid": 1623730
        },
        {
            "appid": 3932890
        },
        {
            "appid": 814380
        },
        {
            "appid": 1620730
        },
        {
            "appid": 2677660
        },
        {
            "appid": 835960
        },
        {
            "appid": 2138720
        },
        {
            "appid": 1118520
        },
        {
            "appid": 1364780
        },
        {
            "appid": 1371980
        },
        {
            "appid": 2567870
        },
        {
            "appid": 1941540
        },
        {
            "appid": 1778820
        }
    ],
    "dlc_onsale": [
        {
            "appid": 2781620
        },
        {
            "appid": 2306620
        },
        {
            "appid": 2671070
        },
        {
            "appid": 5241370
        },
        {
            "appid": 3315530
        },
        {
            "appid": 2311920
        },
        {
            "appid": 2091330
        },
        {
            "appid": 1884560
        },
        {
            "appid": 2059190
        },
        {
            "appid": 1622100
        },
        {
            "appid": 2195430
        },
        {
            "appid": 1303182
        },
        {
            "appid": 4680500
        },
        {
            "appid": 4394810
        },
        {
            "appid": 1824060
        },
        {
            "appid": 3450960
        }
    ],
    "rgUserNewsFriendsPurchased": [
        {
            "appid": 2909400,
            "friends": [
                76363513,
                64391593,
                42834588
            ],
            "i": 0
        },
        {
            "appid": 5077450,
            "friends": [
                64870329,
                161132954,
                194859119
            ],
            "i": 1
        },
        {
            "appid": 3393110,
            "friends": [
                50612019,
                41413022,
                99514091
            ],
            "i": 2
        },
        {
            "appid": 2073850,
            "friends": [
                141257835,
                379279312,
                53454535
            ],
            "i": 3
        },
        {
            "appid": 701160,
            "friends": [
                141257835,
                379279312,
                145014202
            ],
            "i": 4
        },
        {
            "appid": 3077030,
            "friends": [
                161132954,
                194859119,
                8784568
            ],
            "i": 5
        },
        {
            "appid": 3419430,
            "friends": [
                53454535,
                259078115,
                1061954489
            ],
            "i": 6
        },
        {
            "appid": 2288340,
            "friends": [
                81069768,
                117401395,
                173778670
            ],
            "i": 7
        },
        {
            "appid": 275850,
            "friends": [
                33279027,
                172075261,
                118757284
            ],
            "i": 8
        },
        {
            "appid": 795040,
            "friends": [
                60481136,
                65593260,
                113089434
            ],
            "i": 9
        },
        {
            "appid": 1422440,
            "friends": [
                94663632,
                141873956,
                10675503
            ],
            "i": 10
        },
        {
            "appid": 627690,
            "friends": [
                42834588,
                41202921,
                259078115
            ],
            "i": 11
        },
        {
            "appid": 2484110,
            "friends": [
                127878705,
                64870329,
                103265054
            ],
            "i": 12
        },
        {
            "appid": 753,
            "friends": [
                90036111,
                170415313,
                296652229
            ],
            "i": 13
        },
        {
            "appid": 1601580,
            "friends": [
                117401395,
                53051574,
                94663632
            ],
            "i": 14
        },
        {
            "appid": 2807960,
            "friends": [
                194859119,
                69541458,
                8784568
            ],
            "i": 15
        },
        {
            "appid": 1854120,
            "friends": [
                31840190,
                12744164,
                232134058
            ],
            "i": 16
        },
        {
            "appid": 1358700,
            "friends": [
                76363513,
                173778670,
                364648574
            ],
            "i": 17
        },
        {
            "appid": 3061810,
            "friends": [
                94663632,
                1053762784,
                141873956
            ],
            "i": 18
        },
        {
            "appid": 2361460,
            "friends": [
                94663632,
                20372931,
                141873956
            ],
            "i": 19
        },
        {
            "appid": 2054970,
            "friends": [
                85652392,
                40955843,
                66683975
            ],
            "i": 20
        },
        {
            "appid": 1091500,
            "friends": [
                368980241,
                1126625631,
                194859119
            ],
            "i": 21
        },
        {
            "appid": 2400510,
            "friends": [
                94663632,
                1053762784,
                141873956
            ],
            "i": 22
        },
        {
            "appid": 372210,
            "friends": [
                32836808,
                1043533242,
                54205148
            ],
            "i": 23
        },
        {
            "appid": 3098890,
            "friends": [
                60481136,
                173778670,
                101248791
            ],
            "i": 24
        },
        {
            "appid": 2321470,
            "friends": [
                94663632,
                1053762784,
                10760761
            ],
            "i": 25
        },
        {
            "appid": 1304930,
            "friends": [
                171256596,
                113089434,
                46059863
            ],
            "i": 26
        },
        {
            "appid": 2367610,
            "friends": [
                94663632,
                31840190,
                100789
            ],
            "i": 27
        },
        {
            "appid": 730,
            "friends": [
                90036111,
                45459732,
                100652329
            ],
            "i": 28
        },
        {
            "appid": 4564320,
            "friends": [
                194859119,
                173778670
            ],
            "i": 29
        },
        {
            "appid": 1812620,
            "friends": [
                38705360,
                33433253
            ],
            "i": 30
        },
        {
            "appid": 2440510,
            "friends": [
                1043804178,
                65593260
            ],
            "i": 31
        },
        {
            "appid": 5226040,
            "friends": [
                194859119,
                8784568
            ],
            "i": 32
        },
        {
            "appid": 2552430,
            "friends": [
                76363513,
                210670370
            ],
            "i": 33
        },
        {
            "appid": 2134860,
            "friends": [
                334038110,
                379279312
            ],
            "i": 34
        },
        {
            "appid": 536930,
            "friends": [
                76363513
            ],
            "i": 35
        },
        {
            "appid": 921590,
            "friends": [
                76363513
            ],
            "i": 36
        },
        {
            "appid": 4623570,
            "friends": [
                33279027
            ],
            "i": 37
        },
        {
            "appid": 1161580,
            "friends": [
                32836808
            ],
            "i": 38
        },
        {
            "appid": 4592560,
            "friends": [
                194859119
            ],
            "i": 39
        },
        {
            "appid": 4297130,
            "friends": [
                194859119
            ],
            "i": 40
        },
        {
            "appid": 3796350,
            "friends": [
                891727840
            ],
            "i": 41
        },
        {
            "appid": 977400,
            "friends": [
                33279027
            ],
            "i": 42
        },
        {
            "appid": 4201710,
            "friends": [
                891727840
            ],
            "i": 43
        },
        {
            "appid": 3167020,
            "friends": [
                69267054
            ],
            "i": 44
        },
        {
            "appid": 2552440,
            "friends": [
                76363513
            ],
            "i": 45
        },
        {
            "appid": 2552450,
            "friends": [
                76363513
            ],
            "i": 46
        },
        {
            "appid": 386280,
            "friends": [
                135441743
            ],
            "i": 47
        },
        {
            "appid": 939960,
            "friends": [
                159788038
            ],
            "i": 48
        },
        {
            "appid": 4516510,
            "friends": [
                194859119
            ],
            "i": 49
        }
    ],
    "rgRecommendedAppsByCreators": [
        {
            "appid": 4027450,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2638890,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 3787240,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 3483510,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3357650,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4249150,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4249110,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4249120,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4249100,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4233530,
            "creatorid": 44339928,
            "avatar_sha": "2a4160790d454154cb9203ae91ceed1385fc1818",
            "name": "Crystal Dynamics, Inc.",
            "link": "https://store.steampowered.com/publisher/CrystalDynamics",
            "following": false
        },
        {
            "appid": 3500390,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 2624870,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3280350,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 2852190,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 2833580,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3065800,
            "creatorid": 42567202,
            "avatar_sha": "10819fbcab4e170d9ee0a87d4c0597c9bcd598d3",
            "name": "Bungie",
            "link": "https://store.steampowered.com/developer/Bungie",
            "following": false
        },
        {
            "appid": 3747730,
            "creatorid": 44339928,
            "avatar_sha": "2a4160790d454154cb9203ae91ceed1385fc1818",
            "name": "Crystal Dynamics, Inc.",
            "link": "https://store.steampowered.com/publisher/CrystalDynamics",
            "following": false
        },
        {
            "appid": 3764200,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 2701440,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 4249140,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 4249130,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 1598230,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3937550,
            "creatorid": 44982177,
            "avatar_sha": "7b4d1b3fb818971aed807092338af9ed44bb80ed",
            "name": "RGG Studio",
            "link": "https://store.steampowered.com/developer/RGGStudio",
            "following": false
        },
        {
            "appid": 2499860,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3699940,
            "creatorid": 8132109,
            "avatar_sha": "7ec14bc96955b5b72b07465b9501225b55d6b0c0",
            "name": "Winged Cloud",
            "link": "https://store.steampowered.com/developer/WingedCloud",
            "following": false
        },
        {
            "appid": 3717340,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3717330,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2988580,
            "creatorid": 44982177,
            "avatar_sha": "7b4d1b3fb818971aed807092338af9ed44bb80ed",
            "name": "RGG Studio",
            "link": "https://store.steampowered.com/developer/RGGStudio",
            "following": false
        },
        {
            "appid": 3014320,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2951690,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3551340,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2893570,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 1004640,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2486820,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2361770,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3378960,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 2698870,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 3286930,
            "creatorid": 33028765,
            "avatar_sha": "94307444005acb73afbadda08f17eb5692376efb",
            "name": "Bethesda",
            "link": "https://store.steampowered.com/publisher/bethesda",
            "following": false
        },
        {
            "appid": 2928600,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3061570,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2288350,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3169520,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2788160,
            "creatorid": 8132109,
            "avatar_sha": "7ec14bc96955b5b72b07465b9501225b55d6b0c0",
            "name": "Winged Cloud",
            "link": "https://store.steampowered.com/developer/WingedCloud",
            "following": false
        },
        {
            "appid": 3046600,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 2400430,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 3017860,
            "creatorid": 33028765,
            "avatar_sha": "94307444005acb73afbadda08f17eb5692376efb",
            "name": "Bethesda",
            "link": "https://store.steampowered.com/publisher/bethesda",
            "following": false
        },
        {
            "appid": 3351240,
            "creatorid": 33028765,
            "avatar_sha": "94307444005acb73afbadda08f17eb5692376efb",
            "name": "Bethesda",
            "link": "https://store.steampowered.com/publisher/bethesda",
            "following": false
        },
        {
            "appid": 2623190,
            "creatorid": 33028765,
            "avatar_sha": "94307444005acb73afbadda08f17eb5692376efb",
            "name": "Bethesda",
            "link": "https://store.steampowered.com/publisher/bethesda",
            "following": false
        },
        {
            "appid": 2531310,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 2452080,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 3482260,
            "creatorid": 1541443,
            "avatar_sha": "d83a1786f23929deb5f20326f128bbc13a9a1e85",
            "name": "Rockstar Games",
            "link": "https://store.steampowered.com/developer/rockstargames",
            "following": false
        },
        {
            "appid": 2185060,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 3240220,
            "creatorid": 1541443,
            "avatar_sha": "d83a1786f23929deb5f20326f128bbc13a9a1e85",
            "name": "Rockstar Games",
            "link": "https://store.steampowered.com/developer/rockstargames",
            "following": false
        },
        {
            "appid": 3240500,
            "creatorid": 8132109,
            "avatar_sha": "7ec14bc96955b5b72b07465b9501225b55d6b0c0",
            "name": "Winged Cloud",
            "link": "https://store.steampowered.com/developer/WingedCloud",
            "following": false
        },
        {
            "appid": 2246340,
            "creatorid": 33273264,
            "avatar_sha": "6b62a91eb5a093261d8831d1908717bab0d687e9",
            "name": "Capcom",
            "link": "https://store.steampowered.com/developer/capcom",
            "following": false
        },
        {
            "appid": 3061810,
            "creatorid": 44982177,
            "avatar_sha": "7b4d1b3fb818971aed807092338af9ed44bb80ed",
            "name": "RGG Studio",
            "link": "https://store.steampowered.com/developer/RGGStudio",
            "following": false
        },
        {
            "appid": 2525380,
            "creatorid": 44339928,
            "avatar_sha": "2a4160790d454154cb9203ae91ceed1385fc1818",
            "name": "Crystal Dynamics, Inc.",
            "link": "https://store.steampowered.com/publisher/CrystalDynamics",
            "following": false
        },
        {
            "appid": 2651280,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 3112260,
            "creatorid": 44982177,
            "avatar_sha": "7b4d1b3fb818971aed807092338af9ed44bb80ed",
            "name": "RGG Studio",
            "link": "https://store.steampowered.com/developer/RGGStudio",
            "following": false
        },
        {
            "appid": 2909400,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2521380,
            "creatorid": 44339928,
            "avatar_sha": "2a4160790d454154cb9203ae91ceed1385fc1818",
            "name": "Crystal Dynamics, Inc.",
            "link": "https://store.steampowered.com/publisher/CrystalDynamics",
            "following": false
        },
        {
            "appid": 2677660,
            "creatorid": 33028765,
            "avatar_sha": "94307444005acb73afbadda08f17eb5692376efb",
            "name": "Bethesda",
            "link": "https://store.steampowered.com/publisher/bethesda",
            "following": false
        },
        {
            "appid": 2844850,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2701660,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2428810,
            "creatorid": 45360910,
            "avatar_sha": "85ff204bad0d7d326e186694830940d8322e3f1a",
            "name": "Horizon Franchise",
            "link": "https://store.steampowered.com/curator/45360910-Horizon-Franchise/",
            "following": false
        },
        {
            "appid": 2561580,
            "creatorid": 40425349,
            "avatar_sha": "1a1321a8c79abf3ca25274be935b2d241f82848b",
            "name": "PlayStation Studios™",
            "link": "https://store.steampowered.com/publisher/playstationstudios",
            "following": false
        },
        {
            "appid": 1874000,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2668510,
            "creatorid": 1541443,
            "avatar_sha": "d83a1786f23929deb5f20326f128bbc13a9a1e85",
            "name": "Rockstar Games",
            "link": "https://store.steampowered.com/developer/rockstargames",
            "following": false
        },
        {
            "appid": 2513280,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        },
        {
            "appid": 2455640,
            "creatorid": 1012195,
            "avatar_sha": "2fe0615e013c887e87dd230e8268afdd15416f12",
            "name": "Square Enix",
            "link": "https://store.steampowered.com/developer/squareenix",
            "following": false
        },
        {
            "appid": 2679460,
            "creatorid": 32528477,
            "avatar_sha": "93aafaeb1ee958cc14bb78344df71c92d9734980",
            "name": "SEGA",
            "link": "https://store.steampowered.com/publisher/Sega",
            "following": false
        }
    ],
    "item_data": {
        "rgApps": {
            "730": {
                "name": "Counter-Strike 2",
                "url_name": "CounterStrike_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1329\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/730/162664aa5da85f418105350c5d67ca565f6c3713/header_292x136.jpg?t=1789251637",
                "tags": [
                    "FPS",
                    "Shooter",
                    "Multiplayer",
                    "Competitive",
                    "Action"
                ],
                "tagids": [
                    1663,
                    1774,
                    3859,
                    3878,
                    19,
                    5711,
                    5055,
                    1708,
                    3839,
                    1775,
                    3843,
                    1685,
                    9,
                    4168,
                    1678,
                    4202,
                    4026,
                    4175,
                    1734,
                    1669
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/730/6328493f4cc4a8fb83e1149be1cac5a7823fe588/capsule_616x353.jpg?t=1789251637",
                "os_windows": true,
                "os_linux": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/730/612468/aa5a28c78f12232e6b6839034550c28b162fad3e/1748810724/microtrailer.webm?t=1696005467",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    4
                ]
            },
            "753": {
                "name": "Steam Community Items",
                "url_name": "Steam_Community_Items",
                "discount_block": "<div class=\"discount_block empty \"></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/753/header_292x136.jpg?t=1576722337",
                "tags": [],
                "tagids": [],
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/753/header.jpg?t=1576722337",
                "os_windows": true,
                "microtrailer": null,
                "url": "https://store.steampowered.com/app/753/Steam_Community_Items/",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "275850": {
                "name": "No Man's Sky",
                "url_name": "No_Mans_Sky",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5899\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">58,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/275850/2c6e38b43a5309dfcd3cc0f0134e222b0fa2d1b1/header_292x136_alt_assets_25.jpg?t=1789479023",
                "tags": [
                    "Open World",
                    "Space",
                    "Open World Survival Craft",
                    "Exploration",
                    "Sci-fi"
                ],
                "tagids": [
                    1695,
                    1755,
                    1100689,
                    3834,
                    3942,
                    1662,
                    3859,
                    5125,
                    21,
                    3810,
                    3839,
                    4182,
                    4166,
                    1702,
                    16598,
                    492,
                    19,
                    599,
                    21978,
                    1663
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/275850/fa7722a7f8ae7edca879c4c7f969c15e8f47c8b1/capsule_616x353_alt_assets_25.jpg?t=1789479023",
                "os_windows": true,
                "os_macos": true,
                "vr_htcvive": true,
                "vr_oculusrift": true,
                "vr_windowsmr": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/275850/69556425/fe3ddf6e8b23a73b60d94b8f4b9e7069bc456b01/1788806348/microtrailer.webm?t=1788959172",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    34051164
                ]
            },
            "372210": {
                "name": "Spooky Cats",
                "url_name": "Spooky_Cats",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"299\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">2,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/372210/header_292x136.jpg?t=1732724932",
                "tags": [
                    "Casual",
                    "Action",
                    "Indie",
                    "Cats",
                    "Platformer"
                ],
                "tagids": [
                    597,
                    19,
                    492,
                    17894,
                    1625,
                    4342,
                    4726,
                    5537,
                    19995,
                    1667,
                    5923,
                    4182,
                    3871,
                    7208,
                    4234
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/372210/capsule_616x353.jpg?t=1732724932",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/372210/36413/56691cb16e674934b17f82cc5a68cec0a9ca8049/1751271869/microtrailer.webm?t=1447375124",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    17286033
                ]
            },
            "386280": {
                "name": "Vendetta - Curse of Raven's Cry",
                "url_name": "Vendetta__Curse_of_Ravens_Cry",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2899\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">28,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/386280/header_292x136.jpg?t=1577627001",
                "tags": [
                    "Action",
                    "Indie",
                    "RPG",
                    "Pirates",
                    "Open World"
                ],
                "tagids": [
                    19,
                    492,
                    122,
                    1681,
                    1695,
                    21,
                    4182,
                    3859
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/386280/capsule_616x353.jpg?t=1577627001",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/386280/46868/bf1545bfad8b42da46abd34b96fe513b00552471/1751274067/microtrailer.webm?t=1448322892",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "536930": {
                "name": "MOBIUS FINAL FANTASY™",
                "url_name": "MOBIUS_FINAL_FANTASY",
                "discount_block": "<div class=\"discount_block empty \"></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/536930/header_292x136.jpg?t=1593534005",
                "tags": [
                    "Free to Play",
                    "RPG",
                    "Fantasy",
                    "Multiplayer",
                    "MMORPG"
                ],
                "tagids": [
                    113,
                    122,
                    1684,
                    3859,
                    1754,
                    19,
                    4085,
                    1695,
                    1677,
                    4182,
                    4434,
                    21,
                    1666,
                    1742,
                    597,
                    4325,
                    4747,
                    4231,
                    1662,
                    1756
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/536930/capsule_616x353.jpg?t=1593534005",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/536930/216444/cee11cd8884ffd4c3ac72ca0da6197afdcc3ac51/1751298975/microtrailer.webm?t=1554258450",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "627690": {
                "name": "Idle Champions of the Forgotten Realms",
                "url_name": "Idle_Champions_of_the_Forgotten_Realms",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/627690/8364e2faddbe7149c4d18385635bc1a7fb3eaa3a/header_292x136_alt_assets_38.jpg?t=1791400465",
                "tags": [
                    "Idler",
                    "Free to Play",
                    "Strategy",
                    "Fantasy",
                    "Incremental"
                ],
                "tagids": [
                    615955,
                    113,
                    9,
                    1684,
                    560542,
                    21,
                    4182,
                    12472,
                    492,
                    122,
                    597,
                    19,
                    4236,
                    3871,
                    1720,
                    1664,
                    4057,
                    4136,
                    4106,
                    44868
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/627690/ecbe7ab2dddde8f9c50cded3419a6cd403a6190c/capsule_616x353_alt_assets_38.jpg?t=1791400465",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/627690/496130/8479d9778029d9d139f78473e60d7462f18e8b8f/1750564015/microtrailer.webm?t=1744847142",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32992558
                ]
            },
            "701160": {
                "name": "Kingdom Two Crowns",
                "url_name": "Kingdom_Two_Crowns",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"199\" data-bundlediscount=\"0\" data-discount=\"90\"><div class=\"discount_pct\" aria-hidden=\"true\">-90%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">19,99€</div><div class=\"discount_final_price\">1,99€</div></div><span class=\"discount_aria_label\">90% off. 19,99€ normally, discounted to 1,99€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/701160/84f80b39706d257e9b048904b5975a9d4d8d9016/header_292x136_alt_assets_18.jpg?t=1791479063",
                "tags": [
                    "Tower Defense",
                    "Minimalist",
                    "City Builder",
                    "Building",
                    "Singleplayer"
                ],
                "tagids": [
                    1645,
                    4094,
                    4328,
                    1643,
                    4182,
                    7332,
                    4172,
                    9,
                    1684,
                    4166,
                    220585,
                    1685,
                    1662,
                    7481,
                    21,
                    599,
                    7368,
                    3859,
                    3964,
                    3843
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/701160/20f2a7cb420c38567949e3df18d5d57b6c322526/capsule_616x353_alt_assets_18.jpg?t=1791479063",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/701160/1283470261/56260c97eae8ad0496bc46fe695f9df725728012/1787744390/microtrailer.webm?t=1787746446",
                "has_live_broadcast": true,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    28981418,
                    35571109
                ]
            },
            "795040": {
                "name": "E.Z",
                "url_name": "EZ",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"199\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">1,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/795040/header_292x136.jpg?t=1749062437",
                "tags": [
                    "Precision Platformer",
                    "Difficult",
                    "Casual",
                    "Platformer",
                    "2D Platformer"
                ],
                "tagids": [
                    3877,
                    4026,
                    597,
                    1625,
                    5379,
                    3871,
                    4094,
                    3798,
                    19,
                    4726,
                    7481,
                    4004,
                    1734,
                    4234,
                    5154,
                    492,
                    1721,
                    1662,
                    4182
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/795040/capsule_616x353.jpg?t=1749062437",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/795040/144294/f3205df1ba71de8012662b1cb37579dbb4c12ba4/1751145800/microtrailer.webm?t=1568321587",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33026416
                ]
            },
            "814380": {
                "name": "Sekiro™: Shadows Die Twice - GOTY Edition",
                "url_name": "Sekiro_Shadows_Die_Twice__GOTY_Edition",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">59,99€</div><div class=\"discount_final_price\">29,99€</div></div><span class=\"discount_aria_label\">50% off. 59,99€ normally, discounted to 29,99€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/814380/capsule_231x87.jpg?t=1762888662",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/814380/header.jpg?t=1762888662",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 814380,
                        "id": 2,
                        "filename": "ss_15f0e9982621aed44900215ad283811af0779b1d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_15f0e9982621aed44900215ad283811af0779b1d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 814380,
                        "id": 3,
                        "filename": "ss_1e6f5540866a5564d65df915c22fe1e57e336a6f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_1e6f5540866a5564d65df915c22fe1e57e336a6f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 814380,
                        "id": 1,
                        "filename": "ss_2685dd844a2a523b6c7ec207d46a538db6a908cd.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2685dd844a2a523b6c7ec207d46a538db6a908cd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 814380,
                        "id": 0,
                        "filename": "ss_0f7b0f8ed9ffc49aba26f9328caa9a1d59ad60f0.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_0f7b0f8ed9ffc49aba26f9328caa9a1d59ad60f0.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/814380/322401/63cf1fdf9c16536f04b08a5b1939909f7a99a340/1750586450/microtrailer.webm?t=1603837979",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    42356652,
                    45188208,
                    33770678
                ]
            },
            "835960": {
                "name": "The Talos Principle 2",
                "url_name": "The_Talos_Principle_2",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"260\" data-bundlediscount=\"10\" data-discount=\"90\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-90%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">26,09€</div><div class=\"discount_final_price\">2,60€</div></div><span class=\"discount_aria_label\">90% off. 26,09€ normally, discounted to 2,60€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/835960/capsule_231x87.jpg?t=1775138468",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/835960/header.jpg?t=1775138468",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 835960,
                        "id": 1,
                        "filename": "ss_4f849d7ecfa4a7bf7d3f181fb797eecebf6f3bc2.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_4f849d7ecfa4a7bf7d3f181fb797eecebf6f3bc2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 835960,
                        "id": 3,
                        "filename": "ss_50ef9c47289f15137be62db739d754979a54d6ec.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_50ef9c47289f15137be62db739d754979a54d6ec.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 835960,
                        "id": 0,
                        "filename": "ss_97419974d92d1699357f950d452925852080a372.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_97419974d92d1699357f950d452925852080a372.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 835960,
                        "id": 2,
                        "filename": "ss_3aa4b4a649800952141ecfee0c9b046c30554f44.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3aa4b4a649800952141ecfee0c9b046c30554f44.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/835960/624582/fc9c5c3832e82eadc474f1a9d4d33a3bb2409bf6/1750587837/microtrailer.webm?t=1698939929",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33025992,
                    6638525
                ]
            },
            "921590": {
                "name": "DISSIDIA FINAL FANTASY NT Free Edition",
                "url_name": "DISSIDIA_FINAL_FANTASY_NT_Free_Edition",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/921590/header_292x136.jpg?t=1776136434",
                "tags": [
                    "Free to Play",
                    "Action",
                    "Fighting",
                    "Multiplayer",
                    "Anime"
                ],
                "tagids": [
                    113,
                    19,
                    1743,
                    3859,
                    4085,
                    1684,
                    4182,
                    3843,
                    12095,
                    6650,
                    7208,
                    1775,
                    4434
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/921590/capsule_616x353.jpg?t=1776136434",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/921590/213093/6307cf49b2855bed0a745ff5555666b1291e2d97/1750596425/microtrailer.webm?t=1552417003",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459938
                ]
            },
            "939960": {
                "name": "Far Cry® New Dawn",
                "url_name": "Far_Cry_New_Dawn",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">44,99€</div></div></div>",
                "descids": [
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/939960/header_292x136.jpg?t=1750925197",
                "tags": [
                    "Open World",
                    "FPS",
                    "Action",
                    "Multiplayer",
                    "Co-op"
                ],
                "tagids": [
                    1695,
                    1663,
                    19,
                    3859,
                    1685,
                    3835,
                    21,
                    3839,
                    1774,
                    3843,
                    4182,
                    1687,
                    1742,
                    1662,
                    122,
                    7208,
                    4231,
                    44868,
                    597,
                    4747
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/939960/capsule_616x353.jpg?t=1750925197",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/939960/207286/e286e130b75d37b60f3c3e5831f4a2ef18a8c03c/1750599011/microtrailer.webm?t=1550485802",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33075774
                ]
            },
            "977400": {
                "name": "Cell to Singularity - Evolution Never Ends",
                "url_name": "Cell_to_Singularity__Evolution_Never_Ends",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/977400/9f6e88d98dfe4216bf1b424d30a4206dee547e31/header_292x136.jpg?t=1780072395",
                "tags": [
                    "Incremental",
                    "Free to Play",
                    "Simulation",
                    "Science",
                    "Idler"
                ],
                "tagids": [
                    560542,
                    113,
                    599,
                    5794,
                    615955,
                    597,
                    3987,
                    1755,
                    4182,
                    5160,
                    1036,
                    5300,
                    3942,
                    493,
                    3810,
                    1698,
                    3859,
                    4166,
                    5350,
                    9
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/977400/1e3b8d8d4f538619c838739f79bc7f274d742a70/capsule_616x353.jpg?t=1780072395",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/977400/104659407/ac50b4f41a585e75f88ee0b28a770fd6b6e15ae8/1763476245/microtrailer.webm?t=1763477670",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "1004640": {
                "name": "FINAL FANTASY TACTICS - The Ivalice Chronicles",
                "url_name": "FINAL_FANTASY_TACTICS__The_Ivalice_Chronicles",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1004640/12bdfff11d35dbd64055124bcdbf690f49d6ce46/capsule_231x87.jpg?t=1789614656",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1004640/2d8e4389e157b62f07bdc7c9468bf04010d574c0/header_292x136.jpg?t=1789614656",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1004640/7ea3f747f459cea19caa51a38720c115f3a22161/capsule_616x353.jpg?t=1789614656",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1004640,
                        "id": 1,
                        "filename": "7172c9bfece54d0a7f219c6eb6695da14448ba27/ss_7172c9bfece54d0a7f219c6eb6695da14448ba27.jpg",
                        "all_ages": "1",
                        "normalized_name": "7172c9bfece54d0a7f219c6eb6695da14448ba27_ss_7172c9bfece54d0a7f219c6eb6695da14448ba27.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1004640,
                        "id": 2,
                        "filename": "c232076bbd642e93a9b81e0a4f6d59a49e5df54d/ss_c232076bbd642e93a9b81e0a4f6d59a49e5df54d.jpg",
                        "all_ages": "1",
                        "normalized_name": "c232076bbd642e93a9b81e0a4f6d59a49e5df54d_ss_c232076bbd642e93a9b81e0a4f6d59a49e5df54d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1004640,
                        "id": 0,
                        "filename": "5f4594ed422487d2a025f3ac2232e50afd73a0d9/ss_5f4594ed422487d2a025f3ac2232e50afd73a0d9.jpg",
                        "all_ages": "1",
                        "normalized_name": "5f4594ed422487d2a025f3ac2232e50afd73a0d9_ss_5f4594ed422487d2a025f3ac2232e50afd73a0d9.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1004640,
                        "id": 3,
                        "filename": "4b2d7d8241eadc57b122c0f019fa467f280e5dd7/ss_4b2d7d8241eadc57b122c0f019fa467f280e5dd7.jpg",
                        "all_ages": "1",
                        "normalized_name": "4b2d7d8241eadc57b122c0f019fa467f280e5dd7_ss_4b2d7d8241eadc57b122c0f019fa467f280e5dd7.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1004640/805109955/8a979dc71cf7101d6f75b6661f60f3545c21c316/1759498826/microtrailer.webm?t=1759504781",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459938
                ]
            },
            "1091500": {
                "name": "Cyberpunk 2077",
                "url_name": "Cyberpunk_2077",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1091500/e9047d8ec47ae3d94bb8b464fb0fc9e9972b4ac7/header_292x136.jpg?t=1784714077",
                "tags": [
                    "Cyberpunk",
                    "Open World",
                    "Nudity",
                    "RPG",
                    "Singleplayer"
                ],
                "tagids": [
                    4115,
                    1695,
                    6650,
                    122,
                    4182,
                    1742,
                    1663,
                    3942,
                    4295,
                    3839,
                    4166,
                    3834,
                    19,
                    4667,
                    1756,
                    4231,
                    21,
                    4747,
                    9204,
                    44868
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1091500/a757b56d2078be8b09a04e2ad531f1fefafaa129/capsule_616x353.jpg?t=1784714077",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1091500/798578/0d0c54b81225b2b7760d1a99b6c5950cb85a1767/1750617872/microtrailer.webm?t=1734434783",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    32989758
                ]
            },
            "1118520": {
                "name": "Paralives",
                "url_name": "Paralives",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2807\" data-bundlediscount=\"10\" data-discount=\"20\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-20%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">35,09€</div><div class=\"discount_final_price\">28,07€</div></div><span class=\"discount_aria_label\">20% off. 35,09€ normally, discounted to 28,07€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1118520/13d15d732cf142a4546bf749ef587e5e6e6acd64/capsule_231x87.jpg?t=1790014819",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1118520/277ab7a2ad1bbce0f4837bb37a3c86d109bd5258/header.jpg?t=1790014819",
                "os_windows": true,
                "os_macos": true,
                "early_access": true,
                "screenshots": [
                    {
                        "appid": 1118520,
                        "id": 2,
                        "filename": "7a9e0d329fb4f87bbb1ed4285bff0db54602e704/ss_7a9e0d329fb4f87bbb1ed4285bff0db54602e704.jpg",
                        "all_ages": "1",
                        "normalized_name": "7a9e0d329fb4f87bbb1ed4285bff0db54602e704_ss_7a9e0d329fb4f87bbb1ed4285bff0db54602e704.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1118520,
                        "id": 1,
                        "filename": "ss_9dd14f33624a19e7ce3f711543d632446c5b93f2.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_9dd14f33624a19e7ce3f711543d632446c5b93f2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1118520,
                        "id": 5,
                        "filename": "6351f29224f613e11c30b681a17118217d63da85/ss_6351f29224f613e11c30b681a17118217d63da85.jpg",
                        "all_ages": "1",
                        "normalized_name": "6351f29224f613e11c30b681a17118217d63da85_ss_6351f29224f613e11c30b681a17118217d63da85.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1118520,
                        "id": 0,
                        "filename": "7339e23def4d5e2189b8bcfb453e810af4b1d382/ss_7339e23def4d5e2189b8bcfb453e810af4b1d382.jpg",
                        "all_ages": "1",
                        "normalized_name": "7339e23def4d5e2189b8bcfb453e810af4b1d382_ss_7339e23def4d5e2189b8bcfb453e810af4b1d382.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1118520/2097361403/4ba8145fd691013003df6b22a30cf9836336f409/1779623404/microtrailer.webm?t=1779717646",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true
            },
            "1161580": {
                "name": "Hardspace: Shipbreaker",
                "url_name": "Hardspace_Shipbreaker",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">34,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1161580/header_292x136.jpg?t=1779314331",
                "tags": [
                    "Space",
                    "Sci-fi",
                    "Simulation",
                    "Physics",
                    "Singleplayer"
                ],
                "tagids": [
                    1755,
                    3942,
                    599,
                    3968,
                    4182,
                    5363,
                    3810,
                    1664,
                    3839,
                    16598,
                    9,
                    4295,
                    5030,
                    1643,
                    5125,
                    1654,
                    493,
                    1695,
                    1756,
                    19
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1161580/capsule_616x353.jpg?t=1779314331",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1161580/465850/a8333f5a9c32626867e807940cdd3d89c1493135/1750630989/microtrailer.webm?t=1653413142",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    42411130
                ]
            },
            "1191830": {
                "name": "Iverian Wars: Craxion vs Defugel",
                "url_name": "Iverian_Wars_Craxion_vs_Defugel",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1191830/e06f435257b24d49e5522dae0275fb6c6be98d1d/header_292x136.jpg?t=1790654179",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1191830/26a64c2e268cb62d93b08cfed08287edccae39f1/capsule_616x353.jpg?t=1790654179",
                "os_windows": true,
                "early_access": true,
                "screenshots": [
                    {
                        "appid": 1191830,
                        "id": 10,
                        "filename": "afecf99768b42335bc25aeaa70c28f3a8e142955/ss_afecf99768b42335bc25aeaa70c28f3a8e142955.jpg",
                        "all_ages": "1",
                        "normalized_name": "afecf99768b42335bc25aeaa70c28f3a8e142955_ss_afecf99768b42335bc25aeaa70c28f3a8e142955.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1191830,
                        "id": 8,
                        "filename": "0b3daa83cc3c0c91ce0be78618b19f9277a1f0e3/ss_0b3daa83cc3c0c91ce0be78618b19f9277a1f0e3.jpg",
                        "all_ages": "1",
                        "normalized_name": "0b3daa83cc3c0c91ce0be78618b19f9277a1f0e3_ss_0b3daa83cc3c0c91ce0be78618b19f9277a1f0e3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1191830,
                        "id": 11,
                        "filename": "f3c90e0f69be84cb445821ede9a38234c54b856a/ss_f3c90e0f69be84cb445821ede9a38234c54b856a.jpg",
                        "all_ages": "1",
                        "normalized_name": "f3c90e0f69be84cb445821ede9a38234c54b856a_ss_f3c90e0f69be84cb445821ede9a38234c54b856a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1191830,
                        "id": 9,
                        "filename": "b42d8dccb5cde16470ba09040843ed0f84178e94/ss_b42d8dccb5cde16470ba09040843ed0f84178e94.jpg",
                        "all_ages": "1",
                        "normalized_name": "b42d8dccb5cde16470ba09040843ed0f84178e94_ss_b42d8dccb5cde16470ba09040843ed0f84178e94.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1191830/808840437/3fd7cef9de2e561790d7e12a8f9b2886613011fc/1790654027/microtrailer.webm?t=1790654178",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "1280930": {
                "name": "Astral Ascent",
                "url_name": "Astral_Ascent",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"980\" data-bundlediscount=\"0\" data-discount=\"60\"><div class=\"discount_pct\" aria-hidden=\"true\">-60%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">24,50€</div><div class=\"discount_final_price\">9,80€</div></div><span class=\"discount_aria_label\">60% off. 24,50€ normally, discounted to 9,80€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1280930/f1a1e98ad37e47d51d4f9ca5ad19465a10ff460d/header_292x136_alt_assets_1.jpg?t=1791479357",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1280930/728b328291b33795d1dcebe020161ee3ed623572/capsule_616x353_alt_assets_1.jpg?t=1791479357",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "screenshots": [
                    {
                        "appid": 1280930,
                        "id": 1,
                        "filename": "ss_bfbe3e2fd6fe34645602c4f30e27ed4eb9841a8a.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_bfbe3e2fd6fe34645602c4f30e27ed4eb9841a8a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1280930,
                        "id": 3,
                        "filename": "ss_d43692d7f25b408a6ab74a21d21d8821fe24eea8.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_d43692d7f25b408a6ab74a21d21d8821fe24eea8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1280930,
                        "id": 2,
                        "filename": "ss_cc1531e6464155973419b878a6f0069807f84ef3.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_cc1531e6464155973419b878a6f0069807f84ef3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1280930,
                        "id": 0,
                        "filename": "ss_6be80c92570afd159805a081e967128874578fa7.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_6be80c92570afd159805a081e967128874578fa7.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1280930/825904286/4cd06ed28bf8434495b50966fb7a23be7475d692/1791477153/microtrailer.webm?t=1791479355",
                "has_live_broadcast": true,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    37567673
                ]
            },
            "1303182": {
                "name": "Crusader Kings III: Royal Court",
                "url_name": "Crusader_Kings_III_Royal_Court",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">14,99€</div></div><span class=\"discount_aria_label\">50% off. 29,99€ normally, discounted to 14,99€</span></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1303182/capsule_231x87.jpg?t=1765210676",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1303182/header.jpg?t=1765210676",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1158310",
                "screenshots": [
                    {
                        "appid": 1303182,
                        "id": 2,
                        "filename": "ss_99f82107677bc3ddee8f04369aeb8d9ee63b26e9.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_99f82107677bc3ddee8f04369aeb8d9ee63b26e9.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1303182,
                        "id": 1,
                        "filename": "ss_0e26d025a5fc4457a25e3c9b89090a2952c44070.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_0e26d025a5fc4457a25e3c9b89090a2952c44070.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1303182,
                        "id": 3,
                        "filename": "ss_d9eb8be767bc583d1dab4df4fa4b5d4d72789de1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_d9eb8be767bc583d1dab4df4fa4b5d4d72789de1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1303182,
                        "id": 0,
                        "filename": "ss_17c1c0ec6526bdd7584f260ede0f2b134c03eae4.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_17c1c0ec6526bdd7584f260ede0f2b134c03eae4.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1303182/436343/4708eb9873d9fbf7c6fdddb5d9c130fcf525b4b9/1750671092/microtrailer.webm?t=1644339730",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    6859167,
                    36592959
                ]
            },
            "1304930": {
                "name": "The Outlast Trials",
                "url_name": "The_Outlast_Trials",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3899\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">38,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1304930/65fbdba4ad0f1a7ed7a362a086c87042fa40fadc/header_292x136_alt_assets_3.jpg?t=1784123708",
                "tags": [
                    "Horror",
                    "Multiplayer",
                    "Co-op",
                    "Survival Horror",
                    "Psychological Horror"
                ],
                "tagids": [
                    1667,
                    3859,
                    1685,
                    3978,
                    1721,
                    3839,
                    6730,
                    1687,
                    4747,
                    19,
                    1662,
                    5923,
                    4342,
                    4106,
                    4166,
                    4175,
                    4598,
                    4345,
                    5794,
                    21
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1304930/4aaf4d66ab40042a48a69cc8c96c142efc35aa57/capsule_616x353_alt_assets_3.jpg?t=1784123708",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1304930/652862718/0c8922ff5de45cd40b1a164133f29937b70758f4/1784061974/microtrailer.webm?t=1784123706",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33520700
                ]
            },
            "1358700": {
                "name": "STRANGER OF PARADISE FINAL FANTASY ORIGIN",
                "url_name": "STRANGER_OF_PARADISE_FINAL_FANTASY_ORIGIN",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1358700/header_292x136.jpg?t=1775030600",
                "tags": [
                    "Action",
                    "RPG",
                    "Adventure",
                    "Action RPG",
                    "JRPG"
                ],
                "tagids": [
                    19,
                    122,
                    21,
                    4231,
                    4434,
                    4777,
                    4191,
                    1697,
                    4604,
                    4166,
                    4342,
                    29482,
                    1684,
                    3859,
                    1775,
                    4182,
                    3843,
                    1742,
                    4667,
                    1646
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1358700/capsule_616x353.jpg?t=1775030600",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1358700/550388/dc7e9903cc081f97df0323f2532f77ae78e3a389/1750677425/microtrailer.webm?t=1680796659",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    1012195,
                    33016879,
                    34459938
                ]
            },
            "1364780": {
                "name": "Street Fighter™ 6",
                "url_name": "Street_Fighter_6",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1599\" data-bundlediscount=\"0\" data-discount=\"60\"><div class=\"discount_pct\" aria-hidden=\"true\">-60%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">15,99€</div></div><span class=\"discount_aria_label\">60% off. 39,99€ normally, discounted to 15,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1364780/3f34c45db4411c3cdbaa95d7bbd296454ad6300a/capsule_231x87_alt_assets_20.jpg?t=1789611360",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1364780/header.jpg?t=1789611360",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1364780,
                        "id": 0,
                        "filename": "ss_387137f8cccb048c35a8685634372e97785d40aa.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_387137f8cccb048c35a8685634372e97785d40aa.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1364780,
                        "id": 1,
                        "filename": "ss_a381f1b3b450c18900d47b991ce8e7456e9cdba5.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_a381f1b3b450c18900d47b991ce8e7456e9cdba5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1364780,
                        "id": 2,
                        "filename": "ss_f62ce93269a6d8e0027853358af4d6368e2c4b93.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_f62ce93269a6d8e0027853358af4d6368e2c4b93.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1364780,
                        "id": 3,
                        "filename": "ss_d186566a92ada8cdb08b04769a8c95cd1e380006.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_d186566a92ada8cdb08b04769a8c95cd1e380006.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1364780/1891358401/e51e7a67b1715b6c405aba5a1a906232828d90aa/1789605353/microtrailer.webm?t=1789611357",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264,
                    34053640
                ]
            },
            "1371980": {
                "name": "No Rest for the Wicked",
                "url_name": "No_Rest_for_the_Wicked",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2519\" data-bundlediscount=\"10\" data-discount=\"30\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-30%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">35,99€</div><div class=\"discount_final_price\">25,19€</div></div><span class=\"discount_aria_label\">30% off. 35,99€ normally, discounted to 25,19€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1371980/9d2efe7754b0843dddbf7c495fe55ccc69e99b6c/capsule_231x87.jpg?t=1789377119",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1371980/331de7e745f43867f0a220339153ac6019822ea4/header.jpg?t=1789377119",
                "os_windows": true,
                "early_access": true,
                "screenshots": [
                    {
                        "appid": 1371980,
                        "id": 1,
                        "filename": "56066f44f29e8b042c482e0b0680bc101bf1ecd5/ss_56066f44f29e8b042c482e0b0680bc101bf1ecd5.jpg",
                        "all_ages": "1",
                        "normalized_name": "56066f44f29e8b042c482e0b0680bc101bf1ecd5_ss_56066f44f29e8b042c482e0b0680bc101bf1ecd5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1371980,
                        "id": 0,
                        "filename": "079327abaf4866604f9f77200ded37da18d7089e/ss_079327abaf4866604f9f77200ded37da18d7089e.jpg",
                        "all_ages": "1",
                        "normalized_name": "079327abaf4866604f9f77200ded37da18d7089e_ss_079327abaf4866604f9f77200ded37da18d7089e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1371980,
                        "id": 2,
                        "filename": "1163c9191d2261d845aa96cbc011ed6490182ae8/ss_1163c9191d2261d845aa96cbc011ed6490182ae8.jpg",
                        "all_ages": "1",
                        "normalized_name": "1163c9191d2261d845aa96cbc011ed6490182ae8_ss_1163c9191d2261d845aa96cbc011ed6490182ae8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1371980,
                        "id": 3,
                        "filename": "ss_01a87d9ec6cef10244eb5dd8d3f55047060da954.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_01a87d9ec6cef10244eb5dd8d3f55047060da954.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1371980/488625512/5690cd66515b87b74e708c908b6243c2b176274c/1789376658/microtrailer.webm?t=1789377117",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    45708900
                ]
            },
            "1422440": {
                "name": "Cataclismo",
                "url_name": "Cataclismo",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"899\" data-bundlediscount=\"0\" data-discount=\"70\"><div class=\"discount_pct\" aria-hidden=\"true\">-70%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">8,99€</div></div><span class=\"discount_aria_label\">70% off. 29,99€ normally, discounted to 8,99€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1422440/header_292x136.jpg?t=1791278737",
                "tags": [
                    "Strategy",
                    "Simulation",
                    "City Builder",
                    "Base Building",
                    "Grand Strategy"
                ],
                "tagids": [
                    9,
                    599,
                    4328,
                    7332,
                    4364,
                    12472,
                    1643,
                    3987,
                    4695,
                    220585,
                    3810,
                    8945,
                    1695,
                    1662,
                    4182,
                    1669,
                    1670,
                    4711,
                    1676,
                    4598
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1422440/bd0cfc16e1deb096709429b4c20f73c7b85671a4/capsule_616x353.jpg?t=1791278737",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1422440/846943/f6fdb027d0044366c8380b5053719de1040bc3e8/1750686683/microtrailer.webm?t=1742488894",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44087999,
                    38719421
                ]
            },
            "1598230": {
                "name": "KILLER INN",
                "url_name": "KILLER_INN",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1598230/3ba0b441a1a244dfb4dce3d9b09a36f7975c7d49/capsule_231x87.jpg?t=1788544134",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1598230/c25f0ab964ae226259dd2bbc22102e96c5398264/header_292x136.jpg?t=1788544134",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1598230/a563b7a5da0cb2627687166a848e896321f613a6/capsule_616x353.jpg?t=1788544134",
                "os_windows": true,
                "early_access": true,
                "screenshots": [
                    {
                        "appid": 1598230,
                        "id": 2,
                        "filename": "0dc80f01278ce9cb91ab84f39a9da184c263b941/ss_0dc80f01278ce9cb91ab84f39a9da184c263b941.jpg",
                        "all_ages": "1",
                        "normalized_name": "0dc80f01278ce9cb91ab84f39a9da184c263b941_ss_0dc80f01278ce9cb91ab84f39a9da184c263b941.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1598230,
                        "id": 0,
                        "filename": "159d74a4ba9ea28f3deed35f2d4291821c0aa856/ss_159d74a4ba9ea28f3deed35f2d4291821c0aa856.jpg",
                        "all_ages": "1",
                        "normalized_name": "159d74a4ba9ea28f3deed35f2d4291821c0aa856_ss_159d74a4ba9ea28f3deed35f2d4291821c0aa856.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1598230,
                        "id": 3,
                        "filename": "776af0032dafbe32253cbc62d186323d13994d44/ss_776af0032dafbe32253cbc62d186323d13994d44.jpg",
                        "all_ages": "1",
                        "normalized_name": "776af0032dafbe32253cbc62d186323d13994d44_ss_776af0032dafbe32253cbc62d186323d13994d44.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1598230,
                        "id": 1,
                        "filename": "f226bb1ded45f60bb158066ad4c0baa6f3118263/ss_f226bb1ded45f60bb158066ad4c0baa6f3118263.jpg",
                        "all_ages": "1",
                        "normalized_name": "f226bb1ded45f60bb158066ad4c0baa6f3118263_ss_f226bb1ded45f60bb158066ad4c0baa6f3118263.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1598230/1428770397/b81fdc22221afcbf453a82f5950aebd687bf4d40/1773918191/microtrailer.webm?t=1773919956",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    1012195,
                    38315402
                ]
            },
            "1601580": {
                "name": "Frostpunk 2",
                "url_name": "Frostpunk_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">44,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1601580/header_292x136.jpg?t=1788264833",
                "tags": [
                    "City Builder",
                    "Strategy",
                    "Survival",
                    "Resource Management",
                    "Post-apocalyptic"
                ],
                "tagids": [
                    4328,
                    9,
                    1662,
                    8945,
                    3835,
                    599,
                    4182,
                    1777,
                    12472,
                    7332,
                    4166,
                    5230,
                    6426,
                    26921,
                    220585,
                    1756,
                    4667,
                    9803,
                    1721,
                    1670
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1601580/92eece697874f41bbb4a9c123b2e9fb1f3456bfb/capsule_616x353.jpg?t=1788264833",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1601580/2081179672/a51d6a89ce7cb594bf01d5c08904b3888a8593a0/1750709792/microtrailer.webm?t=1747236650",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    32989971
                ]
            },
            "1620730": {
                "name": "Hell is Us",
                "url_name": "Hell_is_Us",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"70\"><div class=\"discount_pct\" aria-hidden=\"true\">-70%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">14,99€</div></div><span class=\"discount_aria_label\">70% off. 49,99€ normally, discounted to 14,99€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1620730/41611f5d522b29f8da16c48ef95d5416850d32d0/capsule_231x87_alt_assets_0.jpg?t=1791467530",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1620730/dfcfb243a5ce1352f2bb080b1eb531ce0cd2cccc/header_alt_assets_0.jpg?t=1791467530",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1620730,
                        "id": 1,
                        "filename": "14b90b033c1d1da3cd6aa1f075712ad78c46567d/ss_14b90b033c1d1da3cd6aa1f075712ad78c46567d.jpg",
                        "all_ages": "1",
                        "normalized_name": "14b90b033c1d1da3cd6aa1f075712ad78c46567d_ss_14b90b033c1d1da3cd6aa1f075712ad78c46567d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1620730,
                        "id": 2,
                        "filename": "30de8ac5e533b2fd76192a17615c44620fc483f5/ss_30de8ac5e533b2fd76192a17615c44620fc483f5.jpg",
                        "all_ages": "1",
                        "normalized_name": "30de8ac5e533b2fd76192a17615c44620fc483f5_ss_30de8ac5e533b2fd76192a17615c44620fc483f5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1620730,
                        "id": 0,
                        "filename": "f9ce8d7f0c3120dc51df4ca68d55699896e2ccec/ss_f9ce8d7f0c3120dc51df4ca68d55699896e2ccec.jpg",
                        "all_ages": "1",
                        "normalized_name": "f9ce8d7f0c3120dc51df4ca68d55699896e2ccec_ss_f9ce8d7f0c3120dc51df4ca68d55699896e2ccec.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1620730,
                        "id": 3,
                        "filename": "616c2bfc0286ec656d334213eff257806903a93c/ss_616c2bfc0286ec656d334213eff257806903a93c.jpg",
                        "all_ages": "1",
                        "normalized_name": "616c2bfc0286ec656d334213eff257806903a93c_ss_616c2bfc0286ec656d334213eff257806903a93c.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1620730/397314878/0574c3abd0254c54749f23aa0af4d2ab3683fa0a/1791281129/microtrailer.webm?t=1791467337",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33118426
                ]
            },
            "1622100": {
                "name": "Outer Wilds - Echoes of the Eye",
                "url_name": "Outer_Wilds__Echoes_of_the_Eye",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"664\" data-bundlediscount=\"5\" data-discount=\"50\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-5%</div><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">13,29€</div><div class=\"discount_final_price\">6,64€</div></div><span class=\"discount_aria_label\">50% off. 13,29€ normally, discounted to 6,64€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1622100/capsule_231x87.jpg?t=1701451540",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1622100/header.jpg?t=1701451540",
                "os_windows": true,
                "dlc": true,
                "dlc_for_app": "753640",
                "screenshots": [
                    {
                        "appid": 1622100,
                        "id": 0,
                        "filename": "ss_80a79b0d013d6a0cc26607d7e399b48a1a9f98d8.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_80a79b0d013d6a0cc26607d7e399b48a1a9f98d8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1622100,
                        "id": 3,
                        "filename": "ss_7992fbd287fce2335db3f174e11d2ed1ae815881.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_7992fbd287fce2335db3f174e11d2ed1ae815881.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1622100,
                        "id": 2,
                        "filename": "ss_848fe7d775eafc458e0e8e8ecf16a117442945f9.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_848fe7d775eafc458e0e8e8ecf16a117442945f9.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1622100,
                        "id": 1,
                        "filename": "ss_e21e94a92b928f36aac030b454189e2a429d3d7a.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_e21e94a92b928f36aac030b454189e2a429d3d7a.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1622100/403954/8a1c61688e23d6fadd4ac23d177594de2320f320/1750712742/microtrailer.webm?t=1633113829",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33023506
                ]
            },
            "1623730": {
                "name": "Palworld",
                "url_name": "Palworld",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1826\" data-bundlediscount=\"10\" data-discount=\"30\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-30%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">26,09€</div><div class=\"discount_final_price\">18,26€</div></div><span class=\"discount_aria_label\">30% off. 26,09€ normally, discounted to 18,26€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1623730/0703d5a0658c7aedaa3be4391d6f5cccc1bb6d7a/capsule_231x87.jpg?t=1790336367",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1623730/6912f19c43a95ff5fe514eedd35e68bf12335459/header.jpg?t=1790336367",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1623730,
                        "id": 2,
                        "filename": "ss_b3cea7c9f04a67d784d4c6a0c157a11d6268b189.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b3cea7c9f04a67d784d4c6a0c157a11d6268b189.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1623730,
                        "id": 0,
                        "filename": "ss_f81b7c4f20be3b99f76a1415c4cdb9b444c99b97.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f81b7c4f20be3b99f76a1415c4cdb9b444c99b97.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1623730,
                        "id": 3,
                        "filename": "cd7b46028d10c21db8fc8217192094d309efcebc/ss_cd7b46028d10c21db8fc8217192094d309efcebc.jpg",
                        "all_ages": "1",
                        "normalized_name": "cd7b46028d10c21db8fc8217192094d309efcebc_ss_cd7b46028d10c21db8fc8217192094d309efcebc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1623730,
                        "id": 1,
                        "filename": "648ed4266fc18f413292292741304ef648421c55/ss_648ed4266fc18f413292292741304ef648421c55.jpg",
                        "all_ages": "1",
                        "normalized_name": "648ed4266fc18f413292292741304ef648421c55_ss_648ed4266fc18f413292292741304ef648421c55.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1623730/1248102289/5810f9197a1aa0ad560333997b04947d443c7bcd/1783607226/microtrailer.webm?t=1783652949",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    41648656
                ]
            },
            "1778820": {
                "name": "TEKKEN 8",
                "url_name": "TEKKEN_8",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2399\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">23,99€</div></div><span class=\"discount_aria_label\">40% off. 39,99€ normally, discounted to 23,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1778820/capsule_231x87.jpg?t=1787180720",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1778820/c7b0b80639fc8c7d386922f414f293ca849e8e81/header.jpg?t=1787180720",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1778820,
                        "id": 0,
                        "filename": "ss_62e6ec252bc1a641e8e42dba07f23631d5da85e6.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_62e6ec252bc1a641e8e42dba07f23631d5da85e6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1778820,
                        "id": 3,
                        "filename": "ss_7c55021d3ba8e4f14c6d9dbea9f19d9b7665d5f0.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_7c55021d3ba8e4f14c6d9dbea9f19d9b7665d5f0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1778820,
                        "id": 2,
                        "filename": "ss_bbd38a5fe748ec966cbc85ffcd4931f0f2da8ffd.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_bbd38a5fe748ec966cbc85ffcd4931f0f2da8ffd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1778820,
                        "id": 1,
                        "filename": "ss_99dabe34abc0f92adc39d7099908c9540be7eb3f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_99dabe34abc0f92adc39d7099908c9540be7eb3f.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1778820/716805/06c478e988f5561fd424d7e3c9253248955528e1/1750735239/microtrailer.webm?t=1721785638",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33042543
                ]
            },
            "1808500": {
                "name": "ARC Raiders",
                "url_name": "ARC_Raiders",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">19,99€</div></div><span class=\"discount_aria_label\">50% off. 39,99€ normally, discounted to 19,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1808500/542a243d39bd7ed791359be9e96c82f419b81475/capsule_231x87.jpg?t=1791401542",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1808500/29e8af9fbf06833558758f94cfb406746f338c45/header_alt_assets_8.jpg?t=1791401542",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1808500,
                        "id": 3,
                        "filename": "cb49dfbcd7175c86e297b35ffc54cf779708f0ae/ss_cb49dfbcd7175c86e297b35ffc54cf779708f0ae.jpg",
                        "all_ages": "1",
                        "normalized_name": "cb49dfbcd7175c86e297b35ffc54cf779708f0ae_ss_cb49dfbcd7175c86e297b35ffc54cf779708f0ae.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1808500,
                        "id": 1,
                        "filename": "5188aa2b07920afe9753409ea9fe3d1324cfc294/ss_5188aa2b07920afe9753409ea9fe3d1324cfc294.jpg",
                        "all_ages": "1",
                        "normalized_name": "5188aa2b07920afe9753409ea9fe3d1324cfc294_ss_5188aa2b07920afe9753409ea9fe3d1324cfc294.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1808500,
                        "id": 0,
                        "filename": "1763664f3ea80080867eafa751685b7feec950c8/ss_1763664f3ea80080867eafa751685b7feec950c8.jpg",
                        "all_ages": "1",
                        "normalized_name": "1763664f3ea80080867eafa751685b7feec950c8_ss_1763664f3ea80080867eafa751685b7feec950c8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1808500,
                        "id": 2,
                        "filename": "155fc161a45949e61f41e473282f9ed7ec221efe/ss_155fc161a45949e61f41e473282f9ed7ec221efe.jpg",
                        "all_ages": "1",
                        "normalized_name": "155fc161a45949e61f41e473282f9ed7ec221efe_ss_155fc161a45949e61f41e473282f9ed7ec221efe.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1808500/1688567022/8ecb330fb51867a492cf9436054ef4a9ed45a3af/1762957801/microtrailer.webm?t=1764583045",
                "free_weekend": true,
                "free_weekend_status": "Play for free until 12 Oct @ 1:00am",
                "free_weekend_status_strong": "<strong>Play for free</strong> until 12 Oct @ 1:00am",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true
            },
            "1812620": {
                "name": "DSX",
                "url_name": "DSX",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"407\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">8,15€</div><div class=\"discount_final_price\">4,07€</div></div><span class=\"discount_aria_label\">50% off. 8,15€ normally, discounted to 4,07€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1812620/37d8d208f3f53e9148402c319712771b1d37045c/header_292x136.jpg?t=1781596342",
                "tags": [
                    "Simulation",
                    "Indie",
                    "Controller",
                    "Utilities",
                    "Software"
                ],
                "tagids": [
                    599,
                    492,
                    7481,
                    87,
                    8013,
                    19,
                    21,
                    150626,
                    1774,
                    176981,
                    3878
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1812620/4c7fff2494d5b6f2b39eeaee14565c24d962e3f8/capsule_616x353.jpg?t=1781596342",
                "os_windows": true,
                "software": true,
                "microtrailer": null,
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true
            },
            "1824060": {
                "name": "Total War: WARHAMMER III - Champions of Chaos",
                "url_name": "Total_War_WARHAMMER_III__Champions_of_Chaos",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"799\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">15,99€</div><div class=\"discount_final_price\">7,99€</div></div><span class=\"discount_aria_label\">50% off. 15,99€ normally, discounted to 7,99€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1824060/capsule_231x87.jpg?t=1790000911",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1824060/header.jpg?t=1790000911",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1142710",
                "screenshots": [
                    {
                        "appid": 1824060,
                        "id": 1,
                        "filename": "ss_f62d8d76ca42582bacd57934569e7a5c255aa363.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f62d8d76ca42582bacd57934569e7a5c255aa363.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1824060,
                        "id": 0,
                        "filename": "ss_9c884e64983a7b2948936b529421b7b74cecf011.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_9c884e64983a7b2948936b529421b7b74cecf011.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1824060,
                        "id": 3,
                        "filename": "ss_0d45ef4f18685ca7492321da92f25c0cf962168c.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_0d45ef4f18685ca7492321da92f25c0cf962168c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1824060,
                        "id": 2,
                        "filename": "ss_75ae618379427f44211cd88ef51ef0744abf2e9f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_75ae618379427f44211cd88ef51ef0744abf2e9f.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1824060/482440/f757461207f5e04aae2d3b78cb6e0592be91366a/1750738106/microtrailer.webm?t=1660064987",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    32528477,
                    32991376,
                    34274830
                ]
            },
            "1854120": {
                "name": "PINK ELEPHANT",
                "url_name": "PINK_ELEPHANT",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1854120/ce65b4b2d1f65eccdfff65928801e5662f2cb630/header_292x136.jpg?t=1791354994",
                "tags": [
                    "Top-Down Shooter",
                    "Retro",
                    "Hack and Slash",
                    "Exploration",
                    "Shoot 'Em Up"
                ],
                "tagids": [
                    4637,
                    4004,
                    1646,
                    3834,
                    4255,
                    1720,
                    5765,
                    3964,
                    1708,
                    21,
                    3916,
                    4182,
                    4726,
                    1664,
                    4026,
                    492,
                    4252,
                    19,
                    4106,
                    1773
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1854120/02596683400b105c8aaef10f4f77737bba14760f/capsule_616x353.jpg?t=1791354994",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/1854120/425750/062e62b053a2091e652fc53e47597029cea15cec/1751038902/microtrailer.webm?t=1778222495",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "1874000": {
                "name": "Life is Strange: Double Exposure",
                "url_name": "Life_is_Strange_Double_Exposure",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"60\"><div class=\"discount_pct\" aria-hidden=\"true\">-60%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">19,99€</div></div><span class=\"discount_aria_label\">60% off. 49,99€ normally, discounted to 19,99€</span></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1874000/b225a16e4e2c4a9069fc87609fc34df9f65c7943/capsule_231x87.jpg?t=1773408764",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1874000/header_292x136.jpg?t=1773408764",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1874000/b28f2c9245c4caf9b3ab03d16bd4d8957e4fe565/capsule_616x353.jpg?t=1773408764",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1874000,
                        "id": 3,
                        "filename": "ss_4eeac7642ef1bea76a8d7fb6a5e2acbbf03d70fc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_4eeac7642ef1bea76a8d7fb6a5e2acbbf03d70fc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1874000,
                        "id": 1,
                        "filename": "ss_7fc1fbd1fbcfe04d2a32972983ff3e465483edcd.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_7fc1fbd1fbcfe04d2a32972983ff3e465483edcd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1874000,
                        "id": 0,
                        "filename": "ss_3356d63bf2b2fa2306a43e6a0553908e17732db8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3356d63bf2b2fa2306a43e6a0553908e17732db8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1874000,
                        "id": 2,
                        "filename": "ss_a85aea632c7828e8084eb0f640b375bbaf6f348b.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_a85aea632c7828e8084eb0f640b375bbaf6f348b.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1874000/778960/2a7c077fc194fc75e5caab4f4d80e4292b305505/1750739210/microtrailer.webm?t=1730223951",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    36149206
                ]
            },
            "1880620": {
                "name": "Once Upon A KATAMARI",
                "url_name": "Once_Upon_A_KATAMARI",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1880620/0baadbdea1a49d2dbbd3ddf7b72b6a19d026f976/header_292x136_alt_assets_1.jpg?t=1791527923",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1880620/f0fe62f26928b6b16f5c6e0d203ad7f16848f755/capsule_616x353_alt_assets_1.jpg?t=1791527923",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1880620,
                        "id": 3,
                        "filename": "e20dc551ce75789ccee62af2d22bb44acd0abdf3/ss_e20dc551ce75789ccee62af2d22bb44acd0abdf3.jpg",
                        "all_ages": "1",
                        "normalized_name": "e20dc551ce75789ccee62af2d22bb44acd0abdf3_ss_e20dc551ce75789ccee62af2d22bb44acd0abdf3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1880620,
                        "id": 2,
                        "filename": "ad6526e092d9d36f81771dc2bed6c7d4b5f78c00/ss_ad6526e092d9d36f81771dc2bed6c7d4b5f78c00.jpg",
                        "all_ages": "1",
                        "normalized_name": "ad6526e092d9d36f81771dc2bed6c7d4b5f78c00_ss_ad6526e092d9d36f81771dc2bed6c7d4b5f78c00.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1880620,
                        "id": 0,
                        "filename": "570e442fa15ff82abe23812bb15c834f4748f2e5/ss_570e442fa15ff82abe23812bb15c834f4748f2e5.jpg",
                        "all_ages": "1",
                        "normalized_name": "570e442fa15ff82abe23812bb15c834f4748f2e5_ss_570e442fa15ff82abe23812bb15c834f4748f2e5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1880620,
                        "id": 1,
                        "filename": "1714601df1a449a389bb788f9f99195ead1c0071/ss_1714601df1a449a389bb788f9f99195ead1c0071.jpg",
                        "all_ages": "1",
                        "normalized_name": "1714601df1a449a389bb788f9f99195ead1c0071_ss_1714601df1a449a389bb788f9f99195ead1c0071.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33042543
                ]
            },
            "1884560": {
                "name": "Two Point Campus: Space Academy",
                "url_name": "Two_Point_Campus_Space_Academy",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"499\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">9,99€</div><div class=\"discount_final_price\">4,99€</div></div><span class=\"discount_aria_label\">50% off. 9,99€ normally, discounted to 4,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1884560/capsule_231x87.jpg?t=1763649247",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1884560/header.jpg?t=1763649247",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1649080",
                "screenshots": [
                    {
                        "appid": 1884560,
                        "id": 1,
                        "filename": "ss_7f1ef65224cb3e459f6acf83d75eee37128a2270.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_7f1ef65224cb3e459f6acf83d75eee37128a2270.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1884560,
                        "id": 2,
                        "filename": "ss_dd240a21bacd4a771552ddf4c955e73808126410.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_dd240a21bacd4a771552ddf4c955e73808126410.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1884560,
                        "id": 0,
                        "filename": "ss_660550a65cb71919b6bd673f755ed70bdb00d5cd.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_660550a65cb71919b6bd673f755ed70bdb00d5cd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1884560,
                        "id": 3,
                        "filename": "ss_72edb98cc10e9d7f2b1c1aa14654facc4c9a6184.jpg",
                        "all_ages": "",
                        "normalized_name": "ss_72edb98cc10e9d7f2b1c1aa14654facc4c9a6184.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1884560/519739/65cd8157864d7e259e2ef3186d002f28b37d704f/1751042998/microtrailer.webm?t=1670338789",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33980359,
                    32528477
                ]
            },
            "1941540": {
                "name": "Mafia: The Old Country",
                "url_name": "Mafia_The_Old_Country",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">29,99€</div></div><span class=\"discount_aria_label\">40% off. 49,99€ normally, discounted to 29,99€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1941540/4cba4ed7de77ea84d94e22eef5cd8c9b284e5b25/capsule_231x87.jpg?t=1788898865",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/1941540/d06980bb8f41737ca68da8eed40079347db09c84/header.jpg?t=1788898865",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 1941540,
                        "id": 1,
                        "filename": "a6ab7a19e69f59d741072c089ca7ad9f6bb60814/ss_a6ab7a19e69f59d741072c089ca7ad9f6bb60814.jpg",
                        "all_ages": "1",
                        "normalized_name": "a6ab7a19e69f59d741072c089ca7ad9f6bb60814_ss_a6ab7a19e69f59d741072c089ca7ad9f6bb60814.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1941540,
                        "id": 0,
                        "filename": "abe3b20e3bdddb8dad947828efbf7f7110c3cae5/ss_abe3b20e3bdddb8dad947828efbf7f7110c3cae5.jpg",
                        "all_ages": "1",
                        "normalized_name": "abe3b20e3bdddb8dad947828efbf7f7110c3cae5_ss_abe3b20e3bdddb8dad947828efbf7f7110c3cae5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1941540,
                        "id": 3,
                        "filename": "ss_8c5af3a1b47337fe9d2f4f48d21975964eb23ccb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8c5af3a1b47337fe9d2f4f48d21975964eb23ccb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1941540,
                        "id": 2,
                        "filename": "ss_3bc232192813ab9250abafd627333f1d8bd53bb9.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3bc232192813ab9250abafd627333f1d8bd53bb9.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/1941540/1374870196/30101bbffee931d45920a078cd7a21fbda324a71/1763588123/microtrailer.webm?t=1763654657",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    2428135,
                    33339572
                ]
            },
            "2054970": {
                "name": "Dragon's Dogma 2",
                "url_name": "Dragons_Dogma_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [
                    1,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2054970/header_292x136.jpg?t=1791504871",
                "tags": [
                    "Open World",
                    "RPG",
                    "Action RPG",
                    "Fantasy",
                    "Singleplayer"
                ],
                "tagids": [
                    1695,
                    122,
                    4231,
                    1684,
                    4182,
                    19,
                    21,
                    4747,
                    4046,
                    4057,
                    4106,
                    4172,
                    4608,
                    1697,
                    3968,
                    3854,
                    3859,
                    7926,
                    4191,
                    6730
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2054970/capsule_616x353.jpg?t=1791504871",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2054970/677540/0401ba618982534aef25238482158a9de6549a5e/1750745434/microtrailer.webm?t=1711065707",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "2059190": {
                "name": "Total War: WARHAMMER III - Forge of the Chaos Dwarfs",
                "url_name": "Total_War_WARHAMMER_III__Forge_of_the_Chaos_Dwarfs",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"60\"><div class=\"discount_pct\" aria-hidden=\"true\">-60%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">24,99€</div><div class=\"discount_final_price\">9,99€</div></div><span class=\"discount_aria_label\">60% off. 24,99€ normally, discounted to 9,99€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2059190/capsule_231x87.jpg?t=1790003160",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2059190/header.jpg?t=1790003160",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1142710",
                "screenshots": [
                    {
                        "appid": 1142710,
                        "id": 2,
                        "filename": "ss_4afac709f1bfe992122e315852cf6ea2f58b28ba.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_4afac709f1bfe992122e315852cf6ea2f58b28ba.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1142710,
                        "id": 0,
                        "filename": "ss_6149b0570c42cda0e40b4de71e6f48bbe5c4c577.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_6149b0570c42cda0e40b4de71e6f48bbe5c4c577.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1142710,
                        "id": 3,
                        "filename": "ss_086d9d777d14d64c9e8bc1713b088381033dfeeb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_086d9d777d14d64c9e8bc1713b088381033dfeeb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 1142710,
                        "id": 1,
                        "filename": "ss_320f5373c16e33f50c0ee2ccc822344c0e0d5f8d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_320f5373c16e33f50c0ee2ccc822344c0e0d5f8d.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2059190/545613/f74ae3b506bbf47a3a5ea1b7f29c3c9348a8e084/1750745620/microtrailer.webm?t=1678809540",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    32528477,
                    32991376,
                    34274830
                ]
            },
            "2073850": {
                "name": "THE FINALS",
                "url_name": "THE_FINALS",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2073850/61f55ef49a74c76bf9fda9ec35bc3101eeee2b3e/header_292x136.jpg?t=1789034839",
                "tags": [
                    "Destruction",
                    "Free to Play",
                    "FPS",
                    "Multiplayer",
                    "Shooter"
                ],
                "tagids": [
                    5363,
                    113,
                    1663,
                    3859,
                    1774,
                    1775,
                    5711,
                    3878,
                    19,
                    3839,
                    5547,
                    1708,
                    4747,
                    3843,
                    3993,
                    1685,
                    4155,
                    4166,
                    4175,
                    176981
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2073850/59f85d9f05142658020639a79c34744d6c77cf8b/capsule_616x353.jpg?t=1789034839",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2073850/31459173/5ff71c603c169f3d70168465b1b57296c293ce23/1783567745/microtrailer.webm?t=1783602451",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "2091330": {
                "name": "The Long Dark: Tales from the Far Territory",
                "url_name": "The_Long_Dark_Tales_from_the_Far_Territory",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"424\" data-bundlediscount=\"0\" data-discount=\"75\"><div class=\"discount_pct\" aria-hidden=\"true\">-75%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">16,99€</div><div class=\"discount_final_price\">4,24€</div></div><span class=\"discount_aria_label\">75% off. 16,99€ normally, discounted to 4,24€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2091330/73aed9f656a523cedf18ed136c8630aaed218f04/capsule_231x87.jpg?t=1785451586",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2091330/b4f22f9408735e28abe8cbf509bb5e8b63b97497/header.jpg?t=1785451586",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "305620",
                "screenshots": [
                    {
                        "appid": 2091330,
                        "id": 2,
                        "filename": "ss_03da67aba59fd79b266d5f38eda9f4816b1195f8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_03da67aba59fd79b266d5f38eda9f4816b1195f8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2091330,
                        "id": 3,
                        "filename": "ss_3cbe4fc0c4e2081bbb744fdf5693887107b984b1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3cbe4fc0c4e2081bbb744fdf5693887107b984b1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2091330,
                        "id": 0,
                        "filename": "ss_194dd9bb6eddd0da693cb86043451347cee43262.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_194dd9bb6eddd0da693cb86043451347cee43262.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2091330,
                        "id": 1,
                        "filename": "ss_079fff24b8687fe8b5ff94eb8512bef53a99e3a3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_079fff24b8687fe8b5ff94eb8512bef53a99e3a3.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2091330/877405/acf23dbaa973429a902b668d4c5695d148e8541d/1750746547/microtrailer.webm?t=1745525190",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33268311
                ]
            },
            "2116280": {
                "name": "LoD",
                "url_name": "LoD",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2116280/c9451f3430a1036c132b8a225780ebe833a90c4b/header_292x136.jpg?t=1791526184",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2116280/4b9dd6999258efa9ce1beaa5b0fb728ca989e694/capsule_616x353.jpg?t=1791526184",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2116280,
                        "id": 2,
                        "filename": "26c811921bc3c1c5f20c89a8451d67f1ea8f7cfd/ss_26c811921bc3c1c5f20c89a8451d67f1ea8f7cfd.jpg",
                        "all_ages": "1",
                        "normalized_name": "26c811921bc3c1c5f20c89a8451d67f1ea8f7cfd_ss_26c811921bc3c1c5f20c89a8451d67f1ea8f7cfd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2116280,
                        "id": 1,
                        "filename": "25a339fa4067187da2c05db2c2d67ffdf83825ac/ss_25a339fa4067187da2c05db2c2d67ffdf83825ac.jpg",
                        "all_ages": "1",
                        "normalized_name": "25a339fa4067187da2c05db2c2d67ffdf83825ac_ss_25a339fa4067187da2c05db2c2d67ffdf83825ac.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2116280,
                        "id": 3,
                        "filename": "195bd526867bf14c5b457cf434c8eed6459f8690/ss_195bd526867bf14c5b457cf434c8eed6459f8690.jpg",
                        "all_ages": "1",
                        "normalized_name": "195bd526867bf14c5b457cf434c8eed6459f8690_ss_195bd526867bf14c5b457cf434c8eed6459f8690.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2116280,
                        "id": 0,
                        "filename": "79a16df8f6c8c869ba9756eb44fa5cf47292984c/ss_79a16df8f6c8c869ba9756eb44fa5cf47292984c.jpg",
                        "all_ages": "1",
                        "normalized_name": "79a16df8f6c8c869ba9756eb44fa5cf47292984c_ss_79a16df8f6c8c869ba9756eb44fa5cf47292984c.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2116280/658515617/6613e5f75adea8020a79d564ea5a9bd392eba5eb/1791524857/microtrailer.webm?t=1791526183",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    45500578
                ]
            },
            "2134860": {
                "name": "My Ex-future Family",
                "url_name": "My_Exfuture_Family",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"995\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,95€</div></div></div>",
                "descids": [
                    1,
                    2,
                    3,
                    4,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2134860/56bbbe43940c4072eb036e62b3053c6f2a9d0dd3/header_292x136.jpg?t=1790720990",
                "tags": [
                    "Nudity",
                    "Sexual Content",
                    "Visual Novel",
                    "Romance",
                    "Adventure"
                ],
                "tagids": [
                    6650,
                    12095,
                    3799,
                    4947,
                    21,
                    4191,
                    4166,
                    1719,
                    6426,
                    1742,
                    4711,
                    4145,
                    4175,
                    4252,
                    4305,
                    11014,
                    1698,
                    3839,
                    4182,
                    492
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2134860/b31a042f3ad55b23fa286297570b3ba8e3d3a0dc/capsule_616x353.jpg?t=1790720990",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    45339695,
                    45792038
                ]
            },
            "2138720": {
                "name": "REMATCH",
                "url_name": "REMATCH",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1399\" data-bundlediscount=\"0\" data-discount=\"60\"><div class=\"discount_pct\" aria-hidden=\"true\">-60%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">34,99€</div><div class=\"discount_final_price\">13,99€</div></div><span class=\"discount_aria_label\">60% off. 34,99€ normally, discounted to 13,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2138720/926eeaa4f0ed77b69b4c64c3e1f22bcd587fc96a/capsule_231x87_alt_assets_1.jpg?t=1791561528",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2138720/cafe24aa9b3c329c4a083b017cbdd7965b6e23c3/header_alt_assets_1.jpg?t=1791561528",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2138720,
                        "id": 1,
                        "filename": "512142d4448903124746b3a41fe8070c007e8aac/ss_512142d4448903124746b3a41fe8070c007e8aac.jpg",
                        "all_ages": "1",
                        "normalized_name": "512142d4448903124746b3a41fe8070c007e8aac_ss_512142d4448903124746b3a41fe8070c007e8aac.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2138720,
                        "id": 3,
                        "filename": "ss_bbe8507b799511b9008af67ac5c32115a9765abf.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_bbe8507b799511b9008af67ac5c32115a9765abf.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2138720,
                        "id": 0,
                        "filename": "8d7ad264920300da08a3b7795b3714db3e7d1e0a/ss_8d7ad264920300da08a3b7795b3714db3e7d1e0a.jpg",
                        "all_ages": "1",
                        "normalized_name": "8d7ad264920300da08a3b7795b3714db3e7d1e0a_ss_8d7ad264920300da08a3b7795b3714db3e7d1e0a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2138720,
                        "id": 2,
                        "filename": "ss_c9fb7a8edb33440b80d4f98866e95da4c0afb819.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c9fb7a8edb33440b80d4f98866e95da4c0afb819.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2138720/1054289758/5e68df085798fce17940dbf73dbb14e13905b34e/1789052022/microtrailer.webm?t=1790258480",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44017243
                ]
            },
            "2185060": {
                "name": "Two Point Museum",
                "url_name": "Two_Point_Museum",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1708\" data-bundlediscount=\"15\" data-discount=\"33\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-15%</div><div class=\"discount_pct\" aria-hidden=\"true\">-33%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">25,49€</div><div class=\"discount_final_price\">17,08€</div></div><span class=\"discount_aria_label\">33% off. 25,49€ normally, discounted to 17,08€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2185060/39af5f1d2a30ca59c8b5302616183ff902322ddd/capsule_231x87.jpg?t=1791468359",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2185060/f518d1aa2754296e280ba3fe0d2bd4392fa6e3eb/header_292x136.jpg?t=1791468359",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2185060/f518d1aa2754296e280ba3fe0d2bd4392fa6e3eb/header.jpg?t=1791468359",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2185060/c4a0ecc4916b1a9a4f70e46535d35fa43833f206/capsule_616x353.jpg?t=1791468359",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "screenshots": [
                    {
                        "appid": 2185060,
                        "id": 0,
                        "filename": "9e6cbc42294ab41d4ebd29f89ec8796220f92293/ss_9e6cbc42294ab41d4ebd29f89ec8796220f92293.jpg",
                        "all_ages": "1",
                        "normalized_name": "9e6cbc42294ab41d4ebd29f89ec8796220f92293_ss_9e6cbc42294ab41d4ebd29f89ec8796220f92293.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2185060,
                        "id": 2,
                        "filename": "28ae4634881bcc2cecfbfce51af5efe421847f3c/ss_28ae4634881bcc2cecfbfce51af5efe421847f3c.jpg",
                        "all_ages": "1",
                        "normalized_name": "28ae4634881bcc2cecfbfce51af5efe421847f3c_ss_28ae4634881bcc2cecfbfce51af5efe421847f3c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2185060,
                        "id": 3,
                        "filename": "fc3903f36c1c6cc278db1222a6a9f337edcb3ccc/ss_fc3903f36c1c6cc278db1222a6a9f337edcb3ccc.jpg",
                        "all_ages": "1",
                        "normalized_name": "fc3903f36c1c6cc278db1222a6a9f337edcb3ccc_ss_fc3903f36c1c6cc278db1222a6a9f337edcb3ccc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2185060,
                        "id": 1,
                        "filename": "04ea6066192b19166cf7ef0d9c1066cd265890f6/ss_04ea6066192b19166cf7ef0d9c1066cd265890f6.jpg",
                        "all_ages": "1",
                        "normalized_name": "04ea6066192b19166cf7ef0d9c1066cd265890f6_ss_04ea6066192b19166cf7ef0d9c1066cd265890f6.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2185060/844385/aa9d0f2dde0f31c970f7a5579d16a2b223e34e74/1750796093/microtrailer.webm?t=1741112161",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33980359,
                    32528477
                ]
            },
            "2195430": {
                "name": "Two Point Campus: Medical School",
                "url_name": "Two_Point_Campus_Medical_School",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"499\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">9,99€</div><div class=\"discount_final_price\">4,99€</div></div><span class=\"discount_aria_label\">50% off. 9,99€ normally, discounted to 4,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2195430/capsule_231x87.jpg?t=1692608954",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2195430/header.jpg?t=1692608954",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1649080",
                "screenshots": [
                    {
                        "appid": 2195430,
                        "id": 2,
                        "filename": "ss_5aa2a5b3f4868d1fde291700bae7a6d32da8a9d5.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5aa2a5b3f4868d1fde291700bae7a6d32da8a9d5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2195430,
                        "id": 3,
                        "filename": "ss_de88dd1727873707546008f3e2d5d232e69c446d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_de88dd1727873707546008f3e2d5d232e69c446d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2195430,
                        "id": 0,
                        "filename": "ss_8018b5b4d5a2d1be884fb69c46bfe373e5fc681d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8018b5b4d5a2d1be884fb69c46bfe373e5fc681d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2195430,
                        "id": 1,
                        "filename": "ss_d6d14c39cbfc619bf4bc3721f6f7f01d08b755c9.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_d6d14c39cbfc619bf4bc3721f6f7f01d08b755c9.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2195430/593286/26b472fb65bf719529cac6c0bcac8ba846acf925/1751088457/microtrailer.webm?t=1691071327",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33980359,
                    32528477
                ]
            },
            "2246340": {
                "name": "Monster Hunter Wilds",
                "url_name": "Monster_Hunter_Wilds",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2246340/970508d58e4f11f6f9ff3e2921b7eec558a50af8/capsule_231x87.jpg?t=1787549555",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2246340/header_292x136.jpg?t=1787549555",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2246340/a1df989a3b439e15171dc7144c1ce13c32abcae6/capsule_616x353.jpg?t=1787549555",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2246340,
                        "id": 1,
                        "filename": "ss_9245c1ede8c3fc2cd65e4890a74a01ef50b726da.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_9245c1ede8c3fc2cd65e4890a74a01ef50b726da.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2246340,
                        "id": 2,
                        "filename": "ss_c722e74607ffda9a1472093ccc934f1bdde10ab8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c722e74607ffda9a1472093ccc934f1bdde10ab8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2246340,
                        "id": 0,
                        "filename": "ss_31b5597fecf2d9a2904bc9bbf8011aacb18143db.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_31b5597fecf2d9a2904bc9bbf8011aacb18143db.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2246340,
                        "id": 3,
                        "filename": "ss_d439e321350c004c4d866c248019aefdc6a50600.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_d439e321350c004c4d866c248019aefdc6a50600.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2246340/308187829/deec0553135bf84ccc5e97acff1376a1e0624477/1770703075/microtrailer.webm?t=1770710677",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264,
                    34827959
                ]
            },
            "2288340": {
                "name": "ACE COMBAT 8: WINGS OF THEVE",
                "url_name": "ACE_COMBAT_8_WINGS_OF_THEVE",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2288340/13dea8084135fd130605b78189c82e39bf944c35/header_292x136.jpg?t=1791286652",
                "tags": [
                    "Flight",
                    "Action",
                    "Shooter",
                    "Military",
                    "Vehicular Combat"
                ],
                "tagids": [
                    15045,
                    19,
                    1774,
                    4168,
                    11104,
                    4684,
                    4145,
                    1678,
                    1742,
                    4182,
                    1756,
                    3843,
                    3859,
                    1773,
                    4175,
                    1685,
                    5395,
                    1775,
                    597,
                    21978
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2288340/3bd993fa9f94ebd60c1b05dd61a4315cde829830/capsule_616x353.jpg?t=1791286652",
                "os_windows": true,
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33042543
                ]
            },
            "2288350": {
                "name": "RAIDOU Remastered: The Mystery of the Soulless Army",
                "url_name": "RAIDOU_Remastered_The_Mystery_of_the_Soulless_Army",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2288350/120562651f1b34cdf731543795a78b86b89d8d08/capsule_231x87.jpg?t=1762275663",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2288350/header_292x136.jpg?t=1762275663",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2288350/e8b00acc725f0fcfb9feb006e34d009c8b543bfb/capsule_616x353.jpg?t=1762275663",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2288350,
                        "id": 2,
                        "filename": "ss_8a03eccfcee121fe4e16485cdbbce61f6903c61a.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8a03eccfcee121fe4e16485cdbbce61f6903c61a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2288350,
                        "id": 1,
                        "filename": "ss_961772b4ddc288277d51d8aea03ec5f54a47c68d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_961772b4ddc288277d51d8aea03ec5f54a47c68d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2288350,
                        "id": 3,
                        "filename": "ss_2dcd6f4aec58c932e1e5fce6fc3021e42d8b1a7e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2dcd6f4aec58c932e1e5fce6fc3021e42d8b1a7e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2288350,
                        "id": 0,
                        "filename": "ss_e40336ee0c347123a7328d149b21023c81479ab0.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_e40336ee0c347123a7328d149b21023c81479ab0.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2288350/1700564548/65c88b248c665c5218cddda50fc9828770246f7a/1751633519/microtrailer.webm?t=1753191961",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    37895402,
                    32528477
                ]
            },
            "2306620": {
                "name": "Risk of Rain 2: Seekers of the Storm",
                "url_name": "Risk_of_Rain_2_Seekers_of_the_Storm",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"749\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">14,99€</div><div class=\"discount_final_price\">7,49€</div></div><span class=\"discount_aria_label\">50% off. 14,99€ normally, discounted to 7,49€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2306620/34cc93c82ce10d48699a532203f8a127a2037965/capsule_231x87.jpg?t=1782157471",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2306620/header.jpg?t=1782157471",
                "os_windows": true,
                "dlc": true,
                "dlc_for_app": "632360",
                "screenshots": [
                    {
                        "appid": 2306620,
                        "id": 0,
                        "filename": "25cfc2d1f1721384687512af47bcd993616fe256/ss_25cfc2d1f1721384687512af47bcd993616fe256.jpg",
                        "all_ages": "1",
                        "normalized_name": "25cfc2d1f1721384687512af47bcd993616fe256_ss_25cfc2d1f1721384687512af47bcd993616fe256.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2306620,
                        "id": 2,
                        "filename": "eb3064b8439c2fdab47b3d2bc94b16969c3a0a3b/ss_eb3064b8439c2fdab47b3d2bc94b16969c3a0a3b.jpg",
                        "all_ages": "1",
                        "normalized_name": "eb3064b8439c2fdab47b3d2bc94b16969c3a0a3b_ss_eb3064b8439c2fdab47b3d2bc94b16969c3a0a3b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2306620,
                        "id": 1,
                        "filename": "885b87546710c16df223590475e7507174b5c6e1/ss_885b87546710c16df223590475e7507174b5c6e1.jpg",
                        "all_ages": "1",
                        "normalized_name": "885b87546710c16df223590475e7507174b5c6e1_ss_885b87546710c16df223590475e7507174b5c6e1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2306620,
                        "id": 3,
                        "filename": "d6d3f63f1bc210564568ab729e146ccb7e8e8c4e/ss_d6d3f63f1bc210564568ab729e146ccb7e8e8c4e.jpg",
                        "all_ages": "1",
                        "normalized_name": "d6d3f63f1bc210564568ab729e146ccb7e8e8c4e_ss_d6d3f63f1bc210564568ab729e146ccb7e8e8c4e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2306620/829227/5c0d96f0c0d02df5d887cdb446497b7b3b35dbc0/1750811349/microtrailer.webm?t=1741123063",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    2428135,
                    45106745
                ]
            },
            "2311920": {
                "name": "Crusader Kings III: Tours &amp; Tournaments",
                "url_name": "Crusader_Kings_III_Tours__Tournaments",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1799\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">17,99€</div></div><span class=\"discount_aria_label\">40% off. 29,99€ normally, discounted to 17,99€</span></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2311920/capsule_231x87.jpg?t=1765210024",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2311920/header.jpg?t=1765210024",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1158310",
                "screenshots": [
                    {
                        "appid": 2311920,
                        "id": 0,
                        "filename": "ss_b0c7e8f9ad6fd4c2c3c58dfb624aea54a9372658.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b0c7e8f9ad6fd4c2c3c58dfb624aea54a9372658.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2311920,
                        "id": 1,
                        "filename": "ss_a78829c04957c1cc159c520ca184849a5ba4ca9e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_a78829c04957c1cc159c520ca184849a5ba4ca9e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2311920,
                        "id": 3,
                        "filename": "ss_1cb41d1200d3cf91c6dcc213461ff652d115edff.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_1cb41d1200d3cf91c6dcc213461ff652d115edff.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2311920,
                        "id": 2,
                        "filename": "ss_c94c988de8b2bc5020fcef69af424b4010f98ab3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c94c988de8b2bc5020fcef69af424b4010f98ab3.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2311920/565014/65eeaf8ab2786972e31541dc357aec726c45b994/1750811469/microtrailer.webm?t=1683820535",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    6859167,
                    36592959
                ]
            },
            "2321470": {
                "name": "Deep Rock Galactic: Survivor",
                "url_name": "Deep_Rock_Galactic_Survivor",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"779\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">12,99€</div><div class=\"discount_final_price\">7,79€</div></div><span class=\"discount_aria_label\">40% off. 12,99€ normally, discounted to 7,79€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2321470/header_292x136.jpg?t=1790750403",
                "tags": [
                    "Dwarves",
                    "Action Roguelike",
                    "Bullet Heaven",
                    "Roguelite",
                    "Bullet Hell"
                ],
                "tagids": [
                    4535,
                    42804,
                    723991,
                    3959,
                    4885,
                    4637,
                    6730,
                    4791,
                    5547,
                    5125,
                    19,
                    1773,
                    4182,
                    3942,
                    1755,
                    5154,
                    1673,
                    4166,
                    3993,
                    1716
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2321470/0426f2501ba447198c912ee4ff4e66d74b427b9c/capsule_616x353.jpg?t=1790750403",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2321470/1362435163/08f575bd5584259123600c82d91ea6f3b3bbe4f2/1758103181/microtrailer.webm?t=1758177979",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    43650308,
                    25371855
                ]
            },
            "2361460": {
                "name": "Toy Shire",
                "url_name": "Toy_Shire",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"487\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">9,75€</div><div class=\"discount_final_price\">4,87€</div></div><span class=\"discount_aria_label\">50% off. 9,75€ normally, discounted to 4,87€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2361460/306437abe2d39fe5010fada60a171d4a59afbe9d/header_292x136_alt_assets_3.jpg?t=1791295208",
                "tags": [
                    "Tower Defense",
                    "Strategy",
                    "RTS",
                    "Cute",
                    "Wholesome"
                ],
                "tagids": [
                    1645,
                    9,
                    1676,
                    4726,
                    552282,
                    5350,
                    3813,
                    19,
                    4168,
                    4684,
                    4191,
                    1708,
                    1678,
                    8945,
                    4182,
                    4195,
                    6730,
                    1654,
                    8122,
                    3916
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2361460/c985897a8f852f31d1ca4439eaf8ae725663f683/capsule_616x353_alt_assets_3.jpg?t=1791295208",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2361460/745265/4bd46daa55acd845907bec9ae106309ae6694455/1750911127/microtrailer.webm?t=1724487496",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    43380866,
                    44636050
                ]
            },
            "2361770": {
                "name": "SHINOBI: Art of Vengeance",
                "url_name": "SHINOBI_Art_of_Vengeance",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">14,99€</div></div><span class=\"discount_aria_label\">50% off. 29,99€ normally, discounted to 14,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2361770/49177b5f0d0b3bca951ff2c57ad8ed3646105635/capsule_231x87.jpg?t=1779224050",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2361770/e9ea86d314aee27fd903e95c626598c09244d468/header_292x136.jpg?t=1779224050",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2361770/c7b4ad527b78d911a6b9325c76a4c43010fa3918/capsule_616x353.jpg?t=1779224050",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2361770,
                        "id": 1,
                        "filename": "875f6f64ded4c15a0e6ffee871310d9f49f9b266/ss_875f6f64ded4c15a0e6ffee871310d9f49f9b266.jpg",
                        "all_ages": "1",
                        "normalized_name": "875f6f64ded4c15a0e6ffee871310d9f49f9b266_ss_875f6f64ded4c15a0e6ffee871310d9f49f9b266.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2361770,
                        "id": 0,
                        "filename": "50de218a1305f4eeaf7e7af881d89a3d31478ae2/ss_50de218a1305f4eeaf7e7af881d89a3d31478ae2.jpg",
                        "all_ages": "1",
                        "normalized_name": "50de218a1305f4eeaf7e7af881d89a3d31478ae2_ss_50de218a1305f4eeaf7e7af881d89a3d31478ae2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2361770,
                        "id": 2,
                        "filename": "a4ec11cc55aab246cf7be82596ddc10374eed9a7/ss_a4ec11cc55aab246cf7be82596ddc10374eed9a7.jpg",
                        "all_ages": "1",
                        "normalized_name": "a4ec11cc55aab246cf7be82596ddc10374eed9a7_ss_a4ec11cc55aab246cf7be82596ddc10374eed9a7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2361770,
                        "id": 3,
                        "filename": "445399c6ae822b84a68e134f8b2091ee18c00769/ss_445399c6ae822b84a68e134f8b2091ee18c00769.jpg",
                        "all_ages": "1",
                        "normalized_name": "445399c6ae822b84a68e134f8b2091ee18c00769_ss_445399c6ae822b84a68e134f8b2091ee18c00769.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2361770/1180178715/388b327820c78b111da0037bf142327528640d3d/1757951067/microtrailer.webm?t=1757952790",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32528477
                ]
            },
            "2367610": {
                "name": "Critter Café",
                "url_name": "Critter_Cafe",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2367610/512af22a1bfb17ba9ea79924ef2af7eb26c90055/header_292x136.jpg?t=1785494450",
                "tags": [
                    "Exploration",
                    "Life Sim",
                    "Creature Collector",
                    "Character Customization",
                    "Puzzle"
                ],
                "tagids": [
                    3834,
                    10235,
                    916648,
                    4747,
                    1664,
                    97376,
                    35079,
                    4726,
                    4305,
                    1684,
                    12472,
                    1654,
                    44868,
                    597,
                    599,
                    5350,
                    4085,
                    4182,
                    552282,
                    91114
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2367610/462d67ef4bad7b2dbac1811e507301be418721dc/capsule_616x353.jpg?t=1785494450",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2367610/791348/67fad32e963e5d965eeb1fe349e4cbfedd99fc9d/1750813091/microtrailer.webm?t=1748949524",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    40103847
                ]
            },
            "2400430": {
                "name": "Capcom Fighting Collection 2",
                "url_name": "Capcom_Fighting_Collection_2",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">19,99€</div></div><span class=\"discount_aria_label\">50% off. 39,99€ normally, discounted to 19,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2400430/aa849fe284417b767972964b1b466389a7d29e74/capsule_231x87.jpg?t=1757478014",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2400430/header_292x136.jpg?t=1757478014",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2400430/7f8ea95d7d852c2884809657241913fd857b2ecd/capsule_616x353.jpg?t=1757478014",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2400430,
                        "id": 1,
                        "filename": "ss_0141372b3b70bd4e3573496e3bf66bf7817997d5.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_0141372b3b70bd4e3573496e3bf66bf7817997d5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2400430,
                        "id": 2,
                        "filename": "ss_c76b8da73f329ebdef6465c84740f3338b1dda45.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c76b8da73f329ebdef6465c84740f3338b1dda45.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2400430,
                        "id": 3,
                        "filename": "ss_f277dd0c994a055fc6aa91e1d4f120e0a1a2b75d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f277dd0c994a055fc6aa91e1d4f120e0a1a2b75d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2400430,
                        "id": 0,
                        "filename": "ss_3def67c71346b4c0707f587dac03513f0ffd4246.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3def67c71346b4c0707f587dac03513f0ffd4246.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2400430/544393991/795a2483a48565b6f08ab651c373314ee9987ced/1750813776/microtrailer.webm?t=1747368675",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "2400510": {
                "name": "Dungeons &amp; Degenerate Gamblers",
                "url_name": "Dungeons__Degenerate_Gamblers",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1479\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,79€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2400510/header_292x136.jpg?t=1785879501",
                "tags": [
                    "Roguelike Deckbuilder",
                    "Roguelike",
                    "Strategy",
                    "Card Game",
                    "Deckbuilding"
                ],
                "tagids": [
                    1091588,
                    1716,
                    9,
                    1666,
                    32322,
                    791774,
                    3959,
                    4182,
                    122,
                    4711,
                    3871,
                    597,
                    5125,
                    16250,
                    1684,
                    3964,
                    1677,
                    4845,
                    11123,
                    4026
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2400510/capsule_616x353.jpg?t=1785879501",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2400510/196559162/a97eeb9e36f47a78d764957b9ddcca7be2a0ba7c/1785405209/microtrailer.webm?t=1785430630",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44057002,
                    423471
                ]
            },
            "2428810": {
                "name": "LEGO® Horizon Adventures™",
                "url_name": "LEGO_Horizon_Adventures",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2428810/capsule_231x87.jpg?t=1780592414",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2428810/header_292x136.jpg?t=1780592414",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2428810/capsule_616x353.jpg?t=1780592414",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2428810,
                        "id": 1,
                        "filename": "ss_850cfddd63e0f76f0a5be65e66394ace4e5ccc0b.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_850cfddd63e0f76f0a5be65e66394ace4e5ccc0b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2428810,
                        "id": 3,
                        "filename": "ss_f4f81149920cb05574696e02b362cd9eeabdf69a.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f4f81149920cb05574696e02b362cd9eeabdf69a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2428810,
                        "id": 2,
                        "filename": "ss_5c3a955c7028893c34cc67d97a5e53869403bcf1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5c3a955c7028893c34cc67d97a5e53869403bcf1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2428810,
                        "id": 0,
                        "filename": "ss_685c00546e52a98f8f210c72683ecb690c221529.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_685c00546e52a98f8f210c72683ecb690c221529.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2428810/785192/8fbfdae9417b08bb54699141aa8156b085550725/1750814675/microtrailer.webm?t=1731600077",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    40425349,
                    45360910
                ]
            },
            "2440510": {
                "name": "Forza Motorsport",
                "url_name": "Forza_Motorsport",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2440510/header_292x136.jpg?t=1747073895",
                "tags": [
                    "Racing",
                    "Automobile Sim",
                    "Multiplayer",
                    "Driving",
                    "Simulation"
                ],
                "tagids": [
                    699,
                    1100687,
                    3859,
                    1644,
                    599,
                    701,
                    3839,
                    4175,
                    4182,
                    1697,
                    3968,
                    1775,
                    21978,
                    9204,
                    5350,
                    12472,
                    10383,
                    5794,
                    4747,
                    1695
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2440510/capsule_616x353.jpg?t=1747073895",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2440510/11793368/fc07e37ec5b6aaa57744fd8d1043a9d61209f950/1750815001/microtrailer.webm?t=1747059355",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44451136,
                    3090835
                ]
            },
            "2452080": {
                "name": "SaGa Frontier 2 Remastered",
                "url_name": "SaGa_Frontier_2_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2452080/capsule_231x87.jpg?t=1777013660",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2452080/header_292x136.jpg?t=1777013660",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2452080/capsule_616x353.jpg?t=1777013660",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2452080,
                        "id": 2,
                        "filename": "ss_c073ef71a8ec1a1cba2dbf94f68cd5a8860aff09.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c073ef71a8ec1a1cba2dbf94f68cd5a8860aff09.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2452080,
                        "id": 0,
                        "filename": "ss_f1f007d165a52983e0d9f82d836baf831a479dd3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f1f007d165a52983e0d9f82d836baf831a479dd3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2452080,
                        "id": 3,
                        "filename": "ss_2efc0bc962737d100475436bac63a5c93fd06197.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2efc0bc962737d100475436bac63a5c93fd06197.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2452080,
                        "id": 1,
                        "filename": "ss_6e2ae23df1ba2adaba09c192d304de8da97b86b2.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_6e2ae23df1ba2adaba09c192d304de8da97b86b2.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2452080/858224/214bd7890ce3f0e11c7ccf8c8b729d4416db1012/1750815154/microtrailer.webm?t=1743090998",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34457012
                ]
            },
            "2455640": {
                "name": "Romancing SaGa 2: Revenge of the Seven",
                "url_name": "Romancing_SaGa_2_Revenge_of_the_Seven",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2455640/94c356f8e5f62c8f79de6293a5fc6f0e3c5f4ab0/capsule_231x87.jpg?t=1777013886",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2455640/header_292x136.jpg?t=1777013886",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2455640/capsule_616x353.jpg?t=1777013886",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2455640,
                        "id": 2,
                        "filename": "ss_f78cb1f52cc0d95c592d0cd85ffaefa6dc7c1e91.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f78cb1f52cc0d95c592d0cd85ffaefa6dc7c1e91.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2455640,
                        "id": 3,
                        "filename": "ss_542e922b12b03d0ae2ea465bcd8d0c996b81a407.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_542e922b12b03d0ae2ea465bcd8d0c996b81a407.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2455640,
                        "id": 0,
                        "filename": "ss_35cd70a338ec5fdfd700a7ade31ede235b3e7f7f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_35cd70a338ec5fdfd700a7ade31ede235b3e7f7f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2455640,
                        "id": 1,
                        "filename": "ss_792ae1d436db7016b459c0e3b61d4526380448a2.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_792ae1d436db7016b459c0e3b61d4526380448a2.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2455640/775695/9a8133800c0811948ae77b7dd513f451504b4fd9/1750815230/microtrailer.webm?t=1729785532",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34457012
                ]
            },
            "2484110": {
                "name": "FINAL FANTASY VII EVER CRISIS",
                "url_name": "FINAL_FANTASY_VII_EVER_CRISIS",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2484110/header_292x136.jpg?t=1788226238",
                "tags": [
                    "RPG",
                    "Adventure",
                    "JRPG",
                    "Party-Based RPG",
                    "3D"
                ],
                "tagids": [
                    122,
                    21,
                    4434,
                    10695,
                    4191,
                    4145,
                    4175,
                    3942,
                    1684,
                    4057,
                    113,
                    1742,
                    4182,
                    1685,
                    1084988,
                    3859,
                    3843,
                    16250,
                    3965,
                    4325
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2484110/capsule_616x353.jpg?t=1788226238",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2484110/629862/2515ce6a63db154508841393d1c7de72df737cb4/1750815662/microtrailer.webm?t=1710779654",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "2486820": {
                "name": "Sonic Racing: CrossWorlds",
                "url_name": "Sonic_Racing_CrossWorlds",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2486820/5d4d7238ed11875c0705e305dfd01563a6db2430/capsule_231x87_alt_assets_15.jpg?t=1790919067",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2486820/e6a01b90be6d5f338fc2479efd544d6015a4c782/header_292x136_alt_assets_15.jpg?t=1790919067",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2486820/60956df8347ab9524111b1e7e9f76b652ba244e7/capsule_616x353_alt_assets_15.jpg?t=1790919067",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2486820,
                        "id": 0,
                        "filename": "3d0d2e2f1ec38bc6e5cb19766f104bfe1442e3c3/ss_3d0d2e2f1ec38bc6e5cb19766f104bfe1442e3c3.jpg",
                        "all_ages": "1",
                        "normalized_name": "3d0d2e2f1ec38bc6e5cb19766f104bfe1442e3c3_ss_3d0d2e2f1ec38bc6e5cb19766f104bfe1442e3c3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2486820,
                        "id": 3,
                        "filename": "86d5c09bf44f310269c4d492135b9a6e911fac33/ss_86d5c09bf44f310269c4d492135b9a6e911fac33.jpg",
                        "all_ages": "1",
                        "normalized_name": "86d5c09bf44f310269c4d492135b9a6e911fac33_ss_86d5c09bf44f310269c4d492135b9a6e911fac33.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2486820,
                        "id": 1,
                        "filename": "68d04858202b2f8fa8f84e5497962cb22c09e22c/ss_68d04858202b2f8fa8f84e5497962cb22c09e22c.jpg",
                        "all_ages": "1",
                        "normalized_name": "68d04858202b2f8fa8f84e5497962cb22c09e22c_ss_68d04858202b2f8fa8f84e5497962cb22c09e22c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2486820,
                        "id": 2,
                        "filename": "bf3f2046733d9bdf12e86a245ca716c01b6dcc88/ss_bf3f2046733d9bdf12e86a245ca716c01b6dcc88.jpg",
                        "all_ages": "1",
                        "normalized_name": "bf3f2046733d9bdf12e86a245ca716c01b6dcc88_ss_bf3f2046733d9bdf12e86a245ca716c01b6dcc88.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2486820/69191239/46516cea1b4dbb843f9194cc0aa87b783e8ca529/1774589783/microtrailer.webm?t=1774594668",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    34987537,
                    32528477
                ]
            },
            "2499860": {
                "name": "DRAGON QUEST VII Reimagined",
                "url_name": "DRAGON_QUEST_VII_Reimagined",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2499860/9d1e5917fb47c7af55a5134a6f7eb302fea2fb16/capsule_231x87.jpg?t=1785474787",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2499860/ea0c655407c078a8994b7e91256c79d90169133a/header_292x136.jpg?t=1785474787",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2499860/2f5ecf8d4a17a0bf959f96145a41250703ee7993/capsule_616x353.jpg?t=1785474787",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2499860,
                        "id": 3,
                        "filename": "cc895dfd164464dc87896ebba30414ac713921cc/ss_cc895dfd164464dc87896ebba30414ac713921cc.jpg",
                        "all_ages": "1",
                        "normalized_name": "cc895dfd164464dc87896ebba30414ac713921cc_ss_cc895dfd164464dc87896ebba30414ac713921cc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2499860,
                        "id": 1,
                        "filename": "c03aa2077121ddeddfc38e0aae8b09fc605ca27d/ss_c03aa2077121ddeddfc38e0aae8b09fc605ca27d.jpg",
                        "all_ages": "1",
                        "normalized_name": "c03aa2077121ddeddfc38e0aae8b09fc605ca27d_ss_c03aa2077121ddeddfc38e0aae8b09fc605ca27d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2499860,
                        "id": 2,
                        "filename": "1bb508b4bcee269585dceab857df7feab4462d87/ss_1bb508b4bcee269585dceab857df7feab4462d87.jpg",
                        "all_ages": "1",
                        "normalized_name": "1bb508b4bcee269585dceab857df7feab4462d87_ss_1bb508b4bcee269585dceab857df7feab4462d87.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2499860,
                        "id": 0,
                        "filename": "61ecb8567de5ab0392bd229ffad5dec14eb29279/ss_61ecb8567de5ab0392bd229ffad5dec14eb29279.jpg",
                        "all_ages": "1",
                        "normalized_name": "61ecb8567de5ab0392bd229ffad5dec14eb29279_ss_61ecb8567de5ab0392bd229ffad5dec14eb29279.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2499860/2046501063/f51d8fd746b5c6a277ff83bf7b442240d9e77f75/1772786078/microtrailer.webm?t=1772804825",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459947
                ]
            },
            "2513280": {
                "name": "SONIC X SHADOW GENERATIONS",
                "url_name": "SONIC_X_SHADOW_GENERATIONS",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"70\"><div class=\"discount_pct\" aria-hidden=\"true\">-70%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">14,99€</div></div><span class=\"discount_aria_label\">70% off. 49,99€ normally, discounted to 14,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2513280/capsule_231x87.jpg?t=1783614811",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2513280/header_292x136.jpg?t=1783614811",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2513280/capsule_616x353.jpg?t=1783614811",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2513280,
                        "id": 1,
                        "filename": "ss_b9efdacae3f0cb1df10206b61e1e9b94d61bdf8e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b9efdacae3f0cb1df10206b61e1e9b94d61bdf8e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2513280,
                        "id": 3,
                        "filename": "ss_2468217796a72956af1a0aa66bf724b6e0f4629d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2468217796a72956af1a0aa66bf724b6e0f4629d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2513280,
                        "id": 0,
                        "filename": "ss_999691f6eaf3e893e98e5ca7220956ed5545a61f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_999691f6eaf3e893e98e5ca7220956ed5545a61f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2513280,
                        "id": 2,
                        "filename": "ss_44984a7484025e3fd66ece25467fed03b6d59ce4.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_44984a7484025e3fd66ece25467fed03b6d59ce4.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2513280/776927/c19fe1224c81f36c300080243ce44a6130d6fec5/1750816567/microtrailer.webm?t=1729872060",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    34987537,
                    32528477
                ]
            },
            "2521380": {
                "name": "Legacy of Kain™ Soul Reaver 1&amp;2 Remastered",
                "url_name": "Legacy_of_Kain_Soul_Reaver_12_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2899\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">28,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2521380/66108d2f93d2c57c0c7feefee875236971c84327/capsule_231x87.jpg?t=1769814502",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2521380/header_292x136.jpg?t=1769814502",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2521380/0e525978f352a8c1e6af1f98b08eaef637d92d85/capsule_616x353.jpg?t=1769814502",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2521380,
                        "id": 11,
                        "filename": "ss_9b75f8c7e1c19ec3bae618d812e791623d4b67b3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_9b75f8c7e1c19ec3bae618d812e791623d4b67b3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2521380,
                        "id": 13,
                        "filename": "ss_b8a4d9f719c0f83d19178641e6a74650e8118b5f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b8a4d9f719c0f83d19178641e6a74650e8118b5f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2521380,
                        "id": 12,
                        "filename": "ss_e08aaa039ed688ad22bd8406f66b5f4e15d022ba.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_e08aaa039ed688ad22bd8406f66b5f4e15d022ba.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2521380,
                        "id": 14,
                        "filename": "ss_c9829f21a428eb46e9d48e04a0168b399cd9bbd1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c9829f21a428eb46e9d48e04a0168b399cd9bbd1.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2521380/754295/bb84e0d3552418ca696ef560bcc8e312bc5b4eef/1750816289/microtrailer.webm?t=1733952367",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    31936442,
                    44339928,
                    45219484
                ]
            },
            "2525380": {
                "name": "Tomb Raider IV-VI Remastered",
                "url_name": "Tomb_Raider_IVVI_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2899\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">28,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2525380/40a0b53a061a9876030cea88b79e56eebf14aa56/capsule_231x87.jpg?t=1788752633",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2525380/header_292x136.jpg?t=1788752633",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2525380/16602aaa2a47e941bf6d8b3e152dae2231356679/capsule_616x353.jpg?t=1788752633",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2525380,
                        "id": 1,
                        "filename": "ss_64196fd927cad1f4c53274b2e60a9f04fc1a2319.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_64196fd927cad1f4c53274b2e60a9f04fc1a2319.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2525380,
                        "id": 3,
                        "filename": "ss_5e5ce135d8ec0ac059d96f6ad5cf0060d7d198f7.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5e5ce135d8ec0ac059d96f6ad5cf0060d7d198f7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2525380,
                        "id": 0,
                        "filename": "ss_ab625d27d9a66199618c9abe37178350148c9bd2.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ab625d27d9a66199618c9abe37178350148c9bd2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2525380,
                        "id": 2,
                        "filename": "ss_ba5e1a75b235479a1424d7a4ee98c3c2df974f22.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ba5e1a75b235479a1424d7a4ee98c3c2df974f22.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2525380/819871/dd45a51be3d6606622f08efd8fedcae51549beda/1750816366/microtrailer.webm?t=1739548679",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    31936442,
                    44339928,
                    35801496
                ]
            },
            "2531310": {
                "name": "The Last of Us™ Part II Remastered",
                "url_name": "The_Last_of_Us_Part_II_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2531310/29904ca69ae022479d64207cc40ce549d0a68acb/capsule_231x87.jpg?t=1750959180",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2531310/header_292x136.jpg?t=1750959180",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2531310/94b5d8b3165a6fe592e406054b08a2dd24e2f848/capsule_616x353.jpg?t=1750959180",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2531310,
                        "id": 4,
                        "filename": "4f29482b4c1875b66d3832b499a290bfeafe35bb/ss_4f29482b4c1875b66d3832b499a290bfeafe35bb.jpg",
                        "all_ages": "1",
                        "normalized_name": "4f29482b4c1875b66d3832b499a290bfeafe35bb_ss_4f29482b4c1875b66d3832b499a290bfeafe35bb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2531310,
                        "id": 0,
                        "filename": "0597b93e5e3d50cf6bd64bc8814386cd65f03410/ss_0597b93e5e3d50cf6bd64bc8814386cd65f03410.jpg",
                        "all_ages": "1",
                        "normalized_name": "0597b93e5e3d50cf6bd64bc8814386cd65f03410_ss_0597b93e5e3d50cf6bd64bc8814386cd65f03410.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2531310,
                        "id": 5,
                        "filename": "d0138412577f8f37d885d9cfa6753951111040dc/ss_d0138412577f8f37d885d9cfa6753951111040dc.jpg",
                        "all_ages": "1",
                        "normalized_name": "d0138412577f8f37d885d9cfa6753951111040dc_ss_d0138412577f8f37d885d9cfa6753951111040dc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2531310,
                        "id": 2,
                        "filename": "ebd2126cf786cea9a0c245fe386b7343e368be53/ss_ebd2126cf786cea9a0c245fe386b7343e368be53.jpg",
                        "all_ages": "1",
                        "normalized_name": "ebd2126cf786cea9a0c245fe386b7343e368be53_ss_ebd2126cf786cea9a0c245fe386b7343e368be53.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2531310/861867/c3dedb932f9954828dc34ded348a15bcdbe22d79/1750816628/microtrailer.webm?t=1746152569",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    3955554,
                    40425349,
                    45527500
                ]
            },
            "2552430": {
                "name": "KINGDOM HEARTS -HD 1.5+2.5 ReMIX-",
                "url_name": "KINGDOM_HEARTS_HD_1525_ReMIX",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552430/header_292x136.jpg?t=1791479393",
                "tags": [
                    "Action",
                    "RPG",
                    "Adventure",
                    "JRPG",
                    "Great Soundtrack"
                ],
                "tagids": [
                    19,
                    122,
                    21,
                    4434,
                    1756,
                    4106,
                    5608,
                    4182,
                    1742,
                    1684,
                    4057,
                    4305,
                    4191,
                    4231,
                    1646,
                    4085,
                    4166,
                    4726,
                    3955,
                    1693
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552430/capsule_616x353.jpg?t=1791479393",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2552430/713446/c26f11c92aaa406fae2d02ce14645e1e4df61323/1750819105/microtrailer.webm?t=1721317936",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    45029091
                ]
            },
            "2552440": {
                "name": "KINGDOM HEARTS HD 2.8 Final Chapter Prologue",
                "url_name": "KINGDOM_HEARTS_HD_28_Final_Chapter_Prologue",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552440/header_292x136.jpg?t=1791479424",
                "tags": [
                    "Action",
                    "Adventure",
                    "RPG",
                    "Action RPG",
                    "JRPG"
                ],
                "tagids": [
                    19,
                    21,
                    122,
                    4231,
                    4434,
                    4182,
                    4191,
                    4106,
                    4166,
                    3955,
                    4305,
                    5608,
                    4726,
                    1684,
                    1742,
                    4057,
                    1756,
                    1646
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552440/capsule_616x353.jpg?t=1791479424",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2552440/713457/78386314f180330462fc099b8223e5c8fb6bc8e5/1750816968/microtrailer.webm?t=1718294754",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    45029091
                ]
            },
            "2552450": {
                "name": "KINGDOM HEARTS III + Re Mind (DLC)",
                "url_name": "KINGDOM_HEARTS_III__Re_Mind_DLC",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552450/header_292x136.jpg?t=1791479434",
                "tags": [
                    "Action",
                    "Adventure",
                    "RPG",
                    "Singleplayer",
                    "Action RPG"
                ],
                "tagids": [
                    19,
                    21,
                    122,
                    4182,
                    4231,
                    4191,
                    4434,
                    4305,
                    4106,
                    5608,
                    1742,
                    4166,
                    3955,
                    4726,
                    4057,
                    1684,
                    1756,
                    1646,
                    4085,
                    29482
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2552450/capsule_616x353.jpg?t=1791479434",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2552450/713464/78386314f180330462fc099b8223e5c8fb6bc8e5/1750816982/microtrailer.webm?t=1718294903",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    45029091
                ]
            },
            "2561580": {
                "name": "Horizon Zero Dawn™ Remastered",
                "url_name": "Horizon_Zero_Dawn_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2561580/507f27b6be81658f406a42e269a2e4b065941ade/capsule_231x87.jpg?t=1750952943",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2561580/header_292x136.jpg?t=1750952943",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2561580/b1967a5567a09cf8f8b67e56ed90ebb074fc1e53/capsule_616x353.jpg?t=1750952943",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2561580,
                        "id": 0,
                        "filename": "ss_cf69250b6b7144244fe5ec715a82e9cf52398715.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_cf69250b6b7144244fe5ec715a82e9cf52398715.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2561580,
                        "id": 3,
                        "filename": "ss_434f39fa7e77ec6e7989acf60a8a5012e9a9c924.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_434f39fa7e77ec6e7989acf60a8a5012e9a9c924.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2561580,
                        "id": 2,
                        "filename": "ss_eea08b3d6b4fe9c1d44d2c5aeb669cfaec8c0e46.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_eea08b3d6b4fe9c1d44d2c5aeb669cfaec8c0e46.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2561580,
                        "id": 1,
                        "filename": "ss_0e5d0eb8f55e5c201e5bfdaf605ecd20e568771e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_0e5d0eb8f55e5c201e5bfdaf605ecd20e568771e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2561580/779260/e06be4059ea8631d035126b49b91355f8e2a425d/1750817037/microtrailer.webm?t=1730386623",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    40425349,
                    45360910
                ]
            },
            "2567870": {
                "name": "Chained Together",
                "url_name": "Chained_Together",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"359\" data-bundlediscount=\"10\" data-discount=\"20\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-20%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">4,49€</div><div class=\"discount_final_price\">3,59€</div></div><span class=\"discount_aria_label\">20% off. 4,49€ normally, discounted to 3,59€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2567870/fe50d80ef2412446a0761056c5d5395e97b525a6/capsule_231x87.jpg?t=1791478907",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2567870/9989d3793429ffa481cc3228bb66d65565b9ce2b/header.jpg?t=1791478907",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2567870,
                        "id": 0,
                        "filename": "ss_b321a9c6a20052b905dba4255680b1cee1f21edc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b321a9c6a20052b905dba4255680b1cee1f21edc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2567870,
                        "id": 2,
                        "filename": "ss_4e06bbb5e1ab4cfe7d38d87bbe45af23f6a0e0c7.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_4e06bbb5e1ab4cfe7d38d87bbe45af23f6a0e0c7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2567870,
                        "id": 3,
                        "filename": "ss_c251b216a011fdb93df75a648d9f264a8b1833c3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_c251b216a011fdb93df75a648d9f264a8b1833c3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2567870,
                        "id": 1,
                        "filename": "ss_4a3cc896599f535905fda9aae0c964a5fcff4bb3.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_4a3cc896599f535905fda9aae0c964a5fcff4bb3.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2567870/1245426936/c3746012c89938fda748b81af214a998f22b92a2/1790271934/microtrailer.webm?t=1791478906",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    40103847
                ]
            },
            "2623190": {
                "name": "The Elder Scrolls IV: Oblivion Remastered",
                "url_name": "The_Elder_Scrolls_IV_Oblivion_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">54,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2623190/4efc3257aabd776d4624da40146fb021d1ef5b38/capsule_231x87.jpg?t=1786648304",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2623190/a7cee9165bb1bfc092c390c5cff215ce0e381dfc/header_292x136.jpg?t=1786648304",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2623190/67e60b0125feb2f0cc6964f0acb785faf1207fbd/capsule_616x353.jpg?t=1786648304",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2623190,
                        "id": 2,
                        "filename": "5d342842ed33010aac7dfa9e04b350a3a8911ef3/ss_5d342842ed33010aac7dfa9e04b350a3a8911ef3.jpg",
                        "all_ages": "1",
                        "normalized_name": "5d342842ed33010aac7dfa9e04b350a3a8911ef3_ss_5d342842ed33010aac7dfa9e04b350a3a8911ef3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2623190,
                        "id": 1,
                        "filename": "27619a5ffb8d3b41d807a0387dc0a3d3616d4b48/ss_27619a5ffb8d3b41d807a0387dc0a3d3616d4b48.jpg",
                        "all_ages": "1",
                        "normalized_name": "27619a5ffb8d3b41d807a0387dc0a3d3616d4b48_ss_27619a5ffb8d3b41d807a0387dc0a3d3616d4b48.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2623190,
                        "id": 0,
                        "filename": "3cfe517f1464aa4d77df744c1e3d96e506da378d/ss_3cfe517f1464aa4d77df744c1e3d96e506da378d.jpg",
                        "all_ages": "1",
                        "normalized_name": "3cfe517f1464aa4d77df744c1e3d96e506da378d_ss_3cfe517f1464aa4d77df744c1e3d96e506da378d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2623190,
                        "id": 3,
                        "filename": "c715d8ef2d024bd4ec0d75a7721f71ddeab9a00e/ss_c715d8ef2d024bd4ec0d75a7721f71ddeab9a00e.jpg",
                        "all_ages": "1",
                        "normalized_name": "c715d8ef2d024bd4ec0d75a7721f71ddeab9a00e_ss_c715d8ef2d024bd4ec0d75a7721f71ddeab9a00e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2623190/872641/f7d60c0dfadccc089788d3370c224f90cd7fa80f/1750817509/microtrailer.webm?t=1745342198",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33028765
                ]
            },
            "2624870": {
                "name": "Life is Strange: Reunion",
                "url_name": "Life_is_Strange_Reunion",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"25\"><div class=\"discount_pct\" aria-hidden=\"true\">-25%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">29,99€</div></div><span class=\"discount_aria_label\">25% off. 39,99€ normally, discounted to 29,99€</span></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2624870/93e13a4730eb8b2cb6cbd1697b9eb6f1cdc9bac7/capsule_231x87.jpg?t=1777999087",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2624870/09c486f1ebf7c30ebf3abf5df054833b03c3367d/header_292x136.jpg?t=1777999087",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2624870/df22658da4ac9d886986cd3d9bd1d5aeee03c915/capsule_616x353.jpg?t=1777999087",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2624870,
                        "id": 3,
                        "filename": "6fec103b62b70e6ef028c9f7fcefcbba8289b685/ss_6fec103b62b70e6ef028c9f7fcefcbba8289b685.jpg",
                        "all_ages": "1",
                        "normalized_name": "6fec103b62b70e6ef028c9f7fcefcbba8289b685_ss_6fec103b62b70e6ef028c9f7fcefcbba8289b685.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2624870,
                        "id": 0,
                        "filename": "199b89bfa0ad61293e0a059c4a1e8259c5d23438/ss_199b89bfa0ad61293e0a059c4a1e8259c5d23438.jpg",
                        "all_ages": "1",
                        "normalized_name": "199b89bfa0ad61293e0a059c4a1e8259c5d23438_ss_199b89bfa0ad61293e0a059c4a1e8259c5d23438.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2624870,
                        "id": 1,
                        "filename": "e2703ae262dac46f703a5d2bcafe0aa0d0a90736/ss_e2703ae262dac46f703a5d2bcafe0aa0d0a90736.jpg",
                        "all_ages": "1",
                        "normalized_name": "e2703ae262dac46f703a5d2bcafe0aa0d0a90736_ss_e2703ae262dac46f703a5d2bcafe0aa0d0a90736.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2624870,
                        "id": 2,
                        "filename": "2802cb7dd327b136709742f164d8a82d31be68f5/ss_2802cb7dd327b136709742f164d8a82d31be68f5.jpg",
                        "all_ages": "1",
                        "normalized_name": "2802cb7dd327b136709742f164d8a82d31be68f5_ss_2802cb7dd327b136709742f164d8a82d31be68f5.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2624870/1696778442/d6393655429a4f8839d81499f66db2c1b0b275db/1774542863/microtrailer.webm?t=1774543792",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    36149206
                ]
            },
            "2638890": {
                "name": "Onimusha: Way of the Sword",
                "url_name": "Onimusha_Way_of_the_Sword",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2638890/4aa8bcfcb20173a0250f03ee15473abece15f6b0/capsule_231x87.jpg?t=1790383151",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2638890/ce31174fea86d0bafa21b26e853dcd0b7326e36f/header_292x136.jpg?t=1790383151",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2638890/d1dbd37ec8ae2471bfd07f4235ea57dfc1f2a767/capsule_616x353.jpg?t=1790383151",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2638890,
                        "id": 0,
                        "filename": "40e49fbd098140a69e897dcce736cba5eae8662f/ss_40e49fbd098140a69e897dcce736cba5eae8662f.jpg",
                        "all_ages": "1",
                        "normalized_name": "40e49fbd098140a69e897dcce736cba5eae8662f_ss_40e49fbd098140a69e897dcce736cba5eae8662f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2638890,
                        "id": 3,
                        "filename": "4ee71e56889c1dc82b55e013d6bbe7f2cd2d1027/ss_4ee71e56889c1dc82b55e013d6bbe7f2cd2d1027.jpg",
                        "all_ages": "1",
                        "normalized_name": "4ee71e56889c1dc82b55e013d6bbe7f2cd2d1027_ss_4ee71e56889c1dc82b55e013d6bbe7f2cd2d1027.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2638890,
                        "id": 2,
                        "filename": "b8d1f33e7777aa1d1a0a2b9af5e84fb52e1f2e1c/ss_b8d1f33e7777aa1d1a0a2b9af5e84fb52e1f2e1c.jpg",
                        "all_ages": "1",
                        "normalized_name": "b8d1f33e7777aa1d1a0a2b9af5e84fb52e1f2e1c_ss_b8d1f33e7777aa1d1a0a2b9af5e84fb52e1f2e1c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2638890,
                        "id": 1,
                        "filename": "8be802aef40ce301104a3ff5d3c6462913d57807/ss_8be802aef40ce301104a3ff5d3c6462913d57807.jpg",
                        "all_ages": "1",
                        "normalized_name": "8be802aef40ce301104a3ff5d3c6462913d57807_ss_8be802aef40ce301104a3ff5d3c6462913d57807.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2638890/2082064362/6796becc43835a4fc2fb0d52c641b09c8bbdd830/1788938140/microtrailer.webm?t=1789430722",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    45494619
                ]
            },
            "2651280": {
                "name": "Marvel's Spider-Man 2",
                "url_name": "Marvels_SpiderMan_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2651280/379bd114fe5c23850555d1eb67fa8ac996bf702b/capsule_231x87.jpg?t=1763569811",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2651280/header_292x136.jpg?t=1763569811",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2651280/cb8da9b3e99cf7362cd88c10a0544b7fe892ccad/capsule_616x353.jpg?t=1763569811",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2651280,
                        "id": 1,
                        "filename": "ss_b4be948946130b7e140be82f24f1f9ccefae9117.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b4be948946130b7e140be82f24f1f9ccefae9117.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2651280,
                        "id": 2,
                        "filename": "ss_f4140ba12158b812d9c1adc86c484d8e84b92e92.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f4140ba12158b812d9c1adc86c484d8e84b92e92.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2651280,
                        "id": 3,
                        "filename": "ss_7ef8bc176702470fdc73f62f8e537c3912e70444.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_7ef8bc176702470fdc73f62f8e537c3912e70444.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2651280,
                        "id": 0,
                        "filename": "ss_e4b67059ddedaeebd91fce113745f3eb99736f56.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_e4b67059ddedaeebd91fce113745f3eb99736f56.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2651280/820778/e9b06e98d15624caa4e550f4a6e54067e1dcc995/1746999933/microtrailer.webm?t=1738262051",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    42527123,
                    40425349,
                    45312323
                ]
            },
            "2668510": {
                "name": "Red Dead Redemption",
                "url_name": "Red_Dead_Redemption",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2668510/c9c0dd50da5b3543c74beb11b6c806fb9fd88a8c/capsule_231x87.jpg?t=1781132266",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2668510/header_292x136.jpg?t=1781132266",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2668510/8f73dc378141e642d00e40484adde709e0ad33cb/capsule_616x353.jpg?t=1781132266",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2668510,
                        "id": 2,
                        "filename": "ss_05772b62ff72903c917ed271ee31fb540a334325.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_05772b62ff72903c917ed271ee31fb540a334325.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2668510,
                        "id": 3,
                        "filename": "ss_6577ffb3592613a13366aa3680d23578dd9099a2.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_6577ffb3592613a13366aa3680d23578dd9099a2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2668510,
                        "id": 4,
                        "filename": "ss_8d45239f5f6ed57bcf7a3b6bf7f5b23fa7d76a57.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8d45239f5f6ed57bcf7a3b6bf7f5b23fa7d76a57.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2668510,
                        "id": 8,
                        "filename": "ss_732808f29f7dcfa86d0bf42548f9b647a430fb73.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_732808f29f7dcfa86d0bf42548f9b647a430fb73.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2668510/768513/cf10be082375569e5f0509f0508cba66b18333d7/1750818181/microtrailer.webm?t=1730234156",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1541443,
                    41245051
                ]
            },
            "2671070": {
                "name": "Crusader Kings III: Roads to Power",
                "url_name": "Crusader_Kings_III_Roads_to_Power",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"1799\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">17,99€</div></div><span class=\"discount_aria_label\">40% off. 29,99€ normally, discounted to 17,99€</span></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2671070/215da45280389b0a994dde23b457598676654f78/capsule_231x87.jpg?t=1776775698",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2671070/header.jpg?t=1776775698",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1158310",
                "screenshots": [
                    {
                        "appid": 2671070,
                        "id": 3,
                        "filename": "ss_63219e14ea21245b61d2fc4b2ed2550c5fe5b43d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_63219e14ea21245b61d2fc4b2ed2550c5fe5b43d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2671070,
                        "id": 0,
                        "filename": "ss_f3bd55373abef9ccabcd07be526e26e67662b043.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f3bd55373abef9ccabcd07be526e26e67662b043.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2671070,
                        "id": 1,
                        "filename": "ss_5fb7a38d644419fedea106108252aa33f56a986b.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5fb7a38d644419fedea106108252aa33f56a986b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2671070,
                        "id": 2,
                        "filename": "ss_f3e2b67748680dfd02c4aebcd22fa3299addc8fa.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f3e2b67748680dfd02c4aebcd22fa3299addc8fa.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2671070/759938/3be0a3edb3eb6a67b1a4a843deb10a03ed0d0913/1750818236/microtrailer.webm?t=1727193609",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    6859167,
                    36592959
                ]
            },
            "2677660": {
                "name": "Indiana Jones and the Great Circle",
                "url_name": "Indiana_Jones_and_the_Great_Circle",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"4199\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">69,99€</div><div class=\"discount_final_price\">41,99€</div></div><span class=\"discount_aria_label\">40% off. 69,99€ normally, discounted to 41,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2677660/13f13e9124e41f9b931d2f286f4012cb9444c853/capsule_231x87.jpg?t=1778168392",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2677660/151ae5a881f05ef630defef85d99b38146b7055c/header_292x136.jpg?t=1778168392",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2677660/151ae5a881f05ef630defef85d99b38146b7055c/header.jpg?t=1778168392",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2677660/c939ee590e5b9ccdd1af63240cd9d6df8177c2aa/capsule_616x353.jpg?t=1778168392",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2677660,
                        "id": 4,
                        "filename": "ss_499e0d79f86e532e40c1b93f9442cb52653a5d15.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_499e0d79f86e532e40c1b93f9442cb52653a5d15.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2677660,
                        "id": 0,
                        "filename": "ss_8221cf729bc6491919a8532679be64f1c67dcdaf.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8221cf729bc6491919a8532679be64f1c67dcdaf.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2677660,
                        "id": 2,
                        "filename": "ss_993951f7591595daa6e121d8f5aa77d61080efbd.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_993951f7591595daa6e121d8f5aa77d61080efbd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2677660,
                        "id": 1,
                        "filename": "ss_ef822ff1dca1f8badda449656bc4c969b60a784f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ef822ff1dca1f8badda449656bc4c969b60a784f.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2677660/791012/102dce50e8b41d127d2c45878d8e6edef2dd85b3/1750818456/microtrailer.webm?t=1749403442",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33028765
                ]
            },
            "2679460": {
                "name": "Metaphor: ReFantazio",
                "url_name": "Metaphor_ReFantazio",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2679460/capsule_231x87.jpg?t=1764776325",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2679460/header_292x136.jpg?t=1764776325",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2679460/capsule_616x353.jpg?t=1764776325",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2679460,
                        "id": 1,
                        "filename": "ss_ec0825cd3ecfa6c74e3041c5842bcb3453e7cb45.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ec0825cd3ecfa6c74e3041c5842bcb3453e7cb45.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2679460,
                        "id": 4,
                        "filename": "ss_dea9ff5f1572b5d4efb4d33b4d1d3decb1e8ce48.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_dea9ff5f1572b5d4efb4d33b4d1d3decb1e8ce48.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2679460,
                        "id": 3,
                        "filename": "ss_de16693b88cfb65a20157ddd41925b3ce80e96f1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_de16693b88cfb65a20157ddd41925b3ce80e96f1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2679460,
                        "id": 0,
                        "filename": "ss_9809b4bfb257dc3e4f39f3f54fad1768234c03ad.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_9809b4bfb257dc3e4f39f3f54fad1768234c03ad.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2679460/787521/3da79b23beb00e761ad08aa9be6887a7078dd064/1750818567/microtrailer.webm?t=1735810889",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    37895402,
                    32528477
                ]
            },
            "2698870": {
                "name": "Midnight Murder Club",
                "url_name": "Midnight_Murder_Club",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2698870/7affbe7baff7738a71611f0fde0ca2fb1daed5b7/capsule_231x87.jpg?t=1780592127",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2698870/header_292x136.jpg?t=1780592127",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2698870/676776a443429f9c541578ba665e26d5cac89bd9/capsule_616x353.jpg?t=1780592127",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2698870,
                        "id": 3,
                        "filename": "5db101d45d6b704732fcf63741c63a329ec781e7/ss_5db101d45d6b704732fcf63741c63a329ec781e7.jpg",
                        "all_ages": "1",
                        "normalized_name": "5db101d45d6b704732fcf63741c63a329ec781e7_ss_5db101d45d6b704732fcf63741c63a329ec781e7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2698870,
                        "id": 0,
                        "filename": "3282f382d7c22ff6e4a0690825a5dceeb999e6f5/ss_3282f382d7c22ff6e4a0690825a5dceeb999e6f5.jpg",
                        "all_ages": "1",
                        "normalized_name": "3282f382d7c22ff6e4a0690825a5dceeb999e6f5_ss_3282f382d7c22ff6e4a0690825a5dceeb999e6f5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2698870,
                        "id": 1,
                        "filename": "2b82bd8d2aba7f0d6c73ef4ded1310c6e8c66437/ss_2b82bd8d2aba7f0d6c73ef4ded1310c6e8c66437.jpg",
                        "all_ages": "1",
                        "normalized_name": "2b82bd8d2aba7f0d6c73ef4ded1310c6e8c66437_ss_2b82bd8d2aba7f0d6c73ef4ded1310c6e8c66437.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2698870,
                        "id": 2,
                        "filename": "d81b6d094a2f23b4c0ab54f1d56ed04817602ba4/ss_d81b6d094a2f23b4c0ab54f1d56ed04817602ba4.jpg",
                        "all_ages": "1",
                        "normalized_name": "d81b6d094a2f23b4c0ab54f1d56ed04817602ba4_ss_d81b6d094a2f23b4c0ab54f1d56ed04817602ba4.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2698870/1973957205/24267f822d77de785f17bd18dad07e4a90891464/1754508736/microtrailer.webm?t=1755180026",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32317471,
                    40425349
                ]
            },
            "2701440": {
                "name": "PARANORMASIGHT: The Mermaid's Curse",
                "url_name": "PARANORMASIGHT_The_Mermaids_Curse",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">24,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701440/298bee104c997551207baab4ccc7265a0cc64963/capsule_231x87.jpg?t=1789527688",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701440/4a2259604c34507b0c5ced80c48c0c9900794cb6/header_292x136.jpg?t=1789527688",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701440/f9e1d4d0bc783fea79ffa27870c08a201c011e14/capsule_616x353.jpg?t=1789527688",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2701440,
                        "id": 2,
                        "filename": "17848cde8a45444ee40178433e755d12fe32fd43/ss_17848cde8a45444ee40178433e755d12fe32fd43.jpg",
                        "all_ages": "1",
                        "normalized_name": "17848cde8a45444ee40178433e755d12fe32fd43_ss_17848cde8a45444ee40178433e755d12fe32fd43.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701440,
                        "id": 4,
                        "filename": "f374ef4c43a991fddb28580857926a341b80f222/ss_f374ef4c43a991fddb28580857926a341b80f222.jpg",
                        "all_ages": "1",
                        "normalized_name": "f374ef4c43a991fddb28580857926a341b80f222_ss_f374ef4c43a991fddb28580857926a341b80f222.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701440,
                        "id": 0,
                        "filename": "6144b80eab53cfbdd787facfa69b24dd5c2eb473/ss_6144b80eab53cfbdd787facfa69b24dd5c2eb473.jpg",
                        "all_ages": "1",
                        "normalized_name": "6144b80eab53cfbdd787facfa69b24dd5c2eb473_ss_6144b80eab53cfbdd787facfa69b24dd5c2eb473.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701440,
                        "id": 1,
                        "filename": "438713a5a601f912da694638bce38ec378997b87/ss_438713a5a601f912da694638bce38ec378997b87.jpg",
                        "all_ages": "1",
                        "normalized_name": "438713a5a601f912da694638bce38ec378997b87_ss_438713a5a601f912da694638bce38ec378997b87.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2701440/434595734/4bdad3e359827751fa9643ab8ae439c5aaa1667e/1769149600/microtrailer.webm?t=1770306979",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "2701660": {
                "name": "DRAGON QUEST III HD-2D Remake",
                "url_name": "DRAGON_QUEST_III_HD2D_Remake",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701660/capsule_231x87.jpg?t=1785184720",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701660/header_292x136.jpg?t=1785184720",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2701660/capsule_616x353.jpg?t=1785184720",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2701660,
                        "id": 2,
                        "filename": "ss_521b3bc526f705ab9727667209097e6e0a8780f8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_521b3bc526f705ab9727667209097e6e0a8780f8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701660,
                        "id": 1,
                        "filename": "ss_01b76fe1eccbd2bfb27759c9413b0577e89afdb6.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_01b76fe1eccbd2bfb27759c9413b0577e89afdb6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701660,
                        "id": 0,
                        "filename": "ss_6a3f03791fade14a9a7a6abd022b31d4b28ff7cb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_6a3f03791fade14a9a7a6abd022b31d4b28ff7cb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2701660,
                        "id": 3,
                        "filename": "ss_2864b8a4a84e3d9669bf6c5961107521d3899d15.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2864b8a4a84e3d9669bf6c5961107521d3899d15.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2701660/779765/a9d3500f8827ed0a7112528030f775fbb92d557d/1750818992/microtrailer.webm?t=1731603393",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459947
                ]
            },
            "2781620": {
                "name": "Risk of Rain 2: Alloyed Collective",
                "url_name": "Risk_of_Rain_2_Alloyed_Collective",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"974\" data-bundlediscount=\"0\" data-discount=\"35\"><div class=\"discount_pct\" aria-hidden=\"true\">-35%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">14,99€</div><div class=\"discount_final_price\">9,74€</div></div><span class=\"discount_aria_label\">35% off. 14,99€ normally, discounted to 9,74€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2781620/182e8dfd04fd1c8ab5693d1defebf4647cd261ed/capsule_231x87.jpg?t=1763508164",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2781620/bc21dbd883483c2d2bc440ca2e89f091f43914be/header.jpg?t=1763508164",
                "os_windows": true,
                "dlc": true,
                "dlc_for_app": "632360",
                "screenshots": [
                    {
                        "appid": 2781620,
                        "id": 2,
                        "filename": "88d3f28d69678db0b9fdf25d38958b84ec04adc1/ss_88d3f28d69678db0b9fdf25d38958b84ec04adc1.jpg",
                        "all_ages": "1",
                        "normalized_name": "88d3f28d69678db0b9fdf25d38958b84ec04adc1_ss_88d3f28d69678db0b9fdf25d38958b84ec04adc1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2781620,
                        "id": 3,
                        "filename": "b80863954432ba080b54da79b61ddf10f1443f9d/ss_b80863954432ba080b54da79b61ddf10f1443f9d.jpg",
                        "all_ages": "1",
                        "normalized_name": "b80863954432ba080b54da79b61ddf10f1443f9d_ss_b80863954432ba080b54da79b61ddf10f1443f9d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2781620,
                        "id": 4,
                        "filename": "578de2e64cced8b605333ab658d5bb2a1e89b0d2/ss_578de2e64cced8b605333ab658d5bb2a1e89b0d2.jpg",
                        "all_ages": "1",
                        "normalized_name": "578de2e64cced8b605333ab658d5bb2a1e89b0d2_ss_578de2e64cced8b605333ab658d5bb2a1e89b0d2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2781620,
                        "id": 1,
                        "filename": "0b10ee1ae5a9a58f545b90f18112b00873153c06/ss_0b10ee1ae5a9a58f545b90f18112b00873153c06.jpg",
                        "all_ages": "1",
                        "normalized_name": "0b10ee1ae5a9a58f545b90f18112b00873153c06_ss_0b10ee1ae5a9a58f545b90f18112b00873153c06.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2781620/1622349359/0540d5a005a2de4cf6c761e345bca12be1fb6210/1763504754/microtrailer.webm?t=1763508155",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    2428135,
                    45106745
                ]
            },
            "2788160": {
                "name": "Sakura Bunny Girls 2",
                "url_name": "Sakura_Bunny_Girls_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2788160/e3726890d37b131b0e1433164cd0948df6cb8d47/capsule_231x87.jpg?t=1748277672",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2788160/00d4284a56ea3937f846e666c78bd9cb55a5b03c/header_292x136.jpg?t=1748277672",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2788160/80c4c3c522684b71ec1db2a2845db6e9f57c55a5/capsule_616x353.jpg?t=1748277672",
                "os_windows": true,
                "os_linux": true,
                "screenshots": [
                    {
                        "appid": 2788160,
                        "id": 0,
                        "filename": "b36a89d6076cc2fbbb7dd39460daf1931dc7abf6/ss_b36a89d6076cc2fbbb7dd39460daf1931dc7abf6.jpg",
                        "all_ages": "1",
                        "normalized_name": "b36a89d6076cc2fbbb7dd39460daf1931dc7abf6_ss_b36a89d6076cc2fbbb7dd39460daf1931dc7abf6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2788160,
                        "id": 3,
                        "filename": "779048d0c805ed2e1c10af1d0e71c4a3f7d42ba5/ss_779048d0c805ed2e1c10af1d0e71c4a3f7d42ba5.jpg",
                        "all_ages": "1",
                        "normalized_name": "779048d0c805ed2e1c10af1d0e71c4a3f7d42ba5_ss_779048d0c805ed2e1c10af1d0e71c4a3f7d42ba5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2788160,
                        "id": 1,
                        "filename": "6d9bc0d589d64574a891f311b7bab14734fb8a05/ss_6d9bc0d589d64574a891f311b7bab14734fb8a05.jpg",
                        "all_ages": "1",
                        "normalized_name": "6d9bc0d589d64574a891f311b7bab14734fb8a05_ss_6d9bc0d589d64574a891f311b7bab14734fb8a05.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2788160,
                        "id": 2,
                        "filename": "a69255afbcf24f50fa8c291e3a86902fcf141dc3/ss_a69255afbcf24f50fa8c291e3a86902fcf141dc3.jpg",
                        "all_ages": "1",
                        "normalized_name": "a69255afbcf24f50fa8c291e3a86902fcf141dc3_ss_a69255afbcf24f50fa8c291e3a86902fcf141dc3.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2788160/877205/1843e5eccfce237d926a5e91e05e3dbc739c091e/1750819979/microtrailer.webm?t=1747410559",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    8132109
                ]
            },
            "2807960": {
                "name": "Battlefield™ 6",
                "url_name": "Battlefield_6",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2807960/c12d12ce3c7d217398d3fcad77427bfc9d57c570/header_292x136.jpg?t=1790375732",
                "tags": [
                    "Multiplayer",
                    "FPS",
                    "Military",
                    "Singleplayer",
                    "Shooter"
                ],
                "tagids": [
                    3859,
                    1663,
                    4168,
                    4182,
                    1774,
                    19,
                    1678,
                    5673,
                    3993,
                    176981,
                    4175,
                    1708,
                    3965,
                    5363,
                    1775,
                    4667,
                    1685,
                    7926,
                    4166,
                    3810
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2807960/92359619c2aa832e3423cebb27a5f921b1a30a67/capsule_616x353_alt_assets_23.jpg?t=1790375732",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2807960/876749856/0d4ecdb8563497074150e91df10e5f095fc7ac60/1784732416/microtrailer.webm?t=1784734565",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    36140373,
                    36135791
                ]
            },
            "2833580": {
                "name": "BRAVELY DEFAULT FLYING FAIRY HD Remaster",
                "url_name": "BRAVELY_DEFAULT_FLYING_FAIRY_HD_Remaster",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2833580/96cb5968be9de64661027f45411cad361e46fc33/capsule_231x87.jpg?t=1788836542",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2833580/560d12106258dde9bc4ac258cbe8e71d540eb8f5/header_292x136.jpg?t=1788836542",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2833580/fea9e154b0fbb440b58b353ff5be7bf734620b1a/capsule_616x353.jpg?t=1788836542",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2833580,
                        "id": 3,
                        "filename": "c0f1a5179182b14f6b599dc594be64b8097ef78a/ss_c0f1a5179182b14f6b599dc594be64b8097ef78a.jpg",
                        "all_ages": "1",
                        "normalized_name": "c0f1a5179182b14f6b599dc594be64b8097ef78a_ss_c0f1a5179182b14f6b599dc594be64b8097ef78a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2833580,
                        "id": 2,
                        "filename": "70be422641ff158919eabe047d724762f25f3668/ss_70be422641ff158919eabe047d724762f25f3668.jpg",
                        "all_ages": "1",
                        "normalized_name": "70be422641ff158919eabe047d724762f25f3668_ss_70be422641ff158919eabe047d724762f25f3668.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2833580,
                        "id": 0,
                        "filename": "65c4adb2ad3355d25ba8a5574e895a60fe471e08/ss_65c4adb2ad3355d25ba8a5574e895a60fe471e08.jpg",
                        "all_ages": "1",
                        "normalized_name": "65c4adb2ad3355d25ba8a5574e895a60fe471e08_ss_65c4adb2ad3355d25ba8a5574e895a60fe471e08.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2833580,
                        "id": 1,
                        "filename": "131369b0918078fc95905f729053885702eb4ca1/ss_131369b0918078fc95905f729053885702eb4ca1.jpg",
                        "all_ages": "1",
                        "normalized_name": "131369b0918078fc95905f729053885702eb4ca1_ss_131369b0918078fc95905f729053885702eb4ca1.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2833580/1483706383/d23c46e889705cc93614b89ebdd19af05e404a08/1770957240/microtrailer.webm?t=1773334807",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "2844850": {
                "name": "FANTASIAN Neo Dimension",
                "url_name": "FANTASIAN_Neo_Dimension",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2844850/capsule_231x87.jpg?t=1751340059",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2844850/header_292x136.jpg?t=1751340059",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2844850/capsule_616x353.jpg?t=1751340059",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2844850,
                        "id": 1,
                        "filename": "ss_ba44efd33068f9c44918d6c2f23b71cdea2c88af.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ba44efd33068f9c44918d6c2f23b71cdea2c88af.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2844850,
                        "id": 3,
                        "filename": "ss_d4d2a864fd7664291f49922c8ad3688c8d80e422.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_d4d2a864fd7664291f49922c8ad3688c8d80e422.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2844850,
                        "id": 0,
                        "filename": "ss_83f55c0ee31990a723c22dbdeead5bf8b3ae3f63.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_83f55c0ee31990a723c22dbdeead5bf8b3ae3f63.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2844850,
                        "id": 2,
                        "filename": "ss_f6eaaccb61be5abb3b9d3e1b92b26eaa8263208d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_f6eaaccb61be5abb3b9d3e1b92b26eaa8263208d.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2844850/794546/01f61895872186c3cae5ef87aed46f59c43cb5a7/1750820629/microtrailer.webm?t=1733456217",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "2852190": {
                "name": "Monster Hunter Stories 3: Twisted Reflection",
                "url_name": "Monster_Hunter_Stories_3_Twisted_Reflection",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2852190/0e9136c2f42fa130b6742b9929267b7188dce255/capsule_231x87.jpg?t=1790900261",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2852190/de3717096a093d7bf9ab504563621bc17e37ccf4/header_292x136.jpg?t=1790900261",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2852190/c5c532b7e5638247d184b4d42259e1c2166ca26c/capsule_616x353.jpg?t=1790900261",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2852190,
                        "id": 3,
                        "filename": "555b1bd374b30c777747ff81fda6f7fbe991517a/ss_555b1bd374b30c777747ff81fda6f7fbe991517a.jpg",
                        "all_ages": "1",
                        "normalized_name": "555b1bd374b30c777747ff81fda6f7fbe991517a_ss_555b1bd374b30c777747ff81fda6f7fbe991517a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2852190,
                        "id": 2,
                        "filename": "c53ab3c8569ed41f6cb7fcecd3c4262173f94769/ss_c53ab3c8569ed41f6cb7fcecd3c4262173f94769.jpg",
                        "all_ages": "1",
                        "normalized_name": "c53ab3c8569ed41f6cb7fcecd3c4262173f94769_ss_c53ab3c8569ed41f6cb7fcecd3c4262173f94769.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2852190,
                        "id": 0,
                        "filename": "22f24ca0e8bea75ba7a2bddb9cb23f77faf607de/ss_22f24ca0e8bea75ba7a2bddb9cb23f77faf607de.jpg",
                        "all_ages": "1",
                        "normalized_name": "22f24ca0e8bea75ba7a2bddb9cb23f77faf607de_ss_22f24ca0e8bea75ba7a2bddb9cb23f77faf607de.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2852190,
                        "id": 1,
                        "filename": "02569c39d7ea1d7f5e68af1809e176b99f3d0ae6/ss_02569c39d7ea1d7f5e68af1809e176b99f3d0ae6.jpg",
                        "all_ages": "1",
                        "normalized_name": "02569c39d7ea1d7f5e68af1809e176b99f3d0ae6_ss_02569c39d7ea1d7f5e68af1809e176b99f3d0ae6.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2852190/2101242175/b325c2c1226f70a62ab0744b208a8b3ef2268c35/1773381978/microtrailer.webm?t=1773387772",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264,
                    34827959
                ]
            },
            "2893570": {
                "name": "DRAGON QUEST I &amp; II HD-2D Remake",
                "url_name": "DRAGON_QUEST_I__II_HD2D_Remake",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2893570/5223489b1b3f4a4ab04e01699394021e147fdfcf/capsule_231x87.jpg?t=1773044632",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2893570/035bf8ec4e6bd65ebea782063b1157e526533740/header_292x136.jpg?t=1773044632",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2893570/7318f0b8665fbbda03ef0c9dbee6c490e0af41d9/capsule_616x353.jpg?t=1773044632",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2893570,
                        "id": 3,
                        "filename": "9155996c69e986f02c9d93668bcf57ebe7ea0fad/ss_9155996c69e986f02c9d93668bcf57ebe7ea0fad.jpg",
                        "all_ages": "1",
                        "normalized_name": "9155996c69e986f02c9d93668bcf57ebe7ea0fad_ss_9155996c69e986f02c9d93668bcf57ebe7ea0fad.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2893570,
                        "id": 2,
                        "filename": "f001285af551dfa2f7495d8f2232c6cb0b2fa424/ss_f001285af551dfa2f7495d8f2232c6cb0b2fa424.jpg",
                        "all_ages": "1",
                        "normalized_name": "f001285af551dfa2f7495d8f2232c6cb0b2fa424_ss_f001285af551dfa2f7495d8f2232c6cb0b2fa424.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2893570,
                        "id": 1,
                        "filename": "6fb386fd0fbfa9ff5dab40fa584206b4643894b7/ss_6fb386fd0fbfa9ff5dab40fa584206b4643894b7.jpg",
                        "all_ages": "1",
                        "normalized_name": "6fb386fd0fbfa9ff5dab40fa584206b4643894b7_ss_6fb386fd0fbfa9ff5dab40fa584206b4643894b7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2893570,
                        "id": 0,
                        "filename": "bcc7e908b0dcef5ebf7c76d9a63f5e80db569a3e/ss_bcc7e908b0dcef5ebf7c76d9a63f5e80db569a3e.jpg",
                        "all_ages": "1",
                        "normalized_name": "bcc7e908b0dcef5ebf7c76d9a63f5e80db569a3e_ss_bcc7e908b0dcef5ebf7c76d9a63f5e80db569a3e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/2893570/1400788715/561d3fe8423a339a842ac808de729c8ccf5bd9a6/1761044243/microtrailer.webm?t=1761238832",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459947
                ]
            },
            "2909400": {
                "name": "FINAL FANTASY VII REBIRTH",
                "url_name": "FINAL_FANTASY_VII_REBIRTH",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2909400/61fda2e598f865ba6e985830661b98f3167e4ccc/capsule_231x87.jpg?t=1789446799",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2909400/64a1006a85342c7d3e4b1e1b8e562fee2dc86578/header_292x136.jpg?t=1789446799",
                "tags": [
                    "RPG",
                    "Action",
                    "Adventure",
                    "JRPG",
                    "Open World"
                ],
                "tagids": [
                    122,
                    19,
                    21,
                    4434,
                    1695,
                    4182,
                    4231,
                    10695,
                    1742,
                    4106,
                    4777,
                    1697,
                    4145,
                    1684,
                    4166,
                    4175,
                    5608,
                    4057,
                    4085,
                    1756
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2909400/c4e617a13d511a72b2787c91e0e08fbe57c99191/capsule_616x353.jpg?t=1789446799",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2909400,
                        "id": 1,
                        "filename": "ss_7c389d8ed52b6bd2350a3bc9866ac45c919fb2e9.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_7c389d8ed52b6bd2350a3bc9866ac45c919fb2e9.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2909400,
                        "id": 0,
                        "filename": "ss_7a83a64967a06edbf0d43821153a0188471d596a.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_7a83a64967a06edbf0d43821153a0188471d596a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2909400,
                        "id": 3,
                        "filename": "ss_45513682d4c2e77b2a89e7bea00ec2851c110116.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_45513682d4c2e77b2a89e7bea00ec2851c110116.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2909400,
                        "id": 2,
                        "filename": "ss_5540aef3258019f77559ca77ef29ba893b61010f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5540aef3258019f77559ca77ef29ba893b61010f.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2909400/817019/6024b25bee44bb45cef9c7f5f6ce5398a84a7b23/1750821378/microtrailer.webm?t=1737642828",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459938
                ]
            },
            "2928600": {
                "name": "Demon Slayer -Kimetsu no Yaiba- The Hinokami Chronicles 2",
                "url_name": "Demon_Slayer_Kimetsu_no_Yaiba_The_Hinokami_Chronicles_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2928600/b50db5f9f322a8b4d99e0f524e7e9f99b06f0a44/capsule_231x87.jpg?t=1779926556",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2928600/f8a7d046233fb84b20fc546c98b8e2d3f3439033/header_292x136.jpg?t=1779926556",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2928600/da7e7a7d803a554609cd1cc5822e770c0d2385a8/capsule_616x353.jpg?t=1779926556",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2928600,
                        "id": 4,
                        "filename": "ss_33771efd2355a708c11578e621f8c3f1c32a5326.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_33771efd2355a708c11578e621f8c3f1c32a5326.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2928600,
                        "id": 3,
                        "filename": "ss_ad41674c90dc638a02ff3a0d82ad69f64cf4af1f.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ad41674c90dc638a02ff3a0d82ad69f64cf4af1f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2928600,
                        "id": 0,
                        "filename": "ss_65bda7a462256287baf41fe28c42268ad2e385cb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_65bda7a462256287baf41fe28c42268ad2e385cb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2928600,
                        "id": 2,
                        "filename": "ss_3fa9a6fbfa3a6370b7fd1b861b1fa6f0e25096d6.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3fa9a6fbfa3a6370b7fd1b861b1fa6f0e25096d6.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2928600/901488506/ee25d42f51186df3e206cfcdd474c4644e37d355/1754420396/microtrailer.webm?t=1754445223",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32528477
                ]
            },
            "2951690": {
                "name": "Sonic Rumble Party",
                "url_name": "Sonic_Rumble_Party",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2951690/78c09f1d6e0fb0081016e3ea52aaec1eb9de5b68/capsule_231x87.jpg?t=1787628064",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2951690/b5b043746584be58c2064bfa23dd1569529c4153/header_292x136.jpg?t=1787628064",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2951690/ac8b0fcfca852cc4f2ad24f2428d44f91c66f74b/capsule_616x353.jpg?t=1787628064",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2951690,
                        "id": 2,
                        "filename": "7e527de9362929da33b425571f867f43fead64e4/ss_7e527de9362929da33b425571f867f43fead64e4.jpg",
                        "all_ages": "1",
                        "normalized_name": "7e527de9362929da33b425571f867f43fead64e4_ss_7e527de9362929da33b425571f867f43fead64e4.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2951690,
                        "id": 3,
                        "filename": "43a99d646a710f720ea3e01fd0d552d69e7484ca/ss_43a99d646a710f720ea3e01fd0d552d69e7484ca.jpg",
                        "all_ages": "1",
                        "normalized_name": "43a99d646a710f720ea3e01fd0d552d69e7484ca_ss_43a99d646a710f720ea3e01fd0d552d69e7484ca.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2951690,
                        "id": 1,
                        "filename": "a754313e0108b6683d082f36ac2080367d94eb4a/ss_a754313e0108b6683d082f36ac2080367d94eb4a.jpg",
                        "all_ages": "1",
                        "normalized_name": "a754313e0108b6683d082f36ac2080367d94eb4a_ss_a754313e0108b6683d082f36ac2080367d94eb4a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2951690,
                        "id": 0,
                        "filename": "5c50bebaa46a15a60364eaa74570b1f831897e13/ss_5c50bebaa46a15a60364eaa74570b1f831897e13.jpg",
                        "all_ages": "1",
                        "normalized_name": "5c50bebaa46a15a60364eaa74570b1f831897e13_ss_5c50bebaa46a15a60364eaa74570b1f831897e13.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2951690/839267855/e06f2d0ea9194da9360fc172a002c0c77491aea3/1773301855/microtrailer.webm?t=1773648040",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32528477
                ]
            },
            "2983300": {
                "name": "Spice Trade",
                "url_name": "Spice_Trade",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2983300/header_292x136.jpg?t=1791292059",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2983300/capsule_616x353.jpg?t=1791292059",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2983300,
                        "id": 1,
                        "filename": "d93f7aa5e746b41842937caf4f866b9e48f84166/ss_d93f7aa5e746b41842937caf4f866b9e48f84166.jpg",
                        "all_ages": "1",
                        "normalized_name": "d93f7aa5e746b41842937caf4f866b9e48f84166_ss_d93f7aa5e746b41842937caf4f866b9e48f84166.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2983300,
                        "id": 2,
                        "filename": "1cf390eaec943285142d4677da77941a9e6b2329/ss_1cf390eaec943285142d4677da77941a9e6b2329.jpg",
                        "all_ages": "1",
                        "normalized_name": "1cf390eaec943285142d4677da77941a9e6b2329_ss_1cf390eaec943285142d4677da77941a9e6b2329.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2983300,
                        "id": 3,
                        "filename": "918fe7be956f1238bf7d6500543548b4c37729d2/ss_918fe7be956f1238bf7d6500543548b4c37729d2.jpg",
                        "all_ages": "1",
                        "normalized_name": "918fe7be956f1238bf7d6500543548b4c37729d2_ss_918fe7be956f1238bf7d6500543548b4c37729d2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2983300,
                        "id": 0,
                        "filename": "d0616d3e4ce1b00d771d4e262a18ae32d563d3ed/ss_d0616d3e4ce1b00d771d4e262a18ae32d563d3ed.jpg",
                        "all_ages": "1",
                        "normalized_name": "d0616d3e4ce1b00d771d4e262a18ae32d563d3ed_ss_d0616d3e4ce1b00d771d4e262a18ae32d563d3ed.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2983300/443428866/7ea080e585a0f67d3ed5890c7c08bce5c4a3681f/1753255690/microtrailer.webm?t=1753256494",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44399090
                ]
            },
            "2988580": {
                "name": "Yakuza 0 Director's Cut",
                "url_name": "Yakuza_0_Directors_Cut",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"2499\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">24,99€</div></div><span class=\"discount_aria_label\">50% off. 49,99€ normally, discounted to 24,99€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2988580/f5180652b2e44152ab1ad4f1cdc3efef1b3cec85/capsule_231x87.jpg?t=1783041339",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2988580/aaceda0f5c16fce191e63f7342d07323e86a1156/header_292x136.jpg?t=1783041339",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2988580/cd4801db60e667d95798120cc4e6e513695beeef/capsule_616x353.jpg?t=1783041339",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 2988580,
                        "id": 1,
                        "filename": "623571304e3b2acc62e0c0d64fd5748b139afdb6/ss_623571304e3b2acc62e0c0d64fd5748b139afdb6.jpg",
                        "all_ages": "1",
                        "normalized_name": "623571304e3b2acc62e0c0d64fd5748b139afdb6_ss_623571304e3b2acc62e0c0d64fd5748b139afdb6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2988580,
                        "id": 3,
                        "filename": "b92821648eddca5730924df55d73f502972bb021/ss_b92821648eddca5730924df55d73f502972bb021.jpg",
                        "all_ages": "1",
                        "normalized_name": "b92821648eddca5730924df55d73f502972bb021_ss_b92821648eddca5730924df55d73f502972bb021.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2988580,
                        "id": 2,
                        "filename": "96730b7510e8f42e3fa60f6d899abbcf349758f2/ss_96730b7510e8f42e3fa60f6d899abbcf349758f2.jpg",
                        "all_ages": "1",
                        "normalized_name": "96730b7510e8f42e3fa60f6d899abbcf349758f2_ss_96730b7510e8f42e3fa60f6d899abbcf349758f2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 2988580,
                        "id": 0,
                        "filename": "003a62cdb4153ecaa10875b54fc9a971d81ae3e1/ss_003a62cdb4153ecaa10875b54fc9a971d81ae3e1.jpg",
                        "all_ages": "1",
                        "normalized_name": "003a62cdb4153ecaa10875b54fc9a971d81ae3e1_ss_003a62cdb4153ecaa10875b54fc9a971d81ae3e1.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/2988580/1937401429/a342e0b4001e4b586b1c24d2770f34256d985760/1764825515/microtrailer.webm?t=1765213233",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3014320": {
                "name": "OCTOPATH TRAVELER 0",
                "url_name": "OCTOPATH_TRAVELER_0",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3014320/67b817b83633861c6330061838917bcc07be9852/capsule_231x87.jpg?t=1779854659",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3014320/64e57769c968124451e35898eae64217f99bd9c4/header_292x136.jpg?t=1779854659",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3014320/9f0279652ac70173cd9d171f423ef83706aff2f4/capsule_616x353.jpg?t=1779854659",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3014320,
                        "id": 1,
                        "filename": "ee821bbdd8209b68d20c625f8c6d7b46edf2f4d6/ss_ee821bbdd8209b68d20c625f8c6d7b46edf2f4d6.jpg",
                        "all_ages": "1",
                        "normalized_name": "ee821bbdd8209b68d20c625f8c6d7b46edf2f4d6_ss_ee821bbdd8209b68d20c625f8c6d7b46edf2f4d6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3014320,
                        "id": 0,
                        "filename": "b09372df2c53ca10574bdd3f0e04b8dacb4472b5/ss_b09372df2c53ca10574bdd3f0e04b8dacb4472b5.jpg",
                        "all_ages": "1",
                        "normalized_name": "b09372df2c53ca10574bdd3f0e04b8dacb4472b5_ss_b09372df2c53ca10574bdd3f0e04b8dacb4472b5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3014320,
                        "id": 3,
                        "filename": "b80341755a2e70c08f14c76366f2fc642c6c50f8/ss_b80341755a2e70c08f14c76366f2fc642c6c50f8.jpg",
                        "all_ages": "1",
                        "normalized_name": "b80341755a2e70c08f14c76366f2fc642c6c50f8_ss_b80341755a2e70c08f14c76366f2fc642c6c50f8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3014320,
                        "id": 2,
                        "filename": "de17bfbb3ef959e635cfe30a38e9372e78695f4d/ss_de17bfbb3ef959e635cfe30a38e9372e78695f4d.jpg",
                        "all_ages": "1",
                        "normalized_name": "de17bfbb3ef959e635cfe30a38e9372e78695f4d_ss_de17bfbb3ef959e635cfe30a38e9372e78695f4d.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3014320/734462553/02b1ff191bfd7139801b55ce75f281169c08621e/1753472066/microtrailer.webm?t=1753977573",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    1012195,
                    45721462
                ]
            },
            "3017860": {
                "name": "DOOM: The Dark Ages",
                "url_name": "DOOM_The_Dark_Ages",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"4999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3017860/4b39d554fb3b3a48ff02e2f05bba7186a58052ce/capsule_231x87.jpg?t=1789406231",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3017860/header_292x136.jpg?t=1789406231",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3017860/83434b237ecb9fd536c1cb9f3fd5dfb93515c67f/capsule_616x353.jpg?t=1789406231",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3017860,
                        "id": 3,
                        "filename": "ss_18de5ba08a6468e26bdc7a991fb00d3383e36d0c.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_18de5ba08a6468e26bdc7a991fb00d3383e36d0c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 1,
                        "filename": "ss_bbb5ead71b9321c6ba9bfc8941917136f9961fdb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_bbb5ead71b9321c6ba9bfc8941917136f9961fdb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 0,
                        "filename": "ss_ba66d42e3d1ea78e5b085682484210b390eb9ccc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ba66d42e3d1ea78e5b085682484210b390eb9ccc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 2,
                        "filename": "ss_3c894cfd44c1c12a539d2dbcb93cbecfbdbbb383.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3c894cfd44c1c12a539d2dbcb93cbecfbdbbb383.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3017860/200174705/846ed8b6482082a599f63b3d144c1a5332a902e8/1780926396/microtrailer.webm?t=1780927881",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33028765,
                    35501448
                ]
            },
            "3046600": {
                "name": "Onimusha 2: Samurai's Destiny",
                "url_name": "Onimusha_2_Samurais_Destiny",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3046600/af42a3d8a847854dc1fe3c161f798f6050fe4547/capsule_231x87.jpg?t=1763712388",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3046600/header_292x136.jpg?t=1763712388",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3046600/c1c72a64e2b591869e473635d6e2841e45d65778/capsule_616x353.jpg?t=1763712388",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3046600,
                        "id": 0,
                        "filename": "ss_07f71229cdd8c32c002efb3d004050ccfd23d5bd.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_07f71229cdd8c32c002efb3d004050ccfd23d5bd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3046600,
                        "id": 2,
                        "filename": "ss_1e8d782990b2539bdafb2d86c296b81fa232b85e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_1e8d782990b2539bdafb2d86c296b81fa232b85e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3046600,
                        "id": 4,
                        "filename": "ss_52b01ad91251bf91683d75f84062b7cb0f3229cc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_52b01ad91251bf91683d75f84062b7cb0f3229cc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3046600,
                        "id": 6,
                        "filename": "ss_12be20a70e977b6e7c4f3125832bbe5ecd242520.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_12be20a70e977b6e7c4f3125832bbe5ecd242520.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3046600/332197203/99fbaa3e55ee1ce8a1d26aef1e756ea540d571ae/1750823167/microtrailer.webm?t=1747972705",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    45494619
                ]
            },
            "3061570": {
                "name": "Persona5: The Phantom X",
                "url_name": "Persona5_The_Phantom_X",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061570/09c0360a8bc6abb44793fe4a8ecad95f5f645c08/capsule_231x87_alt_assets_4.jpg?t=1790928862",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061570/3f8f4447553c7107942053a4ad99e4c45a1bb212/header_292x136_alt_assets_4.jpg?t=1790928862",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061570/72d049d8aec7ae3340d966457fc863e647611633/capsule_616x353_alt_assets_4.jpg?t=1790928862",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3061570,
                        "id": 3,
                        "filename": "f2c724fc1833e41d3e54719b03c98130d4a72b31/ss_f2c724fc1833e41d3e54719b03c98130d4a72b31.jpg",
                        "all_ages": "1",
                        "normalized_name": "f2c724fc1833e41d3e54719b03c98130d4a72b31_ss_f2c724fc1833e41d3e54719b03c98130d4a72b31.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061570,
                        "id": 1,
                        "filename": "839628fd350cdbe711e56baddb192fffbf928f4e/ss_839628fd350cdbe711e56baddb192fffbf928f4e.jpg",
                        "all_ages": "1",
                        "normalized_name": "839628fd350cdbe711e56baddb192fffbf928f4e_ss_839628fd350cdbe711e56baddb192fffbf928f4e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061570,
                        "id": 2,
                        "filename": "ca7184eb63200ee64c7d0d55ad7022c969d939b1/ss_ca7184eb63200ee64c7d0d55ad7022c969d939b1.jpg",
                        "all_ages": "1",
                        "normalized_name": "ca7184eb63200ee64c7d0d55ad7022c969d939b1_ss_ca7184eb63200ee64c7d0d55ad7022c969d939b1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061570,
                        "id": 0,
                        "filename": "8bb7bb086c2456446ebfeb26aeb6ed23464fd6ea/ss_8bb7bb086c2456446ebfeb26aeb6ed23464fd6ea.jpg",
                        "all_ages": "1",
                        "normalized_name": "8bb7bb086c2456446ebfeb26aeb6ed23464fd6ea_ss_8bb7bb086c2456446ebfeb26aeb6ed23464fd6ea.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3061570/615426578/217b0b6541fb2fc716adc6216847414bc303ad81/1750971596/microtrailer.webm?t=1747373879",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    37895402,
                    32528477
                ]
            },
            "3061810": {
                "name": "Like a Dragon: Pirate Yakuza in Hawaii",
                "url_name": "Like_a_Dragon_Pirate_Yakuza_in_Hawaii",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"75\"><div class=\"discount_pct\" aria-hidden=\"true\">-75%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">59,99€</div><div class=\"discount_final_price\">14,99€</div></div><span class=\"discount_aria_label\">75% off. 59,99€ normally, discounted to 14,99€</span></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061810/99ff0f2acf35c829ffea33c2c463beae64999b3a/capsule_231x87.jpg?t=1781258528",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061810/header_292x136.jpg?t=1781258528",
                "tags": [
                    "Action",
                    "Adventure",
                    "Pirates",
                    "RPG",
                    "Naval Combat"
                ],
                "tagids": [
                    19,
                    21,
                    1681,
                    122,
                    4994,
                    1646,
                    4231,
                    4136,
                    1697,
                    4434,
                    4747,
                    4106,
                    1684,
                    3834,
                    4191,
                    4145,
                    6910,
                    13577,
                    4608,
                    1695
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3061810/7028c5abc388a2376e0a19aca1e2362821b2ef62/capsule_616x353.jpg?t=1781258528",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3061810,
                        "id": 6,
                        "filename": "ss_a7adf234b639821c89318b29b8ba9252819c73e8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_a7adf234b639821c89318b29b8ba9252819c73e8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061810,
                        "id": 4,
                        "filename": "ss_8352ef639c0c52b316547ef16a825f06c0b91e39.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8352ef639c0c52b316547ef16a825f06c0b91e39.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061810,
                        "id": 0,
                        "filename": "ss_499b45a4b23d3a0be4db580b438abf79a65ef3c0.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_499b45a4b23d3a0be4db580b438abf79a65ef3c0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3061810,
                        "id": 3,
                        "filename": "ss_5a7eb0f6f7ca7048630528f5715563147340c2a6.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_5a7eb0f6f7ca7048630528f5715563147340c2a6.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3061810/819530/d6a9be1f8a14bd1780da5fd8053ffd329cf451bb/1750823312/microtrailer.webm?t=1739284133",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3062040": {
                "name": "Hot Rod Mayhem",
                "url_name": "Hot_Rod_Mayhem",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1950\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,50€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3062040/header_292x136.jpg?t=1791563230",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3062040/9472ceccc43695bff38ecd9464e022284260e71f/capsule_616x353.jpg?t=1791563230",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3062040,
                        "id": 1,
                        "filename": "ss_8c2624c303dacd9289812864df62c4e62708cfb7.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8c2624c303dacd9289812864df62c4e62708cfb7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3062040,
                        "id": 3,
                        "filename": "ss_a4356b9da758d369cc86cf40eb328e1e8ed64144.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_a4356b9da758d369cc86cf40eb328e1e8ed64144.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3062040,
                        "id": 2,
                        "filename": "ss_609e221056d72cf591e907350823ddccacf42e73.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_609e221056d72cf591e907350823ddccacf42e73.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3062040,
                        "id": 0,
                        "filename": "ss_2d13d9807303694703ed6b5bfa0ce08ed6f54058.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2d13d9807303694703ed6b5bfa0ce08ed6f54058.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3062040/1479974961/528b6ac70733cffaaec89e25b7da16d7e01f2109/1753361944/microtrailer.webm?t=1753363421",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    45594706
                ]
            },
            "3065800": {
                "name": "Marathon",
                "url_name": "Marathon",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"2399\" data-bundlediscount=\"0\" data-discount=\"40\"><div class=\"discount_pct\" aria-hidden=\"true\">-40%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">23,99€</div></div><span class=\"discount_aria_label\">40% off. 39,99€ normally, discounted to 23,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3065800/ffd23760ec97b7d9915c69bed729b1d416a5a7b1/capsule_231x87.jpg?t=1786061300",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3065800/c3093fec19fed6eb0750a87261c53743a5757827/header_292x136.jpg?t=1786061300",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3065800/14feee66aaae7536289672601ac176364dd2ffa1/capsule_616x353.jpg?t=1786061300",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3065800,
                        "id": 2,
                        "filename": "0e2c92f7cdf26d06c793101b26efb572ac8b3102/ss_0e2c92f7cdf26d06c793101b26efb572ac8b3102.jpg",
                        "all_ages": "1",
                        "normalized_name": "0e2c92f7cdf26d06c793101b26efb572ac8b3102_ss_0e2c92f7cdf26d06c793101b26efb572ac8b3102.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3065800,
                        "id": 0,
                        "filename": "8d6f12e089ef10ea63ce7dedb75225bc94670480/ss_8d6f12e089ef10ea63ce7dedb75225bc94670480.jpg",
                        "all_ages": "1",
                        "normalized_name": "8d6f12e089ef10ea63ce7dedb75225bc94670480_ss_8d6f12e089ef10ea63ce7dedb75225bc94670480.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3065800,
                        "id": 3,
                        "filename": "2c6cd7296eea42d71cf6ca061adf3853393b3a13/ss_2c6cd7296eea42d71cf6ca061adf3853393b3a13.jpg",
                        "all_ages": "1",
                        "normalized_name": "2c6cd7296eea42d71cf6ca061adf3853393b3a13_ss_2c6cd7296eea42d71cf6ca061adf3853393b3a13.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3065800,
                        "id": 1,
                        "filename": "43cd320382cb63d6eba654d6fd47d4faf76dac89/ss_43cd320382cb63d6eba654d6fd47d4faf76dac89.jpg",
                        "all_ages": "1",
                        "normalized_name": "43cd320382cb63d6eba654d6fd47d4faf76dac89_ss_43cd320382cb63d6eba654d6fd47d4faf76dac89.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3065800/39848270/0263eb6e0e30bb0fcb72e13b2340c26c951d942c/1786057215/microtrailer.webm?t=1786061281",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    42567202
                ]
            },
            "3077030": {
                "name": "Desktop Pets",
                "url_name": "Desktop_Pets",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3077030/header_292x136.jpg?t=1722796455",
                "tags": [
                    "Casual",
                    "Life Sim",
                    "Sandbox",
                    "2D Platformer",
                    "Time Management"
                ],
                "tagids": [
                    597,
                    10235,
                    3810,
                    5379,
                    16689,
                    3871,
                    6815,
                    4726,
                    4305,
                    12472,
                    4136,
                    17894,
                    4004,
                    4166,
                    3968,
                    113,
                    4182,
                    6426
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3077030/capsule_616x353.jpg?t=1722796455",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3077030/725694/7b0a9624f1860c3566ccd4706d871feb35086dab/1750972910/microtrailer.webm?t=1721149881",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "3098890": {
                "name": "World Crafter TD",
                "url_name": "World_Crafter_TD",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1479\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,79€</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3098890/header_292x136.jpg?t=1791112167",
                "tags": [
                    "Open World Survival Craft",
                    "Tower Defense",
                    "Crafting",
                    "Resource Management",
                    "Base Building"
                ],
                "tagids": [
                    1100689,
                    1645,
                    1702,
                    8945,
                    7332,
                    21,
                    255534,
                    3834,
                    1662,
                    1695,
                    599,
                    87918,
                    9,
                    3814,
                    597,
                    4106,
                    4182,
                    492,
                    1697,
                    3810
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3098890/capsule_616x353.jpg?t=1791112167",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3098890/723711/9fc88d4e25ed354d9f5df5623c4053efe4c932c8/1750974666/microtrailer.webm?t=1720703463",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    41707212
                ]
            },
            "3112260": {
                "name": " Virtua Fighter 5 R.E.V.O. World Stage",
                "url_name": "_Virtua_Fighter_5_REVO_World_Stage",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">19,99€</div><div class=\"discount_final_price\">9,99€</div></div><span class=\"discount_aria_label\">50% off. 19,99€ normally, discounted to 9,99€</span></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3112260/26ef867c539479649b9fcc9217d3f7521d59dc02/capsule_231x87.jpg?t=1781263170",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3112260/9501a2ea86226e8620f07dd889e1c365e2d32e66/header_292x136.jpg?t=1781263170",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3112260/2de7740d3ff342daf5199b89a9df604a000ceefb/capsule_616x353.jpg?t=1781263170",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3112260,
                        "id": 2,
                        "filename": "ss_b8854174b3cc234e5bc8ec49573ee8b5ca1b018e.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_b8854174b3cc234e5bc8ec49573ee8b5ca1b018e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3112260,
                        "id": 1,
                        "filename": "ss_2e8cd29e74239fe87dded592f9238a337410cb0d.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_2e8cd29e74239fe87dded592f9238a337410cb0d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3112260,
                        "id": 3,
                        "filename": "ss_66ed24c38e69d3364e96b68fd86cd943a24db064.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_66ed24c38e69d3364e96b68fd86cd943a24db064.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3112260,
                        "id": 0,
                        "filename": "ss_a608b35e9d7f9b613d0078e2b280b4600538a8af.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_a608b35e9d7f9b613d0078e2b280b4600538a8af.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3112260/83921958/1c639d44db5ab44d8c1b6c8cd184ce30bbf53211/1761728334/microtrailer.webm?t=1761750253",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3167020": {
                "name": "Escape From Duckov",
                "url_name": "Escape_From_Duckov",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1259\" data-bundlediscount=\"0\" data-discount=\"30\"><div class=\"discount_pct\" aria-hidden=\"true\">-30%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">17,99€</div><div class=\"discount_final_price\">12,59€</div></div><span class=\"discount_aria_label\">30% off. 17,99€ normally, discounted to 12,59€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3167020/header_292x136.jpg?t=1788419722",
                "tags": [
                    "Adventure",
                    "Action",
                    "Extraction Shooter",
                    "Looter Shooter",
                    "Top-Down Shooter"
                ],
                "tagids": [
                    21,
                    19,
                    1199779,
                    353880,
                    4637,
                    1774,
                    3834,
                    3814,
                    1662,
                    7332,
                    4726,
                    4791,
                    4562,
                    5765,
                    4136,
                    4106,
                    122,
                    3959,
                    42804,
                    492
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3167020/13a4a283a281d40eb1227eca39a6cdcf0e8f5d6d/capsule_616x353.jpg?t=1788419722",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3167020/816661/9ec7a46766b3979bf8e3f5acc57c63cba7f5fd26/1750877034/microtrailer.webm?t=1737539162",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33416861
                ]
            },
            "3169520": {
                "name": "Warhammer 40,000: Space Marine - Master Crafted Edition",
                "url_name": "Warhammer_40000_Space_Marine__Master_Crafted_Edition",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"75\"><div class=\"discount_pct\" aria-hidden=\"true\">-75%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">9,99€</div></div><span class=\"discount_aria_label\">75% off. 39,99€ normally, discounted to 9,99€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3169520/23c3ae2552da16619de68219f1b84be4d3efc317/capsule_231x87.jpg?t=1783505814",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3169520/02f0f25e1fb2d909a2a6d394057b3b2a5518cf45/header_292x136.jpg?t=1783505814",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3169520/909a3252dd7afe5b07a9cdb6809c79b77d4bcebf/capsule_616x353.jpg?t=1783505814",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3169520,
                        "id": 0,
                        "filename": "663d924870e506d33455f57eb984c97c06e298bb/ss_663d924870e506d33455f57eb984c97c06e298bb.jpg",
                        "all_ages": "1",
                        "normalized_name": "663d924870e506d33455f57eb984c97c06e298bb_ss_663d924870e506d33455f57eb984c97c06e298bb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3169520,
                        "id": 3,
                        "filename": "43e55ae631d48ccb69280b1d453a6794039fdfc5/ss_43e55ae631d48ccb69280b1d453a6794039fdfc5.jpg",
                        "all_ages": "1",
                        "normalized_name": "43e55ae631d48ccb69280b1d453a6794039fdfc5_ss_43e55ae631d48ccb69280b1d453a6794039fdfc5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3169520,
                        "id": 2,
                        "filename": "1db93324a791fdebc3f88186eaaad4c791dfa68b/ss_1db93324a791fdebc3f88186eaaad4c791dfa68b.jpg",
                        "all_ages": "1",
                        "normalized_name": "1db93324a791fdebc3f88186eaaad4c791dfa68b_ss_1db93324a791fdebc3f88186eaaad4c791dfa68b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3169520,
                        "id": 5,
                        "filename": "8ca6b3a276d8e044a341118f6cb38f9e116e1d8c/ss_8ca6b3a276d8e044a341118f6cb38f9e116e1d8c.jpg",
                        "all_ages": "1",
                        "normalized_name": "8ca6b3a276d8e044a341118f6cb38f9e116e1d8c_ss_8ca6b3a276d8e044a341118f6cb38f9e116e1d8c.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3169520/877740/43b89afef37bee4381874b90aa1d28d5c9370427/1750824366/microtrailer.webm?t=1747933187",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    32528477
                ]
            },
            "3218710": {
                "name": "Everlusting Life",
                "url_name": "Everlusting_Life",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [
                    1,
                    3,
                    4,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3218710/d30e062b0937a5cc787b42ff2a6b901ae84b23c4/header_292x136_alt_assets_2.jpg?t=1791566902",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3218710/72204668f65de37e2ea0d20e161e5f8b10f39462/capsule_616x353_alt_assets_2.jpg?t=1791566902",
                "os_windows": true,
                "os_macos": true,
                "screenshots": [
                    {
                        "appid": 3218710,
                        "id": 1,
                        "filename": "6f4fe72ced88da873c7870a81848b0ddaafb77fc/ss_6f4fe72ced88da873c7870a81848b0ddaafb77fc.jpg",
                        "all_ages": "1",
                        "normalized_name": "6f4fe72ced88da873c7870a81848b0ddaafb77fc_ss_6f4fe72ced88da873c7870a81848b0ddaafb77fc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3218710,
                        "id": 4,
                        "filename": "6069f3e9abaf742980de77ac2e5567af7d8e9d6c/ss_6069f3e9abaf742980de77ac2e5567af7d8e9d6c.jpg",
                        "all_ages": "1",
                        "normalized_name": "6069f3e9abaf742980de77ac2e5567af7d8e9d6c_ss_6069f3e9abaf742980de77ac2e5567af7d8e9d6c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3218710,
                        "id": 3,
                        "filename": "f8986f3ee77fabb12fc4e29e7ad082540dc48d78/ss_f8986f3ee77fabb12fc4e29e7ad082540dc48d78.jpg",
                        "all_ages": "1",
                        "normalized_name": "f8986f3ee77fabb12fc4e29e7ad082540dc48d78_ss_f8986f3ee77fabb12fc4e29e7ad082540dc48d78.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3218710,
                        "id": 5,
                        "filename": "c977b09ba09dcbe3107686f0b9d1e61dc62bd19a/ss_c977b09ba09dcbe3107686f0b9d1e61dc62bd19a.jpg",
                        "all_ages": "1",
                        "normalized_name": "c977b09ba09dcbe3107686f0b9d1e61dc62bd19a_ss_c977b09ba09dcbe3107686f0b9d1e61dc62bd19a.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    45260689
                ]
            },
            "3240220": {
                "name": "Grand Theft Auto V Enhanced",
                "url_name": "Grand_Theft_Auto_V_Enhanced",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"1979\" data-bundlediscount=\"0\" data-discount=\"56\"><div class=\"discount_pct\" aria-hidden=\"true\">-56%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">44,99€</div><div class=\"discount_final_price\">19,79€</div></div><span class=\"discount_aria_label\">56% off. 44,99€ normally, discounted to 19,79€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240220/a318bd9affe8eee32984b18794b273c256e9b2d6/capsule_231x87.jpg?t=1781187782",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240220/header_292x136.jpg?t=1781187782",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240220/4c8d7ce5142a528bdac68c093bd1bcc720e2baee/capsule_616x353.jpg?t=1781187782",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3240220,
                        "id": 5,
                        "filename": "60690d0fdbd022ab1527ba6d080d42c1812a0f39/ss_60690d0fdbd022ab1527ba6d080d42c1812a0f39.jpg",
                        "all_ages": "1",
                        "normalized_name": "60690d0fdbd022ab1527ba6d080d42c1812a0f39_ss_60690d0fdbd022ab1527ba6d080d42c1812a0f39.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240220,
                        "id": 3,
                        "filename": "6959cc5d64cce82cb68a27457cfa46fb4d50f897/ss_6959cc5d64cce82cb68a27457cfa46fb4d50f897.jpg",
                        "all_ages": "1",
                        "normalized_name": "6959cc5d64cce82cb68a27457cfa46fb4d50f897_ss_6959cc5d64cce82cb68a27457cfa46fb4d50f897.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240220,
                        "id": 0,
                        "filename": "d61184a98c1cf2db2b08b2999c04b0519e3615bb/ss_d61184a98c1cf2db2b08b2999c04b0519e3615bb.jpg",
                        "all_ages": "1",
                        "normalized_name": "d61184a98c1cf2db2b08b2999c04b0519e3615bb_ss_d61184a98c1cf2db2b08b2999c04b0519e3615bb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240220,
                        "id": 7,
                        "filename": "808b550269f898e227dae2c64b5e026f90da85f9/ss_808b550269f898e227dae2c64b5e026f90da85f9.jpg",
                        "all_ages": "1",
                        "normalized_name": "808b550269f898e227dae2c64b5e026f90da85f9_ss_808b550269f898e227dae2c64b5e026f90da85f9.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3240220/478153532/b74a7322cbaece3aac7ef4f5a07d498d92d1633b/1765478654/microtrailer.webm?t=1765479639",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    1541443
                ]
            },
            "3240500": {
                "name": "Sakura Isekai Adventure 3",
                "url_name": "Sakura_Isekai_Adventure_3",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240500/f82f26b43b1404580440027e4427a57c29d4da88/capsule_231x87.jpg?t=1785780253",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240500/header_292x136.jpg?t=1785780253",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3240500/83b668bdf14164e6daea8ef87efc0253cabd64d8/capsule_616x353.jpg?t=1785780253",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "screenshots": [
                    {
                        "appid": 3240500,
                        "id": 0,
                        "filename": "ss_38256ceff2cecb2a6ba7c3f018f1276f998acb05.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_38256ceff2cecb2a6ba7c3f018f1276f998acb05.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240500,
                        "id": 3,
                        "filename": "ss_74296c781ec50f31866c215fa5b7eb1035fc7520.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_74296c781ec50f31866c215fa5b7eb1035fc7520.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240500,
                        "id": 2,
                        "filename": "ss_de4d54f4e1302546fec8043842c3a8989e0ebb70.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_de4d54f4e1302546fec8043842c3a8989e0ebb70.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3240500,
                        "id": 1,
                        "filename": "ss_e4c19bcd22881dd216cfc0765e2ee43c5a0626fc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_e4c19bcd22881dd216cfc0765e2ee43c5a0626fc.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3240500/784640/22b635e9c1e4489915fc151d322df6e053f468b1/1750883743/microtrailer.webm?t=1738412171",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    8132109
                ]
            },
            "3280350": {
                "name": "DEATH STRANDING 2: ON THE BEACH",
                "url_name": "DEATH_STRANDING_2_ON_THE_BEACH",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"7999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">79,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3280350/6e07f61e2585bae97d2406d45666a7ee70543792/capsule_231x87.jpg?t=1774022345",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3280350/6270c77b0729e2df0a17d660286eeddfd9169386/header_292x136.jpg?t=1774022345",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3280350/4c0873ac29806d09215f16371dfde866bcd4caf1/capsule_616x353.jpg?t=1774022345",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3280350,
                        "id": 0,
                        "filename": "702c9ed8dc25f26be07539cd5cfb9f08046d210a/ss_702c9ed8dc25f26be07539cd5cfb9f08046d210a.jpg",
                        "all_ages": "1",
                        "normalized_name": "702c9ed8dc25f26be07539cd5cfb9f08046d210a_ss_702c9ed8dc25f26be07539cd5cfb9f08046d210a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3280350,
                        "id": 1,
                        "filename": "9732214efafbe68e6618806556cd448578217a04/ss_9732214efafbe68e6618806556cd448578217a04.jpg",
                        "all_ages": "1",
                        "normalized_name": "9732214efafbe68e6618806556cd448578217a04_ss_9732214efafbe68e6618806556cd448578217a04.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3280350,
                        "id": 3,
                        "filename": "f8c42434fe7d51fdb3f039ca06a99f5f18518a31/ss_f8c42434fe7d51fdb3f039ca06a99f5f18518a31.jpg",
                        "all_ages": "1",
                        "normalized_name": "f8c42434fe7d51fdb3f039ca06a99f5f18518a31_ss_f8c42434fe7d51fdb3f039ca06a99f5f18518a31.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3280350,
                        "id": 2,
                        "filename": "1a78ae746ca46713e3c2cb2e5c4f197fea72fe50/ss_1a78ae746ca46713e3c2cb2e5c4f197fea72fe50.jpg",
                        "all_ages": "1",
                        "normalized_name": "1a78ae746ca46713e3c2cb2e5c4f197fea72fe50_ss_1a78ae746ca46713e3c2cb2e5c4f197fea72fe50.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3280350/268802671/82382a7dc1240988a7faed880f0c90290e98061b/1773334709/microtrailer.webm?t=1773930519",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    40425349
                ]
            },
            "3286930": {
                "name": "Heretic + Hexen",
                "url_name": "Heretic__Hexen",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3286930/de32324207e4200d10d717f9e9cf877c1eb897e3/capsule_231x87.jpg?t=1756918167",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3286930/af11a57f074bf3f1b901bb96f9ea519a0928c80c/header_292x136.jpg?t=1756918167",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3286930/a0b0d3447b8101ee6aa75c72fd9fd8c918df7470/capsule_616x353.jpg?t=1756918167",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3286930,
                        "id": 0,
                        "filename": "866ca2f68a655d0f07b3a3cc300475fd97782697/ss_866ca2f68a655d0f07b3a3cc300475fd97782697.jpg",
                        "all_ages": "1",
                        "normalized_name": "866ca2f68a655d0f07b3a3cc300475fd97782697_ss_866ca2f68a655d0f07b3a3cc300475fd97782697.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3286930,
                        "id": 3,
                        "filename": "750ee603a1e8bec0e1cb8ac56b8d6424de9adc35/ss_750ee603a1e8bec0e1cb8ac56b8d6424de9adc35.jpg",
                        "all_ages": "1",
                        "normalized_name": "750ee603a1e8bec0e1cb8ac56b8d6424de9adc35_ss_750ee603a1e8bec0e1cb8ac56b8d6424de9adc35.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3286930,
                        "id": 2,
                        "filename": "977fe39be34400dd9e5f737b882236a6cd10e8b1/ss_977fe39be34400dd9e5f737b882236a6cd10e8b1.jpg",
                        "all_ages": "1",
                        "normalized_name": "977fe39be34400dd9e5f737b882236a6cd10e8b1_ss_977fe39be34400dd9e5f737b882236a6cd10e8b1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3286930,
                        "id": 1,
                        "filename": "61fb408030d93916a2cfdeafd6be7ac2defea6aa/ss_61fb408030d93916a2cfdeafd6be7ac2defea6aa.jpg",
                        "all_ages": "1",
                        "normalized_name": "61fb408030d93916a2cfdeafd6be7ac2defea6aa_ss_61fb408030d93916a2cfdeafd6be7ac2defea6aa.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3286930/754400607/7632227e2fdf32816f567731852b7ab60479ab19/1754330515/microtrailer.webm?t=1754589669",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33028765
                ]
            },
            "3315530": {
                "name": "Crusader Kings III: All Under Heaven",
                "url_name": "Crusader_Kings_III_All_Under_Heaven",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2249\" data-bundlediscount=\"0\" data-discount=\"25\"><div class=\"discount_pct\" aria-hidden=\"true\">-25%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">29,99€</div><div class=\"discount_final_price\">22,49€</div></div><span class=\"discount_aria_label\">25% off. 29,99€ normally, discounted to 22,49€</span></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3315530/97173999bef0c97515cdf157b80c0660c6653bc0/capsule_231x87.jpg?t=1768904480",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3315530/e64322e3ee5b9221a7e15b2667098f7f93077b04/header.jpg?t=1768904480",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1158310",
                "screenshots": [
                    {
                        "appid": 3315530,
                        "id": 3,
                        "filename": "d77837567193560cd58ebc4e1ef88109f478e139/ss_d77837567193560cd58ebc4e1ef88109f478e139.jpg",
                        "all_ages": "1",
                        "normalized_name": "d77837567193560cd58ebc4e1ef88109f478e139_ss_d77837567193560cd58ebc4e1ef88109f478e139.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3315530,
                        "id": 1,
                        "filename": "ef01cb2cc81371f6fdb4cb017a4462f4beae0143/ss_ef01cb2cc81371f6fdb4cb017a4462f4beae0143.jpg",
                        "all_ages": "1",
                        "normalized_name": "ef01cb2cc81371f6fdb4cb017a4462f4beae0143_ss_ef01cb2cc81371f6fdb4cb017a4462f4beae0143.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3315530,
                        "id": 2,
                        "filename": "33fde9f895627c687942565c35684b9495f81a4c/ss_33fde9f895627c687942565c35684b9495f81a4c.jpg",
                        "all_ages": "1",
                        "normalized_name": "33fde9f895627c687942565c35684b9495f81a4c_ss_33fde9f895627c687942565c35684b9495f81a4c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3315530,
                        "id": 0,
                        "filename": "d253cfaa7a3367d4cec085f915e5e3f7390e2e5e/ss_d253cfaa7a3367d4cec085f915e5e3f7390e2e5e.jpg",
                        "all_ages": "1",
                        "normalized_name": "d253cfaa7a3367d4cec085f915e5e3f7390e2e5e_ss_d253cfaa7a3367d4cec085f915e5e3f7390e2e5e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3315530/1813365133/b6397c5eb80a9b55961a0d9769082888f13d2504/1761573251/microtrailer.webm?t=1761670385",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    6859167,
                    36592959
                ]
            },
            "3351240": {
                "name": "DOOM: The Dark Ages Digital Artbook and Soundtrack",
                "url_name": "DOOM_The_Dark_Ages_Digital_Artbook_and_Soundtrack",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3351240/3aad678b48f106088bac0131a238bc5c7c8d77cf/capsule_231x87.jpg?t=1790181050",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3351240/1dcb7d3235478b3879663867e802c692a386203e/header_292x136.jpg?t=1790181050",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3351240/bb9403ef571f478dc8f4945ab1fc9c26747365b2/capsule_616x353.jpg?t=1790181050",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3017860,
                        "id": 2,
                        "filename": "ss_3c894cfd44c1c12a539d2dbcb93cbecfbdbbb383.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_3c894cfd44c1c12a539d2dbcb93cbecfbdbbb383.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 1,
                        "filename": "ss_bbb5ead71b9321c6ba9bfc8941917136f9961fdb.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_bbb5ead71b9321c6ba9bfc8941917136f9961fdb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 3,
                        "filename": "ss_18de5ba08a6468e26bdc7a991fb00d3383e36d0c.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_18de5ba08a6468e26bdc7a991fb00d3383e36d0c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3017860,
                        "id": 0,
                        "filename": "ss_ba66d42e3d1ea78e5b085682484210b390eb9ccc.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_ba66d42e3d1ea78e5b085682484210b390eb9ccc.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33028765
                ]
            },
            "3357650": {
                "name": "PRAGMATA",
                "url_name": "PRAGMATA",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3357650/3e7cf55cf72a980ac94cf45d4212e8f0cb566f7f/capsule_231x87.jpg?t=1791454600",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3357650/e32e168b25ed68a0cf6264c220c07e96c2abfb56/header_292x136.jpg?t=1791454600",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3357650/341da3fa5338fad44ae87b2d14edfe6be80ff4c3/capsule_616x353.jpg?t=1791454600",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3357650,
                        "id": 3,
                        "filename": "8913ab7128c72ddd1b407c274e9615b2f6e658a2/ss_8913ab7128c72ddd1b407c274e9615b2f6e658a2.jpg",
                        "all_ages": "1",
                        "normalized_name": "8913ab7128c72ddd1b407c274e9615b2f6e658a2_ss_8913ab7128c72ddd1b407c274e9615b2f6e658a2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3357650,
                        "id": 0,
                        "filename": "9699288b90d0aad320e998f107b59edd27e9ea61/ss_9699288b90d0aad320e998f107b59edd27e9ea61.jpg",
                        "all_ages": "1",
                        "normalized_name": "9699288b90d0aad320e998f107b59edd27e9ea61_ss_9699288b90d0aad320e998f107b59edd27e9ea61.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3357650,
                        "id": 2,
                        "filename": "26773713a2435c8edc2eac5e7eb234324b3b002f/ss_26773713a2435c8edc2eac5e7eb234324b3b002f.jpg",
                        "all_ages": "1",
                        "normalized_name": "26773713a2435c8edc2eac5e7eb234324b3b002f_ss_26773713a2435c8edc2eac5e7eb234324b3b002f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3357650,
                        "id": 1,
                        "filename": "62486c0475c7bf1a14889d61a51ad24f09e5f044/ss_62486c0475c7bf1a14889d61a51ad24f09e5f044.jpg",
                        "all_ages": "1",
                        "normalized_name": "62486c0475c7bf1a14889d61a51ad24f09e5f044_ss_62486c0475c7bf1a14889d61a51ad24f09e5f044.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3357650/2143987014/b73c5aa6e04e04bf4247653f518d5969dd58a150/1777265632/microtrailer.webm?t=1777271467",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "3378960": {
                "name": "Lost Soul Aside™",
                "url_name": "Lost_Soul_Aside",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3378960/cb3e526e4e026191d35ea4125a1e09bb2d4e8253/capsule_231x87.jpg?t=1756465896",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3378960/header_292x136.jpg?t=1756465896",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3378960/f139f50dd878ca94171cd4c6e6ab79b29b3c097e/capsule_616x353.jpg?t=1756465896",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3378960,
                        "id": 2,
                        "filename": "ss_8b129b2fdaa9186a7a5230de29f9b69167072997.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_8b129b2fdaa9186a7a5230de29f9b69167072997.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3378960,
                        "id": 3,
                        "filename": "ss_d938efdcf3f977f0ca6a422340915992e2892fe0.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_d938efdcf3f977f0ca6a422340915992e2892fe0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3378960,
                        "id": 0,
                        "filename": "ss_81f66d9aea777dd2ff35aab97ce6718c7d88a662.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_81f66d9aea777dd2ff35aab97ce6718c7d88a662.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3378960,
                        "id": 1,
                        "filename": "ss_1d52b0eb04bc0fd516d220986d50c2b5a0b4cab8.jpg",
                        "all_ages": "1",
                        "normalized_name": "ss_1d52b0eb04bc0fd516d220986d50c2b5a0b4cab8.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3378960/1198906115/b0142a37fad7a878c251ac8780422faee4659744/1756394919/microtrailer.webm?t=1756451829",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    40425349
                ]
            },
            "3419430": {
                "name": "Bongo Cat",
                "url_name": "Bongo_Cat",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3419430/2e6c93c020fe13d09d8120bb9164ed7cb58f00c5/header_292x136.jpg?t=1791309178",
                "tags": [
                    "Desktop Companion",
                    "Free to Play",
                    "Cats",
                    "Cute",
                    "Idler"
                ],
                "tagids": [
                    1320952,
                    113,
                    17894,
                    4726,
                    615955,
                    1674,
                    4747,
                    597,
                    3871,
                    560542,
                    4182,
                    1654,
                    492,
                    4195,
                    599,
                    3859,
                    4305,
                    8013,
                    4136,
                    128
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3419430/c155b57e01f013bc2cedad82bc67af295a09c212/capsule_616x353.jpg?t=1791309178",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3419430/901230020/e9d67ccd1939d39314a999cbff28c88521f8efd5/1755094841/microtrailer.webm?t=1755156314",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    45040150
                ]
            },
            "3450960": {
                "name": "Total War: WARHAMMER III - Aislinn – Tides of Torment",
                "url_name": "Total_War_WARHAMMER_III__Aislinn__Tides_of_Torment",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"602\" data-bundlediscount=\"0\" data-discount=\"33\"><div class=\"discount_pct\" aria-hidden=\"true\">-33%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">8,99€</div><div class=\"discount_final_price\">6,02€</div></div><span class=\"discount_aria_label\">33% off. 8,99€ normally, discounted to 6,02€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3450960/b4803e89d1673f4ff02cfa75bcbec2eb25c810f5/capsule_231x87.jpg?t=1764867540",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3450960/12f84d057ba14abf152d1b47013b243092ea88ce/header.jpg?t=1764867540",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "dlc": true,
                "dlc_for_app": "1142710",
                "screenshots": [
                    {
                        "appid": 3450960,
                        "id": 3,
                        "filename": "16382772b89300e54aa00f7ee429a1e9a4f9ee80/ss_16382772b89300e54aa00f7ee429a1e9a4f9ee80.jpg",
                        "all_ages": "",
                        "normalized_name": "16382772b89300e54aa00f7ee429a1e9a4f9ee80_ss_16382772b89300e54aa00f7ee429a1e9a4f9ee80.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3450960,
                        "id": 1,
                        "filename": "4966f50c34fc6b4273776c7446ec83a7e543690b/ss_4966f50c34fc6b4273776c7446ec83a7e543690b.jpg",
                        "all_ages": "",
                        "normalized_name": "4966f50c34fc6b4273776c7446ec83a7e543690b_ss_4966f50c34fc6b4273776c7446ec83a7e543690b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3450960,
                        "id": 2,
                        "filename": "5ba7938543006ecd2bff5f7a7979b25e1adcdd45/ss_5ba7938543006ecd2bff5f7a7979b25e1adcdd45.jpg",
                        "all_ages": "",
                        "normalized_name": "5ba7938543006ecd2bff5f7a7979b25e1adcdd45_ss_5ba7938543006ecd2bff5f7a7979b25e1adcdd45.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3450960,
                        "id": 0,
                        "filename": "77c1479cd54d4e2077325ce793c5ba8e50cafb58/ss_77c1479cd54d4e2077325ce793c5ba8e50cafb58.jpg",
                        "all_ages": "",
                        "normalized_name": "77c1479cd54d4e2077325ce793c5ba8e50cafb58_ss_77c1479cd54d4e2077325ce793c5ba8e50cafb58.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32528477,
                    32991376
                ]
            },
            "3482260": {
                "name": "GTA+",
                "url_name": "GTA",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"799\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">7,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3482260/a11f6a0a28ea1f90fc85af33d9e09e9e26839213/capsule_231x87.jpg?t=1750178120",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3482260/1db70969458bb1e4373ee9c8069d085454c7deb6/header_292x136.jpg?t=1750178120",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3482260/7cbd1df314256d7f685e362f0dd9285e01977719/capsule_616x353.jpg?t=1750178120",
                "os_windows": true,
                "screenshots": [],
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1541443
                ]
            },
            "3483510": {
                "name": "The Adventures of Elliot: The Millennium Tales",
                "url_name": "The_Adventures_of_Elliot_The_Millennium_Tales",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3483510/85a9954203b9e5379de65adf99bfa846e7cbb242/capsule_231x87.jpg?t=1789463096",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3483510/3c96b19255b69aa9b2e131dda3e19d622b0d6562/header_292x136.jpg?t=1789463096",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3483510/0d5cbb1d81642a256b5a690d5c27b57cdd7891d4/capsule_616x353.jpg?t=1789463096",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3483510,
                        "id": 1,
                        "filename": "c96d55e8795fd8fa6660d3ec820722f6935230c0/ss_c96d55e8795fd8fa6660d3ec820722f6935230c0.jpg",
                        "all_ages": "1",
                        "normalized_name": "c96d55e8795fd8fa6660d3ec820722f6935230c0_ss_c96d55e8795fd8fa6660d3ec820722f6935230c0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3483510,
                        "id": 0,
                        "filename": "07a2f6af05397ab6917494b94007cf3f2c252084/ss_07a2f6af05397ab6917494b94007cf3f2c252084.jpg",
                        "all_ages": "1",
                        "normalized_name": "07a2f6af05397ab6917494b94007cf3f2c252084_ss_07a2f6af05397ab6917494b94007cf3f2c252084.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3483510,
                        "id": 3,
                        "filename": "0663edd28f78a3d201271b38002913e99ecf2c6b/ss_0663edd28f78a3d201271b38002913e99ecf2c6b.jpg",
                        "all_ages": "1",
                        "normalized_name": "0663edd28f78a3d201271b38002913e99ecf2c6b_ss_0663edd28f78a3d201271b38002913e99ecf2c6b.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3483510,
                        "id": 2,
                        "filename": "11f68422cda602ab64f5b47cddc147ac72cb6890/ss_11f68422cda602ab64f5b47cddc147ac72cb6890.jpg",
                        "all_ages": "1",
                        "normalized_name": "11f68422cda602ab64f5b47cddc147ac72cb6890_ss_11f68422cda602ab64f5b47cddc147ac72cb6890.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3483510/632943268/ab5efa5d538a2c90f09927047b2df6199cf5e9d6/1780277626/microtrailer.webm?t=1781798240",
                "has_live_broadcast": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195
                ]
            },
            "3500390": {
                "name": "Mega Man Star Force Legacy Collection",
                "url_name": "Mega_Man_Star_Force_Legacy_Collection",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"3999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">39,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3500390/14d87fcb87d8447dcd8b5999bfdf37c0814dcdba/capsule_231x87.jpg?t=1788912796",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3500390/81670785247923be3f05dad43452f84c6ec974ea/header_292x136.jpg?t=1788912796",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3500390/8a5baa09d9f22bc63fea849a7349d16130c41d52/capsule_616x353.jpg?t=1788912796",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3500390,
                        "id": 3,
                        "filename": "5b85695f561535a8a398ee736e037554789b9eb0/ss_5b85695f561535a8a398ee736e037554789b9eb0.jpg",
                        "all_ages": "1",
                        "normalized_name": "5b85695f561535a8a398ee736e037554789b9eb0_ss_5b85695f561535a8a398ee736e037554789b9eb0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3500390,
                        "id": 1,
                        "filename": "b300a944231679c21cb5269d97e3589ee46f8e4e/ss_b300a944231679c21cb5269d97e3589ee46f8e4e.jpg",
                        "all_ages": "1",
                        "normalized_name": "b300a944231679c21cb5269d97e3589ee46f8e4e_ss_b300a944231679c21cb5269d97e3589ee46f8e4e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3500390,
                        "id": 2,
                        "filename": "7f31ccf790a33d6e82d81d8c1c53053fd43d0ada/ss_7f31ccf790a33d6e82d81d8c1c53053fd43d0ada.jpg",
                        "all_ages": "1",
                        "normalized_name": "7f31ccf790a33d6e82d81d8c1c53053fd43d0ada_ss_7f31ccf790a33d6e82d81d8c1c53053fd43d0ada.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3500390,
                        "id": 0,
                        "filename": "376b58ae8221d8b4470b3ae2275e88a5b95bca01/ss_376b58ae8221d8b4470b3ae2275e88a5b95bca01.jpg",
                        "all_ages": "1",
                        "normalized_name": "376b58ae8221d8b4470b3ae2275e88a5b95bca01_ss_376b58ae8221d8b4470b3ae2275e88a5b95bca01.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3500390/221945301/204ebb8076e71df8729c3da19504a4a6ebede35d/1774313178/microtrailer.webm?t=1774584023",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264,
                    34827987
                ]
            },
            "3551340": {
                "name": "Football Manager 26",
                "url_name": "Football_Manager_26",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"5999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">59,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3551340/89a157ed8100b4c8fa49de9fda0b3a83aece1f5e/capsule_231x87.jpg?t=1781176251",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3551340/7d28b9aa8dcfcd96593d112736f58b4b1d3cc7a4/header_292x136.jpg?t=1781176251",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3551340/ad4c96b51296d9694ce4e8e2bb8c742030ba1cb6/capsule_616x353.jpg?t=1781176251",
                "os_windows": true,
                "os_macos": true,
                "screenshots": [
                    {
                        "appid": 3551340,
                        "id": 1,
                        "filename": "e38bb87786e442e3da9820f5139d7572d8dbe244/ss_e38bb87786e442e3da9820f5139d7572d8dbe244.jpg",
                        "all_ages": "1",
                        "normalized_name": "e38bb87786e442e3da9820f5139d7572d8dbe244_ss_e38bb87786e442e3da9820f5139d7572d8dbe244.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3551340,
                        "id": 0,
                        "filename": "f306d9f41c4a1a037ae6cecf4b105442fc1065fd/ss_f306d9f41c4a1a037ae6cecf4b105442fc1065fd.jpg",
                        "all_ages": "1",
                        "normalized_name": "f306d9f41c4a1a037ae6cecf4b105442fc1065fd_ss_f306d9f41c4a1a037ae6cecf4b105442fc1065fd.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3551340,
                        "id": 3,
                        "filename": "fa75547d1aa686774c07f54e45b159ff9b752b2e/ss_fa75547d1aa686774c07f54e45b159ff9b752b2e.jpg",
                        "all_ages": "1",
                        "normalized_name": "fa75547d1aa686774c07f54e45b159ff9b752b2e_ss_fa75547d1aa686774c07f54e45b159ff9b752b2e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3551340,
                        "id": 2,
                        "filename": "52aaa51b9b4519b05dd11234135091638e193ae7/ss_52aaa51b9b4519b05dd11234135091638e193ae7.jpg",
                        "all_ages": "1",
                        "normalized_name": "52aaa51b9b4519b05dd11234135091638e193ae7_ss_52aaa51b9b4519b05dd11234135091638e193ae7.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3551340/938496864/f1352f15142ca70dfa718772dba03e3e5a8bfeb6/1779888189/microtrailer.webm?t=1779890234",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32528477
                ]
            },
            "3699940": {
                "name": "Sakura Succubus 10",
                "url_name": "Sakura_Succubus_10",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3699940/12343eab3974d39fab709442f6adb8c7cef3a36d/capsule_231x87.jpg?t=1770055337",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3699940/8a9f9abee447854b36cf603ca3d2f5842a5ee41d/header_292x136.jpg?t=1770055337",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3699940/c98e8c7fdf010f91d54fa08be17e42f9a6fccf27/capsule_616x353.jpg?t=1770055337",
                "os_windows": true,
                "os_macos": true,
                "os_linux": true,
                "screenshots": [
                    {
                        "appid": 3699940,
                        "id": 0,
                        "filename": "2c13a9a7a332d0c0df5d9d11d75b44c74abb3253/ss_2c13a9a7a332d0c0df5d9d11d75b44c74abb3253.jpg",
                        "all_ages": "1",
                        "normalized_name": "2c13a9a7a332d0c0df5d9d11d75b44c74abb3253_ss_2c13a9a7a332d0c0df5d9d11d75b44c74abb3253.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3699940,
                        "id": 1,
                        "filename": "6094723a3594684691f856087e218bfc53097823/ss_6094723a3594684691f856087e218bfc53097823.jpg",
                        "all_ages": "1",
                        "normalized_name": "6094723a3594684691f856087e218bfc53097823_ss_6094723a3594684691f856087e218bfc53097823.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3699940,
                        "id": 3,
                        "filename": "f609c795cc1700db33120818be430238d360aad5/ss_f609c795cc1700db33120818be430238d360aad5.jpg",
                        "all_ages": "1",
                        "normalized_name": "f609c795cc1700db33120818be430238d360aad5_ss_f609c795cc1700db33120818be430238d360aad5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3699940,
                        "id": 4,
                        "filename": "20ae130a3591e135b85edb899d20454395688167/ss_20ae130a3591e135b85edb899d20454395688167.jpg",
                        "all_ages": "1",
                        "normalized_name": "20ae130a3591e135b85edb899d20454395688167_ss_20ae130a3591e135b85edb899d20454395688167.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3699940/532373410/6a6ae49382186cfa4c57964aa97d30f1cf240320/1763852795/microtrailer.webm?t=1768487973",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    8132109
                ]
            },
            "3717330": {
                "name": "Yakuza Kiwami",
                "url_name": "Yakuza_Kiwami",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"199\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">1,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717330/435c187b30f2adac3e6565d3c927910c0587c4de/capsule_231x87.jpg?t=1784876186",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717330/07bf98df23eb154febbf878a79ff02b915b6cc43/header_292x136.jpg?t=1784876186",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717330/afcac448bb5f508b7e75b8eff7cb8b9431dd721a/capsule_616x353.jpg?t=1784876186",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3717330,
                        "id": 2,
                        "filename": "84a81bf7397a6c9baa8e898afa9c51510291fb24/ss_84a81bf7397a6c9baa8e898afa9c51510291fb24.jpg",
                        "all_ages": "1",
                        "normalized_name": "84a81bf7397a6c9baa8e898afa9c51510291fb24_ss_84a81bf7397a6c9baa8e898afa9c51510291fb24.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717330,
                        "id": 3,
                        "filename": "de558c224b73496d63c9e4d4db454590807db642/ss_de558c224b73496d63c9e4d4db454590807db642.jpg",
                        "all_ages": "1",
                        "normalized_name": "de558c224b73496d63c9e4d4db454590807db642_ss_de558c224b73496d63c9e4d4db454590807db642.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717330,
                        "id": 1,
                        "filename": "a3fe61e383ec2686c1df138fd10ccec4d341f11e/ss_a3fe61e383ec2686c1df138fd10ccec4d341f11e.jpg",
                        "all_ages": "1",
                        "normalized_name": "a3fe61e383ec2686c1df138fd10ccec4d341f11e_ss_a3fe61e383ec2686c1df138fd10ccec4d341f11e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717330,
                        "id": 0,
                        "filename": "149c196db11c34987d6573d8e9980240d7695ca4/ss_149c196db11c34987d6573d8e9980240d7695ca4.jpg",
                        "all_ages": "1",
                        "normalized_name": "149c196db11c34987d6573d8e9980240d7695ca4_ss_149c196db11c34987d6573d8e9980240d7695ca4.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3717330/876811368/0181ca7a2e78b36d50b73b4bf31ea3d7fe7ce49a/1761755118/microtrailer.webm?t=1765479631",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3717340": {
                "name": "Yakuza Kiwami 2",
                "url_name": "Yakuza_Kiwami_2",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">19,99€</div><div class=\"discount_final_price\">9,99€</div></div><span class=\"discount_aria_label\">50% off. 19,99€ normally, discounted to 9,99€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717340/78a7982f2c48b89ef00024fe4fb7134e5e4a4e03/capsule_231x87.jpg?t=1781258352",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717340/894621031b664c828e8114c42934a098e38d182b/header_292x136.jpg?t=1781258352",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3717340/e92c1041d8697ea3eec7a3aafe60246bce742e7d/capsule_616x353.jpg?t=1781258352",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3717340,
                        "id": 1,
                        "filename": "28699a1eafbbb35499206a82591aeabb9b4a9509/ss_28699a1eafbbb35499206a82591aeabb9b4a9509.jpg",
                        "all_ages": "1",
                        "normalized_name": "28699a1eafbbb35499206a82591aeabb9b4a9509_ss_28699a1eafbbb35499206a82591aeabb9b4a9509.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717340,
                        "id": 3,
                        "filename": "e842716e214e9ea10e6e0179643e098820128f0d/ss_e842716e214e9ea10e6e0179643e098820128f0d.jpg",
                        "all_ages": "1",
                        "normalized_name": "e842716e214e9ea10e6e0179643e098820128f0d_ss_e842716e214e9ea10e6e0179643e098820128f0d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717340,
                        "id": 0,
                        "filename": "a495fd859c822e412c8b4338fc77b51f4a7b72d1/ss_a495fd859c822e412c8b4338fc77b51f4a7b72d1.jpg",
                        "all_ages": "1",
                        "normalized_name": "a495fd859c822e412c8b4338fc77b51f4a7b72d1_ss_a495fd859c822e412c8b4338fc77b51f4a7b72d1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3717340,
                        "id": 2,
                        "filename": "8a2c41b0c04b4b228d9d3280316f98dbe1f421d1/ss_8a2c41b0c04b4b228d9d3280316f98dbe1f421d1.jpg",
                        "all_ages": "1",
                        "normalized_name": "8a2c41b0c04b4b228d9d3280316f98dbe1f421d1_ss_8a2c41b0c04b4b228d9d3280316f98dbe1f421d1.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3717340/1972100077/236ab41e0bf4983708b6e7a09cb44e26b40235e6/1761755569/microtrailer.webm?t=1765479709",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3747730": {
                "name": "Legacy of Kain: Defiance Remastered",
                "url_name": "Legacy_of_Kain_Defiance_Remastered",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">24,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3747730/83687f8b1db69ad128d82176958b3617164aa91c/capsule_231x87.jpg?t=1776347758",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3747730/f0b68c0f6aa4adba527cf5635cf08d58464f9dcc/header_292x136.jpg?t=1776347758",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3747730/fb01a6a51ad5dea60703732e5b068a418fdc1832/capsule_616x353.jpg?t=1776347758",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3747730,
                        "id": 5,
                        "filename": "65cc5914e61fa51fdaa404c317420f12e8b206ea/ss_65cc5914e61fa51fdaa404c317420f12e8b206ea.jpg",
                        "all_ages": "1",
                        "normalized_name": "65cc5914e61fa51fdaa404c317420f12e8b206ea_ss_65cc5914e61fa51fdaa404c317420f12e8b206ea.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3747730,
                        "id": 4,
                        "filename": "a0bf13c71ed6b5cf98aad719fb783d43ba9a4fc2/ss_a0bf13c71ed6b5cf98aad719fb783d43ba9a4fc2.jpg",
                        "all_ages": "1",
                        "normalized_name": "a0bf13c71ed6b5cf98aad719fb783d43ba9a4fc2_ss_a0bf13c71ed6b5cf98aad719fb783d43ba9a4fc2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3747730,
                        "id": 3,
                        "filename": "6a844c74daf59bba7c249aa7d8b3e9163fd6e09d/ss_6a844c74daf59bba7c249aa7d8b3e9163fd6e09d.jpg",
                        "all_ages": "1",
                        "normalized_name": "6a844c74daf59bba7c249aa7d8b3e9163fd6e09d_ss_6a844c74daf59bba7c249aa7d8b3e9163fd6e09d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3747730,
                        "id": 2,
                        "filename": "fa68e983330a92180f50c6a0261b31a11f874ff6/ss_fa68e983330a92180f50c6a0261b31a11f874ff6.jpg",
                        "all_ages": "1",
                        "normalized_name": "fa68e983330a92180f50c6a0261b31a11f874ff6_ss_fa68e983330a92180f50c6a0261b31a11f874ff6.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3747730/1947777072/8a19cd5dcfc6aed44b1eb3724036e54f9e890c00/1772471807/microtrailer.webm?t=1772553545",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44339928,
                    45219484
                ]
            },
            "3764200": {
                "name": "Resident Evil Requiem",
                "url_name": "Resident_Evil_Requiem",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3764200/64f506b9b6210df6055136e7017f2082957e5b22/capsule_231x87.jpg?t=1779840172",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3764200/ce5437442768e38eb575f205ab9397d0264017b0/header_292x136.jpg?t=1779840172",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3764200/0731e32e73a1311c20a71199f4e4fd78ee9e9411/capsule_616x353.jpg?t=1779840172",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3764200,
                        "id": 3,
                        "filename": "bbe5c4e0ba4fc551d9389cf2411c2cefe413af1d/ss_bbe5c4e0ba4fc551d9389cf2411c2cefe413af1d.jpg",
                        "all_ages": "1",
                        "normalized_name": "bbe5c4e0ba4fc551d9389cf2411c2cefe413af1d_ss_bbe5c4e0ba4fc551d9389cf2411c2cefe413af1d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3764200,
                        "id": 1,
                        "filename": "4921eb5fb45f6b7a3b62195e47c6d7b4175935a8/ss_4921eb5fb45f6b7a3b62195e47c6d7b4175935a8.jpg",
                        "all_ages": "1",
                        "normalized_name": "4921eb5fb45f6b7a3b62195e47c6d7b4175935a8_ss_4921eb5fb45f6b7a3b62195e47c6d7b4175935a8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3764200,
                        "id": 2,
                        "filename": "e7b791b703759aebe774b813eb29a364008552b8/ss_e7b791b703759aebe774b813eb29a364008552b8.jpg",
                        "all_ages": "1",
                        "normalized_name": "e7b791b703759aebe774b813eb29a364008552b8_ss_e7b791b703759aebe774b813eb29a364008552b8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3764200,
                        "id": 0,
                        "filename": "08af4e9398b8e45152bfbedce3bc24d22e2c0990/ss_08af4e9398b8e45152bfbedce3bc24d22e2c0990.jpg",
                        "all_ages": "1",
                        "normalized_name": "08af4e9398b8e45152bfbedce3bc24d22e2c0990_ss_08af4e9398b8e45152bfbedce3bc24d22e2c0990.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3764200/1018322251/a8dba97a8b7e7b5c36567716d4ffa51a76fd6063/1771907896/microtrailer.webm?t=1772168376",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    34827950
                ]
            },
            "3779810": {
                "name": "Color Connect",
                "url_name": "Color_Connect",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3779810/e1ab2ee0c7bad0e0568728cd238867d4d500a6f6/header_292x136.jpg?t=1791566465",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3779810/a24c08671881b4c60bca3fdd7eb0420960dbeb04/capsule_616x353.jpg?t=1791566465",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3779810,
                        "id": 2,
                        "filename": "546360d8a3d16df78804a6bdfca5df2a79f1acc6/ss_546360d8a3d16df78804a6bdfca5df2a79f1acc6.jpg",
                        "all_ages": "1",
                        "normalized_name": "546360d8a3d16df78804a6bdfca5df2a79f1acc6_ss_546360d8a3d16df78804a6bdfca5df2a79f1acc6.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3779810,
                        "id": 0,
                        "filename": "9b4515833b428c63b3fc2649f0c969cbe42cd4da/ss_9b4515833b428c63b3fc2649f0c969cbe42cd4da.jpg",
                        "all_ages": "1",
                        "normalized_name": "9b4515833b428c63b3fc2649f0c969cbe42cd4da_ss_9b4515833b428c63b3fc2649f0c969cbe42cd4da.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3779810,
                        "id": 1,
                        "filename": "976da70e9bc1a826a7bf9a2601f2fd4f17ee6d9a/ss_976da70e9bc1a826a7bf9a2601f2fd4f17ee6d9a.jpg",
                        "all_ages": "1",
                        "normalized_name": "976da70e9bc1a826a7bf9a2601f2fd4f17ee6d9a_ss_976da70e9bc1a826a7bf9a2601f2fd4f17ee6d9a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3779810,
                        "id": 3,
                        "filename": "40c7db6b929a6972ac8ebae2fec4b3f00d8510b9/ss_40c7db6b929a6972ac8ebae2fec4b3f00d8510b9.jpg",
                        "all_ages": "1",
                        "normalized_name": "40c7db6b929a6972ac8ebae2fec4b3f00d8510b9_ss_40c7db6b929a6972ac8ebae2fec4b3f00d8510b9.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3779810/700407528/6ec7af9fb535f7d4a2e59cd4b597be6eb555de47/1774651435/microtrailer.webm?t=1774651658",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    46080468
                ]
            },
            "3787240": {
                "name": "MARVEL Tōkon: Fighting Souls",
                "url_name": "MARVEL_Tokon_Fighting_Souls",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"6999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">69,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3787240/59af95e2175fe017802e3fe79588197a52bef6c0/capsule_231x87.jpg?t=1788520309",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3787240/943fda32c11b3e3f451458ffa95a4adca1f316a4/header_292x136.jpg?t=1788520309",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3787240/c7f5d61d655d10574e4d1299c34203484b1796b7/capsule_616x353.jpg?t=1788520309",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3787240,
                        "id": 3,
                        "filename": "b64c0eb3fdfa7b80cd8b0899ae0440d02f9daaf4/ss_b64c0eb3fdfa7b80cd8b0899ae0440d02f9daaf4.jpg",
                        "all_ages": "1",
                        "normalized_name": "b64c0eb3fdfa7b80cd8b0899ae0440d02f9daaf4_ss_b64c0eb3fdfa7b80cd8b0899ae0440d02f9daaf4.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3787240,
                        "id": 2,
                        "filename": "4c831d2310a742238e3755366a6b8ae073aa44c0/ss_4c831d2310a742238e3755366a6b8ae073aa44c0.jpg",
                        "all_ages": "1",
                        "normalized_name": "4c831d2310a742238e3755366a6b8ae073aa44c0_ss_4c831d2310a742238e3755366a6b8ae073aa44c0.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3787240,
                        "id": 0,
                        "filename": "10c0fc19577ce7b7d5ea0fbcb257a1744d320f91/ss_10c0fc19577ce7b7d5ea0fbcb257a1744d320f91.jpg",
                        "all_ages": "1",
                        "normalized_name": "10c0fc19577ce7b7d5ea0fbcb257a1744d320f91_ss_10c0fc19577ce7b7d5ea0fbcb257a1744d320f91.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3787240,
                        "id": 1,
                        "filename": "695493c0bcb6f662019b22d148092b60e7de6167/ss_695493c0bcb6f662019b22d148092b60e7de6167.jpg",
                        "all_ages": "1",
                        "normalized_name": "695493c0bcb6f662019b22d148092b60e7de6167_ss_695493c0bcb6f662019b22d148092b60e7de6167.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3787240/1849866460/29934e91b908a2545ae8ed502d143d8f2a0d121e/1788340051/microtrailer.webm?t=1788520307",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33025239,
                    40425349
                ]
            },
            "3796350": {
                "name": "My Auto Clicker",
                "url_name": "My_Auto_Clicker",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3796350/085ea0f4a1f7f8c44ad6d41e8e825e42b39b336c/header_292x136.jpg?t=1789997295",
                "tags": [
                    "Utilities",
                    "Free to Play",
                    "Software",
                    "Automation",
                    "Incremental"
                ],
                "tagids": [
                    87,
                    113,
                    8013,
                    255534,
                    560542
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3796350/0caaf356879cd6bc9902061dea6618759e0b8794/capsule_616x353.jpg?t=1789997295",
                "os_windows": true,
                "software": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3796350/1761645369/59d1ff70273cf3a9d9114611c82103483fbca7d4/1763756832/microtrailer.webm?t=1763757258",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "3932890": {
                "name": "Escape from Tarkov",
                "url_name": "Escape_from_Tarkov",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"3749\" data-bundlediscount=\"0\" data-discount=\"25\"><div class=\"discount_pct\" aria-hidden=\"true\">-25%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">49,99€</div><div class=\"discount_final_price\">37,49€</div></div><span class=\"discount_aria_label\">25% off. 49,99€ normally, discounted to 37,49€</span></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3932890/236dcc64545c082a9f4382757390ce91c474ddbe/capsule_231x87_alt_assets_2.jpg?t=1785782094",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3932890/4dd12ea3b00a4f8b67bfd629f3b9abbf8d5cab05/header_alt_assets_2.jpg?t=1785782094",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3932890,
                        "id": 2,
                        "filename": "1d1112ad4eac1a6d37404fcf2f2c1d1eded3c671/ss_1d1112ad4eac1a6d37404fcf2f2c1d1eded3c671.jpg",
                        "all_ages": "1",
                        "normalized_name": "1d1112ad4eac1a6d37404fcf2f2c1d1eded3c671_ss_1d1112ad4eac1a6d37404fcf2f2c1d1eded3c671.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3932890,
                        "id": 3,
                        "filename": "acfacde1c2a9dfd7f892f2cbe6e03814136f639e/ss_acfacde1c2a9dfd7f892f2cbe6e03814136f639e.jpg",
                        "all_ages": "1",
                        "normalized_name": "acfacde1c2a9dfd7f892f2cbe6e03814136f639e_ss_acfacde1c2a9dfd7f892f2cbe6e03814136f639e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3932890,
                        "id": 1,
                        "filename": "36ab866a12c6717196935cf725abfe374abb7ce9/ss_36ab866a12c6717196935cf725abfe374abb7ce9.jpg",
                        "all_ages": "1",
                        "normalized_name": "36ab866a12c6717196935cf725abfe374abb7ce9_ss_36ab866a12c6717196935cf725abfe374abb7ce9.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3932890,
                        "id": 0,
                        "filename": "ce1407465e6207a69dafd22e7e071097c4a56757/ss_ce1407465e6207a69dafd22e7e071097c4a56757.jpg",
                        "all_ages": "1",
                        "normalized_name": "ce1407465e6207a69dafd22e7e071097c4a56757_ss_ce1407465e6207a69dafd22e7e071097c4a56757.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/3932890/1342260969/48cba9bf9660ebad07ca37fcf71515b75858d66c/1785777700/microtrailer.webm?t=1785778332",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true
            },
            "3937550": {
                "name": "Yakuza Kiwami 3 &amp; Dark Ties",
                "url_name": "Yakuza_Kiwami_3__Dark_Ties",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"2999\" data-bundlediscount=\"0\" data-discount=\"50\"><div class=\"discount_pct\" aria-hidden=\"true\">-50%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">59,99€</div><div class=\"discount_final_price\">29,99€</div></div><span class=\"discount_aria_label\">50% off. 59,99€ normally, discounted to 29,99€</span></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3937550/ac8c4e75acc1e5fbb3560e53af94772b1d99a3eb/capsule_231x87.jpg?t=1781257873",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3937550/a90df0d7be6d8f1dd5d8eceb796840ff522d002a/header_292x136.jpg?t=1781257873",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3937550/2a9851eada96c190d00c135a94320020653ae0ec/capsule_616x353.jpg?t=1781257873",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3937550,
                        "id": 5,
                        "filename": "4a751cbc7f35504b5a60683e89ef57abc1a5e4a1/ss_4a751cbc7f35504b5a60683e89ef57abc1a5e4a1.jpg",
                        "all_ages": "1",
                        "normalized_name": "4a751cbc7f35504b5a60683e89ef57abc1a5e4a1_ss_4a751cbc7f35504b5a60683e89ef57abc1a5e4a1.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3937550,
                        "id": 2,
                        "filename": "f6d5496302d2de4c46d55e782221f7e6f0f03ffb/ss_f6d5496302d2de4c46d55e782221f7e6f0f03ffb.jpg",
                        "all_ages": "1",
                        "normalized_name": "f6d5496302d2de4c46d55e782221f7e6f0f03ffb_ss_f6d5496302d2de4c46d55e782221f7e6f0f03ffb.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3937550,
                        "id": 0,
                        "filename": "a0751c8f4adedccafc6ce8de3d09f3147e1c1ff7/ss_a0751c8f4adedccafc6ce8de3d09f3147e1c1ff7.jpg",
                        "all_ages": "1",
                        "normalized_name": "a0751c8f4adedccafc6ce8de3d09f3147e1c1ff7_ss_a0751c8f4adedccafc6ce8de3d09f3147e1c1ff7.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3937550,
                        "id": 1,
                        "filename": "68abbdfdf1699bea6dbd2c2dab03a47e76bf4e0e/ss_68abbdfdf1699bea6dbd2c2dab03a47e76bf4e0e.jpg",
                        "all_ages": "1",
                        "normalized_name": "68abbdfdf1699bea6dbd2c2dab03a47e76bf4e0e_ss_68abbdfdf1699bea6dbd2c2dab03a47e76bf4e0e.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3937550/929479303/1096e1770188743837ea71113cdfd8b847bafe73/1770935172/microtrailer.webm?t=1770938127",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44982177,
                    32528477
                ]
            },
            "3940610": {
                "name": "EA SPORTS™ Madden NFL 27",
                "url_name": "EA_SPORTS_Madden_NFL_27",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"4549\" data-bundlediscount=\"0\" data-discount=\"35\"><div class=\"discount_pct\" aria-hidden=\"true\">-35%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">69,99€</div><div class=\"discount_final_price\">45,49€</div></div><span class=\"discount_aria_label\">35% off. 69,99€ normally, discounted to 45,49€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3940610/20bc1dc9ca6f0c349c7a7d6f59afd2ff3320d883/capsule_231x87.jpg?t=1790875785",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/3940610/7ed2213f0170c1b55410b82ed89a8bab3911c6ea/header.jpg?t=1790875785",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 3940610,
                        "id": 1,
                        "filename": "89514e0259f1e8a7b068158180fec811b9ab87c4/ss_89514e0259f1e8a7b068158180fec811b9ab87c4.jpg",
                        "all_ages": "1",
                        "normalized_name": "89514e0259f1e8a7b068158180fec811b9ab87c4_ss_89514e0259f1e8a7b068158180fec811b9ab87c4.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3940610,
                        "id": 0,
                        "filename": "38d51293b4c35649078b98fcfb400136edf1975a/ss_38d51293b4c35649078b98fcfb400136edf1975a.jpg",
                        "all_ages": "1",
                        "normalized_name": "38d51293b4c35649078b98fcfb400136edf1975a_ss_38d51293b4c35649078b98fcfb400136edf1975a.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3940610,
                        "id": 2,
                        "filename": "d25b9426498e06f19e9cfe85462627d3cabe3b31/ss_d25b9426498e06f19e9cfe85462627d3cabe3b31.jpg",
                        "all_ages": "1",
                        "normalized_name": "d25b9426498e06f19e9cfe85462627d3cabe3b31_ss_d25b9426498e06f19e9cfe85462627d3cabe3b31.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 3940610,
                        "id": 3,
                        "filename": "34588453e785e37518c3e448c91563c25ea0de95/ss_34588453e785e37518c3e448c91563c25ea0de95.jpg",
                        "all_ages": "1",
                        "normalized_name": "34588453e785e37518c3e448c91563c25ea0de95_ss_34588453e785e37518c3e448c91563c25ea0de95.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/3940610/876298001/8185f55f361333be9914d84fa709bacf48515700/1786653176/microtrailer.webm?t=1786658329",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    38196776,
                    36135791
                ]
            },
            "4027450": {
                "name": "Dragon Quest Heroes: Torneko's Mystery Dungeon -Classic HD-",
                "url_name": "Dragon_Quest_Heroes_Tornekos_Mystery_Dungeon_Classic_HD",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"2499\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">24,99€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4027450/83b8078e3a638b9f6631b357b0fc7dcacc6017d3/capsule_231x87.jpg?t=1788970004",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4027450/f7a5134d56fd93f1a995afab61cc2b1e6250ddc1/header_292x136.jpg?t=1788970004",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4027450/aa17126a0b6f5189375ec2b7e0eb1063a494e36a/capsule_616x353.jpg?t=1788970004",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4027450,
                        "id": 2,
                        "filename": "1058c233ecca5edf26d2e56b59087554ff22f5a2/ss_1058c233ecca5edf26d2e56b59087554ff22f5a2.jpg",
                        "all_ages": "1",
                        "normalized_name": "1058c233ecca5edf26d2e56b59087554ff22f5a2_ss_1058c233ecca5edf26d2e56b59087554ff22f5a2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4027450,
                        "id": 1,
                        "filename": "19f65df2f88333fbaf72b5af59fe4ae37d1cf024/ss_19f65df2f88333fbaf72b5af59fe4ae37d1cf024.jpg",
                        "all_ages": "1",
                        "normalized_name": "19f65df2f88333fbaf72b5af59fe4ae37d1cf024_ss_19f65df2f88333fbaf72b5af59fe4ae37d1cf024.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4027450,
                        "id": 3,
                        "filename": "eaafa0724a842a6742c411bf0ae7725215717dd4/ss_eaafa0724a842a6742c411bf0ae7725215717dd4.jpg",
                        "all_ages": "1",
                        "normalized_name": "eaafa0724a842a6742c411bf0ae7725215717dd4_ss_eaafa0724a842a6742c411bf0ae7725215717dd4.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4027450,
                        "id": 0,
                        "filename": "ecfabbe79263dd520ae0ed4933dbd4a74db34ced/ss_ecfabbe79263dd520ae0ed4933dbd4a74db34ced.jpg",
                        "all_ages": "1",
                        "normalized_name": "ecfabbe79263dd520ae0ed4933dbd4a74db34ced_ss_ecfabbe79263dd520ae0ed4933dbd4a74db34ced.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/4027450/597188413/8487f6c2603ee81959fb6eb1ed3cd67de6a79042/1788409652/microtrailer.webm?t=1788969622",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    1012195,
                    34459947
                ]
            },
            "4201710": {
                "name": "Meow My Crop!",
                "url_name": "Meow_My_Crop",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4201710/678c585b5fcbaa1d0adb974fb8f3cd8c573c24e2/header_292x136.jpg?t=1785833565",
                "tags": [
                    "Casual",
                    "Point & Click",
                    "Typing",
                    "Idler",
                    "Party Game"
                ],
                "tagids": [
                    597,
                    1698,
                    1674,
                    615955,
                    7178,
                    5652,
                    560542,
                    3859,
                    3871,
                    4562,
                    4726,
                    4305,
                    113,
                    492,
                    1654,
                    599,
                    4166,
                    17894,
                    17389,
                    4182
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4201710/0eb434adda9c823789e8261050afc87e9b9e7e37/capsule_616x353.jpg?t=1785833565",
                "os_windows": true,
                "os_macos": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4201710/663651156/bcda83bf1bc8e4b1744d0567b2779ecd92392990/1773419414/microtrailer.webm?t=1773476241",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    45978281
                ]
            },
            "4233530": {
                "name": "Legacy of Kain: Ascendance",
                "url_name": "Legacy_of_Kain_Ascendance",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"1999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "descids": [
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4233530/8d190f725981e830bf7d7a9b5eb29cab352e423b/capsule_231x87.jpg?t=1774969741",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4233530/4dbc04a04c877e9d4dab22f79c2dc7b3f208ae7e/header_292x136.jpg?t=1774969741",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4233530/a670e5a248b3b0cdb5d6e9416b5c29cc648271da/capsule_616x353.jpg?t=1774969741",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4233530,
                        "id": 1,
                        "filename": "2a2f290c424324e82e23357830d550824ed67c32/ss_2a2f290c424324e82e23357830d550824ed67c32.jpg",
                        "all_ages": "1",
                        "normalized_name": "2a2f290c424324e82e23357830d550824ed67c32_ss_2a2f290c424324e82e23357830d550824ed67c32.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4233530,
                        "id": 3,
                        "filename": "3f1daaa8359b818d52ebe56988c12e5cbe85c6aa/ss_3f1daaa8359b818d52ebe56988c12e5cbe85c6aa.jpg",
                        "all_ages": "1",
                        "normalized_name": "3f1daaa8359b818d52ebe56988c12e5cbe85c6aa_ss_3f1daaa8359b818d52ebe56988c12e5cbe85c6aa.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4233530,
                        "id": 0,
                        "filename": "53a5a13958ebbe7883c595e8581e82c8e1fd2a7e/ss_53a5a13958ebbe7883c595e8581e82c8e1fd2a7e.jpg",
                        "all_ages": "1",
                        "normalized_name": "53a5a13958ebbe7883c595e8581e82c8e1fd2a7e_ss_53a5a13958ebbe7883c595e8581e82c8e1fd2a7e.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4233530,
                        "id": 2,
                        "filename": "a93e927086035eac9acc6c801849e5d1a6f5d748/ss_a93e927086035eac9acc6c801849e5d1a6f5d748.jpg",
                        "all_ages": "1",
                        "normalized_name": "a93e927086035eac9acc6c801849e5d1a6f5d748_ss_a93e927086035eac9acc6c801849e5d1a6f5d748.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4233530/1193006738/4e3f477311c7e53d819dfa6c2e59cd28f432fb75/1774522792/microtrailer.webm?t=1774969475",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    44339928,
                    45219484
                ]
            },
            "4249100": {
                "name": "Resident Evil (1996)",
                "url_name": "Resident_Evil_1996",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249100/aef370ca73b7260498a95571f1902a096e534320/capsule_231x87.jpg?t=1783037618",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249100/370da9c8c5e4573ea3c9d6ff22c88e89728fa0ed/header_292x136.jpg?t=1783037618",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249100/c6a3c50a9fd16bb11cf5d1a3f551fa7edcab09ef/capsule_616x353.jpg?t=1783037618",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249100,
                        "id": 1,
                        "filename": "8d5ae1f0295fafc412c86d09c69e077a417ed7f3/ss_8d5ae1f0295fafc412c86d09c69e077a417ed7f3.jpg",
                        "all_ages": "1",
                        "normalized_name": "8d5ae1f0295fafc412c86d09c69e077a417ed7f3_ss_8d5ae1f0295fafc412c86d09c69e077a417ed7f3.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249100,
                        "id": 0,
                        "filename": "28a917f81c38a779214468fce6938458b8d188ba/ss_28a917f81c38a779214468fce6938458b8d188ba.jpg",
                        "all_ages": "1",
                        "normalized_name": "28a917f81c38a779214468fce6938458b8d188ba_ss_28a917f81c38a779214468fce6938458b8d188ba.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249100,
                        "id": 2,
                        "filename": "93a31c5cb17e193807e062b527c4a6e1552a9507/ss_93a31c5cb17e193807e062b527c4a6e1552a9507.jpg",
                        "all_ages": "1",
                        "normalized_name": "93a31c5cb17e193807e062b527c4a6e1552a9507_ss_93a31c5cb17e193807e062b527c4a6e1552a9507.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249100,
                        "id": 3,
                        "filename": "569ea4f3d4273f47d15b48eb26c03c01cd546d48/ss_569ea4f3d4273f47d15b48eb26c03c01cd546d48.jpg",
                        "all_ages": "1",
                        "normalized_name": "569ea4f3d4273f47d15b48eb26c03c01cd546d48_ss_569ea4f3d4273f47d15b48eb26c03c01cd546d48.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4249100/1555514398/48cf6d81a5b530d3cc38dbd9f2955b2c610e131a/1770698093/microtrailer.webm?t=1775088043",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    34827950
                ]
            },
            "4249110": {
                "name": "Resident Evil 2 (1998)",
                "url_name": "Resident_Evil_2_1998",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249110/e93655242b20976a69ff4357d8ce50ddb1ec77ed/capsule_231x87.jpg?t=1775090214",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249110/db95a4fbb11b56b6dc065dc0d6c662dab47498e5/header_292x136.jpg?t=1775090214",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249110/c03d30cdcff74b86d49d8312603d5139bdd402b5/capsule_616x353.jpg?t=1775090214",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249110,
                        "id": 3,
                        "filename": "819e6652ca85565a0c0bb32334a29dfa4590b26d/ss_819e6652ca85565a0c0bb32334a29dfa4590b26d.jpg",
                        "all_ages": "1",
                        "normalized_name": "819e6652ca85565a0c0bb32334a29dfa4590b26d_ss_819e6652ca85565a0c0bb32334a29dfa4590b26d.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249110,
                        "id": 2,
                        "filename": "25760567f5f03c045f148e2b8b353c06bee86d03/ss_25760567f5f03c045f148e2b8b353c06bee86d03.jpg",
                        "all_ages": "1",
                        "normalized_name": "25760567f5f03c045f148e2b8b353c06bee86d03_ss_25760567f5f03c045f148e2b8b353c06bee86d03.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249110,
                        "id": 0,
                        "filename": "daa4c5f111ce4aec73f996bf6f08bff485f29774/ss_daa4c5f111ce4aec73f996bf6f08bff485f29774.jpg",
                        "all_ages": "1",
                        "normalized_name": "daa4c5f111ce4aec73f996bf6f08bff485f29774_ss_daa4c5f111ce4aec73f996bf6f08bff485f29774.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249110,
                        "id": 1,
                        "filename": "bff184be7b2a645ab4f4e3facc21c485184cc363/ss_bff184be7b2a645ab4f4e3facc21c485184cc363.jpg",
                        "all_ages": "1",
                        "normalized_name": "bff184be7b2a645ab4f4e3facc21c485184cc363_ss_bff184be7b2a645ab4f4e3facc21c485184cc363.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    34827950
                ]
            },
            "4249120": {
                "name": "Resident Evil 3 Nemesis (1999)",
                "url_name": "Resident_Evil_3_Nemesis_1999",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249120/c8e9ec1d7923ec2a01b661df41ab558d9a988546/capsule_231x87.jpg?t=1775090236",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249120/a882eb9852c45108a0e4d725cd15132387ab038e/header_292x136.jpg?t=1775090236",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249120/3547af63f5dadb154d21d643349dea4e73596d36/capsule_616x353.jpg?t=1775090236",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249120,
                        "id": 2,
                        "filename": "e6ddd081a3e962676365b3818b275dfa247157cc/ss_e6ddd081a3e962676365b3818b275dfa247157cc.jpg",
                        "all_ages": "1",
                        "normalized_name": "e6ddd081a3e962676365b3818b275dfa247157cc_ss_e6ddd081a3e962676365b3818b275dfa247157cc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249120,
                        "id": 1,
                        "filename": "08803b21ec16d82072ad4904f41fddd29c4ae7b2/ss_08803b21ec16d82072ad4904f41fddd29c4ae7b2.jpg",
                        "all_ages": "1",
                        "normalized_name": "08803b21ec16d82072ad4904f41fddd29c4ae7b2_ss_08803b21ec16d82072ad4904f41fddd29c4ae7b2.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249120,
                        "id": 3,
                        "filename": "cc6eb6225657ab65011d1c58eb953b26faf7cece/ss_cc6eb6225657ab65011d1c58eb953b26faf7cece.jpg",
                        "all_ages": "1",
                        "normalized_name": "cc6eb6225657ab65011d1c58eb953b26faf7cece_ss_cc6eb6225657ab65011d1c58eb953b26faf7cece.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249120,
                        "id": 0,
                        "filename": "b903183bd445532484e1c147237f89078da78686/ss_b903183bd445532484e1c147237f89078da78686.jpg",
                        "all_ages": "1",
                        "normalized_name": "b903183bd445532484e1c147237f89078da78686_ss_b903183bd445532484e1c147237f89078da78686.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4249120/919989108/7a2d4143669663a3421d19e6f6712872311f4e26/1770698082/microtrailer.webm?t=1775088115",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264,
                    34827950
                ]
            },
            "4249130": {
                "name": "Dino Crisis",
                "url_name": "Dino_Crisis",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249130/6e9d118cbb8736c4f6e70dcd9731e2e83e71a762/capsule_231x87.jpg?t=1784794011",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249130/d1469ddd7539cae7f80a82a7764e8605f895b05e/header_292x136.jpg?t=1784794011",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249130/0410b68d682464af5232129cb3fd1ce914a6cf14/capsule_616x353.jpg?t=1784794011",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249130,
                        "id": 3,
                        "filename": "65763caa57fea7e87097a841a616cce3abde7d80/ss_65763caa57fea7e87097a841a616cce3abde7d80.jpg",
                        "all_ages": "1",
                        "normalized_name": "65763caa57fea7e87097a841a616cce3abde7d80_ss_65763caa57fea7e87097a841a616cce3abde7d80.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249130,
                        "id": 4,
                        "filename": "62741f1a73bf27a5eb75467feeeae64e3aa8a681/ss_62741f1a73bf27a5eb75467feeeae64e3aa8a681.jpg",
                        "all_ages": "1",
                        "normalized_name": "62741f1a73bf27a5eb75467feeeae64e3aa8a681_ss_62741f1a73bf27a5eb75467feeeae64e3aa8a681.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249130,
                        "id": 0,
                        "filename": "f494878da7935c8ab3dfab4b44a50c639781485f/ss_f494878da7935c8ab3dfab4b44a50c639781485f.jpg",
                        "all_ages": "1",
                        "normalized_name": "f494878da7935c8ab3dfab4b44a50c639781485f_ss_f494878da7935c8ab3dfab4b44a50c639781485f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249130,
                        "id": 1,
                        "filename": "4e074eb290b39291ea728a779abc03ac0318ce17/ss_4e074eb290b39291ea728a779abc03ac0318ce17.jpg",
                        "all_ages": "1",
                        "normalized_name": "4e074eb290b39291ea728a779abc03ac0318ce17_ss_4e074eb290b39291ea728a779abc03ac0318ce17.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4249130/1883679051/b0e93cb67ccdd8ee6e078e2a7b43ab79679a5404/1768532074/microtrailer.webm?t=1770944177",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "4249140": {
                "name": "Dino Crisis 2",
                "url_name": "Dino_Crisis_2",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    1,
                    2,
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249140/fc58eac3ced36f0c9e9b63eeb50f7b07404edc18/capsule_231x87.jpg?t=1784794013",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249140/b372282ddfc27cd5c62bd5991ccc69fbfea81d18/header_292x136.jpg?t=1784794013",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249140/c4cefca57263fb0980aac41275bc305c91a6848d/capsule_616x353.jpg?t=1784794013",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249140,
                        "id": 2,
                        "filename": "30150036b346b101b5e8f424b8c0b38d755aa21f/ss_30150036b346b101b5e8f424b8c0b38d755aa21f.jpg",
                        "all_ages": "1",
                        "normalized_name": "30150036b346b101b5e8f424b8c0b38d755aa21f_ss_30150036b346b101b5e8f424b8c0b38d755aa21f.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249140,
                        "id": 1,
                        "filename": "338ba47dd94a20bc9c201b9d37d5cf8516b36bbc/ss_338ba47dd94a20bc9c201b9d37d5cf8516b36bbc.jpg",
                        "all_ages": "1",
                        "normalized_name": "338ba47dd94a20bc9c201b9d37d5cf8516b36bbc_ss_338ba47dd94a20bc9c201b9d37d5cf8516b36bbc.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249140,
                        "id": 0,
                        "filename": "297f2c5001ddfe0ce8a812292876d01d1d36124c/ss_297f2c5001ddfe0ce8a812292876d01d1d36124c.jpg",
                        "all_ages": "1",
                        "normalized_name": "297f2c5001ddfe0ce8a812292876d01d1d36124c_ss_297f2c5001ddfe0ce8a812292876d01d1d36124c.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249140,
                        "id": 3,
                        "filename": "63cd3337435b022d009164ca665f87d40ed40e4d/ss_63cd3337435b022d009164ca665f87d40ed40e4d.jpg",
                        "all_ages": "1",
                        "normalized_name": "63cd3337435b022d009164ca665f87d40ed40e4d_ss_63cd3337435b022d009164ca665f87d40ed40e4d.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/4249140/272322042/56d4faf15035960869d80c0d5a44d0bdd2d3767d/1768544837/microtrailer.webm?t=1770944209",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_violence": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "4249150": {
                "name": "Breath of Fire IV",
                "url_name": "Breath_of_Fire_IV",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"999\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "descids": [
                    5
                ],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249150/6296961fbd55b512a04956e9e61170ed1d6b973c/capsule_231x87.jpg?t=1784878197",
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249150/426a889a2d4ec776dc4d87530dadd659ffa393a6/header_292x136.jpg?t=1784878197",
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4249150/a199f4a2d0b2a5226347e679ccf1d74d83d610c4/capsule_616x353.jpg?t=1784878197",
                "os_windows": true,
                "screenshots": [
                    {
                        "appid": 4249150,
                        "id": 3,
                        "filename": "cceb8219b02a2c9510e36d42545f05bba6238512/ss_cceb8219b02a2c9510e36d42545f05bba6238512.jpg",
                        "all_ages": "1",
                        "normalized_name": "cceb8219b02a2c9510e36d42545f05bba6238512_ss_cceb8219b02a2c9510e36d42545f05bba6238512.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249150,
                        "id": 1,
                        "filename": "454560a9807c7947f0886be8e89ff56294a16e21/ss_454560a9807c7947f0886be8e89ff56294a16e21.jpg",
                        "all_ages": "1",
                        "normalized_name": "454560a9807c7947f0886be8e89ff56294a16e21_ss_454560a9807c7947f0886be8e89ff56294a16e21.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249150,
                        "id": 2,
                        "filename": "990ff1b96e9427df956b92c72152482f5a8f0659/ss_990ff1b96e9427df956b92c72152482f5a8f0659.jpg",
                        "all_ages": "1",
                        "normalized_name": "990ff1b96e9427df956b92c72152482f5a8f0659_ss_990ff1b96e9427df956b92c72152482f5a8f0659.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4249150,
                        "id": 0,
                        "filename": "e1193e7b9a97c1d92eee2b3cc49e409d98f9eb27/ss_e1193e7b9a97c1d92eee2b3cc49e409d98f9eb27.jpg",
                        "all_ages": "1",
                        "normalized_name": "e1193e7b9a97c1d92eee2b3cc49e409d98f9eb27_ss_e1193e7b9a97c1d92eee2b3cc49e409d98f9eb27.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4249150/1173239570/f17fa1bddf4a381fdbeb46270e7d2257a5754950/1770697963/microtrailer.webm?t=1775088146",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    33273264
                ]
            },
            "4297130": {
                "name": "Worst Wifey (ワル嫁)",
                "url_name": "Worst_Wifey",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"109\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">1,09€</div></div></div>",
                "descids": [
                    1,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4297130/b3c248989f6573c09191a14c3df3e16e7632e6c4/header_292x136.jpg?t=1776337156",
                "tags": [
                    "Desktop Companion",
                    "Physics",
                    "Simulation",
                    "Casual",
                    "Anime"
                ],
                "tagids": [
                    1320952,
                    3968,
                    599,
                    597,
                    4085,
                    4726,
                    4191,
                    3810,
                    1654,
                    12095,
                    7208,
                    4305,
                    5608,
                    4947,
                    4182
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4297130/cba6aa2b723ceb4dfe32b97d1d6e3fb6304d24c7/capsule_616x353.jpg?t=1776337156",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4297130/244758250/8b0337ed5f4ecf7ed9fa8eb87246267ead1b9e80/1770371121/microtrailer.webm?t=1770371443",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    45035003
                ]
            },
            "4394810": {
                "name": "DAVE THE DIVER - In the Jungle Content Pack",
                "url_name": "DAVE_THE_DIVER__In_the_Jungle_Content_Pack",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"719\" data-bundlediscount=\"10\" data-discount=\"20\"><div class=\"bundle_base_discount\" aria-hidden=\"true\">-10%</div><div class=\"discount_pct\" aria-hidden=\"true\">-20%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">8,99€</div><div class=\"discount_final_price\">7,19€</div></div><span class=\"discount_aria_label\">20% off. 8,99€ normally, discounted to 7,19€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4394810/d1a19a04498220a22ee1b98cda89a316645b3b06/capsule_231x87.jpg?t=1789455748",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4394810/5a2a3fa9dba5b2a5b733ea5bccf91c14694caba5/header.jpg?t=1789455748",
                "os_windows": true,
                "os_macos": true,
                "dlc": true,
                "dlc_for_app": "1868140",
                "screenshots": [
                    {
                        "appid": 4394810,
                        "id": 2,
                        "filename": "c7d2f2f1ba9eb9a39f2e07a3abf0c351045d7be8/ss_c7d2f2f1ba9eb9a39f2e07a3abf0c351045d7be8.jpg",
                        "all_ages": "1",
                        "normalized_name": "c7d2f2f1ba9eb9a39f2e07a3abf0c351045d7be8_ss_c7d2f2f1ba9eb9a39f2e07a3abf0c351045d7be8.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4394810,
                        "id": 1,
                        "filename": "8711a7d158166cd3195cccda7c4de45d4f00ae55/ss_8711a7d158166cd3195cccda7c4de45d4f00ae55.jpg",
                        "all_ages": "1",
                        "normalized_name": "8711a7d158166cd3195cccda7c4de45d4f00ae55_ss_8711a7d158166cd3195cccda7c4de45d4f00ae55.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4394810,
                        "id": 3,
                        "filename": "6c779f4c259b12ff9047d06d74c6e230e6b36aca/ss_6c779f4c259b12ff9047d06d74c6e230e6b36aca.jpg",
                        "all_ages": "1",
                        "normalized_name": "6c779f4c259b12ff9047d06d74c6e230e6b36aca_ss_6c779f4c259b12ff9047d06d74c6e230e6b36aca.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4394810,
                        "id": 0,
                        "filename": "da4ce515a96e25e43e980a78d701269c097a983a/ss_da4ce515a96e25e43e980a78d701269c097a983a.jpg",
                        "all_ages": "1",
                        "normalized_name": "da4ce515a96e25e43e980a78d701269c097a983a_ss_da4ce515a96e25e43e980a78d701269c097a983a.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/4394810/1303692456/b48805405139bdba657b2d12026d6aaded747666/1781543680/microtrailer.webm?t=1781766009",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true
            },
            "4516510": {
                "name": "Koruxa- IDLE RPG",
                "url_name": "Koruxa_IDLE_RPG",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4516510/03c06fe61206a5c3c52f662793b3cd7ed17f7b14/header_292x136.jpg?t=1790865848",
                "tags": [
                    "Idler",
                    "RPG",
                    "MMORPG",
                    "2D",
                    "Resource Management"
                ],
                "tagids": [
                    615955,
                    122,
                    1754,
                    3871,
                    8945,
                    128,
                    6276,
                    1684,
                    3859,
                    4057,
                    4172,
                    1775,
                    3993,
                    113,
                    6730,
                    42804,
                    4231,
                    10695,
                    21725,
                    3834
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4516510/067423d3b23403a8ddcb6acfd807bdde5ad46830/capsule_616x353.jpg?t=1790865848",
                "os_windows": true,
                "microtrailer": "https://video.akamai.steamstatic.com/store_trailers/4516510/119434613/4d2bdc430ca06890caa61d4289ea99b5d842b9d1/1787991985/microtrailer.webm?t=1789050669",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "4564320": {
                "name": "With Your Coworker",
                "url_name": "With_Your_Coworker",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"109\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">1,09€</div></div></div>",
                "descids": [
                    1,
                    3,
                    4,
                    5
                ],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4564320/996a945515a1a66c326b0be5edd79991536d81e7/header_292x136.jpg?t=1783916236",
                "tags": [
                    "Sexual Content",
                    "Nudity",
                    "Desktop Companion",
                    "Hentai",
                    "Anime"
                ],
                "tagids": [
                    12095,
                    6650,
                    1320952,
                    9130,
                    4085,
                    615955,
                    4726,
                    597,
                    17894,
                    1654,
                    560542,
                    3871,
                    4182,
                    1674,
                    7208,
                    1625,
                    5379,
                    9551,
                    29482
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4564320/5d42f0c68c90d7d3fdb97a97f4365a653ad6e73f/capsule_616x353.jpg?t=1783916236",
                "os_windows": true,
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "has_adult_content_sex": true,
                "creator_clan_ids": [
                    41075428
                ]
            },
            "4592560": {
                "name": "Ratalorica",
                "url_name": "Ratalorica",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4592560/4e9bf4761451e0e081ee3e99ef4dec1a7190ccf8/header_292x136.jpg?t=1789386445",
                "tags": [
                    "Desktop Companion",
                    "Indie",
                    "Casual",
                    "Typing",
                    "Incremental"
                ],
                "tagids": [
                    1320952,
                    492,
                    597,
                    1674,
                    560542,
                    31275,
                    615955,
                    1084988,
                    3871,
                    4726,
                    1654,
                    3964,
                    4604,
                    4057,
                    4236,
                    3993,
                    9626,
                    42804,
                    4182,
                    113
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4592560/3d27edc279d9438914e32f17d45409ba23aa9344/capsule_616x353.jpg?t=1789386445",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4592560/1617509328/99e97862833b907fc53f65b6ab58daf89f8f403e/1779193044/microtrailer.webm?t=1779194718",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    36422902
                ]
            },
            "4623570": {
                "name": "Deskrawl: Idle ARPG",
                "url_name": "Deskrawl_Idle_ARPG",
                "discount_block": "<div class=\"discount_block \" data-price-final=\"503\" data-bundlediscount=\"0\" data-discount=\"30\"><div class=\"discount_pct\" aria-hidden=\"true\">-30%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">7,19€</div><div class=\"discount_final_price\">5,03€</div></div><span class=\"discount_aria_label\">30% off. 7,19€ normally, discounted to 5,03€</span></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4623570/4c1aa677f31f987858b5d88981978bb83b86b519/header_292x136.jpg?t=1791545496",
                "tags": [
                    "Idler",
                    "Desktop Companion",
                    "Action RPG",
                    "Adventure",
                    "Loot"
                ],
                "tagids": [
                    615955,
                    1320952,
                    4231,
                    21,
                    4236,
                    597,
                    492,
                    560542,
                    1684,
                    4191,
                    4172,
                    4182,
                    122,
                    19,
                    4202
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4623570/a38f352747c9ca31aeb314112067c238e56bf31b/capsule_616x353.jpg?t=1791545496",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/4623570/1156299364/53d2f033f9a7c9512801da238b69209b8da35f1e/1790246884/microtrailer.webm?t=1790248957",
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    42658688
                ]
            },
            "4680500": {
                "name": "Train Sim World® 7: Liberec - Stará Paka Route Add-On",
                "url_name": "Train_Sim_World_7_Liberec__Stara_Paka_Route_AddOn",
                "discount_block": "<div class=\"discount_block discount_block_inline\" data-price-final=\"2599\" data-bundlediscount=\"0\" data-discount=\"35\"><div class=\"discount_pct\" aria-hidden=\"true\">-35%</div><div class=\"discount_prices\" aria-hidden=\"true\"><div class=\"discount_original_price\">39,99€</div><div class=\"discount_final_price\">25,99€</div></div><span class=\"discount_aria_label\">35% off. 39,99€ normally, discounted to 25,99€</span></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4680500/70bafecbd0344430a8cddf4f3f832d0143eb9f9a/capsule_231x87.jpg?t=1787678310",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4680500/4aa5026fb948150974d7adb5fa0f98fae3284c28/header.jpg?t=1787678310",
                "os_windows": true,
                "dlc": true,
                "dlc_for_app": "4678800",
                "screenshots": [
                    {
                        "appid": 4680500,
                        "id": 2,
                        "filename": "c179144a399a0d860f59aec90043c1c829688946/ss_c179144a399a0d860f59aec90043c1c829688946.jpg",
                        "all_ages": "1",
                        "normalized_name": "c179144a399a0d860f59aec90043c1c829688946_ss_c179144a399a0d860f59aec90043c1c829688946.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4680500,
                        "id": 0,
                        "filename": "eac10fa508e98b343cde2b1c09bf55a843730f75/ss_eac10fa508e98b343cde2b1c09bf55a843730f75.jpg",
                        "all_ages": "1",
                        "normalized_name": "eac10fa508e98b343cde2b1c09bf55a843730f75_ss_eac10fa508e98b343cde2b1c09bf55a843730f75.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4680500,
                        "id": 1,
                        "filename": "e8c99e0cf9741f3a39e9617699336f401e3de8b5/ss_e8c99e0cf9741f3a39e9617699336f401e3de8b5.jpg",
                        "all_ages": "1",
                        "normalized_name": "e8c99e0cf9741f3a39e9617699336f401e3de8b5_ss_e8c99e0cf9741f3a39e9617699336f401e3de8b5.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 4680500,
                        "id": 3,
                        "filename": "9a492c76d77c1b452d02c59a7f7bd01a00d069e3/ss_9a492c76d77c1b452d02c59a7f7bd01a00d069e3.jpg",
                        "all_ages": "1",
                        "normalized_name": "9a492c76d77c1b452d02c59a7f7bd01a00d069e3_ss_9a492c76d77c1b452d02c59a7f7bd01a00d069e3.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": null,
                "has_live_broadcast": false,
                "discount": true,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    32976291
                ]
            },
            "5077450": {
                "name": "TapyBuddy",
                "url_name": "TapyBuddy",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5077450/8640e71be358c38345c90690d2e39dbee616882c/header_292x136.jpg?t=1789771969",
                "tags": [
                    "Casual",
                    "Idler",
                    "Typing",
                    "2D",
                    "Cute"
                ],
                "tagids": [
                    597,
                    615955,
                    1674,
                    3871,
                    4726,
                    9626,
                    1352486,
                    113,
                    492,
                    4182
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5077450/a3bfd7cdfed628e3433852aa227735a999e33a84/capsule_616x353.jpg?t=1789771969",
                "os_windows": true,
                "microtrailer": null,
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "5226040": {
                "name": "Taskbar Armory",
                "url_name": "Taskbar_Armory",
                "discount_block": "<div class=\"discount_block  no_discount\" data-price-final=\"0\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">Free To Play</div></div></div>",
                "descids": [],
                "headerv5": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5226040/433ecd8a1d0b3b07ae00e9376ca2a153c8bf2cd1/header_292x136.jpg?t=1790783384",
                "tags": [
                    "Idler",
                    "RPG",
                    "Incremental",
                    "Strategy",
                    "Automation"
                ],
                "tagids": [
                    615955,
                    122,
                    560542,
                    9,
                    255534,
                    1702,
                    4695,
                    597,
                    599,
                    12472,
                    4172,
                    3871,
                    4726,
                    97376,
                    1654,
                    113,
                    492,
                    3964,
                    5350,
                    1684
                ],
                "main_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5226040/e97b605965bef790101c56a50ec0e495672fd9fb/capsule_616x353.jpg?t=1790783384",
                "os_windows": true,
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/5226040/274162254/b915f8b6694b399ba9f1f6bf2b7c9bcfb3599246/1790659248/microtrailer.webm?t=1790660163",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true
            },
            "5241370": {
                "name": "SOS OPS! - OVERBOOKED",
                "url_name": "SOS_OPS__OVERBOOKED",
                "discount_block": "<div class=\"discount_block discount_block_inline no_discount\" data-price-final=\"489\" data-bundlediscount=\"0\" data-discount=\"0\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,89€</div></div></div>",
                "descids": [],
                "small_capsule": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5241370/c5353cc6032f8b5ef22b66e05679db33d5a3a954/capsule_231x87.jpg?t=1790358406",
                "header": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/5241370/c30734dffa2c96de1045a096b8d475449ae8df87/header.jpg?t=1790358406",
                "os_windows": true,
                "dlc": true,
                "dlc_for_app": "2475460",
                "screenshots": [
                    {
                        "appid": 5241370,
                        "id": 3,
                        "filename": "739c94466f16d6d3329f55bd4db2d2479e94bf56/ss_739c94466f16d6d3329f55bd4db2d2479e94bf56.jpg",
                        "all_ages": "1",
                        "normalized_name": "739c94466f16d6d3329f55bd4db2d2479e94bf56_ss_739c94466f16d6d3329f55bd4db2d2479e94bf56.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 5241370,
                        "id": 1,
                        "filename": "04e1bca67919bb4cb337d4a6d8174b18080e0b71/ss_04e1bca67919bb4cb337d4a6d8174b18080e0b71.jpg",
                        "all_ages": "1",
                        "normalized_name": "04e1bca67919bb4cb337d4a6d8174b18080e0b71_ss_04e1bca67919bb4cb337d4a6d8174b18080e0b71.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 5241370,
                        "id": 2,
                        "filename": "5d867ca724d1c1e6e709a8f0cee2cc87d9f5c497/ss_5d867ca724d1c1e6e709a8f0cee2cc87d9f5c497.jpg",
                        "all_ages": "1",
                        "normalized_name": "5d867ca724d1c1e6e709a8f0cee2cc87d9f5c497_ss_5d867ca724d1c1e6e709a8f0cee2cc87d9f5c497.jpg",
                        "alt_text": null
                    },
                    {
                        "appid": 5241370,
                        "id": 0,
                        "filename": "c2031b39fddac2b51a87644bcd643afceaac3f73/ss_c2031b39fddac2b51a87644bcd643afceaac3f73.jpg",
                        "all_ages": "1",
                        "normalized_name": "c2031b39fddac2b51a87644bcd643afceaac3f73_ss_c2031b39fddac2b51a87644bcd643afceaac3f73.jpg",
                        "alt_text": null
                    }
                ],
                "microtrailer": "https://video.fastly.steamstatic.com/store_trailers/5241370/1192052628/b11df7051ed0b9a36ec17acff80954206309dd6e/1790357527/microtrailer.webm?t=1790358405",
                "has_live_broadcast": false,
                "localized": true,
                "localized_english": true,
                "creator_clan_ids": [
                    44758681,
                    45736840
                ]
            }
        },
        "rgPackages": [],
        "rgBundles": []
    },
    "account_data": [
        {
            "accountid": 76363513,
            "type": 1,
            "name": "ﾚのひ刀ﾑ丂",
            "url": "https://steamcommunity.com/id/Lounas/",
            "avatar": "92b512dd2a789fe359493d2b6798ad129d3852d5"
        },
        {
            "accountid": 64391593,
            "type": 1,
            "name": "nimozd",
            "url": "https://steamcommunity.com/id/nimozd/",
            "avatar": "f48dc1db4049e8e7915e8accfef1c235c411d3b9"
        },
        {
            "accountid": 42834588,
            "type": 1,
            "name": "Madjoki",
            "url": "https://steamcommunity.com/id/madjoki/",
            "avatar": "c8b5e1a4320376939e8577053646d5ff4f045df5"
        },
        {
            "accountid": 64870329,
            "type": 1,
            "name": "Camper-Hunter",
            "url": "https://steamcommunity.com/id/Camper-Hunter/",
            "avatar": "fc18b1dc7a26120b94dafec81d737c0a5b4c4b0f"
        },
        {
            "accountid": 161132954,
            "type": 1,
            "name": "Batprince",
            "url": "https://steamcommunity.com/id/Batprince/",
            "avatar": "ddd9ac32eff46869e8c8759397ba439df017b690"
        },
        {
            "accountid": 194859119,
            "type": 1,
            "name": "AFAK",
            "url": "https://steamcommunity.com/id/A_FAK/",
            "avatar": "7ecde4fdd5769f424980904998dc5a4b205670b2"
        },
        {
            "accountid": 50612019,
            "type": 1,
            "name": "DOMA",
            "url": "https://steamcommunity.com/id/datxssa/",
            "avatar": "e4c5e2ab869df41657cb2108f0d01723d0ba7ba7"
        },
        {
            "accountid": 41413022,
            "type": 1,
            "name": "Axtor",
            "url": "https://steamcommunity.com/id/tallone/",
            "avatar": "563c5f5714184b0bc2bab4dddbfc6364ac824110"
        },
        {
            "accountid": 99514091,
            "type": 1,
            "name": "xRaiden",
            "url": "https://steamcommunity.com/profiles/76561198059779819/",
            "avatar": "7018b3459b82b6e35468be274b5d2de10481291c"
        },
        {
            "accountid": 141257835,
            "type": 1,
            "name": "LRiPPER",
            "url": "https://steamcommunity.com/id/lripper_/",
            "avatar": "92b94cfab622ae663d57f87c4bfa863982909173"
        },
        {
            "accountid": 379279312,
            "type": 1,
            "name": "WAAAAAAAAGH",
            "url": "https://steamcommunity.com/id/WAAAAAAAAGH/",
            "avatar": "2882d75d48e2fde4e726ea0228b1f4c3b31cfa72"
        },
        {
            "accountid": 53454535,
            "type": 1,
            "name": "Gamy",
            "url": "https://steamcommunity.com/id/GAMY7/",
            "avatar": "df3e695857dff607bd77ec1139dba75393171442"
        },
        {
            "accountid": 33279027,
            "type": 1,
            "name": "4inarik",
            "url": "https://steamcommunity.com/id/4inarik/",
            "avatar": "17873c9f4bc048859ce173982fce838eac85d595"
        },
        {
            "accountid": 145014202,
            "type": 1,
            "name": "Osztihun",
            "url": "https://steamcommunity.com/id/osztihun/",
            "avatar": "65fdd2058f4ff2daf39c6ff799fb88851f21f777"
        },
        {
            "accountid": 8784568,
            "type": 1,
            "name": "Tony Montana",
            "url": "https://steamcommunity.com/id/tmontana/",
            "avatar": "7f5886c3984f4d756bb0adb80bafe3c877197060"
        },
        {
            "accountid": 259078115,
            "type": 1,
            "name": "DRIFTER",
            "url": "https://steamcommunity.com/id/vgDrifter/",
            "avatar": "21ffa38b4b810b4f137733ef8f1f80390d4e164c"
        },
        {
            "accountid": 1061954489,
            "type": 1,
            "name": "greddoz",
            "url": "https://steamcommunity.com/id/greddo/",
            "avatar": "0956f3b372bfef54055162c5e9c01c5fd9820ba7"
        },
        {
            "accountid": 32836808,
            "type": 1,
            "name": "Kevin Aimlessly",
            "url": "https://steamcommunity.com/id/KevKeef/",
            "avatar": "856d7eaab924d7c0997dc4bd50d21b620b7161c2"
        },
        {
            "accountid": 81069768,
            "type": 1,
            "name": "⑧ ҠƗ₱ɗєҠƗ₱.ᵉˣᵉ [⇄]",
            "url": "https://steamcommunity.com/id/KIPdeKIP/",
            "avatar": "92c669e44bebd106a94c578a07e655ce846891e5"
        },
        {
            "accountid": 117401395,
            "type": 1,
            "name": "Abrix",
            "url": "https://steamcommunity.com/id/callmeabrix/",
            "avatar": "b98d7a1b857f54a062d057b2227615297c18937d"
        },
        {
            "accountid": 173778670,
            "type": 1,
            "name": "Dokiiin",
            "url": "https://steamcommunity.com/id/dokiiin/",
            "avatar": "c7b7564589a7bcdb0b1b73841f0c60a638bcf982"
        },
        {
            "accountid": 172075261,
            "type": 1,
            "name": "Gamerkuipers",
            "url": "https://steamcommunity.com/id/Gamerkuipers/",
            "avatar": "bb7cb3edd7a7ac1230ecfef2a7823563447b4b94"
        },
        {
            "accountid": 118757284,
            "type": 1,
            "name": "[Сало322]",
            "url": "https://steamcommunity.com/profiles/76561198079023012/",
            "avatar": "39e750a0a1bad8489ef9a01dad851c5f45068754"
        },
        {
            "accountid": 60481136,
            "type": 1,
            "name": "Kiss_Of_Kill",
            "url": "https://steamcommunity.com/id/kiss_of_kill/",
            "avatar": "df21509e174474b24e83ebe6108f58db08716b35"
        },
        {
            "accountid": 65593260,
            "type": 1,
            "name": "HACKED",
            "url": "https://steamcommunity.com/id/nwinch/",
            "avatar": "97caee00eb9e2fd9f78eaf034b7f9f4d2fd9210d"
        },
        {
            "accountid": 113089434,
            "type": 1,
            "name": "DKA",
            "url": "https://steamcommunity.com/id/fabuless/",
            "avatar": "1e367e2d8c87cd1dc31323c18bb585dd7e76f23d"
        },
        {
            "accountid": 94663632,
            "type": 1,
            "name": "REX2630-CZ",
            "url": "https://steamcommunity.com/id/davidkonvin/",
            "avatar": "b04effccf062783c8e26028907448bbf27b1478f"
        },
        {
            "accountid": 141873956,
            "type": 1,
            "name": "ÐemøN",
            "url": "https://steamcommunity.com/id/demon69696/",
            "avatar": "1ea286928be0ee3a6217ecb9b6c14275e71b0e72"
        },
        {
            "accountid": 10675503,
            "type": 1,
            "name": "TheSurvivor",
            "url": "https://steamcommunity.com/id/TheSurv1v0r/",
            "avatar": "7171de9b8d784071da0c0da8b7aa97f38cdc3e56"
        },
        {
            "accountid": 891727840,
            "type": 1,
            "name": "Philth",
            "url": "https://steamcommunity.com/id/CanadianPhilth/",
            "avatar": "31086b76abafab7b1ae214c2532c0aa8fb2402fe"
        },
        {
            "accountid": 41202921,
            "type": 1,
            "name": "Dandey",
            "url": "https://steamcommunity.com/profiles/76561198001468649/",
            "avatar": "41e92573fe8918062c03def418231ffb5b599c1a"
        },
        {
            "accountid": 38705360,
            "type": 1,
            "name": "MartnK",
            "url": "https://steamcommunity.com/profiles/76561197998971088/",
            "avatar": "fef49e7fa7e1997310d705b2a6158ff8dc1cdfeb"
        },
        {
            "accountid": 33433253,
            "type": 1,
            "name": "maplesyrupghost",
            "url": "https://steamcommunity.com/id/maplesyrupghost/",
            "avatar": "285d635369473f75b75139b2b4e436661ae568a8"
        },
        {
            "accountid": 127878705,
            "type": 1,
            "name": "clevedon.mc",
            "url": "https://steamcommunity.com/id/clwxa/",
            "avatar": "34db23f961ea3a65d9fba473011302107b41914b"
        },
        {
            "accountid": 103265054,
            "type": 1,
            "name": "Arte dei Videogiochi",
            "url": "https://steamcommunity.com/id/artofvidya/",
            "avatar": "b698f81978cd408b5e210f5b5c09d308ae75165b"
        },
        {
            "accountid": 90036111,
            "type": 1,
            "name": "Psy0ch",
            "url": "https://steamcommunity.com/id/Psy0ch/",
            "avatar": "0b55a132a44b824cffd02466cf9859fda7de731e"
        },
        {
            "accountid": 170415313,
            "type": 1,
            "name": "Starless Pilgrim",
            "url": "https://steamcommunity.com/id/StarlessPilgrim/",
            "avatar": "8442685651231b08503c282a75c5f324df2ae085"
        },
        {
            "accountid": 296652229,
            "type": 1,
            "name": "W4RR1OR",
            "url": "https://steamcommunity.com/id/W4RR1OR/",
            "avatar": "eb455beaf533c637b296dc75462be1903eef8500"
        },
        {
            "accountid": 53051574,
            "type": 1,
            "name": "Capitão Claw",
            "url": "https://steamcommunity.com/profiles/76561198013317302/",
            "avatar": "222998849ddebe15c26222f9ece6a08e37d94c67"
        },
        {
            "accountid": 69541458,
            "type": 1,
            "name": "ObeseWhale",
            "url": "https://steamcommunity.com/id/obesewhale/",
            "avatar": "b5f8cb71e2246c39f1c7a9b54e22db1907ce989a"
        },
        {
            "accountid": 69267054,
            "type": 1,
            "name": "FIN",
            "url": "https://steamcommunity.com/id/fenetic/",
            "avatar": "87699c0a9cdbbbe2809d13da976ad45f839a8ea1"
        },
        {
            "accountid": 31840190,
            "type": 1,
            "name": "TandborsteN^",
            "url": "https://steamcommunity.com/id/Tanden/",
            "avatar": "6330c0531c83e7262767b52a29728f6801bcc289"
        },
        {
            "accountid": 12744164,
            "type": 1,
            "name": "Cos",
            "url": "https://steamcommunity.com/id/_C0S_/",
            "avatar": "7654bbd29949e98c9bebcf211e501c502f1261ac"
        },
        {
            "accountid": 232134058,
            "type": 1,
            "name": "UnmetPlayer",
            "url": "https://steamcommunity.com/id/unmet26/",
            "avatar": "ad4913f81a8e5616ca64c6f34fbcea1218a6c89d"
        },
        {
            "accountid": 364648574,
            "type": 1,
            "name": "enio",
            "url": "https://steamcommunity.com/id/scarymistake/",
            "avatar": "7f9ca6f49e6c5c332328ed404b8e6ad821753b2b"
        },
        {
            "accountid": 1043804178,
            "type": 1,
            "name": "GLOVEZ 1 2 3",
            "url": "https://steamcommunity.com/id/glovez123/",
            "avatar": "532a88e415c16e460ff65d777835ebe38cd49367"
        },
        {
            "accountid": 1053762784,
            "type": 1,
            "name": "Nitoned",
            "url": "https://steamcommunity.com/id/client/",
            "avatar": "2fb304488ae47a80a25217e54feb133db87d3ad1"
        },
        {
            "accountid": 20372931,
            "type": 1,
            "name": "dimon222",
            "url": "https://steamcommunity.com/id/dimon222/",
            "avatar": "9e760614fb4d5b5a86d9eefaaaf378bf17868102"
        },
        {
            "accountid": 85652392,
            "type": 1,
            "name": "PatchworkPrincess",
            "url": "https://steamcommunity.com/profiles/76561198045918120/",
            "avatar": "0a9ac9811e5f3d19cea525fdf6de7de60f4f6072"
        },
        {
            "accountid": 40955843,
            "type": 1,
            "name": "an0rose",
            "url": "https://steamcommunity.com/id/An0rose/",
            "avatar": "eecb34e26ea59067475bc411c73da82162960079"
        },
        {
            "accountid": 66683975,
            "type": 1,
            "name": "baalimv2",
            "url": "https://steamcommunity.com/profiles/76561198026949703/",
            "avatar": "6c0f5f1f8ec41f6a044a418acb2658dba20c7b9c"
        },
        {
            "accountid": 368980241,
            "type": 1,
            "name": "Necro",
            "url": "https://steamcommunity.com/profiles/76561198329245969/",
            "avatar": "950f9f3147d4c8530a5072825d01c34ee3f1afa1"
        },
        {
            "accountid": 1126625631,
            "type": 1,
            "name": "Araf-I.J.B ツ",
            "url": "https://steamcommunity.com/id/arafijb/",
            "avatar": "b199ea01b0fa8ee2ef1886ae756ee93c3dd3a6a0"
        },
        {
            "accountid": 1043533242,
            "type": 1,
            "name": "Ki77y666 | The Snow Leopard Neko",
            "url": "https://steamcommunity.com/id/Ki77y666/",
            "avatar": "22568c0f45d07678a91ef7e5a8d8e70f2abdea9c"
        },
        {
            "accountid": 54205148,
            "type": 1,
            "name": "Necronomicron",
            "url": "https://steamcommunity.com/id/necronomicron8/",
            "avatar": "798970dd357488907ac7ae219183a38e457aeabb"
        },
        {
            "accountid": 101248791,
            "type": 1,
            "name": "⭐BK84",
            "url": "https://steamcommunity.com/id/basimov/",
            "avatar": "e73e74a65dca67916ca3b996222d746726bf2035"
        },
        {
            "accountid": 10760761,
            "type": 1,
            "name": "JohCar",
            "url": "https://steamcommunity.com/id/Johcar/",
            "avatar": "d353bbef3d8a8b87c1b9391daa970a59465c6e4e"
        },
        {
            "accountid": 210670370,
            "type": 1,
            "name": "Swerdie",
            "url": "https://steamcommunity.com/profiles/76561198170936098/",
            "avatar": "3af7507f4f116ef3a6941d9ea3d7b39c299f464c"
        },
        {
            "accountid": 171256596,
            "type": 1,
            "name": "B3cold",
            "url": "https://steamcommunity.com/id/b3cold/",
            "avatar": "87bc7d05ac074be05e6b869a3c97ddf6b2802abe"
        },
        {
            "accountid": 46059863,
            "type": 1,
            "name": "⭐Lord RubiS⭐",
            "url": "https://steamcommunity.com/id/indemion666/",
            "avatar": "adfe5c9dbadb211c9e9bb7bd490371c2700106b9"
        },
        {
            "accountid": 135441743,
            "type": 1,
            "name": "ypsilon",
            "url": "https://steamcommunity.com/id/ypsilondaone/",
            "avatar": "213415f63f75f2d9b1936290c3a3f7a87ea13028"
        },
        {
            "accountid": 100789,
            "type": 1,
            "name": "Sepp",
            "url": "https://steamcommunity.com/id/Seppel/",
            "avatar": "58ae2fef4214d0b90eef58b6366aa42d0c47fe3d"
        },
        {
            "accountid": 45459732,
            "type": 1,
            "name": "0rangee",
            "url": "https://steamcommunity.com/id/utkuorange/",
            "avatar": "1109a4ab92374ac7bb47d351304fb208e98aea11"
        },
        {
            "accountid": 100652329,
            "type": 1,
            "name": "K0IN",
            "url": "https://steamcommunity.com/id/K0IN/",
            "avatar": "48b6bf49c0fe58f1a091bd03405483f5655f92c7"
        },
        {
            "accountid": 159788038,
            "type": 1,
            "name": "Vendal",
            "url": "https://steamcommunity.com/id/Vendal/",
            "avatar": "3d89e1a6f4fc0421a749ebfb6fa9b22dfeb0f226"
        },
        {
            "accountid": 334038110,
            "type": 1,
            "name": "LeaNy",
            "url": "https://steamcommunity.com/id/off1ean/",
            "avatar": "af6a683a6b239c01e7d3c9ce9b67814286e42a81"
        },
        {
            "accountid": 4145017,
            "type": 7,
            "name": "Steamworks Development",
            "url": "steamworks",
            "avatar": "3bdb2be55b3ffafff9f641f3a589848edc07ab1b"
        },
        {
            "accountid": 45040373,
            "type": 7,
            "name": "Destiny",
            "url": "DestinyTheGame",
            "avatar": "f7419597b5804a11db69fa49c63173430c0ca396"
        },
        {
            "accountid": 40425349,
            "type": 7,
            "name": "PlayStation Studios™",
            "url": "playstation",
            "avatar": "1a1321a8c79abf3ca25274be935b2d241f82848b"
        },
        {
            "accountid": 1012195,
            "type": 7,
            "name": "Square Enix",
            "url": "squareenix",
            "avatar": "2fe0615e013c887e87dd230e8268afdd15416f12"
        },
        {
            "accountid": 42567202,
            "type": 7,
            "name": "Bungie",
            "url": "bungieofficial",
            "avatar": "10819fbcab4e170d9ee0a87d4c0597c9bcd598d3"
        },
        {
            "accountid": 33273264,
            "type": 7,
            "name": "Capcom",
            "url": "capcom",
            "avatar": "6b62a91eb5a093261d8831d1908717bab0d687e9"
        },
        {
            "accountid": 44797534,
            "type": 7,
            "name": "Red Six Development",
            "url": "redsixdev",
            "avatar": "b551f6bfa030d73d633a3017e25df59af03ce108"
        },
        {
            "accountid": 44339928,
            "type": 7,
            "name": "Crystal Dynamics, Inc.",
            "url": "crystasldynamicsinc",
            "avatar": "2a4160790d454154cb9203ae91ceed1385fc1818"
        },
        {
            "accountid": 44797558,
            "type": 7,
            "name": "Dungeon Master Games",
            "url": "dungeonmastergames",
            "avatar": "239758e5ba6b4b4ca2157288041ae75a162d611a"
        },
        {
            "accountid": 4,
            "type": 7,
            "name": "Valve",
            "url": "Valve",
            "avatar": "7ba781b5f0b8a99d4cc0b0b0dcaa22df73db7db2"
        },
        {
            "accountid": 37913704,
            "type": 7,
            "name": "Respawn",
            "url": "respawnea",
            "avatar": "ec27b116a739a9b545eec153622541ac78421199"
        },
        {
            "accountid": 39322141,
            "type": 7,
            "name": "Amazon Games",
            "url": "amazongamestudios",
            "avatar": "0b5eabf233ae4378a22d36e735fe51c5e6df0d77"
        },
        {
            "accountid": 32528477,
            "type": 7,
            "name": "SEGA",
            "url": "SEGA",
            "avatar": "93aafaeb1ee958cc14bb78344df71c92d9734980"
        },
        {
            "accountid": 32988160,
            "type": 7,
            "name": "Psyonix",
            "url": "Psyonix",
            "avatar": "ccc88a65bdcfc01a3d97444afa1087233a375a8a"
        },
        {
            "accountid": 45360910,
            "type": 7,
            "name": "Horizon Franchise",
            "url": "HorizonFranchisePC",
            "avatar": "85ff204bad0d7d326e186694830940d8322e3f1a"
        },
        {
            "accountid": 8132109,
            "type": 7,
            "name": "Winged Cloud",
            "url": "wingedcloud",
            "avatar": "7ec14bc96955b5b72b07465b9501225b55d6b0c0"
        },
        {
            "accountid": 44982177,
            "type": 7,
            "name": "RGG Studio",
            "url": "RGGStudio",
            "avatar": "7b4d1b3fb818971aed807092338af9ed44bb80ed"
        },
        {
            "accountid": 33028765,
            "type": 7,
            "name": "Bethesda",
            "url": "bethesda",
            "avatar": "94307444005acb73afbadda08f17eb5692376efb"
        },
        {
            "accountid": 1541443,
            "type": 7,
            "name": "Rockstar Games",
            "url": "rockstargames_group",
            "avatar": "d83a1786f23929deb5f20326f128bbc13a9a1e85"
        },
        {
            "accountid": 46115001,
            "type": 7,
            "name": "Firstgamedevelopment",
            "url": "fgmdev",
            "avatar": "05957625a55a2d86ce501097936c6262710c76f8"
        }
    ]
}
```