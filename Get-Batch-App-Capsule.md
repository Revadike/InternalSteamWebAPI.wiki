# GET /broadcast/ajaxgetbatchappcapsuleinfo

## Important note
This endpoint was deactivated on May 4, 2023

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxgetbatchappcapsuleinfo`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appids` | string | Yes | Array of Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `apps[]` | array | The apps |
> | `apps[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `apps[].type` | string | The type |
> | `apps[].title` | string | The title |
> | `apps[].capsule` | string | URL of the capsule image |
> | `apps[].main_capsule` | string | URL of the main capsule image |
> | `apps[].tiny_capsule` | string | URL of the tiny capsule image |
> | `apps[].subid` | number | The subscription ID |
> | `apps[].orig_price_in_cents` | number | The original price (in cents) |
> | `apps[].orig_price` | string | The original price |
> | `apps[].price_in_cents` | number | The price (in cents) |
> | `apps[].price` | string | The price |
> | `apps[].is_free` | boolean | Whether the app is free |
> | `apps[].free_weekend_label` | string | `TODO` |
> | `apps[].library_asset` | string | URL of the library asset |
> | `apps[].discount_percent` | number | The discount percentage |
> | `apps[].rt_release_date` | number | Unix timestamp of the release date |
> | `apps[].release` | string | The release date (formatted) |
> | `apps[].reviews_filtered` | object | The filtered reviews |
> | `apps[].reviews_filtered.num_reviews` | number | The number of reviews |
> | `apps[].reviews_filtered.num_positive` | number | The number of positive reviews |
> | `apps[].reviews_filtered.score` | number | The score |
> | `apps[].reviews_filtered.label` | string | The label |
> | `apps[].reviews_unfiltered` | object | The unfiltered reviews |
> | `apps[].reviews_unfiltered.num_reviews` | number | The number of reviews |
> | `apps[].reviews_unfiltered.num_positive` | number | The number of positive reviews |
> | `apps[].reviews_unfiltered.score` | number | The score |
> | `apps[].reviews_unfiltered.label` | string | The label |
> | `apps[].content_descriptors[]` | array | The content descriptors |
> | `apps[].available_windows` | boolean | Whether it is available on Windows |
> | `apps[].available_mac` | boolean | Whether it is available on macOS |
> | `apps[].available_linux` | boolean | Whether it is available on Linux |
> | `apps[].screenshot_list[]` | array | The list of screenshots |
> | `apps[].microtrailer` | string | URL of the micro trailer |
> | `apps[].microtrailer_mp4` | string | URL of the micro trailer (MP4) |
> | `apps[].button_action` | string | The button action |
> | `apps[].tags[]` | array | The tags |
> | `apps[].tags[].name` | string | The name |
> | `apps[].tags[].tagid` | number | The tag ID |
> | `apps[].app_to_run` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) to launch |
> | `apps[].coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `apps[].early_access` | boolean | Whether the app is in early access |
> | `apps[].no_main_cap` | boolean | Whether the main capsule is missing |
> | `apps[].required_age` | number | The required age |
> | `apps[].support_vrhmd` | boolean | Whether it supports VR headsets |
> | `apps[].support_vrhmd_only` | boolean | Whether it only supports VR headsets |
> | `apps[].creator_clan_ids[]` | array | The account IDs of the creator groups |
> | `apps[].localized_langs[]` | array | The localized languages |
> | `apps[].deck_compatibility_category` | number | The Deck compatibility category |
> | `success` | number | Whether the request was successful |

