# GET /broadcast/ajaxgetbatchappcapsuleinfo

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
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
> | `appids` | string | `TODO` | `TODO` |
> | `cc` | string | `TODO` | `TODO` |
> | `l` | string | `TODO` | `TODO` |
> | `origin` | string | `TODO` | `TODO` |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `apps[]` | array | `TODO` |
> | `apps[].appid` | number | `TODO` |
> | `apps[].type` | string | `TODO` |
> | `apps[].title` | string | `TODO` |
> | `apps[].capsule` | string | `TODO` |
> | `apps[].main_capsule` | string | `TODO` |
> | `apps[].tiny_capsule` | string | `TODO` |
> | `apps[].subid` | number | `TODO` |
> | `apps[].orig_price_in_cents` | number | `TODO` |
> | `apps[].orig_price` | string | `TODO` |
> | `apps[].price_in_cents` | number | `TODO` |
> | `apps[].price` | string | `TODO` |
> | `apps[].is_free` | boolean | `TODO` |
> | `apps[].library_asset` | string | `TODO` |
> | `apps[].discount_percent` | number | `TODO` |
> | `apps[].rt_release_date` | number | `TODO` |
> | `apps[].release` | string | `TODO` |
> | `apps[].reviews_filtered` | object | `TODO` |
> | `apps[].reviews_filtered.num_reviews` | number | `TODO` |
> | `apps[].reviews_filtered.num_positive` | number | `TODO` |
> | `apps[].reviews_filtered.score` | number | `TODO` |
> | `apps[].reviews_filtered.label` | string | `TODO` |
> | `apps[].reviews_unfiltered` | object | `TODO` |
> | `apps[].reviews_unfiltered.num_reviews` | number | `TODO` |
> | `apps[].reviews_unfiltered.num_positive` | number | `TODO` |
> | `apps[].reviews_unfiltered.score` | number | `TODO` |
> | `apps[].reviews_unfiltered.label` | string | `TODO` |
> | `apps[].content_descriptors[]` | array | `TODO` |
> | `apps[].available_windows` | boolean | `TODO` |
> | `apps[].available_mac` | boolean | `TODO` |
> | `apps[].available_linux` | boolean | `TODO` |
> | `apps[].screenshot_list[]` | array | `TODO` |
> | `apps[].screenshot_list[].0` | string | `TODO` |
> | `apps[].screenshot_list[].1` | string | `TODO` |
> | `apps[].screenshot_list[].2` | string | `TODO` |
> | `apps[].screenshot_list[].3` | string | `TODO` |
> | `apps[].screenshot_list[].4` | string | `TODO` |
> | `apps[].screenshot_list[].5` | string | `TODO` |
> | `apps[].screenshot_list[].6` | string | `TODO` |
> | `apps[].screenshot_list[].7` | string | `TODO` |
> | `apps[].screenshot_list[].8` | string | `TODO` |
> | `apps[].screenshot_list[].9` | string | `TODO` |
> | `apps[].screenshot_list[].10` | string | `TODO` |
> | `apps[].screenshot_list[].11` | string | `TODO` |
> | `apps[].screenshot_list[].12` | string | `TODO` |
> | `apps[].screenshot_list[].13` | string | `TODO` |
> | `apps[].screenshot_list[].14` | string | `TODO` |
> | `apps[].screenshot_list[].15` | string | `TODO` |
> | `apps[].screenshot_list[].16` | string | `TODO` |
> | `apps[].screenshot_list[].17` | string | `TODO` |
> | `apps[].screenshot_list[].18` | string | `TODO` |
> | `apps[].screenshot_list[].19` | string | `TODO` |
> | `apps[].screenshot_list[].20` | string | `TODO` |
> | `apps[].screenshot_list[].21` | string | `TODO` |
> | `apps[].screenshot_list[].22` | string | `TODO` |
> | `apps[].screenshot_list[].23` | string | `TODO` |
> | `apps[].screenshot_list[].24` | string | `TODO` |
> | `apps[].screenshot_list[].25` | string | `TODO` |
> | `apps[].screenshot_list[].26` | string | `TODO` |
> | `apps[].screenshot_list[].27` | string | `TODO` |
> | `apps[].screenshot_list[].28` | string | `TODO` |
> | `apps[].screenshot_list[].29` | string | `TODO` |
> | `apps[].screenshot_list[].30` | string | `TODO` |
> | `apps[].screenshot_list[].31` | string | `TODO` |
> | `apps[].microtrailer` | string | `TODO` |
> | `apps[].microtrailer_mp4` | string | `TODO` |
> | `apps[].button_action` | string | `TODO` |
> | `apps[].tags[]` | array | `TODO` |
> | `apps[].tags[].name` | string | `TODO` |
> | `apps[].tags[].tagid` | number | `TODO` |
> | `apps[].app_to_run` | number | `TODO` |
> | `apps[].coming_soon` | boolean | `TODO` |
> | `apps[].early_access` | boolean | `TODO` |
> | `apps[].no_main_cap` | boolean | `TODO` |
> | `apps[].required_age` | number | `TODO` |
> | `apps[].support_vrhmd` | boolean | `TODO` |
> | `apps[].support_vrhmd_only` | boolean | `TODO` |
> | `apps[].creator_clan_ids[]` | array | `TODO` |
> | `apps[].localized_langs[]` | array | `TODO` |
> | `success` | number | `TODO` |


## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetbatchappcapsuleinfo?appids=2800,2810,2820,283160,2870,363360,375910,401760,430210,609150,647590&cc=NL&l=english&origin=https:%2F%2Fstore.steampowered.com
```
```json
{
    "apps": [
        {
            "appid": 2800,
            "type": "game",
            "title": "X2: The Threat",
            "capsule": "2800/header.jpg?t=1598361540",
            "main_capsule": "2800/capsule_616x353.jpg?t=1598361540",
            "tiny_capsule": "2800/capsule_sm_120.jpg?t=1598361540",
            "subid": 100,
            "orig_price_in_cents": 499,
            "orig_price": "4,99€",
            "price_in_cents": 249,
            "price": "2,49€",
            "is_free": false,
            "library_asset": "2800/library_600x900.jpg?t=1598361540",
            "discount_percent": 50,
            "rt_release_date": 1153465200,
            "release": "21 Jul, 2006",
            "reviews_filtered": {
                "num_reviews": 288,
                "num_positive": 238,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 288,
                "num_positive": 238,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "2800/0000000397.jpg?t=1598361540",
                "2800/0000000398.jpg?t=1598361540",
                "2800/0000000399.jpg?t=1598361540",
                "2800/0000000400.jpg?t=1598361540"
            ],
            "microtrailer": "5968/microtrailer.webm?t=1447353615",
            "microtrailer_mp4": "5968/microtrailer.mp4?t=1447353615",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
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
                    "name": "Sci-fi",
                    "tagid": 3942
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
                    "name": "Economy",
                    "tagid": 4695
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "Trading",
                    "tagid": 4202
                }
            ],
            "app_to_run": 2800,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32942949
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                5,
                8,
                12,
                19
            ]
        },
        {
            "appid": 2810,
            "type": "game",
            "title": "X3: Reunion",
            "capsule": "2810/header.jpg?t=1598361614",
            "main_capsule": "2810/capsule_616x353.jpg?t=1598361614",
            "tiny_capsule": "2810/capsule_sm_120.jpg?t=1598361614",
            "subid": 101,
            "orig_price_in_cents": 999,
            "orig_price": "9,99€",
            "price_in_cents": 499,
            "price": "4,99€",
            "is_free": false,
            "library_asset": "2810/library_600x900.jpg?t=1598361614",
            "discount_percent": 50,
            "rt_release_date": 1153465200,
            "release": "21 Jul, 2006",
            "reviews_filtered": {
                "num_reviews": 403,
                "num_positive": 294,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 403,
                "num_positive": 294,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "2810/0000000402.jpg?t=1598361614",
                "2810/0000000403.jpg?t=1598361614",
                "2810/0000000404.jpg?t=1598361614",
                "2810/0000000405.jpg?t=1598361614"
            ],
            "microtrailer": "5968/microtrailer.webm?t=1447353615",
            "microtrailer_mp4": "5968/microtrailer.mp4?t=1447353615",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "Economy",
                    "tagid": 4695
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
                    "name": "Flight",
                    "tagid": 15045
                }
            ],
            "app_to_run": 2810,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32942949
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                5,
                6,
                7,
                8,
                12,
                19
            ]
        },
        {
            "appid": 2820,
            "type": "game",
            "title": "X3: Terran Conflict",
            "capsule": "2820/header.jpg?t=1617705027",
            "main_capsule": "2820/capsule_616x353.jpg?t=1617705027",
            "tiny_capsule": "2820/capsule_sm_120.jpg?t=1617705027",
            "subid": 1040,
            "orig_price_in_cents": 1599,
            "orig_price": "15,99€",
            "price_in_cents": 799,
            "price": "7,99€",
            "is_free": false,
            "library_asset": "2820/library_600x900.jpg?t=1617705027",
            "discount_percent": 50,
            "rt_release_date": 1224140400,
            "release": "16 Oct, 2008",
            "reviews_filtered": {
                "num_reviews": 1709,
                "num_positive": 1456,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1709,
                "num_positive": 1456,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "2820/0000005344.jpg?t=1617705027",
                "2820/0000005345.jpg?t=1617705027",
                "2820/0000005346.jpg?t=1617705027",
                "2820/0000005347.jpg?t=1617705027"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/5785/microtrailer.webm?t=1447353269",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/5785/microtrailer.mp4?t=1447353269",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Trading",
                    "tagid": 4202
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Economy",
                    "tagid": 4695
                }
            ],
            "app_to_run": 2820,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32942949
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                5,
                6,
                7,
                8,
                10,
                12,
                19
            ]
        },
        {
            "appid": 283160,
            "type": "game",
            "title": "House of the Dying Sun",
            "capsule": "283160/header.jpg?t=1577079246",
            "main_capsule": "283160/capsule_616x353.jpg?t=1577079246",
            "tiny_capsule": "283160/capsule_sm_120.jpg?t=1577079246",
            "subid": 38986,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 679,
            "price": "6,79€",
            "is_free": false,
            "library_asset": "283160/library_600x900.jpg?t=1577079246",
            "discount_percent": 66,
            "rt_release_date": 1478026452,
            "release": "1 Nov, 2016",
            "reviews_filtered": {
                "num_reviews": 1370,
                "num_positive": 1238,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1370,
                "num_positive": 1238,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "283160/ss_9b37494a4e196b257bdcff87b9a8e6d7b951c8b6.jpg?t=1577079246",
                "283160/ss_a53d67aecc9f6437ed6bd982721b0e0445f224f9.jpg?t=1577079246",
                "283160/ss_c91a31528db74b6ec18177aaf2b8c3bde37587a6.jpg?t=1577079246",
                "283160/ss_9a26ef270ce4f29c3ad3ffacffff893e84a4072d.jpg?t=1577079246"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256664552/microtrailer.webm?t=1464274870",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256664552/microtrailer.mp4?t=1464274870",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Flight",
                    "tagid": 15045
                }
            ],
            "app_to_run": 283160,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 2870,
            "type": "game",
            "title": "X Rebirth",
            "capsule": "2870/header.jpg?t=1611605118",
            "main_capsule": "2870/capsule_616x353.jpg?t=1611605118",
            "tiny_capsule": "2870/capsule_sm_120.jpg?t=1611605118",
            "subid": 30310,
            "orig_price_in_cents": 2999,
            "orig_price": "29,99€",
            "price_in_cents": 1499,
            "price": "14,99€",
            "is_free": false,
            "library_asset": "2870/library_600x900.jpg?t=1611605118",
            "discount_percent": 50,
            "rt_release_date": 1384516740,
            "release": "15 Nov, 2013",
            "reviews_filtered": {
                "num_reviews": 5023,
                "num_positive": 2056,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 5023,
                "num_positive": 2056,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "2870/ss_14acb03326709f51a0303a1be7ee73713e74b292.jpg?t=1611605118",
                "2870/ss_362d9cd877666525627d99e0141e2fdc5a40fed4.jpg?t=1611605118",
                "2870/ss_fcb31a49d3f80918b25ee8c587d190220b9bf0c2.jpg?t=1611605118",
                "2870/ss_4ad3baeb96d144ec35af90b246c5cbe410c6a77c.jpg?t=1611605118"
            ],
            "microtrailer": "256676399/microtrailer.webm?t=1481819088",
            "microtrailer_mp4": "256676399/microtrailer.mp4?t=1481819088",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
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
                    "name": "Economy",
                    "tagid": 4695
                },
                {
                    "name": "Trading",
                    "tagid": 4202
                }
            ],
            "app_to_run": 2870,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32942949
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                4,
                6,
                7,
                8
            ]
        },
        {
            "appid": 363360,
            "type": "game",
            "title": "Interstellar Rift",
            "capsule": "363360/header.jpg?t=1608771955",
            "main_capsule": "363360/capsule_616x353.jpg?t=1608771955",
            "tiny_capsule": "363360/capsule_sm_120.jpg?t=1608771955",
            "subid": 65298,
            "orig_price_in_cents": 1799,
            "orig_price": "17,99€",
            "price_in_cents": 1079,
            "price": "10,79€",
            "is_free": false,
            "library_asset": "363360/library_600x900.jpg?t=1608771955",
            "discount_percent": 40,
            "rt_release_date": 1600963200,
            "release": "24 Sep, 2020",
            "reviews_filtered": {
                "num_reviews": 1137,
                "num_positive": 811,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1137,
                "num_positive": 811,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "363360/ss_7c086f7ed1b87218b9132e71a08ea71368e259d5.jpg?t=1608771955",
                "363360/ss_3be5d48d963e0b77dedb054486774acdc18b9c43.jpg?t=1608771955",
                "363360/ss_33ac4b7b4d734e5f7b16f512d5595829e200d76e.jpg?t=1608771955",
                "363360/ss_59a47b89909bc3445b42fcbfb70b73a6e234c65c.jpg?t=1608771955"
            ],
            "microtrailer": "256799073/microtrailer.webm?t=1598725776",
            "microtrailer_mp4": "256799073/microtrailer.mp4?t=1598725776",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Crafting",
                    "tagid": 1702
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
                    "name": "Mining",
                    "tagid": 5981
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                }
            ],
            "app_to_run": 363360,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                1137099
            ],
            "localized_langs": [
                0,
                1,
                2,
                5,
                6,
                8,
                10
            ]
        },
        {
            "appid": 375910,
            "type": "game",
            "title": "Anno 2205™",
            "capsule": "375910/header.jpg?t=1617125892",
            "main_capsule": "375910/capsule_616x353.jpg?t=1617125892",
            "tiny_capsule": "375910/capsule_sm_120.jpg?t=1617125892",
            "subid": 83771,
            "orig_price_in_cents": 3999,
            "orig_price": "39,99€",
            "price_in_cents": 999,
            "price": "9,99€",
            "is_free": false,
            "library_asset": "375910/library_600x900.jpg?t=1617125892",
            "discount_percent": 75,
            "rt_release_date": 1446505200,
            "release": "3 Nov, 2015",
            "reviews_filtered": {
                "num_reviews": 4537,
                "num_positive": 3153,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 4537,
                "num_positive": 3153,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "375910/ss_21fac098cd7fbc6f35e443ab46baebafe4857856.jpg?t=1617125892",
                "375910/ss_b85d5da5e99e5eeecde7645831c61abcfca74f9a.jpg?t=1617125892",
                "375910/ss_b17603c33eb4b160e7257b3616fb76acecd3c763.jpg?t=1617125892",
                "375910/ss_d7e66b572dfcf8e68527dc9c92f8ece94871dc64.jpg?t=1617125892"
            ],
            "microtrailer": "",
            "microtrailer_mp4": "",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "City Builder",
                    "tagid": 4328
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Economy",
                    "tagid": 4695
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Management",
                    "tagid": 12472
                },
                {
                    "name": "Resource Management",
                    "tagid": 8945
                }
            ],
            "app_to_run": 375910,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33075774
            ],
            "localized_langs": [
                0,
                1,
                2,
                5,
                8,
                12
            ]
        },
        {
            "appid": 401760,
            "type": "game",
            "title": "Drone Swarm",
            "capsule": "401760/header.jpg?t=1608643803",
            "main_capsule": "401760/capsule_616x353.jpg?t=1608643803",
            "tiny_capsule": "401760/capsule_sm_120.jpg?t=1608643803",
            "subid": 78392,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 1599,
            "price": "15,99€",
            "is_free": false,
            "library_asset": "401760/library_600x900.jpg?t=1608643803",
            "discount_percent": 20,
            "rt_release_date": 1603180800,
            "release": "20 Oct, 2020",
            "reviews_filtered": {
                "num_reviews": 140,
                "num_positive": 92,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 140,
                "num_positive": 92,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "401760/ss_3c0e5f1b8e15d025e41c764d7406779148ccbdb7.jpg?t=1608643803",
                "401760/ss_07caac5e6187c93cd0e5d8ee48d3e12eee33a681.jpg?t=1608643803",
                "401760/ss_324c6f0351addab40971e4c228fec245139d767d.jpg?t=1608643803",
                "401760/ss_370ebe3ca4172e06ad1de71af2f7ec0027efe34d.jpg?t=1608643803"
            ],
            "microtrailer": "256798058/microtrailer.webm?t=1605286640",
            "microtrailer_mp4": "256798058/microtrailer.mp4?t=1605286640",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Real Time Tactics",
                    "tagid": 3813
                },
                {
                    "name": "Combat",
                    "tagid": 3993
                },
                {
                    "name": "Physics",
                    "tagid": 3968
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "RTS",
                    "tagid": 1676
                }
            ],
            "app_to_run": 401760,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32942452
            ],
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
                10,
                12,
                21,
                22
            ]
        },
        {
            "appid": 430210,
            "type": "game",
            "title": "Megaton Rainfall",
            "capsule": "430210/header.jpg?t=1572861367",
            "main_capsule": "430210/capsule_616x353.jpg?t=1572861367",
            "tiny_capsule": "430210/capsule_sm_120.jpg?t=1572861367",
            "subid": 89217,
            "orig_price_in_cents": 1599,
            "orig_price": "15,99€",
            "price_in_cents": 591,
            "price": "5,91€",
            "is_free": false,
            "library_asset": "430210/library_600x900.jpg?t=1572861367",
            "discount_percent": 63,
            "rt_release_date": 1510942087,
            "release": "17 Nov, 2017",
            "reviews_filtered": {
                "num_reviews": 1161,
                "num_positive": 837,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1161,
                "num_positive": 837,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "430210/ss_dcd6e7de207b31ab2cd0239e753501a64607cc4a.jpg?t=1572861367",
                "430210/ss_83265599639cae86366c989db13932e74d5f8826.jpg?t=1572861367",
                "430210/ss_d9044df0aab447d2d54e8a0d5f44179d8ec4649e.jpg?t=1572861367",
                "430210/ss_20781e960acfcaadafb532aa2c281f6fb82594a6.jpg?t=1572861367"
            ],
            "microtrailer": "256692224/microtrailer.webm?t=1502322063",
            "microtrailer_mp4": "256692224/microtrailer.mp4?t=1502322063",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Destruction",
                    "tagid": 5363
                },
                {
                    "name": "Superhero",
                    "tagid": 1671
                },
                {
                    "name": "Open World",
                    "tagid": 1695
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
                    "name": "God Game",
                    "tagid": 5300
                },
                {
                    "name": "Violent",
                    "tagid": 4667
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                }
            ],
            "app_to_run": 430210,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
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
                10,
                22
            ]
        },
        {
            "appid": 609150,
            "type": "game",
            "title": "STAR OCEAN™ - THE LAST HOPE -™ 4K & Full HD Remaster",
            "capsule": "609150/header.jpg?t=1549382904",
            "main_capsule": "609150/capsule_616x353.jpg?t=1549382904",
            "tiny_capsule": "609150/capsule_sm_120.jpg?t=1549382904",
            "subid": 216135,
            "orig_price_in_cents": 2099,
            "orig_price": "20,99€",
            "price_in_cents": 1049,
            "price": "10,49€",
            "is_free": false,
            "library_asset": "609150/library_600x900.jpg?t=1549382904",
            "discount_percent": 50,
            "rt_release_date": 1511887860,
            "release": "28 Nov, 2017",
            "reviews_filtered": {
                "num_reviews": 976,
                "num_positive": 688,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 976,
                "num_positive": 688,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "609150/ss_728e3de828eff72fc3f6e4761102298bac62ed12.jpg?t=1549382904",
                "609150/ss_647de7a7917aa1687d8a6c25aa5b6a2d8116c101.jpg?t=1549382904",
                "609150/ss_20d70b0167a1fcd8e211baa1586e81c328bf6371.jpg?t=1549382904",
                "609150/ss_1ec2864de5c94e49fd753932ecf98ebfeaeec7a2.jpg?t=1549382904"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256698189/microtrailer.webm?t=1511886929",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256698189/microtrailer.mp4?t=1511886929",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "JRPG",
                    "tagid": 4434
                },
                {
                    "name": "Anime",
                    "tagid": 4085
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Great Soundtrack",
                    "tagid": 1756
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 609150,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": "12",
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                1012195
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                5,
                10
            ]
        },
        {
            "appid": 647590,
            "type": "game",
            "title": "Space Junkies™",
            "capsule": "647590/header.jpg?t=1560331673",
            "main_capsule": "647590/capsule_616x353.jpg?t=1560331673",
            "tiny_capsule": "647590/capsule_sm_120.jpg?t=1560331673",
            "subid": 182036,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 499,
            "price": "4,99€",
            "is_free": false,
            "library_asset": "647590/library_600x900.jpg?t=1560331673",
            "discount_percent": 75,
            "rt_release_date": 1553619600,
            "release": "26 Mar, 2019",
            "reviews_filtered": {
                "num_reviews": 289,
                "num_positive": 191,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 289,
                "num_positive": 191,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "647590/ss_ec437d708b9a0af62954e507b48ac997cde9eee0.jpg?t=1560331673",
                "647590/ss_550aea7eeb6f2501c8163bd087186deeea3a6ae2.jpg?t=1560331673",
                "647590/ss_265178d0448082eef5f3b2e51b54b5d18acb60ee.jpg?t=1560331673",
                "647590/ss_cd92c1769e3e4ef6bd4ad10e31c0f7c3974c2041.jpg?t=1560331673"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256743611/microtrailer.webm?t=1550765484",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256743611/microtrailer.mp4?t=1550765484",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Sports",
                    "tagid": 701
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                }
            ],
            "app_to_run": 647590,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [
                33075774
            ],
            "localized_langs": [
                0,
                1,
                2,
                4,
                5,
                6,
                7,
                10
            ]
        }
    ],
    "success": 1
}
```