> ### 404 Not Found
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetbatchappcapsuleinfo?appids=1012790,1056640,1092430,1097420,1147660,1151680,1178830,1180380,1194830,1252600,1254120,1352080,1370130,1374200,1377580,967050&cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "apps": [
        {
            "appid": 1012790,
            "type": "game",
            "title": "Into the Radius VR",
            "capsule": "1012790/header.jpg?t=1637492521",
            "main_capsule": "1012790/capsule_616x353.jpg?t=1637492521",
            "tiny_capsule": "1012790/capsule_sm_120.jpg?t=1637492521",
            "subid": 335526,
            "orig_price_in_cents": 2799,
            "orig_price": "",
            "price_in_cents": 2799,
            "price": "27,99€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1012790/library_600x900.jpg?t=1637492521",
            "discount_percent": 0,
            "rt_release_date": 1595254091,
            "release": "20 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 3064,
                "num_positive": 2800,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 3064,
                "num_positive": 2800,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1012790/ss_9eef75777727bb58f8a345038551e0ff84142a05.jpg?t=1637492521",
                "1012790/ss_3ffb8f2821d5bbda60d645359120288d3372d3c4.jpg?t=1637492521",
                "1012790/ss_4524a9ee4c2c1b3fb1918099193e299a7a8c32b8.jpg?t=1637492521",
                "1012790/ss_f732b44bf719007914c142a2ad62de0901a34c71.jpg?t=1637492521"
            ],
            "microtrailer": "256859052/microtrailer.webm?t=1636053166",
            "microtrailer_mp4": "256859052/microtrailer.mp4?t=1636053166",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Atmospheric",
                    "tagid": 4166
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "Post-apocalyptic",
                    "tagid": 3835
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Realistic",
                    "tagid": 4175
                }
            ],
            "app_to_run": 1012790,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1092430,
            "type": "game",
            "title": "Budget Cuts 2: Mission Insolvency",
            "capsule": "1092430/header.jpg?t=1642144613",
            "main_capsule": "1092430/capsule_616x353.jpg?t=1642144613",
            "tiny_capsule": "1092430/capsule_sm_120.jpg?t=1642144613",
            "subid": 367970,
            "orig_price_in_cents": 2499,
            "orig_price": "",
            "price_in_cents": 2499,
            "price": "24,99€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1092430/library_600x900.jpg?t=1642144613",
            "discount_percent": 0,
            "rt_release_date": 1576170000,
            "release": "12 Dec, 2019",
            "reviews_filtered": {
                "num_reviews": 313,
                "num_positive": 259,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 313,
                "num_positive": 259,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1092430/ss_39cb1f16fc45081cae6f3febbc7986e4ae2225e6.jpg?t=1642144613",
                "1092430/ss_917ad2e7095fd00421bc9ad7ce14a5710484324a.jpg?t=1642144613",
                "1092430/ss_226e4e870db0e7e5e856522cd3ca22ea1a66a4fd.jpg?t=1642144613",
                "1092430/ss_fa4550e91334b05defd71d2a1d57237cf780319e.jpg?t=1642144613"
            ],
            "microtrailer": "256768188/microtrailer.webm?t=1574947367",
            "microtrailer_mp4": "256768188/microtrailer.mp4?t=1574947367",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Stealth",
                    "tagid": 1687
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Robots",
                    "tagid": 5752
                },
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                }
            ],
            "app_to_run": 1092430,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [
                37700539
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                5,
                8,
                10
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1097420,
            "type": "game",
            "title": "No-brainer Heroes 挂机吧！勇者",
            "capsule": "1097420/header.jpg?t=1605081602",
            "main_capsule": "1097420/capsule_616x353.jpg?t=1605081602",
            "tiny_capsule": "1097420/capsule_sm_120.jpg?t=1605081602",
            "subid": 370051,
            "orig_price_in_cents": 819,
            "orig_price": "",
            "price_in_cents": 819,
            "price": "8,19€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1097420/library_600x900.jpg?t=1605081602",
            "discount_percent": 0,
            "rt_release_date": 1575029916,
            "release": "29 Nov, 2019",
            "reviews_filtered": {
                "num_reviews": 1265,
                "num_positive": 999,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1265,
                "num_positive": 999,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "1097420/ss_e32a0aa3318bbaa10fa35b12738883a828d2e600.jpg?t=1605081602",
                "1097420/ss_2335b5d0b72ef7bc077d9dfa327e771ae9570b9d.jpg?t=1605081602",
                "1097420/ss_f7b2d0f7be881da27e7ccd8153424988410719ae.jpg?t=1605081602",
                "1097420/ss_fc199e4dc2aeb987647d874d7d9801e9788f8ea3.jpg?t=1605081602"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256753579/microtrailer.webm?t=1563850029",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256753579/microtrailer.mp4?t=1563850029",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Idler",
                    "tagid": 615955
                },
                {
                    "name": "Clicker",
                    "tagid": 379975
                }
            ],
            "app_to_run": 1097420,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36382426
            ],
            "localized_langs": [
                0,
                6,
                7,
                10
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1147660,
            "type": "game",
            "title": "ArcheAge: Unchained",
            "capsule": "1147660/header.jpg?t=1638560845",
            "main_capsule": "1147660/capsule_616x353.jpg?t=1638560845",
            "tiny_capsule": "1147660/capsule_sm_120.jpg?t=1638560845",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "free_weekend_label": "",
            "library_asset": "1147660/library_600x900.jpg?t=1638560845",
            "discount_percent": "",
            "rt_release_date": 1571335200,
            "release": "17 Oct, 2019",
            "reviews_filtered": {
                "num_reviews": 3434,
                "num_positive": 2034,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 3434,
                "num_positive": 2034,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [
                1,
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1147660/ss_a3b7053b67902caafc44a3fcda730f49be9635ff.jpg?t=1638560845",
                "1147660/ss_1450e27d81b814645ce0854a5c60870b6f781ec9.jpg?t=1638560845",
                "1147660/ss_8e2126e8ead040463f27f26328a5a82175af97a9.jpg?t=1638560845"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256862968/microtrailer.webm?t=1638390118",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256862968/microtrailer.mp4?t=1638390118",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Violent",
                    "tagid": 4667
                },
                {
                    "name": "Sexual Content",
                    "tagid": 12095
                },
                {
                    "name": "Gore",
                    "tagid": 4345
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                }
            ],
            "app_to_run": 1147660,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                1,
                2
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1151680,
            "type": "game",
            "title": "Galactic Rangers VR",
            "capsule": "1151680/header.jpg?t=1644579864",
            "main_capsule": "1151680/capsule_616x353.jpg?t=1644579864",
            "tiny_capsule": "1151680/capsule_sm_120.jpg?t=1644579864",
            "subid": 392539,
            "orig_price_in_cents": 1079,
            "orig_price": "",
            "price_in_cents": 1079,
            "price": "10,79€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1151680/library_600x900.jpg?t=1644579864",
            "discount_percent": 0,
            "rt_release_date": 1572968400,
            "release": "5 Nov, 2019",
            "reviews_filtered": {
                "num_reviews": 27,
                "num_positive": 25,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 27,
                "num_positive": 25,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1151680/ss_24d664b14b5ef8480dbc63de0aa5a7275c66a937.jpg?t=1644579864",
                "1151680/ss_0d9e57982e83c41e6285de35f220b12bb56783bd.jpg?t=1644579864",
                "1151680/ss_9a9972da644239b82103493e51c2500adb8b0579.jpg?t=1644579864",
                "1151680/ss_d695624b82b386f647e37b653298bd1fe8e60d73.jpg?t=1644579864"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256824699/microtrailer.webm?t=1614943655",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256824699/microtrailer.mp4?t=1614943655",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Co-op Campaign",
                    "tagid": 4508
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                }
            ],
            "app_to_run": 1151680,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [
                39683704
            ],
            "localized_langs": [
                0,
                6,
                8
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1178830,
            "type": "game",
            "title": "Bright Memory: Infinite",
            "capsule": "1178830/header.jpg?t=1644728665",
            "main_capsule": "1178830/capsule_616x353.jpg?t=1644728665",
            "tiny_capsule": "1178830/capsule_sm_120.jpg?t=1644728665",
            "subid": 404909,
            "orig_price_in_cents": 1679,
            "orig_price": "",
            "price_in_cents": 1679,
            "price": "16,79€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1178830/library_600x900.jpg?t=1644728665",
            "discount_percent": 0,
            "rt_release_date": 1636678409,
            "release": "12 Nov, 2021",
            "reviews_filtered": {
                "num_reviews": 24629,
                "num_positive": 22908,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 24629,
                "num_positive": 22908,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1178830/ss_b017cf633a1e6b16f6d98aa93c23a349ff0de6de.jpg?t=1644728665",
                "1178830/ss_0e1e81e2320071530220c13de1568f30fb54e9b7.jpg?t=1644728665",
                "1178830/ss_8012f15b18bbf952ba38826426f37d745a6a2dd0.jpg?t=1644728665",
                "1178830/ss_7114b2a3f984dfb5a7e382e2a54e4e803267c820.jpg?t=1644728665"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256857788/microtrailer.webm?t=1635429742",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256857788/microtrailer.mp4?t=1635429742",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Female Protagonist",
                    "tagid": 7208
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Sexual Content",
                    "tagid": 12095
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "Gore",
                    "tagid": 4345
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                }
            ],
            "app_to_run": 1178830,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                8438467
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                4,
                6,
                7,
                8,
                10,
                22,
                27
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1180380,
            "type": "game",
            "title": "Stay Out",
            "capsule": "1180380/header.jpg?t=1640003164",
            "main_capsule": "1180380/capsule_616x353.jpg?t=1640003164",
            "tiny_capsule": "1180380/capsule_sm_120.jpg?t=1640003164",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "free_weekend_label": "",
            "library_asset": "1180380/library_600x900.jpg?t=1640003164",
            "discount_percent": "",
            "rt_release_date": 1574843040,
            "release": "27 Nov, 2019",
            "reviews_filtered": {
                "num_reviews": 12669,
                "num_positive": 6830,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 12669,
                "num_positive": 6830,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1180380/ss_b1e89982377a4d8f2602fe5986169021d1f9364c.jpg?t=1640003164",
                "1180380/ss_7851deb3127dc4e23afa20e5e66b61066c62d605.jpg?t=1640003164",
                "1180380/ss_d2f84882f370b61ad85424aafb3e856c185fd96d.jpg?t=1640003164",
                "1180380/ss_998deb4c5eadfa49a65e556bf6a1ae569d60427c.jpg?t=1640003164"
            ],
            "microtrailer": "256765374/microtrailer.webm?t=1572363200",
            "microtrailer_mp4": "256765374/microtrailer.mp4?t=1572363200",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Online Co-Op",
                    "tagid": 3843
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Zombies",
                    "tagid": 1659
                },
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "Action",
                    "tagid": 19
                }
            ],
            "app_to_run": 1180380,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                8
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1194830,
            "type": "game",
            "title": "Master Bladesmith",
            "capsule": "1194830/header.jpg?t=1624825867",
            "main_capsule": "1194830/capsule_616x353.jpg?t=1624825867",
            "tiny_capsule": "1194830/capsule_sm_120.jpg?t=1624825867",
            "subid": 411490,
            "orig_price_in_cents": 2499,
            "orig_price": "",
            "price_in_cents": 2499,
            "price": "24,99€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1194830/library_600x900.jpg?t=1624825867",
            "discount_percent": 0,
            "rt_release_date": 1580756329,
            "release": "3 Feb, 2020",
            "reviews_filtered": {
                "num_reviews": 275,
                "num_positive": 245,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 275,
                "num_positive": 245,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1194830/ss_36e526652824a36d92507ae745657356ec4dfaea.jpg?t=1624825867",
                "1194830/ss_352acfa230ca226dcdf50d2594da3bac39d4d477.jpg?t=1624825867",
                "1194830/ss_b826d18943d1e1186b42cbb097cb849745eaa583.jpg?t=1624825867",
                "1194830/ss_86b70adf564c9ac1e42ae3062be0cd4604b658d8.jpg?t=1624825867"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256768264/microtrailer.webm?t=1575581490",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256768264/microtrailer.mp4?t=1575581490",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Crafting",
                    "tagid": 1702
                }
            ],
            "app_to_run": 1194830,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1252600,
            "type": "game",
            "title": "ANOTHER EDEN",
            "capsule": "1252600/header.jpg?t=1639451442",
            "main_capsule": "1252600/capsule_616x353.jpg?t=1639451442",
            "tiny_capsule": "1252600/capsule_sm_120.jpg?t=1639451442",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "free_weekend_label": "",
            "library_asset": "1252600/library_600x900.jpg?t=1639451442",
            "discount_percent": "",
            "rt_release_date": 1617163819,
            "release": "31 Mar, 2021",
            "reviews_filtered": {
                "num_reviews": 1069,
                "num_positive": 737,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 1069,
                "num_positive": 737,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1252600/ss_f999e7f4ed886c3f158ec1ff67b138387d90a2cc.jpg?t=1639451442",
                "1252600/ss_1390874b50ab8011d4b95fbfa4737d23611ad76f.jpg?t=1639451442",
                "1252600/ss_647d190eab07ba65f22e8f673648669d2f03721c.jpg?t=1639451442",
                "1252600/ss_83e869d20e041ca89c28b84709f245dfdc39a065.jpg?t=1639451442"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256864907/microtrailer.webm?t=1639451431",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256864907/microtrailer.mp4?t=1639451431",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "JRPG",
                    "tagid": 4434
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Time Travel",
                    "tagid": 10679
                },
                {
                    "name": "Fantasy",
                    "tagid": 1684
                },
                {
                    "name": "2.5D",
                    "tagid": 4975
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Anime",
                    "tagid": 4085
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                }
            ],
            "app_to_run": 1252600,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                4,
                7,
                10
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1370130,
            "type": "game",
            "title": "Rezzil Index / Lite",
            "capsule": "1370130/header.jpg?t=1627046480",
            "main_capsule": "1370130/capsule_616x353.jpg?t=1627046480",
            "tiny_capsule": "1370130/capsule_sm_120.jpg?t=1627046480",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "free_weekend_label": "",
            "library_asset": "1370130/library_600x900.jpg?t=1627046480",
            "discount_percent": "",
            "rt_release_date": 1611014445,
            "release": "19 Jan, 2021",
            "reviews_filtered": {
                "num_reviews": 16,
                "num_positive": 16,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 16,
                "num_positive": 16,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1370130/ss_b9a9cc719e1d05f376a8416737ae7c6db789333f.jpg?t=1627046480",
                "1370130/ss_02655c08030b268aa68d7e7b69ec8700d1917598.jpg?t=1627046480",
                "1370130/ss_d40a2c19cdc9b77290cf5fc4a6f869fa59866c9c.jpg?t=1627046480",
                "1370130/ss_4cb50a1524d1f9552a80d2d58eebe849a43ffde2.jpg?t=1627046480"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256804382/microtrailer.webm?t=1627046461",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256804382/microtrailer.mp4?t=1627046461",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Sports",
                    "tagid": 701
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "eSports",
                    "tagid": 5055
                },
                {
                    "name": "Physics",
                    "tagid": 3968
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Asynchronous Multiplayer",
                    "tagid": 17770
                },
                {
                    "name": "Realistic",
                    "tagid": 4175
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "3D",
                    "tagid": 4191
                }
            ],
            "app_to_run": 1370130,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                1,
                4,
                5,
                6,
                10,
                27
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1374200,
            "type": "game",
            "title": "Lockdown VR: Kidnapped",
            "capsule": "1374200/header.jpg?t=1597920108",
            "main_capsule": "1374200/capsule_616x353.jpg?t=1597920108",
            "tiny_capsule": "1374200/capsule_sm_120.jpg?t=1597920108",
            "subid": 481984,
            "orig_price_in_cents": 819,
            "orig_price": "",
            "price_in_cents": 819,
            "price": "8,19€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "1374200/library_600x900.jpg?t=1597920108",
            "discount_percent": 0,
            "rt_release_date": 1597920113,
            "release": "20 Aug, 2020",
            "reviews_filtered": {
                "num_reviews": 9,
                "num_positive": 8,
                "score": 0,
                "label": "9 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 9,
                "num_positive": 8,
                "score": 0,
                "label": "9 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1374200/ss_5c899bcb2cbc3b3b8fdad7ab5f7fae704986bc82.jpg?t=1597920108",
                "1374200/ss_cec9c8223160a88d012c79762bf555b6f8c01ed3.jpg?t=1597920108",
                "1374200/ss_e12e14a921bc79a28c800136488afdab1f8431e3.jpg?t=1597920108",
                "1374200/ss_1e474345744525b4da72d70c2962efc53cd9c789.jpg?t=1597920108"
            ],
            "microtrailer": "256792967/microtrailer.webm?t=1596313598",
            "microtrailer_mp4": "256792967/microtrailer.mp4?t=1596313598",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Investigation",
                    "tagid": 8369
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Puzzle Platformer",
                    "tagid": 5537
                },
                {
                    "name": "Mystery Dungeon",
                    "tagid": 198631
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Funny",
                    "tagid": 4136
                }
            ],
            "app_to_run": 1374200,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 1377580,
            "type": "game",
            "title": "Soulworker",
            "capsule": "1377580/header.jpg?t=1645081525",
            "main_capsule": "1377580/capsule_616x353.jpg?t=1645081525",
            "tiny_capsule": "1377580/capsule_sm_120.jpg?t=1645081525",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "free_weekend_label": "",
            "library_asset": "1377580/library_600x900.jpg?t=1645081525",
            "discount_percent": "",
            "rt_release_date": 1620867360,
            "release": "13 May, 2021",
            "reviews_filtered": {
                "num_reviews": 7624,
                "num_positive": 5799,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 7624,
                "num_positive": 5799,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [
                1,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1377580/ss_91b90dc6eefbb400ce90802503bce9d00fe825a2.jpg?t=1645081525"
            ],
            "microtrailer": "256850763/microtrailer.webm?t=1631156834",
            "microtrailer_mp4": "256850763/microtrailer.mp4?t=1631156834",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Anime",
                    "tagid": 4085
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Sexual Content",
                    "tagid": 12095
                },
                {
                    "name": "Nudity",
                    "tagid": 6650
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Action RPG",
                    "tagid": 4231
                },
                {
                    "name": "Hack and Slash",
                    "tagid": 1646
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                }
            ],
            "app_to_run": 1377580,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                7
            ],
            "deck_compatibility_category": 1
        },
        {
            "appid": 967050,
            "type": "game",
            "title": "Pacify",
            "capsule": "967050/header.jpg?t=1639171467",
            "main_capsule": "967050/capsule_616x353.jpg?t=1639171467",
            "tiny_capsule": "967050/capsule_sm_120.jpg?t=1639171467",
            "subid": 316741,
            "orig_price_in_cents": 399,
            "orig_price": "",
            "price_in_cents": 399,
            "price": "3,99€",
            "is_free": false,
            "free_weekend_label": "",
            "library_asset": "967050/library_600x900.jpg?t=1639171467",
            "discount_percent": 0,
            "rt_release_date": 1550865738,
            "release": "22 Feb, 2019",
            "reviews_filtered": {
                "num_reviews": 23318,
                "num_positive": 20678,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 23318,
                "num_positive": 20678,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "967050/ss_cae7f7fdc93c2ac0cd52dfe86c587b7d98db4f6b.jpg?t=1639171467",
                "967050/ss_1e49cd6687fc5de595f727e61e594004e7cb6c40.jpg?t=1639171467",
                "967050/ss_11b6f6e646370dd236f175e2ac6bc054dc979c1b.jpg?t=1639171467",
                "967050/ss_50ca1ab00c1f42df947876e0b66358e7a7e16623.jpg?t=1639171467"
            ],
            "microtrailer": "https://cdn.akamai.steamstatic.com/steam/apps/256740850/microtrailer.webm?t=1547910096",
            "microtrailer_mp4": "https://cdn.akamai.steamstatic.com/steam/apps/256740850/microtrailer.mp4?t=1547910096",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Survival Horror",
                    "tagid": 3978
                },
                {
                    "name": "Online Co-Op",
                    "tagid": 3843
                },
                {
                    "name": "Psychological Horror",
                    "tagid": 1721
                },
                {
                    "name": "Thriller",
                    "tagid": 4064
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                }
            ],
            "app_to_run": 967050,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                1,
                2,
                3,
                4,
                5,
                6,
                7,
                8,
                9,
                10,
                11,
                12,
                21,
                22,
                27
            ],
            "deck_compatibility_category": 1
        }
    ],
    "success": 1
}
```