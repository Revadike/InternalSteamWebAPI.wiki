# GET /saleaction/ajaxgetsaledynamicappquery
## Rate limits
> *No known rate limit*
## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/saleaction/ajaxgetsaledynamicappquery`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `cc` | string | `TODO` | `TODO` |
> | `l` | string | `TODO` | `TODO` |
> | `clanAccountID` | string | `TODO` | `TODO` |
> | `clanAnnouncementGID` | string | `TODO` | `TODO` |
> | `flavor` | string | `TODO` | `TODO` |
> | `strFacetFilter` | string | `TODO` | `TODO` |
> | `start` | string | `TODO` | `TODO` |
> | `count` | string | `TODO` | `TODO` |
> | `return_capsules` | string | `TODO` | `TODO` |
> | `origin` | string | `TODO` | `TODO` |
> | `bForceUseSaleTag` | string | `TODO` | `TODO` |
> | `strContentHub` | string | `TODO` | `TODO` |
> | `bContentHubDiscountedOnly` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `appids[]` | array | `TODO` |
> | `faceting` | object | `TODO` |
> | `faceting.:TODO` | string | `TODO` |
> | `app_info[]` | array | `TODO` |
> | `app_info[].appid` | number | `TODO` |
> | `app_info[].type` | string | `TODO` |
> | `app_info[].title` | string | `TODO` |
> | `app_info[].capsule` | string | `TODO` |
> | `app_info[].main_capsule` | string | `TODO` |
> | `app_info[].tiny_capsule` | string | `TODO` |
> | `app_info[].subid` | string | `TODO` |
> | `app_info[].orig_price_in_cents` | object | `TODO` |
> | `app_info[].orig_price` | object | `TODO` |
> | `app_info[].price_in_cents` | object | `TODO` |
> | `app_info[].price` | string | `TODO` |
> | `app_info[].is_free` | boolean | `TODO` |
> | `app_info[].library_asset` | string | `TODO` |
> | `app_info[].discount_percent` | string | `TODO` |
> | `app_info[].rt_release_date` | number | `TODO` |
> | `app_info[].release` | string | `TODO` |
> | `app_info[].reviews_filtered` | object | `TODO` |
> | `app_info[].reviews_filtered.num_reviews` | number | `TODO` |
> | `app_info[].reviews_filtered.num_positive` | number | `TODO` |
> | `app_info[].reviews_filtered.score` | number | `TODO` |
> | `app_info[].reviews_filtered.label` | string | `TODO` |
> | `app_info[].reviews_unfiltered` | object | `TODO` |
> | `app_info[].reviews_unfiltered.num_reviews` | number | `TODO` |
> | `app_info[].reviews_unfiltered.num_positive` | number | `TODO` |
> | `app_info[].reviews_unfiltered.score` | number | `TODO` |
> | `app_info[].reviews_unfiltered.label` | string | `TODO` |
> | `app_info[].content_descriptors[]` | array | `TODO` |
> | `app_info[].available_windows` | boolean | `TODO` |
> | `app_info[].available_mac` | boolean | `TODO` |
> | `app_info[].available_linux` | boolean | `TODO` |
> | `app_info[].screenshot_list[]` | array | `TODO` |
> | `app_info[].screenshot_list[].0` | string | `TODO` |
> | `app_info[].screenshot_list[].1` | string | `TODO` |
> | `app_info[].screenshot_list[].2` | string | `TODO` |
> | `app_info[].screenshot_list[].3` | string | `TODO` |
> | `app_info[].screenshot_list[].4` | string | `TODO` |
> | `app_info[].screenshot_list[].5` | string | `TODO` |
> | `app_info[].screenshot_list[].6` | string | `TODO` |
> | `app_info[].screenshot_list[].7` | string | `TODO` |
> | `app_info[].screenshot_list[].8` | string | `TODO` |
> | `app_info[].screenshot_list[].9` | string | `TODO` |
> | `app_info[].screenshot_list[].10` | string | `TODO` |
> | `app_info[].screenshot_list[].11` | string | `TODO` |
> | `app_info[].screenshot_list[].12` | string | `TODO` |
> | `app_info[].screenshot_list[].13` | string | `TODO` |
> | `app_info[].screenshot_list[].14` | string | `TODO` |
> | `app_info[].screenshot_list[].15` | string | `TODO` |
> | `app_info[].screenshot_list[].16` | string | `TODO` |
> | `app_info[].screenshot_list[].17` | string | `TODO` |
> | `app_info[].screenshot_list[].18` | string | `TODO` |
> | `app_info[].screenshot_list[].19` | string | `TODO` |
> | `app_info[].screenshot_list[].20` | string | `TODO` |
> | `app_info[].screenshot_list[].21` | string | `TODO` |
> | `app_info[].screenshot_list[].22` | string | `TODO` |
> | `app_info[].screenshot_list[].23` | string | `TODO` |
> | `app_info[].screenshot_list[].24` | string | `TODO` |
> | `app_info[].screenshot_list[].25` | string | `TODO` |
> | `app_info[].screenshot_list[].26` | string | `TODO` |
> | `app_info[].screenshot_list[].27` | string | `TODO` |
> | `app_info[].screenshot_list[].28` | string | `TODO` |
> | `app_info[].screenshot_list[].29` | string | `TODO` |
> | `app_info[].screenshot_list[].30` | string | `TODO` |
> | `app_info[].screenshot_list[].31` | string | `TODO` |
> | `app_info[].screenshot_list[].32` | string | `TODO` |
> | `app_info[].screenshot_list[].33` | string | `TODO` |
> | `app_info[].screenshot_list[].34` | string | `TODO` |
> | `app_info[].screenshot_list[].35` | string | `TODO` |
> | `app_info[].screenshot_list[].36` | string | `TODO` |
> | `app_info[].screenshot_list[].37` | string | `TODO` |
> | `app_info[].screenshot_list[].38` | string | `TODO` |
> | `app_info[].screenshot_list[].39` | string | `TODO` |
> | `app_info[].screenshot_list[].40` | string | `TODO` |
> | `app_info[].screenshot_list[].41` | string | `TODO` |
> | `app_info[].screenshot_list[].42` | string | `TODO` |
> | `app_info[].screenshot_list[].43` | string | `TODO` |
> | `app_info[].screenshot_list[].44` | string | `TODO` |
> | `app_info[].screenshot_list[].45` | string | `TODO` |
> | `app_info[].screenshot_list[].46` | string | `TODO` |
> | `app_info[].screenshot_list[].47` | string | `TODO` |
> | `app_info[].screenshot_list[].48` | string | `TODO` |
> | `app_info[].screenshot_list[].49` | string | `TODO` |
> | `app_info[].screenshot_list[].50` | string | `TODO` |
> | `app_info[].screenshot_list[].51` | string | `TODO` |
> | `app_info[].screenshot_list[].52` | string | `TODO` |
> | `app_info[].screenshot_list[].53` | string | `TODO` |
> | `app_info[].screenshot_list[].54` | string | `TODO` |
> | `app_info[].screenshot_list[].55` | string | `TODO` |
> | `app_info[].screenshot_list[].56` | string | `TODO` |
> | `app_info[].screenshot_list[].57` | string | `TODO` |
> | `app_info[].screenshot_list[].58` | string | `TODO` |
> | `app_info[].screenshot_list[].59` | string | `TODO` |
> | `app_info[].screenshot_list[].60` | string | `TODO` |
> | `app_info[].screenshot_list[].61` | string | `TODO` |
> | `app_info[].screenshot_list[].62` | string | `TODO` |
> | `app_info[].screenshot_list[].63` | string | `TODO` |
> | `app_info[].screenshot_list[].64` | string | `TODO` |
> | `app_info[].screenshot_list[].65` | string | `TODO` |
> | `app_info[].screenshot_list[].66` | string | `TODO` |
> | `app_info[].microtrailer` | string | `TODO` |
> | `app_info[].microtrailer_mp4` | string | `TODO` |
> | `app_info[].button_action` | string | `TODO` |
> | `app_info[].tags[]` | array | `TODO` |
> | `app_info[].tags[].name` | string | `TODO` |
> | `app_info[].tags[].tagid` | number | `TODO` |
> | `app_info[].app_to_run` | number | `TODO` |
> | `app_info[].coming_soon` | boolean | `TODO` |
> | `app_info[].early_access` | boolean | `TODO` |
> | `app_info[].no_main_cap` | boolean | `TODO` |
> | `app_info[].required_age` | string | `TODO` |
> | `app_info[].support_vrhmd` | boolean | `TODO` |
> | `app_info[].support_vrhmd_only` | boolean | `TODO` |
> | `app_info[].creator_clan_ids[]` | array | `TODO` |
> | `app_info[].localized_langs[]` | array | `TODO` |
> | `solr_index` | number | `TODO` |
> | `possible_has_more` | boolean | `TODO` |

## Example
```
GET https://store.steampowered.com/saleaction/ajaxgetsaledynamicappquery?cc=NL&l=english&clanAccountID=39049601&clanAnnouncementGID=5585007547459424751&flavor=popularpurchased&strFacetFilter=&start=0&count=100&return_capsules=true&origin=https:%2F%2Fstore.steampowered.com&bForceUseSaleTag=true&strContentHub=space&bContentHubDiscountedOnly=true
```
```json
{
    "success": 1,
    "appids": [
        230410,
        1286830,
        1366540,
        8500,
        803050,
        9900,
        1314563,
        600750,
        339600,
        1149460,
        212070,
        378760,
        573410,
        835860,
        589870,
        1133730,
        950180,
        623340,
        954870,
        1055610,
        435440,
        408900,
        755800,
        1196420,
        366910,
        40400,
        273070,
        415270,
        1638080,
        1070690,
        465020,
        1510460,
        895040,
        410820,
        96100,
        1449750,
        344910,
        364910,
        304690,
        388660,
        222160,
        1453940,
        684680,
        404570,
        636150,
        1615980,
        1384820,
        1450200,
        1618240,
        381320,
        810460,
        1554140,
        1101130,
        1461000,
        999200,
        489560,
        1659710,
        1180700,
        1502600,
        1626110,
        1354530,
        1207770,
        1217510,
        1265810,
        1240350,
        1348060,
        1344800,
        1271350,
        1272340,
        1273010,
        1174120,
        1204800,
        1382710,
        1383220,
        1368970,
        1513950,
        1386110,
        1486330,
        1486360,
        1474430,
        1559850,
        1570000,
        1585340,
        1629240,
        1629260,
        1653360,
        1673220,
        1606320,
        1344950,
        1526340,
        1605290,
        1605550,
        1355390,
        1564870,
        718310,
        403690,
        720300,
        756410,
        488430,
        423890
    ],
    "faceting": {
        "9": "71",
        "19": "106",
        "21": "56",
        "84": "1",
        "113": "117",
        "122": "41",
        "128": "39",
        "492": "120",
        "493": "33",
        "597": "68",
        "599": "53",
        "699": "6",
        "701": "3",
        "872": "1",
        "1036": "8",
        "1621": "1",
        "1625": "13",
        "1628": "1",
        "1643": "15",
        "1644": "1",
        "1645": "2",
        "1646": "4",
        "1649": "6",
        "1651": "1",
        "1654": "20",
        "1659": "1",
        "1662": "13",
        "1663": "21",
        "1664": "17",
        "1665": "1",
        "1666": "3",
        "1667": "6",
        "1669": "4",
        "1670": "8",
        "1673": "24",
        "1674": "1",
        "1676": "13",
        "1677": "3",
        "1678": "7",
        "1679": "1",
        "1681": "1",
        "1684": "5",
        "1685": "22",
        "1688": "3",
        "1693": "5",
        "1695": "29",
        "1697": "22",
        "1698": "2",
        "1702": "6",
        "1708": "13",
        "1710": "5",
        "1714": "6",
        "1716": "4",
        "1717": "1",
        "1718": "5",
        "1719": "11",
        "1720": "4",
        "1721": "6",
        "1723": "2",
        "1730": "1",
        "1734": "9",
        "1741": "9",
        "1742": "18",
        "1743": "6",
        "1751": "2",
        "1754": "12",
        "1755": "194",
        "1756": "19",
        "1759": "5",
        "1770": "4",
        "1773": "41",
        "1774": "48",
        "1775": "35",
        "3798": "12",
        "3799": "5",
        "3810": "27",
        "3813": "7",
        "3814": "4",
        "3834": "25",
        "3839": "29",
        "3841": "4",
        "3843": "20",
        "3854": "3",
        "3859": "63",
        "3871": "65",
        "3877": "3",
        "3878": "9",
        "3916": "9",
        "3942": "108",
        "3955": "3",
        "3959": "7",
        "3964": "26",
        "3968": "16",
        "3978": "1",
        "3993": "17",
        "4004": "20",
        "4026": "23",
        "4036": "2",
        "4057": "1",
        "4064": "2",
        "4085": "9",
        "4094": "12",
        "4102": "3",
        "4106": "12",
        "4115": "4",
        "4136": "16",
        "4137": "2",
        "4145": "4",
        "4155": "1",
        "4158": "4",
        "4161": "3",
        "4166": "35",
        "4168": "3",
        "4172": "1",
        "4175": "10",
        "4182": "106",
        "4190": "2",
        "4191": "31",
        "4195": "6",
        "4202": "5",
        "4231": "5",
        "4234": "9",
        "4236": "5",
        "4252": "9",
        "4255": "28",
        "4291": "6",
        "4295": "35",
        "4305": "25",
        "4325": "2",
        "4328": "3",
        "4342": "8",
        "4345": "3",
        "4364": "5",
        "4400": "6",
        "4474": "1",
        "4486": "3",
        "4508": "2",
        "4520": "1",
        "4559": "1",
        "4562": "3",
        "4598": "1",
        "4637": "19",
        "4667": "4",
        "4684": "2",
        "4695": "3",
        "4711": "8",
        "4726": "14",
        "4736": "1",
        "4747": "17",
        "4758": "14",
        "4791": "22",
        "4821": "4",
        "4835": "7",
        "4840": "2",
        "4845": "3",
        "4853": "1",
        "4878": "2",
        "4885": "15",
        "4947": "1",
        "4975": "5",
        "5030": "5",
        "5055": "1",
        "5094": "3",
        "5125": "13",
        "5154": "15",
        "5160": "1",
        "5179": "1",
        "5186": "4",
        "5230": "1",
        "5300": "1",
        "5350": "16",
        "5363": "2",
        "5379": "8",
        "5395": "6",
        "5411": "4",
        "5432": "1",
        "5537": "6",
        "5547": "10",
        "5608": "1",
        "5673": "1",
        "5711": "9",
        "5716": "5",
        "5752": "13",
        "5765": "1",
        "5794": "11",
        "5796": "1",
        "5851": "2",
        "5900": "3",
        "5923": "3",
        "5981": "8",
        "5984": "3",
        "6052": "1",
        "6129": "10",
        "6310": "1",
        "6426": "6",
        "6506": "3",
        "6625": "4",
        "6650": "5",
        "6691": "5",
        "6702": "8",
        "6730": "21",
        "6815": "5",
        "6869": "2",
        "6971": "2",
        "7107": "5",
        "7108": "1",
        "7208": "4",
        "7250": "7",
        "7332": "10",
        "7368": "5",
        "7478": "1",
        "7481": "9",
        "7569": "1",
        "7622": "1",
        "7743": "8",
        "7782": "4",
        "7926": "4",
        "8093": "2",
        "8122": "2",
        "8369": "2",
        "8666": "4",
        "8945": "11",
        "9130": "1",
        "9204": "4",
        "9271": "1",
        "9541": "1",
        "9551": "1",
        "10235": "1",
        "10397": "3",
        "10437": "1",
        "10679": "2",
        "10695": "1",
        "10816": "4",
        "11014": "4",
        "11104": "2",
        "11123": "1",
        "12057": "5",
        "12095": "2",
        "12472": "5",
        "13070": "2",
        "13190": "1",
        "13782": "9",
        "13906": "1",
        "14139": "7",
        "15045": "18",
        "15172": "3",
        "15277": "3",
        "16598": "36",
        "16689": "1",
        "17305": "1",
        "17389": "4",
        "17770": "1",
        "17894": "1",
        "19995": "1",
        "21725": "1",
        "21978": "17",
        "24003": "1",
        "26921": "1",
        "29855": "1",
        "30358": "3",
        "31275": "3",
        "32322": "1",
        "42804": "2",
        "44868": "1",
        "56690": "1",
        "92092": "1",
        "176981": "5",
        "220585": "4",
        "255534": "4",
        "353880": "9",
        "379975": "3",
        "615955": "5",
        "620519": "2",
        "745697": "1",
        "791774": "3",
        "856791": "1",
        "1084988": "1",
        "1100686": "1",
        "1100687": "2",
        "1100689": "2"
    },
    "app_info": [
        {
            "appid": 230410,
            "type": "game",
            "title": "Warframe",
            "capsule": "230410/header.jpg?t=1625588632",
            "main_capsule": "230410/capsule_616x353.jpg?t=1625588632",
            "tiny_capsule": "230410/capsule_sm_120.jpg?t=1625588632",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "230410/library_600x900.jpg?t=1625588632",
            "discount_percent": "",
            "rt_release_date": 1364234640,
            "release": "25 Mar, 2013",
            "reviews_filtered": {
                "num_reviews": 432100,
                "num_positive": 393889,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 436470,
                "num_positive": 395546,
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
                "230410/ss_2d79448091149a8cc790b62e7422615a011d015a.jpg?t=1625588632",
                "230410/ss_a0bbf96bf2f5498f5625bdf67a28493365cf6d72.jpg?t=1625588632",
                "230410/ss_1a353df5ca981d9aea85571fc2e2e2e1193b78f6.jpg?t=1625588632",
                "230410/ss_3708c72116bdf5e9e306c1a9857c3f257b1011f5.jpg?t=1625588632"
            ],
            "microtrailer": "256841818/microtrailer.webm?t=1625588620",
            "microtrailer_mp4": "256841818/microtrailer.mp4?t=1625588620",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Looter Shooter",
                    "tagid": 353880
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Third-Person Shooter",
                    "tagid": 3814
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Ninja",
                    "tagid": 1688
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Parkour",
                    "tagid": 4036
                }
            ],
            "app_to_run": 230410,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": "18",
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32978945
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
                22,
                26
            ]
        },
        {
            "appid": 1286830,
            "type": "game",
            "title": "STAR WARS™: The Old Republic™",
            "capsule": "1286830/header.jpg?t=1616604893",
            "main_capsule": "1286830/capsule_616x353.jpg?t=1616604893",
            "tiny_capsule": "1286830/capsule_sm_120.jpg?t=1616604893",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1286830/library_600x900.jpg?t=1616604893",
            "discount_percent": "",
            "rt_release_date": 1595343480,
            "release": "21 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 27248,
                "num_positive": 24663,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 27248,
                "num_positive": 24663,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1286830/ss_b6fafdde1787fe13de505c586399f4a6a8611e66.jpg?t=1616604893",
                "1286830/ss_4c0af2dc7d9d63dee90cb5a8d1ebbe4d630ca70f.jpg?t=1616604893",
                "1286830/ss_18f1059caf837ef615b805579028ed3dc4198e0a.jpg?t=1616604893",
                "1286830/ss_47999e3d89f062e9565d61371984dbf6afc8c907.jpg?t=1616604893"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256792746/microtrailer.webm?t=1595344814",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256792746/microtrailer.mp4?t=1595344814",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Character Customization",
                    "tagid": 4747
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                }
            ],
            "app_to_run": 1286830,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                37192820,
                36135791,
                37385824
            ],
            "localized_langs": [
                0,
                1,
                2
            ]
        },
        {
            "appid": 1366540,
            "type": "game",
            "title": "Dyson Sphere Program",
            "capsule": "1366540/header.jpg?t=1625570661",
            "main_capsule": "1366540/capsule_616x353.jpg?t=1625570661",
            "tiny_capsule": "1366540/capsule_sm_120.jpg?t=1625570661",
            "subid": 479270,
            "orig_price_in_cents": 1679,
            "orig_price": "16,79€",
            "price_in_cents": 1511,
            "price": "15,11€",
            "is_free": false,
            "library_asset": "1366540/library_600x900.jpg?t=1625570661",
            "discount_percent": 10,
            "rt_release_date": 1611212340,
            "release": "21 Jan, 2021",
            "reviews_filtered": {
                "num_reviews": 40289,
                "num_positive": 39418,
                "score": 9,
                "label": "Overwhelmingly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 40289,
                "num_positive": 39418,
                "score": 9,
                "label": "Overwhelmingly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1366540/ss_ca1c8ba11e539cbeb8f4d91f6685b0fa01ddf705.jpg?t=1625570661",
                "1366540/ss_36242c2930a50355982a0da128f37e23e25a1047.jpg?t=1625570661",
                "1366540/ss_602b6ca003277c4a70f63bd723a494a5558e1aee.jpg?t=1625570661",
                "1366540/ss_7b635ae1ca6d88b52fca183407f06cfd94850b26.jpg?t=1625570661"
            ],
            "microtrailer": "https://media.st.dl.pinyuncloud.com/steam/apps/256817738/microtrailer.webm?t=1610275128",
            "microtrailer_mp4": "https://media.st.dl.pinyuncloud.com/steam/apps/256817738/microtrailer.mp4?t=1610275128",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Automation",
                    "tagid": 255534
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Management",
                    "tagid": 12472
                },
                {
                    "name": "Resource Management",
                    "tagid": 8945
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                }
            ],
            "app_to_run": 1366540,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33788459
            ],
            "localized_langs": [
                0,
                6
            ]
        },
        {
            "appid": 8500,
            "type": "game",
            "title": "EVE Online",
            "capsule": "8500/header_alt_assets_2.jpg?t=1625740931",
            "main_capsule": "8500/capsule_616x353_alt_assets_2.jpg?t=1625740931",
            "tiny_capsule": "8500/capsule_sm_120_alt_assets_2.jpg?t=1625740931",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "8500/library_600x900.jpg?t=1625740931",
            "discount_percent": "",
            "rt_release_date": 1292467920,
            "release": "16 Dec, 2010",
            "reviews_filtered": {
                "num_reviews": 23631,
                "num_positive": 17944,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 23631,
                "num_positive": 17944,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "8500/ss_4d73c6c9f7971e8cd956a0a451790dc32754e61d.jpg?t=1625740931",
                "8500/ss_10f55adbd9a9b5501a22f1591369de961ce9e7f7.jpg?t=1625740931",
                "8500/ss_502f8349bee0b5828c85199003edb18e29bd4ee1.jpg?t=1625740931",
                "8500/ss_2f07ae7ec78c57b48e1134c03fe5958685536855.jpg?t=1625740931"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256702886/microtrailer.webm?t=1607431976",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256702886/microtrailer.mp4?t=1607431976",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Action",
                    "tagid": 19
                }
            ],
            "app_to_run": 8500,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                10551
            ],
            "localized_langs": [
                0,
                1,
                2,
                4,
                8,
                10
            ]
        },
        {
            "appid": 803050,
            "type": "game",
            "title": "Per Aspera",
            "capsule": "803050/header.jpg?t=1625871234",
            "main_capsule": "803050/capsule_616x353.jpg?t=1625871234",
            "tiny_capsule": "803050/capsule_sm_120.jpg?t=1625871234",
            "subid": 244484,
            "orig_price_in_cents": 2999,
            "orig_price": "29,99€",
            "price_in_cents": 2009,
            "price": "20,09€",
            "is_free": false,
            "library_asset": "803050/library_600x900.jpg?t=1625871234",
            "discount_percent": 33,
            "rt_release_date": 1607013659,
            "release": "3 Dec, 2020",
            "reviews_filtered": {
                "num_reviews": 1761,
                "num_positive": 1235,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1761,
                "num_positive": 1235,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "803050/ss_e53684321e1eb6b69de8cad1d2d4bdb6fb88fe14.jpg?t=1625871234",
                "803050/ss_fbcf4d366fdd7cb5cf17165a7291149e628e1b89.jpg?t=1625871234",
                "803050/ss_4381dd6f3e4ed9b62bcaa54108c16a3bfb0ae57b.jpg?t=1625871234",
                "803050/ss_5de357fdeb8bbf1994022b19c8d37158cb5ea67e.jpg?t=1625871234"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256812190/microtrailer.webm?t=1607008101",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256812190/microtrailer.mp4?t=1607008101",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Colony Sim",
                    "tagid": 220585
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "City Builder",
                    "tagid": 4328
                },
                {
                    "name": "Resource Management",
                    "tagid": 8945
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Science",
                    "tagid": 5794
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Mars",
                    "tagid": 6702
                }
            ],
            "app_to_run": 803050,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                28981418
            ],
            "localized_langs": [
                0,
                1,
                2,
                5,
                6,
                8,
                10,
                22
            ]
        },
        {
            "appid": 9900,
            "type": "game",
            "title": "Star Trek Online",
            "capsule": "9900/header.jpg?t=1602006243",
            "main_capsule": "9900/capsule_616x353.jpg?t=1602006243",
            "tiny_capsule": "9900/capsule_sm_120.jpg?t=1602006243",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "9900/library_600x900.jpg?t=1602006243",
            "discount_percent": "",
            "rt_release_date": 1328044080,
            "release": "31 Jan, 2012",
            "reviews_filtered": {
                "num_reviews": 14751,
                "num_positive": 11567,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 14751,
                "num_positive": 11567,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "9900/ss_94779a79b0f847ef9fe8c10349041e5c55a510ed.jpg?t=1602006243",
                "9900/ss_36d5b891f3bccf7d4b37ebbb56fed4380ee03fd7.jpg?t=1602006243",
                "9900/ss_4f026badf5436a3891f1872daa7c8eda31315dab.jpg?t=1602006243",
                "9900/ss_7d69715dd073f65dd8b68cc0756a548be0187dd7.jpg?t=1602006243"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256803681/microtrailer.webm?t=1602006237",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256803681/microtrailer.mp4?t=1602006237",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Space",
                    "tagid": 1755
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
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Character Customization",
                    "tagid": 4747
                }
            ],
            "app_to_run": 9900,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32981301
            ],
            "localized_langs": [
                0,
                1,
                2
            ]
        },
        {
            "appid": 1314563,
            "type": "dlc",
            "title": "Destiny 2: Beyond Light",
            "capsule": "1314563/header.jpg?t=1623451583",
            "main_capsule": "1314563/capsule_616x353.jpg?t=1623451583",
            "tiny_capsule": "1314563/capsule_sm_120.jpg?t=1623451583",
            "subid": 522390,
            "orig_price_in_cents": 3999,
            "orig_price": "",
            "price_in_cents": 3999,
            "price": "39,99€",
            "is_free": false,
            "library_asset": "1314563/library_600x900.jpg?t=1623451583",
            "discount_percent": 0,
            "rt_release_date": 1605038400,
            "release": "10 Nov, 2020",
            "reviews_filtered": {
                "num_reviews": 3166,
                "num_positive": 1626,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 3166,
                "num_positive": 1626,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1314563/ss_fcebf497068fff62596a3812f66dae342011d700.jpg?t=1623451583",
                "1314563/ss_f7aa8bd7370caae1e8e2c797cd0076de3c48d135.jpg?t=1623451583",
                "1314563/ss_c53ce545671c759121c1c82119571378d1512158.jpg?t=1623451583",
                "1314563/ss_570ba8bf1ef6ae0440d561bde8ba23f14b58c7de.jpg?t=1623451583"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822023/microtrailer.webm?t=1613067612",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822023/microtrailer.mp4?t=1613067612",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Looter Shooter",
                    "tagid": 353880
                },
                {
                    "name": "PvE",
                    "tagid": 6730
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                },
                {
                    "name": "Competitive",
                    "tagid": 3878
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                }
            ],
            "app_to_run": 1085660,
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
                10,
                12,
                22,
                27
            ],
            "full_game_appid": 1085660
        },
        {
            "appid": 600750,
            "type": "game",
            "title": "Star Trek Timelines",
            "capsule": "600750/header.jpg?t=1621332082",
            "main_capsule": "600750/capsule_616x353.jpg?t=1621332082",
            "tiny_capsule": "600750/capsule_sm_120.jpg?t=1621332082",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "600750/library_600x900.jpg?t=1621332082",
            "discount_percent": "",
            "rt_release_date": 1499873378,
            "release": "12 Jul, 2017",
            "reviews_filtered": {
                "num_reviews": 1001,
                "num_positive": 633,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 1001,
                "num_positive": 633,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "600750/ss_59c23d37c0defcb1905745e16b40ce7edbaa34ce.jpg?t=1621332082",
                "600750/ss_68c2e0d50396375d2d1b489b1fd997e52abfe690.jpg?t=1621332082",
                "600750/ss_ceb798e9ad9fe2d77dcc333ea4dbfd829c801bd9.jpg?t=1621332082",
                "600750/ss_c2a15d89a054b8d5f33b93f5009b6664b084ff91.jpg?t=1621332082"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256689992/microtrailer.webm?t=1499883119",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256689992/microtrailer.mp4?t=1499883119",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space",
                    "tagid": 1755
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
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Action",
                    "tagid": 19
                }
            ],
            "app_to_run": 600750,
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
                5,
                22
            ]
        },
        {
            "appid": 339600,
            "type": "game",
            "title": "VEGA Conflict",
            "capsule": "339600/header.jpg?t=1569200370",
            "main_capsule": "339600/capsule_616x353.jpg?t=1569200370",
            "tiny_capsule": "339600/capsule_sm_120.jpg?t=1569200370",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "339600/library_600x900.jpg?t=1569200370",
            "discount_percent": "",
            "rt_release_date": 1450133927,
            "release": "14 Dec, 2015",
            "reviews_filtered": {
                "num_reviews": 4169,
                "num_positive": 2437,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 4169,
                "num_positive": 2437,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "339600/ss_131cd54cdc282f3a4ef1e7bd738ec84e0baec48a.jpg?t=1569200370",
                "339600/ss_fb934ddaf537019608596a865cd1140047ea4728.jpg?t=1569200370",
                "339600/ss_8c2222c9f678eabcf191c53757d8a5e16671dc4f.jpg?t=1569200370",
                "339600/ss_0630abb186a5d308e43ec032e8b03d4321238a49.jpg?t=1569200370"
            ],
            "microtrailer": "256655316/microtrailer.webm?t=1450134010",
            "microtrailer_mp4": "256655316/microtrailer.mp4?t=1450134010",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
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
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "War",
                    "tagid": 1678
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                }
            ],
            "app_to_run": 339600,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                3832866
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
                11,
                21
            ]
        },
        {
            "appid": 1149460,
            "type": "game",
            "title": "Pre-Purchase ICARUS",
            "capsule": "1149460/header.jpg?t=1624842756",
            "main_capsule": "1149460/capsule_616x353.jpg?t=1624842756",
            "tiny_capsule": "1149460/capsule_sm_120.jpg?t=1624842756",
            "subid": 391699,
            "orig_price_in_cents": 2499,
            "orig_price": "24,99€",
            "price_in_cents": 2249,
            "price": "22,49€",
            "is_free": false,
            "library_asset": "1149460/library_600x900.jpg?t=1624842756",
            "discount_percent": 10,
            "rt_release_date": 1628787600,
            "release": "12 Aug, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1149460/ss_6b9c1dadbb9a9f09f9c13aa98306cc660bb8e9c2.jpg?t=1624842756",
                "1149460/ss_8e0fead47c305cbe5552b94375b4b90a1289d3d5.jpg?t=1624842756",
                "1149460/ss_0c91d1d43d36eb15ea0d9b66dde494fcdd024c83.jpg?t=1624842756",
                "1149460/ss_6850fcdc61539f9d05a30be0401fa629b9af0974.jpg?t=1624842756"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256828330/microtrailer.webm?t=1617361618",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256828330/microtrailer.mp4?t=1617361618",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Open World Survival Craft",
                    "tagid": 1100689
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Online Co-Op",
                    "tagid": 3843
                },
                {
                    "name": "Crafting",
                    "tagid": 1702
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "PvE",
                    "tagid": 6730
                }
            ],
            "app_to_run": 1149460,
            "coming_soon": true,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33409284
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 212070,
            "type": "game",
            "title": "Star Conflict",
            "capsule": "212070/header.jpg?t=1625566641",
            "main_capsule": "212070/capsule_616x353.jpg?t=1625566641",
            "tiny_capsule": "212070/capsule_sm_120.jpg?t=1625566641",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "212070/library_600x900.jpg?t=1625566641",
            "discount_percent": "",
            "rt_release_date": 1361984640,
            "release": "27 Feb, 2013",
            "reviews_filtered": {
                "num_reviews": 13476,
                "num_positive": 10147,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 13476,
                "num_positive": 10147,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "212070/ss_a16cdfb4dcb1bd154c01fdd61ba626eac4f5a12d.jpg?t=1625566641",
                "212070/ss_b1204854e17284d5aa1f86ccd6554a30ff56b109.jpg?t=1625566641",
                "212070/ss_195d25ec29f7f8ae3859b457e862d549c26be2ef.jpg?t=1625566641",
                "212070/ss_fe7cffd6dd7eb6b4a44276d273dd701dfcaf82d3.jpg?t=1625566641"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837797/microtrailer.webm?t=1623130294",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837797/microtrailer.mp4?t=1623130294",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Flight",
                    "tagid": 15045
                }
            ],
            "app_to_run": 212070,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                3957614,
                37819846
            ],
            "localized_langs": [
                0,
                1,
                2,
                5,
                6,
                8,
                11,
                12,
                18,
                19,
                26
            ]
        },
        {
            "appid": 378760,
            "type": "game",
            "title": "Pixel Starships",
            "capsule": "378760/header.jpg?t=1591791368",
            "main_capsule": "378760/capsule_616x353.jpg?t=1591791368",
            "tiny_capsule": "378760/capsule_sm_120.jpg?t=1591791368",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "378760/library_600x900.jpg?t=1591791368",
            "discount_percent": "",
            "rt_release_date": 1588346964,
            "release": "1 May, 2020",
            "reviews_filtered": {
                "num_reviews": 1038,
                "num_positive": 741,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1038,
                "num_positive": 741,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "378760/ss_adbd2b8943a990fc4e075572dbec141b51e8d9ca.jpg?t=1591791368",
                "378760/ss_b4d073e1460cf2400b7c5c503acc106921528d59.jpg?t=1591791368",
                "378760/ss_7f5a2cf3f30a5fabab7fd2f5ec1037604f185d48.jpg?t=1591791368",
                "378760/ss_7d147bd806bab14e55cd70281f6eb3fa15143df8.jpg?t=1591791368"
            ],
            "microtrailer": "256778540/microtrailer.webm?t=1585093789",
            "microtrailer_mp4": "256778540/microtrailer.mp4?t=1585093789",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "RPG",
                    "tagid": 122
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
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                }
            ],
            "app_to_run": 378760,
            "coming_soon": false,
            "early_access": true,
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
                14,
                21,
                25
            ]
        },
        {
            "appid": 573410,
            "type": "game",
            "title": "AI War 2",
            "capsule": "573410/header_alt_assets_3.jpg?t=1622553169",
            "main_capsule": "573410/capsule_616x353_alt_assets_3.jpg?t=1622553169",
            "tiny_capsule": "573410/capsule_sm_120_alt_assets_3.jpg?t=1622553169",
            "subid": 145884,
            "orig_price_in_cents": 1679,
            "orig_price": "16,79€",
            "price_in_cents": 671,
            "price": "6,71€",
            "is_free": false,
            "library_asset": "573410/library_600x900.jpg?t=1622553169",
            "discount_percent": 60,
            "rt_release_date": 1571756401,
            "release": "22 Oct, 2019",
            "reviews_filtered": {
                "num_reviews": 826,
                "num_positive": 735,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 826,
                "num_positive": 735,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "573410/ss_f8491d5efbc94ff1bfa5fb7dbd30d62009ca5686.jpg?t=1622553169",
                "573410/ss_3218be2f8b96ba4d032e0f371daa37b4f4c81f43.jpg?t=1622553169",
                "573410/ss_21392d50115a7d6eab55b1c0f82e663f8872a2b9.jpg?t=1622553169",
                "573410/ss_ed5744ac049913f8ea9401abd16e864f5d894052.jpg?t=1622553169"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256714994/microtrailer.webm?t=1571103504",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256714994/microtrailer.mp4?t=1571103504",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Grand Strategy",
                    "tagid": 4364
                },
                {
                    "name": "4X",
                    "tagid": 1670
                },
                {
                    "name": "Real-Time with Pause",
                    "tagid": 7107
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                }
            ],
            "app_to_run": 573410,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32938991
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 835860,
            "type": "game",
            "title": "Dreadnought",
            "capsule": "835860/header.jpg?t=1625234794",
            "main_capsule": "835860/capsule_616x353.jpg?t=1625234794",
            "tiny_capsule": "835860/capsule_sm_120.jpg?t=1625234794",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "835860/library_600x900.jpg?t=1625234794",
            "discount_percent": "",
            "rt_release_date": 1539514068,
            "release": "14 Oct, 2018",
            "reviews_filtered": {
                "num_reviews": 5237,
                "num_positive": 3404,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 5237,
                "num_positive": 3404,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "835860/ss_fe56bf8042e5fc10e18b48fa59b032d3dad9864d.jpg?t=1625234794",
                "835860/ss_051f8699f078f5d2c99a49313447bcbc5e47d713.jpg?t=1625234794",
                "835860/ss_8c3d6b8ccb319b20d317261e6fa760a7a644f7f0.jpg?t=1625234794",
                "835860/ss_3dbdae96692fd7d14b5b7dc7a25eeb47f5c19e54.jpg?t=1625234794"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256791421/microtrailer.webm?t=1593579535",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256791421/microtrailer.mp4?t=1593579535",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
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
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                }
            ],
            "app_to_run": 835860,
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
                5,
                6,
                8,
                12
            ]
        },
        {
            "appid": 589870,
            "type": "game",
            "title": "Learn to Fly 3",
            "capsule": "589870/header.jpg?t=1494617216",
            "main_capsule": "589870/capsule_616x353.jpg?t=1494617216",
            "tiny_capsule": "589870/capsule_sm_120.jpg?t=1494617216",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "589870/library_600x900.jpg?t=1494617216",
            "discount_percent": "",
            "rt_release_date": 1494617211,
            "release": "12 May, 2017",
            "reviews_filtered": {
                "num_reviews": 4467,
                "num_positive": 4119,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 4467,
                "num_positive": 4119,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "589870/ss_9e89c5fda71522565d0dd770d15dcb0a748bffef.jpg?t=1494617216",
                "589870/ss_758425c1b711ce25514c6c55567a9e96874006f8.jpg?t=1494617216",
                "589870/ss_f62181dd79ae7f772f483a4231a1c51d9a25c15f.jpg?t=1494617216",
                "589870/ss_4abccce80922f37a32020d9249220c110e00df13.jpg?t=1494617216"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256684294/microtrailer.webm?t=1493994319",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256684294/microtrailer.mp4?t=1493994319",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Casual",
                    "tagid": 597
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
                    "name": "Cute",
                    "tagid": 4726
                },
                {
                    "name": "Funny",
                    "tagid": 4136
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 589870,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1133730,
            "type": "game",
            "title": "Second Galaxy",
            "capsule": "1133730/header.jpg?t=1582712242",
            "main_capsule": "1133730/capsule_616x353.jpg?t=1582712242",
            "tiny_capsule": "1133730/capsule_sm_120.jpg?t=1582712242",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1133730/library_600x900.jpg?t=1582712242",
            "discount_percent": "",
            "rt_release_date": 1568201535,
            "release": "11 Sep, 2019",
            "reviews_filtered": {
                "num_reviews": 1015,
                "num_positive": 514,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 1015,
                "num_positive": 514,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1133730/ss_bbbfdbb1652d7c5899b17c730262654aa657b5ef.jpg?t=1582712242",
                "1133730/ss_231e92a7c3ef1253b91d18786c8f0d8a56cc4bc1.jpg?t=1582712242",
                "1133730/ss_d0890b62c21311a96622f409072953710329fff9.jpg?t=1582712242",
                "1133730/ss_9011001033d28ffa93ee4f3eccc0d7c52e97be31.jpg?t=1582712242"
            ],
            "microtrailer": "256758680/microtrailer.webm?t=1565686054",
            "microtrailer_mp4": "256758680/microtrailer.mp4?t=1565686054",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Political",
                    "tagid": 4853
                }
            ],
            "app_to_run": 1133730,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                6,
                7
            ]
        },
        {
            "appid": 950180,
            "type": "game",
            "title": "Pre-Purchase Lemnis Gate",
            "capsule": "950180/header.jpg?t=1625657954",
            "main_capsule": "950180/capsule_616x353.jpg?t=1625657954",
            "tiny_capsule": "950180/capsule_sm_120.jpg?t=1625657954",
            "subid": 575446,
            "orig_price_in_cents": 1679,
            "orig_price": "16,79€",
            "price_in_cents": 1343,
            "price": "13,43€",
            "is_free": false,
            "library_asset": "950180/library_600x900.jpg?t=1625657954",
            "discount_percent": 20,
            "rt_release_date": 1627999200,
            "release": "3 Aug, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [
                2,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [],
            "microtrailer": "256838642/microtrailer.webm?t=1623607967",
            "microtrailer_mp4": "256838642/microtrailer.mp4?t=1623607967",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Arena Shooter",
                    "tagid": 5547
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                },
                {
                    "name": "Time Manipulation",
                    "tagid": 6625
                },
                {
                    "name": "Real Time Tactics",
                    "tagid": 3813
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Competitive",
                    "tagid": 3878
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Character Customization",
                    "tagid": 4747
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "3D",
                    "tagid": 4191
                }
            ],
            "app_to_run": 950180,
            "coming_soon": true,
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
                10,
                12,
                22,
                27
            ]
        },
        {
            "appid": 623340,
            "type": "game",
            "title": "Stars End",
            "capsule": "623340/header.jpg?t=1607806963",
            "main_capsule": "623340/capsule_616x353.jpg?t=1607806963",
            "tiny_capsule": "623340/capsule_sm_120.jpg?t=1607806963",
            "subid": 167851,
            "orig_price_in_cents": 1249,
            "orig_price": "12,49€",
            "price_in_cents": 412,
            "price": "4,12€",
            "is_free": false,
            "library_asset": "623340/library_600x900.jpg?t=1607806963",
            "discount_percent": 67,
            "rt_release_date": 1571094534,
            "release": "15 Oct, 2019",
            "reviews_filtered": {
                "num_reviews": 652,
                "num_positive": 455,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 652,
                "num_positive": 455,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "623340/ss_71d85c5270b77502601c1d83c4425afc22f8a717.jpg?t=1607806963",
                "623340/ss_99ffed3aa4706685fbc3bfff30f298e755296b51.jpg?t=1607806963",
                "623340/ss_23e9097c26c718a96b8bbf0c3ce9ecf30293cb3b.jpg?t=1607806963",
                "623340/ss_2f70fb1b5b4c62e554a4e9e94b804a27209e2a30.jpg?t=1607806963"
            ],
            "microtrailer": "256764791/microtrailer.webm?t=1571321602",
            "microtrailer_mp4": "256764791/microtrailer.mp4?t=1571321602",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Survival",
                    "tagid": 1662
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
                    "name": "Open World Survival Craft",
                    "tagid": 1100689
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                }
            ],
            "app_to_run": 623340,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33020329
            ],
            "localized_langs": [
                0,
                1,
                2,
                6
            ]
        },
        {
            "appid": 954870,
            "type": "game",
            "title": "Astrox Imperium",
            "capsule": "954870/header.jpg?t=1622278788",
            "main_capsule": "954870/capsule_616x353.jpg?t=1622278788",
            "tiny_capsule": "954870/capsule_sm_120.jpg?t=1622278788",
            "subid": 311467,
            "orig_price_in_cents": 1249,
            "orig_price": "12,49€",
            "price_in_cents": 686,
            "price": "6,86€",
            "is_free": false,
            "library_asset": "954870/library_600x900.jpg?t=1622278788",
            "discount_percent": 45,
            "rt_release_date": 1553270416,
            "release": "22 Mar, 2019",
            "reviews_filtered": {
                "num_reviews": 543,
                "num_positive": 485,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 543,
                "num_positive": 485,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "954870/ss_f8dd9d1a2d3a43e4f884a046ae5d78f678e03108.jpg?t=1622278788",
                "954870/ss_bba5241c77cdf4db173d37efeb729907cd0cdd16.jpg?t=1622278788",
                "954870/ss_e40e2185e8f02b16cafb50802866a71fee17a660.jpg?t=1622278788",
                "954870/ss_55e922d9eac0f967854a5ec8a9de85c65590a1d8.jpg?t=1622278788"
            ],
            "microtrailer": "256810969/microtrailer.webm?t=1606287679",
            "microtrailer_mp4": "256810969/microtrailer.mp4?t=1606287679",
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
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Mining",
                    "tagid": 5981
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Atmospheric",
                    "tagid": 4166
                }
            ],
            "app_to_run": 954870,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1055610,
            "type": "game",
            "title": "Deep Space Battle Simulator",
            "capsule": "1055610/header.jpg?t=1584626181",
            "main_capsule": "1055610/capsule_616x353.jpg?t=1584626181",
            "tiny_capsule": "1055610/capsule_sm_120.jpg?t=1584626181",
            "subid": 352447,
            "orig_price_in_cents": 549,
            "orig_price": "5,49€",
            "price_in_cents": 439,
            "price": "4,39€",
            "is_free": false,
            "library_asset": "1055610/library_600x900.jpg?t=1584626181",
            "discount_percent": 20,
            "rt_release_date": 1583504323,
            "release": "6 Mar, 2020",
            "reviews_filtered": {
                "num_reviews": 170,
                "num_positive": 156,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 170,
                "num_positive": 156,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": true,
            "screenshot_list": [
                "1055610/ss_9abd7b59a838c04fb397eb4506fd9ddfe725daa0.jpg?t=1584626181",
                "1055610/ss_8f7001113b309303043d70808e3b649f4bf9ac95.jpg?t=1584626181",
                "1055610/ss_fb6dece633f2e4b0f97c6929dfc38cfc76f76761.jpg?t=1584626181",
                "1055610/ss_e1636ba7559bf03b903f0aca080e148c8e07844c.jpg?t=1584626181"
            ],
            "microtrailer": "256777364/microtrailer.webm?t=1583784255",
            "microtrailer_mp4": "256777364/microtrailer.mp4?t=1583784255",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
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
                    "name": "6DOF",
                    "tagid": 4835
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 1055610,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 435440,
            "type": "game",
            "title": "Galaxy Control: 3D Strategy",
            "capsule": "435440/header.jpg?t=1536128066",
            "main_capsule": "435440/capsule_616x353.jpg?t=1536128066",
            "tiny_capsule": "435440/capsule_sm_120.jpg?t=1536128066",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "435440/library_600x900.jpg?t=1536128066",
            "discount_percent": "",
            "rt_release_date": 1470816632,
            "release": "10 Aug, 2016",
            "reviews_filtered": {
                "num_reviews": 424,
                "num_positive": 240,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 424,
                "num_positive": 240,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "435440/ss_cec2e858cb2e08de55146495bd65dae2f1262043.jpg?t=1536128066",
                "435440/ss_53520f1c4e09b94df1b87b16be554ee09e87867b.jpg?t=1536128066",
                "435440/ss_5e91c3dd3f8d383d8bc576f607afc34bf6615531.jpg?t=1536128066",
                "435440/ss_0e695a77e02a14eea336eb0cc628b11c40e827d2.jpg?t=1536128066"
            ],
            "microtrailer": "256667356/microtrailer.webm?t=1470816793",
            "microtrailer_mp4": "256667356/microtrailer.mp4?t=1470816793",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Action",
                    "tagid": 19
                }
            ],
            "app_to_run": 435440,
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
                8,
                10,
                11,
                22
            ]
        },
        {
            "appid": 408900,
            "type": "game",
            "title": "Unfortunate Spacemen",
            "capsule": "408900/header.jpg?t=1617618401",
            "main_capsule": "408900/capsule_616x353.jpg?t=1617618401",
            "tiny_capsule": "408900/capsule_sm_120.jpg?t=1617618401",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "408900/library_600x900.jpg?t=1617618401",
            "discount_percent": "",
            "rt_release_date": 1592020740,
            "release": "13 Jun, 2020",
            "reviews_filtered": {
                "num_reviews": 6074,
                "num_positive": 5309,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 6074,
                "num_positive": 5309,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "408900/ss_a48118f623fff18f62a16981de285623d61d4fc6.jpg?t=1617618401",
                "408900/ss_9610c6a5e307cc94169d102fcf066243dec805a6.jpg?t=1617618401",
                "408900/ss_309a727396b4c707669918ea1313a29d5fa3fda4.jpg?t=1617618401",
                "408900/ss_22d206d13f9a0762b673da2900b3cfc9015efa15.jpg?t=1617618401"
            ],
            "microtrailer": "256789280/microtrailer.webm?t=1592226585",
            "microtrailer_mp4": "256789280/microtrailer.mp4?t=1592226585",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Survival Horror",
                    "tagid": 3978
                },
                {
                    "name": "Investigation",
                    "tagid": 8369
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Comedy",
                    "tagid": 1719
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Social Deduction",
                    "tagid": 745697
                },
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                }
            ],
            "app_to_run": 408900,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                6856383
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 755800,
            "type": "game",
            "title": "Hades' Star",
            "capsule": "755800/header.jpg?t=1612071962",
            "main_capsule": "755800/capsule_616x353.jpg?t=1612071962",
            "tiny_capsule": "755800/capsule_sm_120.jpg?t=1612071962",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "755800/library_600x900.jpg?t=1612071962",
            "discount_percent": "",
            "rt_release_date": 1551282908,
            "release": "27 Feb, 2019",
            "reviews_filtered": {
                "num_reviews": 1643,
                "num_positive": 1317,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1643,
                "num_positive": 1317,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "755800/ss_e3df09d2915eb38fab19cbd597710279abda8710.jpg?t=1612071962",
                "755800/ss_c3744ba7e1aeb512ffa76dfbfe55655077a931ef.jpg?t=1612071962",
                "755800/ss_2bb7e4e61fc36ecdc4423d6e196882fa527d46ec.jpg?t=1612071962",
                "755800/ss_97738cb069438c715e23b9c1f462cd0a0b0b5696.jpg?t=1612071962"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256718312/microtrailer.webm?t=1542394235",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256718312/microtrailer.mp4?t=1542394235",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Online Co-Op",
                    "tagid": 3843
                },
                {
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "PvE",
                    "tagid": 6730
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                }
            ],
            "app_to_run": 755800,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                39731871
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                4,
                5,
                6,
                8,
                10,
                22
            ]
        },
        {
            "appid": 1196420,
            "type": "dlc",
            "title": "AI War 2: The Spire Rises",
            "capsule": "1196420/header.jpg?t=1622644740",
            "main_capsule": "1196420/capsule_616x353.jpg?t=1622644740",
            "tiny_capsule": "1196420/capsule_sm_120.jpg?t=1622644740",
            "subid": 412237,
            "orig_price_in_cents": 659,
            "orig_price": "6,59€",
            "price_in_cents": 395,
            "price": "3,95€",
            "is_free": false,
            "library_asset": "1196420/library_600x900.jpg?t=1622644740",
            "discount_percent": 40,
            "rt_release_date": 1582816570,
            "release": "27 Feb, 2020",
            "reviews_filtered": {
                "num_reviews": 32,
                "num_positive": 30,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 32,
                "num_positive": 30,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "1196420/ss_8909d169850d5ea76b14d6557003673495de4dde.jpg?t=1622644740",
                "1196420/ss_8034ba916c1832f29732129df9d605308ad2565f.jpg?t=1622644740",
                "1196420/ss_056b9635b3de0a62f349108ac4c4b574b224308a.jpg?t=1622644740",
                "1196420/ss_a5fb4d57cb6ab8a84314948db65dadcd1354edcc.jpg?t=1622644740"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256778905/microtrailer.webm?t=1584988111",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256778905/microtrailer.mp4?t=1584988111",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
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
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "4X",
                    "tagid": 1670
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Real-Time with Pause",
                    "tagid": 7107
                }
            ],
            "app_to_run": 573410,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ],
            "full_game_appid": 573410
        },
        {
            "appid": 366910,
            "type": "game",
            "title": "The Long Journey Home",
            "capsule": "366910/header.jpg?t=1579272404",
            "main_capsule": "366910/capsule_616x353.jpg?t=1579272404",
            "tiny_capsule": "366910/capsule_sm_120.jpg?t=1579272404",
            "subid": 66410,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 199,
            "price": "1,99€",
            "is_free": false,
            "library_asset": "366910/library_600x900.jpg?t=1579272404",
            "discount_percent": 90,
            "rt_release_date": 1496164000,
            "release": "30 May, 2017",
            "reviews_filtered": {
                "num_reviews": 1126,
                "num_positive": 681,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 1126,
                "num_positive": 681,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "366910/ss_d2898fbb96d4e74c67254785cd9f96ffc2db3227.jpg?t=1579272404",
                "366910/ss_f74b281f3fc8947d6a7d09e351470b1bc5f54498.jpg?t=1579272404",
                "366910/ss_fe1c16ea529ae624f8347a2d13e2d228dddc1a40.jpg?t=1579272404",
                "366910/ss_620e12cd28c729b565cc726006a57a960cee0275.jpg?t=1579272404"
            ],
            "microtrailer": "256685974/microtrailer.webm?t=1496148122",
            "microtrailer_mp4": "256685974/microtrailer.mp4?t=1496148122",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Strategy",
                    "tagid": 9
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Roguelike",
                    "tagid": 1716
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Procedural Generation",
                    "tagid": 5125
                }
            ],
            "app_to_run": 366910,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                1738300
            ],
            "localized_langs": [
                0,
                1,
                2,
                4,
                5,
                6,
                8,
                12
            ]
        },
        {
            "appid": 40400,
            "type": "game",
            "title": "AI War: Fleet Command",
            "capsule": "40400/header.jpg?t=1591802086",
            "main_capsule": "40400/capsule_616x353.jpg?t=1591802086",
            "tiny_capsule": "40400/capsule_sm_120.jpg?t=1591802086",
            "subid": 2312,
            "orig_price_in_cents": 999,
            "orig_price": "9,99€",
            "price_in_cents": 249,
            "price": "2,49€",
            "is_free": false,
            "library_asset": "40400/library_600x900.jpg?t=1591802086",
            "discount_percent": 75,
            "rt_release_date": 1256168040,
            "release": "22 Oct, 2009",
            "reviews_filtered": {
                "num_reviews": 922,
                "num_positive": 792,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 922,
                "num_positive": 792,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "40400/ss_98bd1b6f9edaf09b0b7c683300557a2efc52f152.jpg?t=1591802086",
                "40400/ss_ccf43ceb8aaa890ef225688e1fc2b6c13fd193f6.jpg?t=1591802086",
                "40400/ss_36b0da3b643aa5143ff584e8eb76e511bd7bac92.jpg?t=1591802086",
                "40400/ss_f3b64ed9b1df34522a357f3c3b3496d5a397c235.jpg?t=1591802086"
            ],
            "microtrailer": "2033873/microtrailer.webm?t=1447363104",
            "microtrailer_mp4": "2033873/microtrailer.mp4?t=1447363104",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "4X",
                    "tagid": 1670
                },
                {
                    "name": "Grand Strategy",
                    "tagid": 4364
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                }
            ],
            "app_to_run": 40400,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32938991
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 273070,
            "type": "game",
            "title": "The Last Federation",
            "capsule": "273070/header.jpg?t=1601317123",
            "main_capsule": "273070/capsule_616x353.jpg?t=1601317123",
            "tiny_capsule": "273070/capsule_sm_120.jpg?t=1601317123",
            "subid": 36798,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 499,
            "price": "4,99€",
            "is_free": false,
            "library_asset": "273070/library_600x900.jpg?t=1601317123",
            "discount_percent": 75,
            "rt_release_date": 1397855916,
            "release": "18 Apr, 2014",
            "reviews_filtered": {
                "num_reviews": 343,
                "num_positive": 248,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 343,
                "num_positive": 248,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "273070/ss_e41eaf82b37dd862dcc80c20339885c46dcd317c.jpg?t=1601317123",
                "273070/ss_20cbc4a4b63acb1fbe65b5d7054752339454eacb.jpg?t=1601317123",
                "273070/ss_9f4ba86441bb5f3639f05f4ebcbad1a9e064f04c.jpg?t=1601317123",
                "273070/ss_b2ca67ebfbb89a9a5bd06d963628e508f47d8ae1.jpg?t=1601317123"
            ],
            "microtrailer": "2031982/microtrailer.webm?t=1447361533",
            "microtrailer_mp4": "2031982/microtrailer.mp4?t=1447361533",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space",
                    "tagid": 1755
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
                    "name": "Turn-Based",
                    "tagid": 1677
                },
                {
                    "name": "4X",
                    "tagid": 1670
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Grand Strategy",
                    "tagid": 4364
                },
                {
                    "name": "Capitalism",
                    "tagid": 4845
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                }
            ],
            "app_to_run": 273070,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32938991
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 415270,
            "type": "game",
            "title": "Star Crusade CCG",
            "capsule": "415270/header.jpg?t=1503495246",
            "main_capsule": "415270/capsule_616x353.jpg?t=1503495246",
            "tiny_capsule": "415270/capsule_sm_120.jpg?t=1503495246",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "415270/library_600x900.jpg?t=1503495246",
            "discount_percent": "",
            "rt_release_date": 1473304520,
            "release": "8 Sep, 2016",
            "reviews_filtered": {
                "num_reviews": 1874,
                "num_positive": 1527,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 1874,
                "num_positive": 1527,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "415270/ss_649a26de46ed4b0633be6dca537fea3cdb574da5.jpg?t=1503495246",
                "415270/ss_ce11e4a06dce6b2824ede5eacdae8441a2599f4f.jpg?t=1503495246",
                "415270/ss_df70110729d0a54a23be9346a6c042a4226b67d3.jpg?t=1503495246",
                "415270/ss_0816743290623e18df3d6c15e935bd51ff8de554.jpg?t=1503495246"
            ],
            "microtrailer": "256670191/microtrailer.webm?t=1490700421",
            "microtrailer_mp4": "256670191/microtrailer.mp4?t=1490700421",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Card Battler",
                    "tagid": 791774
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Deckbuilding",
                    "tagid": 32322
                },
                {
                    "name": "Card Game",
                    "tagid": 1666
                },
                {
                    "name": "Trading Card Game",
                    "tagid": 9271
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 415270,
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
                5,
                8,
                10,
                22
            ]
        },
        {
            "appid": 1638080,
            "type": "game",
            "title": "AMG",
            "capsule": "1638080/header.jpg?t=1625034848",
            "main_capsule": "1638080/capsule_616x353.jpg?t=1625034848",
            "tiny_capsule": "1638080/capsule_sm_120.jpg?t=1625034848",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1638080/library_600x900.jpg?t=1625034848",
            "discount_percent": "",
            "rt_release_date": 1624414560,
            "release": "23 Jun, 2021",
            "reviews_filtered": {
                "num_reviews": 32,
                "num_positive": 22,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 32,
                "num_positive": 22,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1638080/ss_cdf9566dc783dc4e036e91e551f282ed82d1e1ce.jpg?t=1625034848",
                "1638080/ss_832719d09ab7ad7d94460eb65fda3df06bc79a73.jpg?t=1625034848",
                "1638080/ss_1dfbb69664d58c6b2cbb3557d4c274a1a1035972.jpg?t=1625034848",
                "1638080/ss_a9360bf5c97565b9a140da896ba5d49b21abd7a9.jpg?t=1625034848"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256835232/microtrailer.webm?t=1622170221",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256835232/microtrailer.mp4?t=1622170221",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Military",
                    "tagid": 4168
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Grand Strategy",
                    "tagid": 4364
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                }
            ],
            "app_to_run": 1638080,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                6,
                7
            ]
        },
        {
            "appid": 1070690,
            "type": "game",
            "title": "RollerCoaster VR Universe",
            "capsule": "1070690/header.jpg?t=1617802991",
            "main_capsule": "1070690/capsule_616x353.jpg?t=1617802991",
            "tiny_capsule": "1070690/capsule_sm_120.jpg?t=1617802991",
            "subid": 358866,
            "orig_price_in_cents": 239,
            "orig_price": "2,39€",
            "price_in_cents": 107,
            "price": "1,07€",
            "is_free": false,
            "library_asset": "1070690/library_600x900.jpg?t=1617802991",
            "discount_percent": 55,
            "rt_release_date": 1589545539,
            "release": "15 May, 2020",
            "reviews_filtered": {
                "num_reviews": 64,
                "num_positive": 49,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 64,
                "num_positive": 49,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1070690/ss_60f738f82b9866211787e55b854a7431757578cf.jpg?t=1617802991",
                "1070690/ss_9cc4892ad04e6e7286b1c09a3729f70cd32dcaca.jpg?t=1617802991",
                "1070690/ss_4c006690eaa9d3402bde97c659b8fbd41eee489c.jpg?t=1617802991",
                "1070690/ss_12b8a01a88271ef8d8f3649bccb21f9542114264.jpg?t=1617802991"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256783381/microtrailer.webm?t=1588347750",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256783381/microtrailer.mp4?t=1588347750",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "VR",
                    "tagid": 21978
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Medieval",
                    "tagid": 4172
                }
            ],
            "app_to_run": 1070690,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 465020,
            "type": "game",
            "title": "Sector Six",
            "capsule": "465020/header.jpg?t=1625495354",
            "main_capsule": "465020/capsule_616x353.jpg?t=1625495354",
            "tiny_capsule": "465020/capsule_sm_120.jpg?t=1625495354",
            "subid": 102019,
            "orig_price_in_cents": 819,
            "orig_price": "8,19€",
            "price_in_cents": 204,
            "price": "2,04€",
            "is_free": false,
            "library_asset": "465020/library_600x900.jpg?t=1625495354",
            "discount_percent": 75,
            "rt_release_date": 1536349920,
            "release": "7 Sep, 2018",
            "reviews_filtered": {
                "num_reviews": 163,
                "num_positive": 153,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 163,
                "num_positive": 153,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": true,
            "screenshot_list": [
                "465020/ss_60a39c792c180e14c40612e4dc4b5c5f5979a877.jpg?t=1625495354",
                "465020/ss_ebaae0543f0f58b43d3d51de9667ff89ad56bcb4.jpg?t=1625495354",
                "465020/ss_79b0355bdfb5affb4730b9b92db08b0213eb6fe7.jpg?t=1625495354",
                "465020/ss_54b21853b4e9a5cac7de2d139cd8c1cc4c114b54.jpg?t=1625495354"
            ],
            "microtrailer": "256728176/microtrailer.webm?t=1584734327",
            "microtrailer_mp4": "256728176/microtrailer.mp4?t=1584734327",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Looter Shooter",
                    "tagid": 353880
                },
                {
                    "name": "Character Customization",
                    "tagid": 4747
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Procedural Generation",
                    "tagid": 5125
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "War",
                    "tagid": 1678
                },
                {
                    "name": "Action RPG",
                    "tagid": 4231
                },
                {
                    "name": "Loot",
                    "tagid": 4236
                },
                {
                    "name": "RPG",
                    "tagid": 122
                }
            ],
            "app_to_run": 465020,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40818024
            ],
            "localized_langs": [
                0,
                1,
                2,
                22
            ]
        },
        {
            "appid": 1510460,
            "type": "game",
            "title": "Chicken Invaders Universe",
            "capsule": "1510460/header.jpg?t=1618560314",
            "main_capsule": "1510460/capsule_616x353.jpg?t=1618560314",
            "tiny_capsule": "1510460/capsule_sm_120.jpg?t=1618560314",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1510460/library_600x900.jpg?t=1618560314",
            "discount_percent": "",
            "rt_release_date": 1618560310,
            "release": "16 Apr, 2021",
            "reviews_filtered": {
                "num_reviews": 662,
                "num_positive": 609,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 662,
                "num_positive": 609,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1510460/ss_09ddace9b3d2ecd80b190329917200f8455be65a.jpg?t=1618560314",
                "1510460/ss_2f6d895beb1f8cdbaa0864543c57c5cf0e2ea4c1.jpg?t=1618560314",
                "1510460/ss_cef04caa8a8c11aae261f1fbf4abc687445a1c5f.jpg?t=1618560314",
                "1510460/ss_b2e3586aeaf3db15a401ab2dae277c357dc559a9.jpg?t=1618560314"
            ],
            "microtrailer": "256817901/microtrailer.webm?t=1612367778",
            "microtrailer_mp4": "256817901/microtrailer.mp4?t=1612367778",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Family Friendly",
                    "tagid": 5350
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Old School",
                    "tagid": 3916
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                }
            ],
            "app_to_run": 1510460,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40284276
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 895040,
            "type": "game",
            "title": "CSC | Space MMO",
            "capsule": "895040/header.jpg?t=1607392568",
            "main_capsule": "895040/capsule_616x353.jpg?t=1607392568",
            "tiny_capsule": "895040/capsule_sm_120.jpg?t=1607392568",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "895040/library_600x900.jpg?t=1607392568",
            "discount_percent": "",
            "rt_release_date": 1599141908,
            "release": "3 Sep, 2020",
            "reviews_filtered": {
                "num_reviews": 437,
                "num_positive": 273,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 437,
                "num_positive": 273,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "895040/ss_265004f9948b580de5ef8e46ac7491b4b3287852.jpg?t=1607392568",
                "895040/ss_7dfce92182927367fca7f3297a0770e947983a62.jpg?t=1607392568",
                "895040/ss_e36615eeb500e79e9d3aca6d4d872c06eb915f4a.jpg?t=1607392568",
                "895040/ss_f8b899c1bdb2432876068a94e0bd59cfe387a90f.jpg?t=1607392568"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256790564/microtrailer.webm?t=1595283838",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256790564/microtrailer.mp4?t=1595283838",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Space",
                    "tagid": 1755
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
                    "name": "Open World",
                    "tagid": 1695
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Spaceships",
                    "tagid": 4291
                }
            ],
            "app_to_run": 895040,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 410820,
            "type": "game",
            "title": "Starward Rogue",
            "capsule": "410820/header.jpg?t=1606596044",
            "main_capsule": "410820/capsule_616x353.jpg?t=1606596044",
            "tiny_capsule": "410820/capsule_sm_120.jpg?t=1606596044",
            "subid": 81818,
            "orig_price_in_cents": 1199,
            "orig_price": "11,99€",
            "price_in_cents": 299,
            "price": "2,99€",
            "is_free": false,
            "library_asset": "410820/library_600x900.jpg?t=1606596044",
            "discount_percent": 75,
            "rt_release_date": 1453338000,
            "release": "21 Jan, 2016",
            "reviews_filtered": {
                "num_reviews": 254,
                "num_positive": 236,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 254,
                "num_positive": 236,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "410820/ss_158a1ae3598dab41bc879bbec21b8748733d5e97.jpg?t=1606596044",
                "410820/ss_910a62f479161fb3f0259a13fa53d68de368ff4f.jpg?t=1606596044",
                "410820/ss_c8d2932016a66beb4178fd800caeddcc8ba0fbe3.jpg?t=1606596044",
                "410820/ss_41250f24728aa49e7ae28bed9984fbee768fbfa4.jpg?t=1606596044"
            ],
            "microtrailer": "256660042/microtrailer.webm?t=1453486745",
            "microtrailer_mp4": "256660042/microtrailer.mp4?t=1453486745",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Action Roguelike",
                    "tagid": 42804
                },
                {
                    "name": "Bullet Hell",
                    "tagid": 4885
                },
                {
                    "name": "Roguelite",
                    "tagid": 3959
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Roguelike",
                    "tagid": 1716
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "2D",
                    "tagid": 3871
                }
            ],
            "app_to_run": 410820,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32938991
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 96100,
            "type": "game",
            "title": "Defy Gravity Extended",
            "capsule": "96100/header.jpg?t=1562661240",
            "main_capsule": "96100/capsule_616x353.jpg?t=1562661240",
            "tiny_capsule": "96100/capsule_sm_120.jpg?t=1562661240",
            "subid": 8967,
            "orig_price_in_cents": 99,
            "orig_price": "0,99€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "96100/library_600x900.jpg?t=1562661240",
            "discount_percent": 61,
            "rt_release_date": 1458338100,
            "release": "18 Mar, 2016",
            "reviews_filtered": {
                "num_reviews": 6894,
                "num_positive": 5927,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 6894,
                "num_positive": 5927,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "96100/ss_4d6aeae74425e7c50137e1f4ec1f7ea3eb9e22ec.jpg?t=1562661240",
                "96100/ss_3ccb0ac388e116d3f7e1008cea7f2b6b4c95885a.jpg?t=1562661240",
                "96100/ss_9451fdd43fc330f999836dced2059a8cf0174fea.jpg?t=1562661240",
                "96100/ss_4797b323f84f7c321c14c0c617b6b73afb809f78.jpg?t=1562661240"
            ],
            "microtrailer": "80945/microtrailer.webm?t=1562661233",
            "microtrailer_mp4": "80945/microtrailer.mp4?t=1562661233",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Puzzle Platformer",
                    "tagid": 5537
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "Casual",
                    "tagid": 597
                }
            ],
            "app_to_run": 96100,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1449750,
            "type": "game",
            "title": "Space Commander: War and Trade",
            "capsule": "1449750/header.jpg?t=1604512303",
            "main_capsule": "1449750/capsule_616x353.jpg?t=1604512303",
            "tiny_capsule": "1449750/capsule_sm_120.jpg?t=1604512303",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1449750/library_600x900.jpg?t=1604512303",
            "discount_percent": "",
            "rt_release_date": 1604512297,
            "release": "4 Nov, 2020",
            "reviews_filtered": {
                "num_reviews": 332,
                "num_positive": 226,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 332,
                "num_positive": 226,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "1449750/ss_110e9838b20f74df5e3f4b93d1185fb0e4971f74.jpg?t=1604512303",
                "1449750/ss_f6c3fcb170715a243241d3dfad835813e0b973cd.jpg?t=1604512303",
                "1449750/ss_4c938acbff23ffc6e408ce4b8806c554b164ee2e.jpg?t=1604512303",
                "1449750/ss_b8ba07e1556f45927cfe862eb23531a8b33370d1.jpg?t=1604512303"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256804810/microtrailer.webm?t=1602835501",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256804810/microtrailer.mp4?t=1602835501",
            "button_action": "Play for Free!",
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
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Action RPG",
                    "tagid": 4231
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Flight",
                    "tagid": 15045
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                }
            ],
            "app_to_run": 1449750,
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
                5,
                8,
                11,
                12,
                18,
                26
            ]
        },
        {
            "appid": 344910,
            "type": "game",
            "title": "Sun Blast: Star Fighter",
            "capsule": "344910/header.jpg?t=1574484801",
            "main_capsule": "344910/capsule_616x353.jpg?t=1574484801",
            "tiny_capsule": "344910/capsule_sm_120.jpg?t=1574484801",
            "subid": 58935,
            "orig_price_in_cents": 99,
            "orig_price": "0,99€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "344910/library_600x900.jpg?t=1574484801",
            "discount_percent": 61,
            "rt_release_date": 1428042622,
            "release": "3 Apr, 2015",
            "reviews_filtered": {
                "num_reviews": 522,
                "num_positive": 311,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 522,
                "num_positive": 311,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "344910/ss_74854491d69af9921ed472893f990609375de88b.jpg?t=1574484801",
                "344910/ss_27f92476add9d12033695ea9883d4d986a5236f3.jpg?t=1574484801",
                "344910/ss_5e5bbbe6662b880859164f2cf4b8c84fda48993a.jpg?t=1574484801",
                "344910/ss_bd15da12589f5db65af75af1c01ea82b15b651ed.jpg?t=1574484801"
            ],
            "microtrailer": "256655663/microtrailer.webm?t=1447377589",
            "microtrailer_mp4": "256655663/microtrailer.mp4?t=1447377589",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Anime",
                    "tagid": 4085
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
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
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Third Person",
                    "tagid": 1697
                }
            ],
            "app_to_run": 344910,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36233224
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 364910,
            "type": "game",
            "title": "Redemption: Saints And Sinners",
            "capsule": "364910/header.jpg?t=1480497201",
            "main_capsule": "364910/capsule_616x353.jpg?t=1480497201",
            "tiny_capsule": "364910/capsule_sm_120.jpg?t=1480497201",
            "subid": 65766,
            "orig_price_in_cents": 99,
            "orig_price": "0,99€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "364910/library_600x900.jpg?t=1480497201",
            "discount_percent": 61,
            "rt_release_date": 1479495244,
            "release": "18 Nov, 2016",
            "reviews_filtered": {
                "num_reviews": 216,
                "num_positive": 110,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 216,
                "num_positive": 110,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "364910/ss_f581b2be7259d1c91beb057480bde2a0283d7fee.jpg?t=1480497201",
                "364910/ss_8c714caf52d346e467852deb20bdd9a3ccabdf65.jpg?t=1480497201",
                "364910/ss_f9c0cb4f08adc87a66d3ec5e73dabd27b1387e97.jpg?t=1480497201",
                "364910/ss_ff50410715ea64162b526a49319ee8d24bc11d02.jpg?t=1480497201"
            ],
            "microtrailer": "",
            "microtrailer_mp4": "",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Violent",
                    "tagid": 4667
                },
                {
                    "name": "Gore",
                    "tagid": 4345
                },
                {
                    "name": "Nudity",
                    "tagid": 6650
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                }
            ],
            "app_to_run": 364910,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                35106648
            ],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 304690,
            "type": "game",
            "title": "Star Sonata 2",
            "capsule": "304690/header.jpg?t=1594676903",
            "main_capsule": "304690/capsule_616x353.jpg?t=1594676903",
            "tiny_capsule": "304690/capsule_sm_120.jpg?t=1594676903",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "304690/library_600x900.jpg?t=1594676903",
            "discount_percent": "",
            "rt_release_date": 1591981200,
            "release": "12 Jun, 2020",
            "reviews_filtered": {
                "num_reviews": 174,
                "num_positive": 125,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 174,
                "num_positive": 125,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "304690/ss_5910a52a000dea69016c302e4fbd787c9cd4a4fb.jpg?t=1594676903",
                "304690/ss_325969da362004f8dd8744206b6bb7de2c391bd4.jpg?t=1594676903",
                "304690/ss_9e6c1759f37c1532ff27bd293a5c9a11590581f4.jpg?t=1594676903",
                "304690/ss_9d5749b57c28ffc9691e9d5e29acf73f1b09b0fd.jpg?t=1594676903"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/2034341/microtrailer.webm?t=1487827549",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/2034341/microtrailer.mp4?t=1487827549",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Trading",
                    "tagid": 4202
                },
                {
                    "name": "Science",
                    "tagid": 5794
                },
                {
                    "name": "Robots",
                    "tagid": 5752
                }
            ],
            "app_to_run": 304690,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 388660,
            "type": "game",
            "title": "Project Tarvotan",
            "capsule": "388660/header.jpg?t=1590647499",
            "main_capsule": "388660/capsule_616x353.jpg?t=1590647499",
            "tiny_capsule": "388660/capsule_sm_120.jpg?t=1590647499",
            "subid": 73642,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "388660/library_600x900.jpg?t=1590647499",
            "discount_percent": 51,
            "rt_release_date": 1443164401,
            "release": "25 Sep, 2015",
            "reviews_filtered": {
                "num_reviews": 21,
                "num_positive": 7,
                "score": 4,
                "label": "Mostly Negative"
            },
            "reviews_unfiltered": {
                "num_reviews": 21,
                "num_positive": 7,
                "score": 4,
                "label": "Mostly Negative"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "388660/ss_6d17ec26ed525b19b90b3de2c7e04eee5380a387.jpg?t=1590647499",
                "388660/ss_45c36620b8710884ff03999e7e87d8133d4e67e3.jpg?t=1590647499",
                "388660/ss_59c3bfe66c1e924ef18b4d83a128b59f4267a568.jpg?t=1590647499",
                "388660/ss_901d16b26e29ce42b35ad4407b479ef8ebaca429.jpg?t=1590647499"
            ],
            "microtrailer": "256656705/microtrailer.webm?t=1447378234",
            "microtrailer_mp4": "256656705/microtrailer.mp4?t=1447378234",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Turn-Based Strategy",
                    "tagid": 1741
                },
                {
                    "name": "Roguelike",
                    "tagid": 1716
                }
            ],
            "app_to_run": 388660,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 222160,
            "type": "game",
            "title": "Hamlet or the Last Game without MMORPG Features, Shaders ...",
            "capsule": "222160/header.jpg?t=1561527683",
            "main_capsule": "222160/capsule_616x353.jpg?t=1561527683",
            "tiny_capsule": "222160/capsule_sm_120.jpg?t=1561527683",
            "subid": 17604,
            "orig_price_in_cents": 399,
            "orig_price": "3,99€",
            "price_in_cents": 43,
            "price": "0,43€",
            "is_free": false,
            "library_asset": "222160/library_600x900.jpg?t=1561527683",
            "discount_percent": 89,
            "rt_release_date": 1350931200,
            "release": "22 Oct, 2012",
            "reviews_filtered": {
                "num_reviews": 274,
                "num_positive": 183,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 274,
                "num_positive": 183,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "222160/ss_004736b034c1130c90ef9efe20a2da7472ba004c.jpg?t=1561527683",
                "222160/ss_1663f2e7a0bd875e5a2e34145fca89bc0c2dc3c0.jpg?t=1561527683",
                "222160/ss_f633f6a769cde3f33125d7311d7009886d1fe611.jpg?t=1561527683",
                "222160/ss_677c486f6af7df5d129245c4afd65b3f22887db2.jpg?t=1561527683"
            ],
            "microtrailer": "2033986/microtrailer.webm?t=1447363250",
            "microtrailer_mp4": "2033986/microtrailer.mp4?t=1447363250",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Point & Click",
                    "tagid": 1698
                },
                {
                    "name": "Short",
                    "tagid": 4234
                },
                {
                    "name": "Comedy",
                    "tagid": 1719
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Funny",
                    "tagid": 4136
                },
                {
                    "name": "Parody ",
                    "tagid": 4878
                },
                {
                    "name": "MMORPG",
                    "tagid": 1754
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 222160,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32980097
            ],
            "localized_langs": [
                0,
                1,
                2,
                3,
                4,
                5,
                8,
                10,
                11,
                12,
                18,
                21
            ]
        },
        {
            "appid": 1453940,
            "type": "game",
            "title": "Deep Space",
            "capsule": "1453940/header.jpg?t=1606143455",
            "main_capsule": "1453940/capsule_616x353.jpg?t=1606143455",
            "tiny_capsule": "1453940/capsule_sm_120.jpg?t=1606143455",
            "subid": 511643,
            "orig_price_in_cents": 299,
            "orig_price": "2,99€",
            "price_in_cents": 89,
            "price": "0,89€",
            "is_free": false,
            "library_asset": "1453940/library_600x900.jpg?t=1606143455",
            "discount_percent": 70,
            "rt_release_date": 1606143460,
            "release": "23 Nov, 2020",
            "reviews_filtered": {
                "num_reviews": 116,
                "num_positive": 75,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 116,
                "num_positive": 75,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1453940/ss_9963d610838edeea4b412752cd1a177c09e1d568.jpg?t=1606143455",
                "1453940/ss_59dc429c66cfd9cfa678d55e850f6004354d4762.jpg?t=1606143455",
                "1453940/ss_b67275540a0858113792a7338844c887d145b09c.jpg?t=1606143455",
                "1453940/ss_34ac671152ffac341cb61dcab434c461e088254e.jpg?t=1606143455"
            ],
            "microtrailer": "256809899/microtrailer.webm?t=1606142771",
            "microtrailer_mp4": "256809899/microtrailer.mp4?t=1606142771",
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
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                },
                {
                    "name": "Action RPG",
                    "tagid": 4231
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "FPS",
                    "tagid": 1663
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                }
            ],
            "app_to_run": 1453940,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 684680,
            "type": "game",
            "title": "Polygoneer",
            "capsule": "684680/header.jpg?t=1604006699",
            "main_capsule": "684680/capsule_616x353.jpg?t=1604006699",
            "tiny_capsule": "684680/capsule_sm_120.jpg?t=1604006699",
            "subid": 195824,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "684680/library_600x900.jpg?t=1604006699",
            "discount_percent": 51,
            "rt_release_date": 1503602728,
            "release": "24 Aug, 2017",
            "reviews_filtered": {
                "num_reviews": 124,
                "num_positive": 113,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 124,
                "num_positive": 113,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "684680/ss_bc32d2a78fde1ad99412515790b3d815d4f6c78c.jpg?t=1604006699",
                "684680/ss_68a92de78e70456514ee31d561e3a906648ef589.jpg?t=1604006699",
                "684680/ss_c49960670c4c5b8c9637b7e028979b28c91d48ed.jpg?t=1604006699",
                "684680/ss_122e310f04009f5deea4b26ff1102f151d12cb31.jpg?t=1604006699"
            ],
            "microtrailer": "256692253/microtrailer.webm?t=1502396795",
            "microtrailer_mp4": "256692253/microtrailer.mp4?t=1502396795",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 684680,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                7243354
            ],
            "localized_langs": [
                0,
                1,
                6,
                8,
                22
            ]
        },
        {
            "appid": 404570,
            "type": "dlc",
            "title": "GameGuru - Sci-Fi Mission to Mars Pack",
            "capsule": "404570/header.jpg?t=1535479609",
            "main_capsule": "404570/capsule_616x353.jpg?t=1535479609",
            "tiny_capsule": "404570/capsule_sm_120.jpg?t=1535479609",
            "subid": 79357,
            "orig_price_in_cents": 1999,
            "orig_price": "19,99€",
            "price_in_cents": 599,
            "price": "5,99€",
            "is_free": false,
            "library_asset": "404570/library_600x900.jpg?t=1535479609",
            "discount_percent": 70,
            "rt_release_date": 1453740720,
            "release": "25 Jan, 2016",
            "reviews_filtered": {
                "num_reviews": 13,
                "num_positive": 11,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 13,
                "num_positive": 11,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "404570/ss_d6b8c0dd7d4471cd26f0df713201aabe117b7057.jpg?t=1535479609",
                "404570/ss_f02b4b392270a2e0cddffb3eed6d9773606bcda9.jpg?t=1535479609",
                "404570/ss_01ba1a90480c28c70ec2ff5def934fa74d568a01.jpg?t=1535479609",
                "404570/ss_5a4a77832dce3a8f89ff1a04263b4ac50fc57d6d.jpg?t=1535479609"
            ],
            "microtrailer": "256660136/microtrailer.webm?t=1453740794",
            "microtrailer_mp4": "256660136/microtrailer.mp4?t=1453740794",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Game Development",
                    "tagid": 13906
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Design & Illustration",
                    "tagid": 84
                },
                {
                    "name": "Animation & Modeling",
                    "tagid": 872
                },
                {
                    "name": "GameMaker",
                    "tagid": 1649
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Education",
                    "tagid": 1036
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                }
            ],
            "app_to_run": 266310,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                32941525
            ],
            "localized_langs": [
                0
            ],
            "full_game_appid": 266310
        },
        {
            "appid": 636150,
            "type": "game",
            "title": "Cyberhunt",
            "capsule": "636150/header.jpg?t=1622828279",
            "main_capsule": "636150/capsule_616x353.jpg?t=1622828279",
            "tiny_capsule": "636150/capsule_sm_120.jpg?t=1622828279",
            "subid": 96994,
            "orig_price_in_cents": 390,
            "orig_price": "3,90€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "636150/library_600x900.jpg?t=1622828279",
            "discount_percent": 90,
            "rt_release_date": 1470844680,
            "release": "10 Aug, 2016",
            "reviews_filtered": {
                "num_reviews": 899,
                "num_positive": 734,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 899,
                "num_positive": 734,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "636150/ss_8c62dcfb9c899dfe87d6f285d63b17526c29f26a.jpg?t=1622828279",
                "636150/ss_f0683ad73e5c9a3346634e789ae659b4e2362ab2.jpg?t=1622828279",
                "636150/ss_f4d4d3dc7ec04f6e1c974d220d164a824634f4e7.jpg?t=1622828279",
                "636150/ss_441ad7cb23faaea6d1b96e5083fa7a0e8359c4af.jpg?t=1622828279"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256829966/microtrailer.webm?t=1618262057",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256829966/microtrailer.mp4?t=1618262057",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "Great Soundtrack",
                    "tagid": 1756
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                }
            ],
            "app_to_run": 636150,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                7243354
            ],
            "localized_langs": [
                0,
                1,
                2,
                4,
                5,
                6,
                8,
                22,
                27
            ]
        },
        {
            "appid": 1615980,
            "type": "game",
            "title": "Elite Fighter",
            "capsule": "1615980/header.jpg?t=1621943848",
            "main_capsule": "1615980/capsule_616x353.jpg?t=1621943848",
            "tiny_capsule": "1615980/capsule_sm_120.jpg?t=1621943848",
            "subid": 573243,
            "orig_price_in_cents": 239,
            "orig_price": "2,39€",
            "price_in_cents": 119,
            "price": "1,19€",
            "is_free": false,
            "library_asset": "1615980/library_600x900.jpg?t=1621943848",
            "discount_percent": 50,
            "rt_release_date": 1621943853,
            "release": "25 May, 2021",
            "reviews_filtered": {
                "num_reviews": 1,
                "num_positive": 0,
                "score": 0,
                "label": "1 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 1,
                "num_positive": 0,
                "score": 0,
                "label": "1 user reviews"
            },
            "content_descriptors": [
                1,
                3,
                5
            ],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256831861/microtrailer.webm?t=1620734619",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256831861/microtrailer.mp4?t=1620734619",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Interactive Fiction",
                    "tagid": 11014
                },
                {
                    "name": "Dating Sim",
                    "tagid": 9551
                },
                {
                    "name": "Visual Novel",
                    "tagid": 3799
                },
                {
                    "name": "Looter Shooter",
                    "tagid": 353880
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Hand-drawn",
                    "tagid": 6815
                }
            ],
            "app_to_run": 1615980,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                6,
                10
            ]
        },
        {
            "appid": 1384820,
            "type": "game",
            "title": "Psychocat: The Door",
            "capsule": "1384820/header.jpg?t=1621091969",
            "main_capsule": "1384820/capsule_616x353.jpg?t=1621091969",
            "tiny_capsule": "1384820/capsule_sm_120.jpg?t=1621091969",
            "subid": 485966,
            "orig_price_in_cents": 399,
            "orig_price": "3,99€",
            "price_in_cents": 319,
            "price": "3,19€",
            "is_free": false,
            "library_asset": "1384820/library_600x900.jpg?t=1621091969",
            "discount_percent": 20,
            "rt_release_date": 1610474443,
            "release": "12 Jan, 2021",
            "reviews_filtered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1384820/ss_112bbc5e54889d6af3fac3e8b1a9024ecf021b5f.jpg?t=1621091969",
                "1384820/ss_e122e6433446d5458b4ca8a76001fff783c25421.jpg?t=1621091969",
                "1384820/ss_f34cd66e1eab2684bc30fb9419cff8662e00d7f2.jpg?t=1621091969",
                "1384820/ss_d891363bde3778594d6f7fde5c2d06ee4acf463e.jpg?t=1621091969"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256794692/microtrailer.webm?t=1619569767",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256794692/microtrailer.mp4?t=1619569767",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Psychedelic",
                    "tagid": 1714
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Runner",
                    "tagid": 8666
                },
                {
                    "name": "Multiple Endings",
                    "tagid": 6971
                },
                {
                    "name": "Surreal",
                    "tagid": 1710
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Experimental",
                    "tagid": 13782
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                },
                {
                    "name": "Time Travel",
                    "tagid": 10679
                }
            ],
            "app_to_run": 1384820,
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
                8
            ]
        },
        {
            "appid": 1450200,
            "type": "game",
            "title": "Space Squadron",
            "capsule": "1450200/header.jpg?t=1624902030",
            "main_capsule": "1450200/capsule_616x353.jpg?t=1624902030",
            "tiny_capsule": "1450200/capsule_sm_120.jpg?t=1624902030",
            "subid": 510251,
            "orig_price_in_cents": 159,
            "orig_price": "1,59€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1450200/library_600x900.jpg?t=1624902030",
            "discount_percent": 75,
            "rt_release_date": 1605707721,
            "release": "18 Nov, 2020",
            "reviews_filtered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1450200/ss_dc84fd1ef9e1ce20d55575da0bea3ecdad2972e4.jpg?t=1624902030",
                "1450200/ss_bf872cdf26d123348bed7f4a076e024680908e39.jpg?t=1624902030",
                "1450200/ss_841f0106bb635cfe51ba669d60b9bac60a41f6ca.jpg?t=1624902030",
                "1450200/ss_abfec016248ca79affbe93f6c22554c6c8b12194.jpg?t=1624902030"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256807940/microtrailer.webm?t=1604500405",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256807940/microtrailer.mp4?t=1604500405",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Sports",
                    "tagid": 701
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Atmospheric",
                    "tagid": 4166
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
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
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 1450200,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1618240,
            "type": "game",
            "title": "The Alien Way",
            "capsule": "1618240/header.jpg?t=1620633864",
            "main_capsule": "1618240/capsule_616x353.jpg?t=1620633864",
            "tiny_capsule": "1618240/capsule_sm_120.jpg?t=1620633864",
            "subid": 574187,
            "orig_price_in_cents": 819,
            "orig_price": "8,19€",
            "price_in_cents": 81,
            "price": "0,81€",
            "is_free": false,
            "library_asset": "1618240/library_600x900.jpg?t=1620633864",
            "discount_percent": 90,
            "rt_release_date": 1620633869,
            "release": "10 May, 2021",
            "reviews_filtered": {
                "num_reviews": 10,
                "num_positive": 9,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 10,
                "num_positive": 9,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1618240/ss_cb13a8c6ccf95717421ba055a4fb64ab491abbee.jpg?t=1620633864",
                "1618240/ss_ab6a01cff126ae93c38b8e3e7db93f196a436232.jpg?t=1620633864",
                "1618240/ss_ca6df5ce094b887594a813a00a5c2712061a76c8.jpg?t=1620633864",
                "1618240/ss_277ccb242e6314287435fba70ed9c65ab268cfcf.jpg?t=1620633864"
            ],
            "microtrailer": "256832113/microtrailer.webm?t=1619468673",
            "microtrailer_mp4": "256832113/microtrailer.mp4?t=1619468673",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Precision Platformer",
                    "tagid": 3877
                },
                {
                    "name": "Runner",
                    "tagid": 8666
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                },
                {
                    "name": "Character Customization",
                    "tagid": 4747
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Perma Death",
                    "tagid": 1759
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                }
            ],
            "app_to_run": 1618240,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40666085
            ],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 381320,
            "type": "game",
            "title": "Bezier",
            "capsule": "381320/header.jpg?t=1612812998",
            "main_capsule": "381320/capsule_616x353.jpg?t=1612812998",
            "tiny_capsule": "381320/capsule_sm_120.jpg?t=1612812998",
            "subid": 71413,
            "orig_price_in_cents": 999,
            "orig_price": "9,99€",
            "price_in_cents": 249,
            "price": "2,49€",
            "is_free": false,
            "library_asset": "381320/library_600x900.jpg?t=1612812998",
            "discount_percent": 75,
            "rt_release_date": 1457000727,
            "release": "3 Mar, 2016",
            "reviews_filtered": {
                "num_reviews": 40,
                "num_positive": 37,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 40,
                "num_positive": 37,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "381320/ss_82000f39eb2ca00ddd72558138a5d92a19ecca72.jpg?t=1612812998",
                "381320/ss_78075e1e0cd62364da35e427d727208c6f439590.jpg?t=1612812998",
                "381320/ss_551162d856a8831638f3a1738fb265a3d2ab7acc.jpg?t=1612812998",
                "381320/ss_905af536b2921564a51f80b67d4bddf1c186739c.jpg?t=1612812998"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256660761/microtrailer.webm?t=1455651699",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256660761/microtrailer.mp4?t=1455651699",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Bullet Hell",
                    "tagid": 4885
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Great Soundtrack",
                    "tagid": 1756
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "2D",
                    "tagid": 3871
                }
            ],
            "app_to_run": 381320,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 810460,
            "type": "game",
            "title": "Riverhill Trials",
            "capsule": "810460/header.jpg?t=1523552034",
            "main_capsule": "810460/capsule_616x353.jpg?t=1523552034",
            "tiny_capsule": "810460/capsule_sm_120.jpg?t=1523552034",
            "subid": 247359,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "810460/library_600x900.jpg?t=1523552034",
            "discount_percent": 51,
            "rt_release_date": 1523552038,
            "release": "12 Apr, 2018",
            "reviews_filtered": {
                "num_reviews": 40,
                "num_positive": 23,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 40,
                "num_positive": 23,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "810460/ss_f32df54acf98957afb898f0323bce3450fd4fc3f.jpg?t=1523552034",
                "810460/ss_73e7f18e213056eb99827fbe10dad28d3b0718f1.jpg?t=1523552034",
                "810460/ss_7f51f81c6379a2bb0a894d2d021ca39a749c6461.jpg?t=1523552034",
                "810460/ss_e49408e2e1a0a8f2497d4f52a7a1054794f10be3.jpg?t=1523552034"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256709185/microtrailer.webm?t=1522963710",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256709185/microtrailer.mp4?t=1522963710",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Great Soundtrack",
                    "tagid": 1756
                },
                {
                    "name": "Funny",
                    "tagid": 4136
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "3D Platformer",
                    "tagid": 5395
                },
                {
                    "name": "Atmospheric",
                    "tagid": 4166
                }
            ],
            "app_to_run": 810460,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1554140,
            "type": "game",
            "title": "Jetpack astronaut",
            "capsule": "1554140/header.jpg?t=1614763264",
            "main_capsule": "1554140/capsule_616x353.jpg?t=1614763264",
            "tiny_capsule": "1554140/capsule_sm_120.jpg?t=1614763264",
            "subid": 548857,
            "orig_price_in_cents": 819,
            "orig_price": "8,19€",
            "price_in_cents": 81,
            "price": "0,81€",
            "is_free": false,
            "library_asset": "1554140/library_600x900.jpg?t=1614763264",
            "discount_percent": 90,
            "rt_release_date": 1614763268,
            "release": "3 Mar, 2021",
            "reviews_filtered": {
                "num_reviews": 11,
                "num_positive": 9,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 11,
                "num_positive": 9,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1554140/ss_279fe08abbf651b28f5659b4c104fa39283392f1.jpg?t=1614763264",
                "1554140/ss_dd1caebc7528b5b6c93dcd628b3f085c041b15db.jpg?t=1614763264",
                "1554140/ss_b202c433925f5d4e49dd8f7694498ed7a8e06a5b.jpg?t=1614763264",
                "1554140/ss_0b56c2d46deba62456b7ec26c2abaa21b25336a1.jpg?t=1614763264"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822506/microtrailer.webm?t=1613558836",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822506/microtrailer.mp4?t=1613558836",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Idler",
                    "tagid": 615955
                },
                {
                    "name": "Flight",
                    "tagid": 15045
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Side Scroller",
                    "tagid": 3798
                },
                {
                    "name": "Cute",
                    "tagid": 4726
                },
                {
                    "name": "Cartoony",
                    "tagid": 4195
                }
            ],
            "app_to_run": 1554140,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40666085
            ],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 1101130,
            "type": "game",
            "title": "My Typing Skill",
            "capsule": "1101130/header.jpg?t=1571447582",
            "main_capsule": "1101130/capsule_616x353.jpg?t=1571447582",
            "tiny_capsule": "1101130/capsule_sm_120.jpg?t=1571447582",
            "subid": 371695,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1101130/library_600x900.jpg?t=1571447582",
            "discount_percent": 51,
            "rt_release_date": 1571447588,
            "release": "19 Oct, 2019",
            "reviews_filtered": {
                "num_reviews": 43,
                "num_positive": 34,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 43,
                "num_positive": 34,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1101130/ss_ec233c44e682c413272869c982421bb95e2bc5b9.jpg?t=1571447582",
                "1101130/ss_0b9d05702a8257a9f4cf64b212b2070b40bbe32d.jpg?t=1571447582",
                "1101130/ss_571be2cf927771b08e77db06fc2a6c5c335643d4.jpg?t=1571447582",
                "1101130/ss_dc4cde8780374a35292a2d114f9fa3cc2759cea2.jpg?t=1571447582"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256752674/microtrailer.webm?t=1559933414",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256752674/microtrailer.mp4?t=1559933414",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Typing",
                    "tagid": 1674
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Short",
                    "tagid": 4234
                },
                {
                    "name": "Family Friendly",
                    "tagid": 5350
                },
                {
                    "name": "Text-Based",
                    "tagid": 31275
                }
            ],
            "app_to_run": 1101130,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                30833987
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1461000,
            "type": "game",
            "title": "SPACE Craft",
            "capsule": "1461000/header.jpg?t=1605646192",
            "main_capsule": "1461000/capsule_616x353.jpg?t=1605646192",
            "tiny_capsule": "1461000/capsule_sm_120.jpg?t=1605646192",
            "subid": 514437,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1461000/library_600x900.jpg?t=1605646192",
            "discount_percent": 51,
            "rt_release_date": 1605646198,
            "release": "17 Nov, 2020",
            "reviews_filtered": {
                "num_reviews": 7,
                "num_positive": 5,
                "score": 0,
                "label": "7 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 7,
                "num_positive": 5,
                "score": 0,
                "label": "7 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1461000/ss_521ed53261ec48fa57122f2fba411d5579bf231b.jpg?t=1605646192",
                "1461000/ss_e2f54045d5eb260f21542c294cddedfe8e27a988.jpg?t=1605646192",
                "1461000/ss_8c0b32034f7cb4c1cf7a1dee29076dddae136cd7.jpg?t=1605646192",
                "1461000/ss_1b0333cca730fa7a713ee20c9d9cfb747dbb95d4.jpg?t=1605646192"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256806939/microtrailer.webm?t=1605639972",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256806939/microtrailer.mp4?t=1605639972",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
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
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Building",
                    "tagid": 1643
                },
                {
                    "name": "Base Building",
                    "tagid": 7332
                },
                {
                    "name": "2D Platformer",
                    "tagid": 5379
                },
                {
                    "name": "Side Scroller",
                    "tagid": 3798
                }
            ],
            "app_to_run": 1461000,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 999200,
            "type": "game",
            "title": "Offendron Warrior",
            "capsule": "999200/header.jpg?t=1610734164",
            "main_capsule": "999200/capsule_616x353.jpg?t=1610734164",
            "tiny_capsule": "999200/capsule_sm_120.jpg?t=1610734164",
            "subid": 428195,
            "orig_price_in_cents": 79,
            "orig_price": "",
            "price_in_cents": 79,
            "price": "0,79€",
            "is_free": false,
            "library_asset": "999200/library_600x900.jpg?t=1610734164",
            "discount_percent": 0,
            "rt_release_date": 1545985800,
            "release": "28 Dec, 2018",
            "reviews_filtered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "999200/ss_93c56144819290da8501d3fbe176e54d2f84cb49.jpg?t=1610734164",
                "999200/ss_36ce25316401ad99db8dbd59004de6951fdff731.jpg?t=1610734164",
                "999200/ss_53ed3959fdbf48c10e10981a11b9ea20bcfdc0f4.jpg?t=1610734164",
                "999200/ss_009743fb00acae10eda7f325f59554c5ccc1fa38.jpg?t=1610734164"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256738043/microtrailer.webm?t=1544751742",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256738043/microtrailer.mp4?t=1544751742",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                    "name": "Retro",
                    "tagid": 4004
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Bullet Hell",
                    "tagid": 4885
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Side Scroller",
                    "tagid": 3798
                }
            ],
            "app_to_run": 999200,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                34128533,
                6188768
            ],
            "localized_langs": [
                0,
                4
            ]
        },
        {
            "appid": 489560,
            "type": "game",
            "title": "Astroflux",
            "capsule": "489560/header.jpg?t=1475140710",
            "main_capsule": "489560/capsule_616x353.jpg?t=1475140710",
            "tiny_capsule": "489560/capsule_sm_120.jpg?t=1475140710",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "489560/library_600x900.jpg?t=1475140710",
            "discount_percent": "",
            "rt_release_date": 1474965958,
            "release": "27 Sep, 2016",
            "reviews_filtered": {
                "num_reviews": 251,
                "num_positive": 180,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 251,
                "num_positive": 180,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "489560/ss_5ef29bc39e5615220621531ec6888f4fbeeab3a7.jpg?t=1475140710",
                "489560/ss_094aa3d887d64e3d8309d84c620ee0bab7a3e97b.jpg?t=1475140710",
                "489560/ss_5f54d137362be93a60b9a2d044683504258025c2.jpg?t=1475140710",
                "489560/ss_ff4b2d3339ea7877338a6440a078893d0220adea.jpg?t=1475140710"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256671250/microtrailer.webm?t=1474966140",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256671250/microtrailer.mp4?t=1474966140",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Bullet Hell",
                    "tagid": 4885
                },
                {
                    "name": "2D",
                    "tagid": 3871
                }
            ],
            "app_to_run": 489560,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1659710,
            "type": "game",
            "title": "Devileader",
            "capsule": "1659710/header.jpg?t=1624604425",
            "main_capsule": "1659710/capsule_616x353.jpg?t=1624604425",
            "tiny_capsule": "1659710/capsule_sm_120.jpg?t=1624604425",
            "subid": 589895,
            "orig_price_in_cents": 79,
            "orig_price": "",
            "price_in_cents": 79,
            "price": "0,79€",
            "is_free": false,
            "library_asset": "1659710/library_600x900.jpg?t=1624604425",
            "discount_percent": 0,
            "rt_release_date": 1624604430,
            "release": "25 Jun, 2021",
            "reviews_filtered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1659710/ss_28286ee4f8c0593866a2d07db53bdecddc58cd96.jpg?t=1624604425",
                "1659710/ss_70bed5495038085e646ae0f9a2eb16f6a49d7f16.jpg?t=1624604425",
                "1659710/ss_14e686da2605ef2201bd6753881ed13da7bb5c59.jpg?t=1624604425",
                "1659710/ss_df11abd12eea8d2497123ef872234502ea3a5372.jpg?t=1624604425"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837483/microtrailer.webm?t=1623198060",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837483/microtrailer.mp4?t=1623198060",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "PvE",
                    "tagid": 6730
                },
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
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                },
                {
                    "name": "Demons",
                    "tagid": 9541
                }
            ],
            "app_to_run": 1659710,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                34128533,
                6188768
            ],
            "localized_langs": [
                0,
                4
            ]
        },
        {
            "appid": 1180700,
            "type": "game",
            "title": "Shooting Star",
            "capsule": "1180700/header.jpg?t=1581169935",
            "main_capsule": "1180700/capsule_616x353.jpg?t=1581169935",
            "tiny_capsule": "1180700/capsule_sm_120.jpg?t=1581169935",
            "subid": 405732,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1180700/library_600x900.jpg?t=1581169935",
            "discount_percent": 51,
            "rt_release_date": 1581169940,
            "release": "8 Feb, 2020",
            "reviews_filtered": {
                "num_reviews": 8,
                "num_positive": 7,
                "score": 0,
                "label": "8 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 8,
                "num_positive": 7,
                "score": 0,
                "label": "8 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1180700/ss_23a8d8ad2f025a3d3d923394b5b7ac5272661c48.jpg?t=1581169935",
                "1180700/ss_9800fd9df49cd2231881bc3807b3b5db7032627c.jpg?t=1581169935",
                "1180700/ss_964717d4e181b1070856d1f09ac5bef9d42fe83b.jpg?t=1581169935",
                "1180700/ss_ea8c8cc734a55f99e424b3cbeabeb0be90bdd207.jpg?t=1581169935"
            ],
            "microtrailer": "256764893/microtrailer.webm?t=1571682340",
            "microtrailer_mp4": "256764893/microtrailer.mp4?t=1571682340",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Runner",
                    "tagid": 8666
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Third Person",
                    "tagid": 1697
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "2D",
                    "tagid": 3871
                }
            ],
            "app_to_run": 1180700,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                37502320
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1502600,
            "type": "game",
            "title": "Alien X",
            "capsule": "1502600/header.jpg?t=1610133103",
            "main_capsule": "1502600/capsule_616x353.jpg?t=1610133103",
            "tiny_capsule": "1502600/capsule_sm_120.jpg?t=1610133103",
            "subid": 529809,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1502600/library_600x900.jpg?t=1610133103",
            "discount_percent": 51,
            "rt_release_date": 1610133115,
            "release": "8 Jan, 2021",
            "reviews_filtered": {
                "num_reviews": 22,
                "num_positive": 19,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 22,
                "num_positive": 19,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1502600/ss_0129f24862995c6144734a135b0bd9308964ea31.jpg?t=1610133103",
                "1502600/ss_58c26f1c33b92ee55e0e3655969c33d6ab448c03.jpg?t=1610133103",
                "1502600/ss_a71225a0341e7f1685b2f9bf1149bdabc5f412be.jpg?t=1610133103",
                "1502600/ss_2c6af6db0ac5c408ff9161e06cfe0675f0e33a48.jpg?t=1610133103"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256814479/microtrailer.webm?t=1610005505",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256814479/microtrailer.mp4?t=1610005505",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "2D Platformer",
                    "tagid": 5379
                },
                {
                    "name": "Survival",
                    "tagid": 1662
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Horror",
                    "tagid": 1667
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Puzzle Platformer",
                    "tagid": 5537
                }
            ],
            "app_to_run": 1502600,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1626110,
            "type": "game",
            "title": "Space Porter",
            "capsule": "1626110/header.jpg?t=1621321590",
            "main_capsule": "1626110/capsule_616x353.jpg?t=1621321590",
            "tiny_capsule": "1626110/capsule_sm_120.jpg?t=1621321590",
            "subid": 577293,
            "orig_price_in_cents": 819,
            "orig_price": "8,19€",
            "price_in_cents": 81,
            "price": "0,81€",
            "is_free": false,
            "library_asset": "1626110/library_600x900.jpg?t=1621321590",
            "discount_percent": 90,
            "rt_release_date": 1621321595,
            "release": "18 May, 2021",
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
                "1626110/ss_0c815e14116e637267e11542c359a0b4a58af577.jpg?t=1621321590",
                "1626110/ss_6218a85ad8eac93077ed2157cf3bf8a40fb13420.jpg?t=1621321590",
                "1626110/ss_f5a2c417146471ad84d09eb391f81ea03f7561a2.jpg?t=1621321590",
                "1626110/ss_e15fe287e5a66c2c81882ee8e8dad0fcd6b1c2ab.jpg?t=1621321590"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256833104/microtrailer.webm?t=1620156198",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256833104/microtrailer.mp4?t=1620156198",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Sokoban",
                    "tagid": 1730
                },
                {
                    "name": "Turn-Based Tactics",
                    "tagid": 14139
                },
                {
                    "name": "Idler",
                    "tagid": 615955
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Perma Death",
                    "tagid": 1759
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Logic",
                    "tagid": 6129
                },
                {
                    "name": "Turn-Based Strategy",
                    "tagid": 1741
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                }
            ],
            "app_to_run": 1626110,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40666085
            ],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 1354530,
            "type": "game",
            "title": "Ultikill",
            "capsule": "1354530/header.jpg?t=1607278118",
            "main_capsule": "1354530/capsule_616x353.jpg?t=1607278118",
            "tiny_capsule": "1354530/capsule_sm_120.jpg?t=1607278118",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1354530/library_600x900.jpg?t=1607278118",
            "discount_percent": "",
            "rt_release_date": 1607278113,
            "release": "6 Dec, 2020",
            "reviews_filtered": {
                "num_reviews": 5,
                "num_positive": 5,
                "score": 0,
                "label": "5 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 5,
                "num_positive": 5,
                "score": 0,
                "label": "5 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1354530/ss_ca08a8d032eff30d31c5be59521ca7ae7d43c7a9.jpg?t=1607278118",
                "1354530/ss_2086d1b06f4a7ca2ab45b97e41d4e818a9fd47a9.jpg?t=1607278118",
                "1354530/ss_5d99c528a6493b884404fcec171a5223f6000ac7.jpg?t=1607278118",
                "1354530/ss_7cf03c6b2f9eaf5b5fc008191e06d837dcc4c27b.jpg?t=1607278118"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256792089/microtrailer.webm?t=1606051547",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256792089/microtrailer.mp4?t=1606051547",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "War",
                    "tagid": 1678
                },
                {
                    "name": "Fighting",
                    "tagid": 1743
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                }
            ],
            "app_to_run": 1354530,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1207770,
            "type": "game",
            "title": "Planet Bounce",
            "capsule": "1207770/header.jpg?t=1618182415",
            "main_capsule": "1207770/capsule_616x353.jpg?t=1618182415",
            "tiny_capsule": "1207770/capsule_sm_120.jpg?t=1618182415",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1207770/library_600x900.jpg?t=1618182415",
            "discount_percent": "",
            "rt_release_date": 1578373837,
            "release": "7 Jan, 2020",
            "reviews_filtered": {
                "num_reviews": 35,
                "num_positive": 25,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 35,
                "num_positive": 25,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1207770/ss_81435f7e7204dbfc8a076428202b7739098d09e7.jpg?t=1618182415",
                "1207770/ss_325af1e52d8d6f2e6d806b70322460deedafd986.jpg?t=1618182415",
                "1207770/ss_75e4e92c2a5448fe5a3eb0317e0095ae4c94035e.jpg?t=1618182415",
                "1207770/ss_69ae7b5843eab176113da3686d0f519827f9f0fb.jpg?t=1618182415"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256770040/microtrailer.webm?t=1576643558",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256770040/microtrailer.mp4?t=1576643558",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Local Multiplayer",
                    "tagid": 7368
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Split Screen",
                    "tagid": 10816
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Fast-Paced",
                    "tagid": 1734
                }
            ],
            "app_to_run": 1207770,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                8,
                27
            ]
        },
        {
            "appid": 1217510,
            "type": "game",
            "title": "Terminal Singularity",
            "capsule": "1217510/header.jpg?t=1595001771",
            "main_capsule": "1217510/capsule_616x353.jpg?t=1595001771",
            "tiny_capsule": "1217510/capsule_sm_120.jpg?t=1595001771",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1217510/library_600x900.jpg?t=1595001771",
            "discount_percent": "",
            "rt_release_date": 1595001767,
            "release": "17 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": true,
            "screenshot_list": [
                "1217510/ss_9f533713921d7c7881a68126c0ae8c3e42b2c19e.jpg?t=1595001771",
                "1217510/ss_059c43524ea5dae5167b4c95f8354e7759b6bc1e.jpg?t=1595001771",
                "1217510/ss_afa6da60e127c188914620050f79b7c529d5fe2f.jpg?t=1595001771",
                "1217510/ss_614093782ec6401c05e86137f248fc1b98e44571.jpg?t=1595001771"
            ],
            "microtrailer": "256791498/microtrailer.webm?t=1593628920",
            "microtrailer_mp4": "256791498/microtrailer.mp4?t=1593628920",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Turn-Based Strategy",
                    "tagid": 1741
                },
                {
                    "name": "Turn-Based Tactics",
                    "tagid": 14139
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Logic",
                    "tagid": 6129
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Science",
                    "tagid": 5794
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 1217510,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                38172218
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1265810,
            "type": "game",
            "title": "Spacen: The Beginning",
            "capsule": "1265810/header.jpg?t=1586517739",
            "main_capsule": "1265810/capsule_616x353.jpg?t=1586517739",
            "tiny_capsule": "1265810/capsule_sm_120.jpg?t=1586517739",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1265810/library_600x900.jpg?t=1586517739",
            "discount_percent": "",
            "rt_release_date": 1586517737,
            "release": "10 Apr, 2020",
            "reviews_filtered": {
                "num_reviews": 18,
                "num_positive": 11,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 18,
                "num_positive": 11,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1265810/ss_0e9be96c9249b34d37b2e335fc65dc23f450a5bf.jpg?t=1586517739",
                "1265810/ss_ae9dd7e674a9be0a730b6de8af596357175798af.jpg?t=1586517739",
                "1265810/ss_3b6d5f978e0f0c40ce5c80ad3cb29c87bcadb876.jpg?t=1586517739",
                "1265810/ss_a90578c98439d246a407433d5f77e3a6403e26ff.jpg?t=1586517739"
            ],
            "microtrailer": "256780751/microtrailer.webm?t=1586255980",
            "microtrailer_mp4": "256780751/microtrailer.mp4?t=1586255980",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Difficult",
                    "tagid": 4026
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "Bullet Hell",
                    "tagid": 4885
                }
            ],
            "app_to_run": 1265810,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1240350,
            "type": "game",
            "title": "Galactic Center VR",
            "capsule": "1240350/header.jpg?t=1593627805",
            "main_capsule": "1240350/capsule_616x353.jpg?t=1593627805",
            "tiny_capsule": "1240350/capsule_sm_120.jpg?t=1593627805",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1240350/library_600x900.jpg?t=1593627805",
            "discount_percent": "",
            "rt_release_date": 1585054800,
            "release": "24 Mar, 2020",
            "reviews_filtered": {
                "num_reviews": 9,
                "num_positive": 5,
                "score": 0,
                "label": "9 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 9,
                "num_positive": 5,
                "score": 0,
                "label": "9 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1240350/ss_9b9eb35e989ac4159401d0d586cfec6c0c4f4190.jpg?t=1593627805",
                "1240350/ss_24ed6def87e1633750466ac0190c940012d6f08c.jpg?t=1593627805",
                "1240350/ss_97004268fe1f67cb7c3c8aff5bf00a232555c45b.jpg?t=1593627805",
                "1240350/ss_c57aaaceabac38c0c18e9b0c2f4fc1b32b7b3fc2.jpg?t=1593627805"
            ],
            "microtrailer": "256778763/microtrailer.webm?t=1584852187",
            "microtrailer_mp4": "256778763/microtrailer.mp4?t=1584852187",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Casual",
                    "tagid": 597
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
                    "name": "Physics",
                    "tagid": 3968
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Science",
                    "tagid": 5794
                },
                {
                    "name": "Education",
                    "tagid": 1036
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                }
            ],
            "app_to_run": 1240350,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                27
            ]
        },
        {
            "appid": 1348060,
            "type": "game",
            "title": "Bug Blast",
            "capsule": "1348060/header.jpg?t=1593206231",
            "main_capsule": "1348060/capsule_616x353.jpg?t=1593206231",
            "tiny_capsule": "1348060/capsule_sm_120.jpg?t=1593206231",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1348060/library_600x900.jpg?t=1593206231",
            "discount_percent": "",
            "rt_release_date": 1593206168,
            "release": "26 Jun, 2020",
            "reviews_filtered": {
                "num_reviews": 8,
                "num_positive": 6,
                "score": 0,
                "label": "8 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 8,
                "num_positive": 6,
                "score": 0,
                "label": "8 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1348060/ss_6c1c7ce774aae01401f9b60a8226f780dd8121a1.jpg?t=1593206231",
                "1348060/ss_bf574129b98099732e0c49cda458198f55d05286.jpg?t=1593206231",
                "1348060/ss_803cef03bf818c8754698f38999dc8e453a8b529.jpg?t=1593206231",
                "1348060/ss_503ce845868e812998130b9bafce37fb3d89fd3d.jpg?t=1593206231"
            ],
            "microtrailer": "256788571/microtrailer.webm?t=1592025071",
            "microtrailer_mp4": "256788571/microtrailer.mp4?t=1592025071",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Twin Stick Shooter",
                    "tagid": 4758
                },
                {
                    "name": "Roguelite",
                    "tagid": 3959
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                }
            ],
            "app_to_run": 1348060,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40427995
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1344800,
            "type": "game",
            "title": "Twin-Turbo Supercharged Nitro-Fueled Papamobile",
            "capsule": "1344800/header.jpg?t=1599307969",
            "main_capsule": "1344800/capsule_616x353.jpg?t=1599307969",
            "tiny_capsule": "1344800/capsule_sm_120.jpg?t=1599307969",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1344800/library_600x900.jpg?t=1599307969",
            "discount_percent": "",
            "rt_release_date": 1594980107,
            "release": "17 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 44,
                "num_positive": 33,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 44,
                "num_positive": 33,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "1344800/ss_4aaa525e8a49dfb59b676dbbe28c5165b99809cc.jpg?t=1599307969",
                "1344800/ss_51949d8f9af822d5309a5ec695a51b0d50ec3eba.jpg?t=1599307969",
                "1344800/ss_3a22c8a32361fb67840617870aee14156a5005d0.jpg?t=1599307969",
                "1344800/ss_41aef7eded7cbdd1704cf345fadc340c2c4619e7.jpg?t=1599307969"
            ],
            "microtrailer": "256788777/microtrailer.webm?t=1592206198",
            "microtrailer_mp4": "256788777/microtrailer.mp4?t=1592206198",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Cyberpunk",
                    "tagid": 4115
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Dark",
                    "tagid": 4342
                },
                {
                    "name": "Racing",
                    "tagid": 699
                },
                {
                    "name": "Noir",
                    "tagid": 6052
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "3D Platformer",
                    "tagid": 5395
                },
                {
                    "name": "Satire",
                    "tagid": 1651
                }
            ],
            "app_to_run": 1344800,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                37980684
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1271350,
            "type": "dlc",
            "title": "Terminal Singularity - Unit Customization",
            "capsule": "1271350/header.jpg?t=1595078544",
            "main_capsule": "1271350/capsule_616x353.jpg?t=1595078544",
            "tiny_capsule": "1271350/capsule_sm_120.jpg?t=1595078544",
            "subid": 442494,
            "orig_price_in_cents": 399,
            "orig_price": "",
            "price_in_cents": 399,
            "price": "3,99€",
            "is_free": false,
            "library_asset": "1271350/library_600x900.jpg?t=1595078544",
            "discount_percent": 0,
            "rt_release_date": 1595003160,
            "release": "17 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": true,
            "screenshot_list": [
                "1271350/ss_e8377a4bd7c831dc29e9ff1bd48f8a8b1d2305b0.jpg?t=1595078544",
                "1271350/ss_a0ac0b67a6f6eb60ba0c266fb1ca1fbe4f0a51bf.jpg?t=1595078544",
                "1271350/ss_c433348ca8309e7812441c7ac744b9ca7c6ceab3.jpg?t=1595078544",
                "1271350/ss_c92943bc3815cc74c50b224d5a46f50c6c18c5d2.jpg?t=1595078544"
            ],
            "microtrailer": "",
            "microtrailer_mp4": "",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Turn-Based Strategy",
                    "tagid": 1741
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Board Game",
                    "tagid": 1770
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                }
            ],
            "app_to_run": 1217510,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                38172218
            ],
            "localized_langs": [
                0
            ],
            "full_game_appid": 1217510
        },
        {
            "appid": 1272340,
            "type": "game",
            "title": "Escape to Sidious",
            "capsule": "1272340/header.jpg?t=1599842326",
            "main_capsule": "1272340/capsule_616x353.jpg?t=1599842326",
            "tiny_capsule": "1272340/capsule_sm_120.jpg?t=1599842326",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1272340/library_600x900.jpg?t=1599842326",
            "discount_percent": "",
            "rt_release_date": 1598980172,
            "release": "1 Sep, 2020",
            "reviews_filtered": {
                "num_reviews": 32,
                "num_positive": 22,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 32,
                "num_positive": 22,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1272340/ss_3c60ae2c7cfbe9e159db9593ba9876d26a604da7.jpg?t=1599842326",
                "1272340/ss_8d8a350ee04d515d75fdc3178d798d686819dd8f.jpg?t=1599842326",
                "1272340/ss_8fb1b05519937e208a4755e1a496792d4290a2f1.jpg?t=1599842326",
                "1272340/ss_ec009f504ed13b8a64734b268744db4528a4e577.jpg?t=1599842326"
            ],
            "microtrailer": "256778589/microtrailer.webm?t=1585090988",
            "microtrailer_mp4": "256778589/microtrailer.mp4?t=1585090988",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Real-Time",
                    "tagid": 4161
                },
                {
                    "name": "Trading",
                    "tagid": 4202
                }
            ],
            "app_to_run": 1272340,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                37117108
            ],
            "localized_langs": [
                0,
                1
            ]
        },
        {
            "appid": 1273010,
            "type": "game",
            "title": "ASTRALODE Freeminers",
            "capsule": "1273010/header.jpg?t=1592946971",
            "main_capsule": "1273010/capsule_616x353.jpg?t=1592946971",
            "tiny_capsule": "1273010/capsule_sm_120.jpg?t=1592946971",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1273010/library_600x900.jpg?t=1592946971",
            "discount_percent": "",
            "rt_release_date": 1592933947,
            "release": "23 Jun, 2020",
            "reviews_filtered": {
                "num_reviews": 7,
                "num_positive": 7,
                "score": 0,
                "label": "7 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 7,
                "num_positive": 7,
                "score": 0,
                "label": "7 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1273010/ss_118820e478ed6488598719bfd29c618bcfcca647.jpg?t=1592946971",
                "1273010/ss_7e775a8aeb0f113d413b8e120a93e9705f822c09.jpg?t=1592946971",
                "1273010/ss_9e7c582b2d3dccce0a05d226b2c56c44392a3f02.jpg?t=1592946971",
                "1273010/ss_a6962e42db47287a26ba466dcfa09f4a7847c7bf.jpg?t=1592946971"
            ],
            "microtrailer": "256778912/microtrailer.webm?t=1592925262",
            "microtrailer_mp4": "256778912/microtrailer.mp4?t=1592925262",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Mining",
                    "tagid": 5981
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                }
            ],
            "app_to_run": 1273010,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33316254,
                37189280
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1174120,
            "type": "game",
            "title": "Space Road",
            "capsule": "1174120/header.jpg?t=1586266975",
            "main_capsule": "1174120/capsule_616x353.jpg?t=1586266975",
            "tiny_capsule": "1174120/capsule_sm_120.jpg?t=1586266975",
            "subid": 402117,
            "orig_price_in_cents": 79,
            "orig_price": "0,79€",
            "price_in_cents": 39,
            "price": "0,39€",
            "is_free": false,
            "library_asset": "1174120/library_600x900.jpg?t=1586266975",
            "discount_percent": 51,
            "rt_release_date": 1572884835,
            "release": "4 Nov, 2019",
            "reviews_filtered": {
                "num_reviews": 4,
                "num_positive": 4,
                "score": 0,
                "label": "4 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 4,
                "num_positive": 4,
                "score": 0,
                "label": "4 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1174120/ss_3e0d2517bf7d8acd10f163afa07b4d4ecf442237.jpg?t=1586266975",
                "1174120/ss_f604bb6c450fe3eda3a0e699f037088072b5ea93.jpg?t=1586266975",
                "1174120/ss_61b8221b19b76ae579a26d065d99659bdfb99e84.jpg?t=1586266975",
                "1174120/ss_b07dfa8bd9ecfff116e94f8b4bdc7ca25a21a833.jpg?t=1586266975"
            ],
            "microtrailer": "256763974/microtrailer.webm?t=1570789788",
            "microtrailer_mp4": "256763974/microtrailer.mp4?t=1570789788",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Score Attack",
                    "tagid": 5154
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "3D Platformer",
                    "tagid": 5395
                },
                {
                    "name": "Modern",
                    "tagid": 5673
                },
                {
                    "name": "Time Manipulation",
                    "tagid": 6625
                },
                {
                    "name": "Linear",
                    "tagid": 7250
                }
            ],
            "app_to_run": 1174120,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                37502320
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1204800,
            "type": "game",
            "title": "Spacebase19",
            "capsule": "1204800/header.jpg?t=1623677248",
            "main_capsule": "1204800/capsule_616x353.jpg?t=1623677248",
            "tiny_capsule": "1204800/capsule_sm_120.jpg?t=1623677248",
            "subid": 415989,
            "orig_price_in_cents": 159,
            "orig_price": "",
            "price_in_cents": 159,
            "price": "1,59€",
            "is_free": false,
            "library_asset": "1204800/library_600x900.jpg?t=1623677248",
            "discount_percent": 0,
            "rt_release_date": 1621259712,
            "release": "17 May, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": true,
            "screenshot_list": [
                "1204800/ss_c9d203cc67b3456d2a4488712b7c25425359ea4e.jpg?t=1623677248",
                "1204800/ss_4cadefb7c5c1d595bd36e57e5e9d2e58a4079c9f.jpg?t=1623677248",
                "1204800/ss_8e54103f01511eebce1a436d98ad236fbc69f337.jpg?t=1623677248",
                "1204800/ss_a69509d68b20e82796078b9d29164da0d93946e1.jpg?t=1623677248"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256832787/microtrailer.webm?t=1620064984",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256832787/microtrailer.mp4?t=1620064984",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Arena Shooter",
                    "tagid": 5547
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                }
            ],
            "app_to_run": 1204800,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1382710,
            "type": "game",
            "title": "OUBEY VR – Cosmic Voyage",
            "capsule": "1382710/header.jpg?t=1597130876",
            "main_capsule": "1382710/capsule_616x353.jpg?t=1597130876",
            "tiny_capsule": "1382710/capsule_sm_120.jpg?t=1597130876",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1382710/library_600x900.jpg?t=1597130876",
            "discount_percent": "",
            "rt_release_date": 1597130872,
            "release": "11 Aug, 2020",
            "reviews_filtered": {
                "num_reviews": 5,
                "num_positive": 3,
                "score": 0,
                "label": "5 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 5,
                "num_positive": 3,
                "score": 0,
                "label": "5 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1382710/ss_21ae6b14a7f33feb7abaaef01664d07706a9c6c0.jpg?t=1597130876",
                "1382710/ss_7b11c8e33bc8c16f1ad967b5541dfeffdaaa0998.jpg?t=1597130876",
                "1382710/ss_9e57b787cb96db520be3e3d3c1f4a1bec5fd3831.jpg?t=1597130876",
                "1382710/ss_2349ab1d99008be0e4be6343ebdf321670f86241.jpg?t=1597130876"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256794210/microtrailer.webm?t=1596786308",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256794210/microtrailer.mp4?t=1596786308",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Experimental",
                    "tagid": 13782
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Abstract",
                    "tagid": 4400
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Atmospheric",
                    "tagid": 4166
                },
                {
                    "name": "Dark",
                    "tagid": 4342
                },
                {
                    "name": "Psychedelic",
                    "tagid": 1714
                },
                {
                    "name": "6DOF",
                    "tagid": 4835
                },
                {
                    "name": "Asymmetric VR",
                    "tagid": 856791
                }
            ],
            "app_to_run": 1382710,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                1
            ]
        },
        {
            "appid": 1383220,
            "type": "game",
            "title": "Space Crisis",
            "capsule": "1383220/header.jpg?t=1625833874",
            "main_capsule": "1383220/capsule_616x353.jpg?t=1625833874",
            "tiny_capsule": "1383220/capsule_sm_120.jpg?t=1625833874",
            "subid": 485354,
            "orig_price_in_cents": 499,
            "orig_price": "",
            "price_in_cents": 499,
            "price": "4,99€",
            "is_free": false,
            "library_asset": "1383220/library_600x900.jpg?t=1625833874",
            "discount_percent": 0,
            "rt_release_date": 1597392264,
            "release": "14 Aug, 2020",
            "reviews_filtered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 1,
                "num_positive": 1,
                "score": 0,
                "label": "1 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1383220/ss_2952d83f3e3f389cc4cb92cda38bbee0a3fc0f54.jpg?t=1625833874",
                "1383220/ss_d4c094723d89f36f6b7549e5bcebce47a5aed838.jpg?t=1625833874",
                "1383220/ss_8cfb62c31fa7b1007b6e3461b393b1d094f98a6a.jpg?t=1625833874",
                "1383220/ss_480dc3689748da33962de4e25244e2cb32068754.jpg?t=1625833874"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256814555/microtrailer.webm?t=1608203302",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256814555/microtrailer.mp4?t=1608203302",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Online Co-Op",
                    "tagid": 3843
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Co-op",
                    "tagid": 1685
                },
                {
                    "name": "Controller",
                    "tagid": 7481
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Side Scroller",
                    "tagid": 3798
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                }
            ],
            "app_to_run": 1383220,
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
                13,
                14,
                15,
                16,
                17,
                18,
                19,
                20,
                21,
                22,
                23,
                24,
                25,
                26,
                27,
                28,
                29
            ]
        },
        {
            "appid": 1368970,
            "type": "game",
            "title": "Rover Mechanic Challenge - ERC Competition",
            "capsule": "1368970/header.jpg?t=1615921648",
            "main_capsule": "1368970/capsule_616x353.jpg?t=1615921648",
            "tiny_capsule": "1368970/capsule_sm_120.jpg?t=1615921648",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1368970/library_600x900.jpg?t=1615921648",
            "discount_percent": "",
            "rt_release_date": 1600114158,
            "release": "14 Sep, 2020",
            "reviews_filtered": {
                "num_reviews": 5,
                "num_positive": 3,
                "score": 0,
                "label": "5 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 5,
                "num_positive": 3,
                "score": 0,
                "label": "5 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1368970/ss_6973501959ed87c1c4fc8f9c38c7fda297732f8c.jpg?t=1615921648",
                "1368970/ss_ec213570c716483c114df0b4c192d869ac05d756.jpg?t=1615921648",
                "1368970/ss_21490bd11b8e4ad292b93f44ff376dbacaba8e13.jpg?t=1615921648",
                "1368970/ss_d011858d164741670a2e6e77ab69df630a1fcb51.jpg?t=1615921648"
            ],
            "microtrailer": "256800941/microtrailer.webm?t=1600112718",
            "microtrailer_mp4": "256800941/microtrailer.mp4?t=1600112718",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Management",
                    "tagid": 12472
                },
                {
                    "name": "Sandbox",
                    "tagid": 3810
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "Education",
                    "tagid": 1036
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "Realistic",
                    "tagid": 4175
                },
                {
                    "name": "Mars",
                    "tagid": 6702
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Building",
                    "tagid": 1643
                }
            ],
            "app_to_run": 1368970,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                12
            ]
        },
        {
            "appid": 1513950,
            "type": "game",
            "title": "Motor Assailant: Prologue",
            "capsule": "1513950/header.jpg?t=1621943068",
            "main_capsule": "1513950/capsule_616x353.jpg?t=1621943068",
            "tiny_capsule": "1513950/capsule_sm_120.jpg?t=1621943068",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1513950/library_600x900.jpg?t=1621943068",
            "discount_percent": "",
            "rt_release_date": 1614704446,
            "release": "2 Mar, 2021",
            "reviews_filtered": {
                "num_reviews": 8,
                "num_positive": 7,
                "score": 0,
                "label": "8 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 8,
                "num_positive": 7,
                "score": 0,
                "label": "8 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1513950/ss_9ee2be3fe9e64f7935d254429553cc333277ae5d.jpg?t=1621943068",
                "1513950/ss_a90af27e5e288d7d3b4303d6278a5cb3a850822a.jpg?t=1621943068",
                "1513950/ss_d2e00f1c5f169d86f29cab2876373ac36d74b9a6.jpg?t=1621943068",
                "1513950/ss_d1eb4fe0f6efe9754e1c667112a3d709b0aed8b2.jpg?t=1621943068"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256818507/microtrailer.webm?t=1610878965",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256818507/microtrailer.mp4?t=1610878965",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Vehicular Combat",
                    "tagid": 11104
                },
                {
                    "name": "Cyberpunk",
                    "tagid": 4115
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Transhumanism",
                    "tagid": 4137
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Combat Racing",
                    "tagid": 4102
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Dark",
                    "tagid": 4342
                },
                {
                    "name": "Racing",
                    "tagid": 699
                }
            ],
            "app_to_run": 1513950,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                40571236
            ],
            "localized_langs": [
                0,
                8
            ]
        },
        {
            "appid": 1386110,
            "type": "game",
            "title": "Xentron Attack",
            "capsule": "1386110/header.jpg?t=1610734673",
            "main_capsule": "1386110/capsule_616x353.jpg?t=1610734673",
            "tiny_capsule": "1386110/capsule_sm_120.jpg?t=1610734673",
            "subid": 486426,
            "orig_price_in_cents": 79,
            "orig_price": "",
            "price_in_cents": 79,
            "price": "0,79€",
            "is_free": false,
            "library_asset": "1386110/library_600x900.jpg?t=1610734673",
            "discount_percent": 0,
            "rt_release_date": 1599807639,
            "release": "11 Sep, 2020",
            "reviews_filtered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1386110/ss_609b80852abf4e776cf118d9f786b3c16849f6f3.jpg?t=1610734673",
                "1386110/ss_dafef2a459728dbcec57de7c71f64789033e0d3f.jpg?t=1610734673",
                "1386110/ss_7431ff847b2d1852f011825c13c0e2a296efe4a4.jpg?t=1610734673",
                "1386110/ss_bc2041cd4ea45b731cf76d37509cd526561b705f.jpg?t=1610734673"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256797948/microtrailer.webm?t=1598378824",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256797948/microtrailer.mp4?t=1598378824",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "PvE",
                    "tagid": 6730
                },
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
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                }
            ],
            "app_to_run": 1386110,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                34128533,
                6188768
            ],
            "localized_langs": [
                0,
                4
            ]
        },
        {
            "appid": 1486330,
            "type": "game",
            "title": "VR探索梅西爾",
            "capsule": "1486330/header.jpg?t=1613102140",
            "main_capsule": "1486330/capsule_616x353.jpg?t=1613102140",
            "tiny_capsule": "1486330/capsule_sm_120.jpg?t=1613102140",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1486330/library_600x900.jpg?t=1613102140",
            "discount_percent": "",
            "rt_release_date": 1613102133,
            "release": "12 Feb, 2021",
            "reviews_filtered": {
                "num_reviews": 5,
                "num_positive": 1,
                "score": 0,
                "label": "5 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 5,
                "num_positive": 1,
                "score": 0,
                "label": "5 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1486330/ss_b1351e4be882e19964ff598c885051c1514418df.jpg?t=1613102140",
                "1486330/ss_c46149794ad88f0a972e557230439ca88d331aed.jpg?t=1613102140",
                "1486330/ss_49b49a39a81b912a2ca84408683f83227fdf2ebb.jpg?t=1613102140",
                "1486330/ss_743e9116e9de6c566fbd6265a04a4774b9022475.jpg?t=1613102140"
            ],
            "microtrailer": "256816330/microtrailer.webm?t=1611626081",
            "microtrailer_mp4": "256816330/microtrailer.mp4?t=1611626081",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Education",
                    "tagid": 1036
                },
                {
                    "name": "3D Platformer",
                    "tagid": 5395
                },
                {
                    "name": "Exploration",
                    "tagid": 3834
                },
                {
                    "name": "Immersive Sim",
                    "tagid": 9204
                },
                {
                    "name": "Simulation",
                    "tagid": 599
                },
                {
                    "name": "Trivia",
                    "tagid": 10437
                },
                {
                    "name": "Physics",
                    "tagid": 3968
                },
                {
                    "name": "Space Sim",
                    "tagid": 16598
                },
                {
                    "name": "First-Person",
                    "tagid": 3839
                },
                {
                    "name": "VR",
                    "tagid": 21978
                }
            ],
            "app_to_run": 1486330,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                7
            ]
        },
        {
            "appid": 1486360,
            "type": "dlc",
            "title": "Planet Bounce Devastator DLC Pack",
            "capsule": "1486360/header.jpg?t=1617859368",
            "main_capsule": "1486360/capsule_616x353.jpg?t=1617859368",
            "tiny_capsule": "1486360/capsule_sm_120.jpg?t=1617859368",
            "subid": 523908,
            "orig_price_in_cents": 79,
            "orig_price": "",
            "price_in_cents": 79,
            "price": "0,79€",
            "is_free": false,
            "library_asset": "1486360/library_600x900.jpg?t=1617859368",
            "discount_percent": 0,
            "rt_release_date": 1609928468,
            "release": "6 Jan, 2021",
            "reviews_filtered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1486360/ss_d000d4580cf48f7f23fd43a29078217ecb502df3.jpg?t=1617859368",
                "1486360/ss_5199d93ecb332ddf9a094645e4632f7cb41e8d80.jpg?t=1617859368",
                "1486360/ss_4a1eacf2083572e412db03da80056fb772e69c64.jpg?t=1617859368",
                "1486360/ss_f71115b7dbea52bac5336ee2050f34739aaae721.jpg?t=1617859368"
            ],
            "microtrailer": "",
            "microtrailer_mp4": "",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Split Screen",
                    "tagid": 10816
                },
                {
                    "name": "Fast-Paced",
                    "tagid": 1734
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Local Multiplayer",
                    "tagid": 7368
                }
            ],
            "app_to_run": 1207770,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                8,
                27
            ],
            "full_game_appid": 1207770
        },
        {
            "appid": 1474430,
            "type": "game",
            "title": "Stars Survivor",
            "capsule": "1474430/header.jpg?t=1616876398",
            "main_capsule": "1474430/capsule_616x353.jpg?t=1616876398",
            "tiny_capsule": "1474430/capsule_sm_120.jpg?t=1616876398",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1474430/library_600x900.jpg?t=1616876398",
            "discount_percent": "",
            "rt_release_date": 1607183392,
            "release": "5 Dec, 2020",
            "reviews_filtered": {
                "num_reviews": 7,
                "num_positive": 5,
                "score": 0,
                "label": "7 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 7,
                "num_positive": 5,
                "score": 0,
                "label": "7 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1474430/ss_4de7220fe12a782d6d361fc770a351bfe81ee590.jpg?t=1616876398",
                "1474430/ss_f3b2285ad00c6331481041664b78de796b684799.jpg?t=1616876398",
                "1474430/ss_3b1cd00ffda65ac75260e17e7e29edbee2bc8187.jpg?t=1616876398",
                "1474430/ss_31235364b4e030fd2d85e48282bdce49a48d60bf.jpg?t=1616876398"
            ],
            "microtrailer": "256827715/microtrailer.webm?t=1616876387",
            "microtrailer_mp4": "256827715/microtrailer.mp4?t=1616876387",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "PvP",
                    "tagid": 1775
                },
                {
                    "name": "Team-Based",
                    "tagid": 5711
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Real Time Tactics",
                    "tagid": 3813
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Fighting",
                    "tagid": 1743
                },
                {
                    "name": "Battle Royale",
                    "tagid": 176981
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                }
            ],
            "app_to_run": 1474430,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                2
            ]
        },
        {
            "appid": 1559850,
            "type": "game",
            "title": "Space Survival",
            "capsule": "1559850/header.jpg?t=1615369790",
            "main_capsule": "1559850/capsule_616x353.jpg?t=1615369790",
            "tiny_capsule": "1559850/capsule_sm_120.jpg?t=1615369790",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1559850/library_600x900.jpg?t=1615369790",
            "discount_percent": "",
            "rt_release_date": 1615369786,
            "release": "10 Mar, 2021",
            "reviews_filtered": {
                "num_reviews": 10,
                "num_positive": 6,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 10,
                "num_positive": 6,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1559850/ss_3ce44bc08d9b447e67932286747a0d3dda286344.jpg?t=1615369790",
                "1559850/ss_be7244c760ea0205652ac4afa75e8a90b1b56e75.jpg?t=1615369790",
                "1559850/ss_a5b80fade9dc29aba718e0a9746d2b2134ff1aa5.jpg?t=1615369790",
                "1559850/ss_eac7d1349f2ae0677740f1eae733daf0d24f9fae.jpg?t=1615369790"
            ],
            "microtrailer": "256823251/microtrailer.webm?t=1614219324",
            "microtrailer_mp4": "256823251/microtrailer.mp4?t=1614219324",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "Third Person",
                    "tagid": 1697
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                }
            ],
            "app_to_run": 1559850,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1570000,
            "type": "game",
            "title": "Space Ninja Simulator",
            "capsule": "1570000/header.jpg?t=1616695274",
            "main_capsule": "1570000/capsule_616x353.jpg?t=1616695274",
            "tiny_capsule": "1570000/capsule_sm_120.jpg?t=1616695274",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1570000/library_600x900.jpg?t=1616695274",
            "discount_percent": "",
            "rt_release_date": 1616695270,
            "release": "25 Mar, 2021",
            "reviews_filtered": {
                "num_reviews": 12,
                "num_positive": 10,
                "score": 7,
                "label": "Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 12,
                "num_positive": 10,
                "score": 7,
                "label": "Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1570000/ss_1bdcd58740444cdf63a59f10e39b9233ae4cda51.jpg?t=1616695274",
                "1570000/ss_fb865b9ebc54e8795ccffc669a2f6685a644e067.jpg?t=1616695274",
                "1570000/ss_d7cd01e0b4435941840e63b5d46bb37d7d060012.jpg?t=1616695274",
                "1570000/ss_2d78e2ec6cce1c40b703c4e88624bf4893d8ae9e.jpg?t=1616695274"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256824516/microtrailer.webm?t=1615400468",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256824516/microtrailer.mp4?t=1615400468",
            "button_action": "Play for Free!",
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
                    "name": "3D Fighter",
                    "tagid": 6506
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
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
                    "name": "Immersive Sim",
                    "tagid": 9204
                },
                {
                    "name": "3D",
                    "tagid": 4191
                },
                {
                    "name": "Abstract",
                    "tagid": 4400
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                }
            ],
            "app_to_run": 1570000,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1585340,
            "type": "game",
            "title": "Stellar Raid",
            "capsule": "1585340/header.jpg?t=1622853031",
            "main_capsule": "1585340/capsule_616x353.jpg?t=1622853031",
            "tiny_capsule": "1585340/capsule_sm_120.jpg?t=1622853031",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1585340/library_600x900.jpg?t=1622853031",
            "discount_percent": "",
            "rt_release_date": 1630490400,
            "release": "1 Sep, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1585340/ss_5bcdfe9e36c04def77e44583c14b66731f877d79.jpg?t=1622853031",
                "1585340/ss_8fe5c691a390f3b819d2d3492cd435fa2698e358.jpg?t=1622853031",
                "1585340/ss_4e2e537ff9d372dbf41cc22a50c735fd7b7e4880.jpg?t=1622853031",
                "1585340/ss_92f9829e9e83e996939de3bf6ff31d704d59e325.jpg?t=1622853031"
            ],
            "microtrailer": "",
            "microtrailer_mp4": "",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Side Scroller",
                    "tagid": 3798
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                }
            ],
            "app_to_run": 1585340,
            "coming_soon": true,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1629240,
            "type": "dlc",
            "title": "Artists Of Fortune - Ferrum Planet",
            "capsule": "1629240/header.jpg?t=1621543670",
            "main_capsule": "1629240/capsule_616x353.jpg?t=1621543670",
            "tiny_capsule": "1629240/capsule_sm_120.jpg?t=1621543670",
            "subid": 578460,
            "orig_price_in_cents": 159,
            "orig_price": "",
            "price_in_cents": 159,
            "price": "1,59€",
            "is_free": false,
            "library_asset": "1629240/library_600x900.jpg?t=1621543670",
            "discount_percent": 0,
            "rt_release_date": 1621543674,
            "release": "20 May, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1629240/ss_6d272520878415aee917a7c440846f51aee8a1f5.jpg?t=1621543670",
                "1629240/ss_425cc210b6d5cf9498809dae5e60ea4f50d58b79.jpg?t=1621543670",
                "1629240/ss_078eb254c299f5207f1732f1afd193c1625b40b4.jpg?t=1621543670",
                "1629240/ss_0ced319baffad0284def7a2f53e44e0b609542b7.jpg?t=1621543670"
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
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                },
                {
                    "name": "Cute",
                    "tagid": 4726
                },
                {
                    "name": "Family Friendly",
                    "tagid": 5350
                },
                {
                    "name": "Logic",
                    "tagid": 6129
                }
            ],
            "app_to_run": 1605290,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36373068
            ],
            "localized_langs": [
                0,
                1,
                2,
                8
            ],
            "full_game_appid": 1605290
        },
        {
            "appid": 1629260,
            "type": "dlc",
            "title": "Artists Of Fortune - Crystallus Planet",
            "capsule": "1629260/header.jpg?t=1621543728",
            "main_capsule": "1629260/capsule_616x353.jpg?t=1621543728",
            "tiny_capsule": "1629260/capsule_sm_120.jpg?t=1621543728",
            "subid": 578466,
            "orig_price_in_cents": 159,
            "orig_price": "",
            "price_in_cents": 159,
            "price": "1,59€",
            "is_free": false,
            "library_asset": "1629260/library_600x900.jpg?t=1621543728",
            "discount_percent": 0,
            "rt_release_date": 1621543732,
            "release": "20 May, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1629260/ss_8d020a910d54735addda68e8659920ec39eb4d64.jpg?t=1621543728",
                "1629260/ss_574bdeed790bdc8f54a7f6b23e4ce7708ac01403.jpg?t=1621543728",
                "1629260/ss_9666f86a4eea1aec50e382a7d6d8b36b2be9d462.jpg?t=1621543728",
                "1629260/ss_cac342c6b86dbf2b862ac18a58321874bc7279b2.jpg?t=1621543728"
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
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Board Game",
                    "tagid": 1770
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                },
                {
                    "name": "Cute",
                    "tagid": 4726
                },
                {
                    "name": "Family Friendly",
                    "tagid": 5350
                }
            ],
            "app_to_run": 1605290,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36373068
            ],
            "localized_langs": [
                0,
                1,
                2,
                8
            ],
            "full_game_appid": 1605290
        },
        {
            "appid": 1653360,
            "type": "game",
            "title": "Black Space",
            "capsule": "1653360/header.jpg?t=1624198555",
            "main_capsule": "1653360/capsule_616x353.jpg?t=1624198555",
            "tiny_capsule": "1653360/capsule_sm_120.jpg?t=1624198555",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1653360/library_600x900.jpg?t=1624198555",
            "discount_percent": "",
            "rt_release_date": 1624198537,
            "release": "20 Jun, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1653360/ss_194c14e45ea5dd62b15b973d45ad123fde103ef4.jpg?t=1624198555",
                "1653360/ss_e74b881a44c9687822ea093d650c6cdf66fd3c28.jpg?t=1624198555",
                "1653360/ss_22f1bc9b55f63f98da996d75d7c8af0c3f5c2d98.jpg?t=1624198555",
                "1653360/ss_bd446b5cb11ba3ae6a54c18125aad116be1ec110.jpg?t=1624198555"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837097/microtrailer.webm?t=1624198545",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256837097/microtrailer.mp4?t=1624198545",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Arena Shooter",
                    "tagid": 5547
                },
                {
                    "name": "Shoot 'Em Up",
                    "tagid": 4255
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Retro",
                    "tagid": 4004
                },
                {
                    "name": "Minimalist",
                    "tagid": 4094
                }
            ],
            "app_to_run": 1653360,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1673220,
            "type": "game",
            "title": "Meteor Genocide",
            "capsule": "1673220/header.jpg?t=1625516615",
            "main_capsule": "1673220/capsule_616x353.jpg?t=1625516615",
            "tiny_capsule": "1673220/capsule_sm_120.jpg?t=1625516615",
            "subid": 594886,
            "orig_price_in_cents": 819,
            "orig_price": "8,19€",
            "price_in_cents": 491,
            "price": "4,91€",
            "is_free": false,
            "library_asset": "1673220/library_600x900.jpg?t=1625516615",
            "discount_percent": 40,
            "rt_release_date": 1625516619,
            "release": "5 Jul, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1673220/ss_3dfa2a7d85868c558bbf173ebf85bb09b64c7ba1.jpg?t=1625516615",
                "1673220/ss_c4e24b520bb1df71e7903355bd8bdaff782e8ead.jpg?t=1625516615",
                "1673220/ss_17432109048e5365ee404f10f86414f24d5552b1.jpg?t=1625516615",
                "1673220/ss_a2d6784b0733d1f1cd0d629bef267c1e16c9a3fd.jpg?t=1625516615"
            ],
            "microtrailer": "256839662/microtrailer.webm?t=1624257755",
            "microtrailer_mp4": "256839662/microtrailer.mp4?t=1624257755",
            "button_action": "Add to Cart",
            "tags": [
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Action-Adventure",
                    "tagid": 4106
                },
                {
                    "name": "2D Platformer",
                    "tagid": 5379
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Hand-drawn",
                    "tagid": 6815
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "1990's",
                    "tagid": 6691
                },
                {
                    "name": "Jet",
                    "tagid": 92092
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 1673220,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1606320,
            "type": "dlc",
            "title": "Artists Of Fortune - Lacerta Planet",
            "capsule": "1606320/header.jpg?t=1621543609",
            "main_capsule": "1606320/capsule_616x353.jpg?t=1621543609",
            "tiny_capsule": "1606320/capsule_sm_120.jpg?t=1621543609",
            "subid": 569627,
            "orig_price_in_cents": 159,
            "orig_price": "",
            "price_in_cents": 159,
            "price": "1,59€",
            "is_free": false,
            "library_asset": "1606320/library_600x900.jpg?t=1621543609",
            "discount_percent": 0,
            "rt_release_date": 1621543615,
            "release": "20 May, 2021",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1606320/ss_d0b78255d56a78ac74dc474638a8c34f2ba45ff2.jpg?t=1621543609",
                "1606320/ss_e10455f9b0c9627cbaafb135987d6d21763db5a2.jpg?t=1621543609",
                "1606320/ss_2dd9b202e1d4cfcf1e3f2fb95f13c1388a69764f.jpg?t=1621543609",
                "1606320/ss_1049603c6653027c48b31d76d87a285ae2eb7a20.jpg?t=1621543609"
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
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Board Game",
                    "tagid": 1770
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                },
                {
                    "name": "Colorful",
                    "tagid": 4305
                }
            ],
            "app_to_run": 1605290,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36373068
            ],
            "localized_langs": [
                0,
                1,
                2,
                8
            ],
            "full_game_appid": 1605290
        },
        {
            "appid": 1344950,
            "type": "game",
            "title": "Lone King",
            "capsule": "1344950/header.jpg?t=1622939527",
            "main_capsule": "1344950/capsule_616x353.jpg?t=1622939527",
            "tiny_capsule": "1344950/capsule_sm_120.jpg?t=1622939527",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1344950/library_600x900.jpg?t=1622939527",
            "discount_percent": "",
            "rt_release_date": 1593894223,
            "release": "4 Jul, 2020",
            "reviews_filtered": {
                "num_reviews": 7,
                "num_positive": 7,
                "score": 0,
                "label": "7 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 7,
                "num_positive": 7,
                "score": 0,
                "label": "7 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1344950/ss_f97c1768686f9c707d049489fc9822e3f081e9a9.jpg?t=1622939527",
                "1344950/ss_5dea7e33ce6e2957c17014ef2c39cf59086d938b.jpg?t=1622939527",
                "1344950/ss_2f76c7e809f9c9de6d9d0ea5041b6f4075cf530c.jpg?t=1622939527",
                "1344950/ss_48101add1182c9bfc82b073a9d5a82b631274308.jpg?t=1622939527"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256797516/microtrailer.webm?t=1597874441",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256797516/microtrailer.mp4?t=1597874441",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Turn-Based Tactics",
                    "tagid": 14139
                },
                {
                    "name": "Mechs",
                    "tagid": 4821
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Tactical",
                    "tagid": 1708
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Robots",
                    "tagid": 5752
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                }
            ],
            "app_to_run": 1344950,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1526340,
            "type": "game",
            "title": "Jetscout: Boot Camp",
            "capsule": "1526340/header.jpg?t=1614174810",
            "main_capsule": "1526340/capsule_616x353.jpg?t=1614174810",
            "tiny_capsule": "1526340/capsule_sm_120.jpg?t=1614174810",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1526340/library_600x900.jpg?t=1614174810",
            "discount_percent": "",
            "rt_release_date": 1614174094,
            "release": "24 Feb, 2021",
            "reviews_filtered": {
                "num_reviews": 9,
                "num_positive": 9,
                "score": 0,
                "label": "9 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 9,
                "num_positive": 9,
                "score": 0,
                "label": "9 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1526340/ss_b8d15de7d401c1c5ab3b53de9e9dbea027cd8927.jpg?t=1614174810",
                "1526340/ss_a1c9c6001c9f7c6eea9d6557581416634aba2486.jpg?t=1614174810",
                "1526340/ss_2cc9b720a202296dc0209b43a6b9ca9f0a04d05f.jpg?t=1614174810",
                "1526340/ss_07dc1b2b874e621d7b59f381921e272cd7886a9a.jpg?t=1614174810"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822019/microtrailer.webm?t=1612989488",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256822019/microtrailer.mp4?t=1612989488",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "2D Platformer",
                    "tagid": 5379
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Flight",
                    "tagid": 15045
                },
                {
                    "name": "Platformer",
                    "tagid": 1625
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Pixel Graphics",
                    "tagid": 3964
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Singleplayer",
                    "tagid": 4182
                }
            ],
            "app_to_run": 1526340,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                33811409
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1605290,
            "type": "game",
            "title": "Artists Of Fortune: Distant Worlds",
            "capsule": "1605290/header.jpg?t=1621543535",
            "main_capsule": "1605290/capsule_616x353.jpg?t=1621543535",
            "tiny_capsule": "1605290/capsule_sm_120.jpg?t=1621543535",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1605290/library_600x900.jpg?t=1621543535",
            "discount_percent": "",
            "rt_release_date": 1621543531,
            "release": "20 May, 2021",
            "reviews_filtered": {
                "num_reviews": 3,
                "num_positive": 3,
                "score": 0,
                "label": "3 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 3,
                "num_positive": 3,
                "score": 0,
                "label": "3 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1605290/ss_ce1022dba9abff527e0ef4877ed96fdb773c2abf.jpg?t=1621543535",
                "1605290/ss_63ba4725c8afabbc9ccbcf4ae95f63a8bec60e20.jpg?t=1621543535",
                "1605290/ss_a28c9b1c61bab613209739ce29784184f9a376f5.jpg?t=1621543535",
                "1605290/ss_c5f082839d28d2d88ce3a3e961a553b7988f739c.jpg?t=1621543535"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256830149/microtrailer.webm?t=1618502775",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256830149/microtrailer.mp4?t=1618502775",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Relaxing",
                    "tagid": 1654
                },
                {
                    "name": "Aliens",
                    "tagid": 1673
                },
                {
                    "name": "Logic",
                    "tagid": 6129
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                },
                {
                    "name": "Tabletop",
                    "tagid": 17389
                },
                {
                    "name": "2D",
                    "tagid": 3871
                },
                {
                    "name": "Abstract",
                    "tagid": 4400
                },
                {
                    "name": "Cute",
                    "tagid": 4726
                }
            ],
            "app_to_run": 1605290,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                36373068
            ],
            "localized_langs": [
                0,
                1,
                2,
                8
            ]
        },
        {
            "appid": 1605550,
            "type": "game",
            "title": "Final Pilot",
            "capsule": "1605550/header.jpg?t=1625066994",
            "main_capsule": "1605550/capsule_616x353.jpg?t=1625066994",
            "tiny_capsule": "1605550/capsule_sm_120.jpg?t=1625066994",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1605550/library_600x900.jpg?t=1625066994",
            "discount_percent": "",
            "rt_release_date": 1624283403,
            "release": "21 Jun, 2021",
            "reviews_filtered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 2,
                "num_positive": 2,
                "score": 0,
                "label": "2 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1605550/ss_26175957e778a81ba4a6f79a6266e3e22eea8710.jpg?t=1625066994",
                "1605550/ss_ad6690010fccee0da9491c93c59c0a64a1b9bd8c.jpg?t=1625066994",
                "1605550/ss_9f55cf73fbf9a2ad100cec07cdbea59a5fe98c1c.jpg?t=1625066994",
                "1605550/ss_37ea93095347c7ebf4030ed4182219774a28d81b.jpg?t=1625066994"
            ],
            "microtrailer": "256837332/microtrailer.webm?t=1622945491",
            "microtrailer_mp4": "256837332/microtrailer.mp4?t=1622945491",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Arcade",
                    "tagid": 1773
                },
                {
                    "name": "Vehicular Combat",
                    "tagid": 11104
                },
                {
                    "name": "Top-Down",
                    "tagid": 4791
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Battle Royale",
                    "tagid": 176981
                },
                {
                    "name": "Action",
                    "tagid": 19
                },
                {
                    "name": "Top-Down Shooter",
                    "tagid": 4637
                },
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                }
            ],
            "app_to_run": 1605550,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1355390,
            "type": "game",
            "title": "Obreno: Chapter One",
            "capsule": "1355390/header.jpg?t=1598088887",
            "main_capsule": "1355390/capsule_616x353.jpg?t=1598088887",
            "tiny_capsule": "1355390/capsule_sm_120.jpg?t=1598088887",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1355390/library_600x900.jpg?t=1598088887",
            "discount_percent": "",
            "rt_release_date": 1596477996,
            "release": "3 Aug, 2020",
            "reviews_filtered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 6,
                "num_positive": 5,
                "score": 0,
                "label": "6 user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": true,
            "available_linux": false,
            "screenshot_list": [
                "1355390/ss_3a94447a2c55701c7819e78f55f2c82bf09afe57.jpg?t=1598088887",
                "1355390/ss_ccef908420f63193f73df583a8a502971f212174.jpg?t=1598088887",
                "1355390/ss_435e15eb388357580b8a06201d60b26e4153498c.jpg?t=1598088887",
                "1355390/ss_33ce5ac2c7e72615083d273c0272f4f12dcfe161.jpg?t=1598088887"
            ],
            "microtrailer": "256792523/microtrailer.webm?t=1596741843",
            "microtrailer_mp4": "256792523/microtrailer.mp4?t=1596741843",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Interactive Fiction",
                    "tagid": 11014
                },
                {
                    "name": "Experimental",
                    "tagid": 13782
                },
                {
                    "name": "Philosophical",
                    "tagid": 15277
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Visual Novel",
                    "tagid": 3799
                },
                {
                    "name": "Choose Your Own Adventure",
                    "tagid": 4486
                },
                {
                    "name": "Transhumanism",
                    "tagid": 4137
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 1355390,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [
                38291687
            ],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 1564870,
            "type": "game",
            "title": "Humanity: First Woman In Space",
            "capsule": "1564870/header.jpg?t=1623006972",
            "main_capsule": "1564870/capsule_616x353.jpg?t=1623006972",
            "tiny_capsule": "1564870/capsule_sm_120.jpg?t=1623006972",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "1564870/library_600x900.jpg?t=1623006972",
            "discount_percent": "",
            "rt_release_date": 1630944000,
            "release": "Coming Soon",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "1564870/ss_8b2ec6a317f244c7510d8be45bc48813590b4370.jpg?t=1623006972",
                "1564870/ss_ff9eaa83c506d8429b481b8b7f6021e146696bc8.jpg?t=1623006972",
                "1564870/ss_b979861ae65edb3308cc1223dd7bd20b568dcf0a.jpg?t=1623006972",
                "1564870/ss_90cec309f9ad72c630298cd75ec9e3e96b960b8a.jpg?t=1623006972"
            ],
            "microtrailer": "https://media.st.dl.pinyuncloud.com/steam/apps/256836430/microtrailer.webm?t=1623006968",
            "microtrailer_mp4": "https://media.st.dl.pinyuncloud.com/steam/apps/256836430/microtrailer.mp4?t=1623006968",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Casual",
                    "tagid": 597
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Interactive Fiction",
                    "tagid": 11014
                },
                {
                    "name": "Female Protagonist",
                    "tagid": 7208
                },
                {
                    "name": "Story Rich",
                    "tagid": 1742
                },
                {
                    "name": "Education",
                    "tagid": 1036
                },
                {
                    "name": "Simulation",
                    "tagid": 599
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
                    "name": "Immersive Sim",
                    "tagid": 9204
                }
            ],
            "app_to_run": 1564870,
            "coming_soon": true,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0,
                1
            ]
        },
        {
            "appid": 718310,
            "type": "game",
            "title": "Diaspora : Mass Exodus",
            "capsule": "718310/header.jpg?t=1573515835",
            "main_capsule": "718310/capsule_616x353.jpg?t=1573515835",
            "tiny_capsule": "718310/capsule_sm_120.jpg?t=1573515835",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "718310/library_600x900.jpg?t=1573515835",
            "discount_percent": "",
            "rt_release_date": 1545465223,
            "release": "22 Dec, 2018",
            "reviews_filtered": {
                "num_reviews": 176,
                "num_positive": 121,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 176,
                "num_positive": 121,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "718310/ss_b7b801f598d956adac0b7e14e721ee5b5c782ddc.jpg?t=1573515835",
                "718310/ss_8893d188327bc0bcce0960b640750f71d4dc533d.jpg?t=1573515835",
                "718310/ss_e812ef12cf88a98daf61ae78307b3db72ffa6423.jpg?t=1573515835",
                "718310/ss_58551431d57275e01daf59f5b76551fa13720a56.jpg?t=1573515835"
            ],
            "microtrailer": "256717385/microtrailer.webm?t=1527765454",
            "microtrailer_mp4": "256717385/microtrailer.mp4?t=1527765454",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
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
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 718310,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 403690,
            "type": "game",
            "title": "Codename: Rogue Fleet",
            "capsule": "403690/header.jpg?t=1482452586",
            "main_capsule": "403690/capsule_616x353.jpg?t=1482452586",
            "tiny_capsule": "403690/capsule_sm_120.jpg?t=1482452586",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "403690/library_600x900.jpg?t=1482452586",
            "discount_percent": "",
            "rt_release_date": 1452892831,
            "release": "15 Jan, 2016",
            "reviews_filtered": {
                "num_reviews": 317,
                "num_positive": 189,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 317,
                "num_positive": 189,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "403690/ss_4a9fd489641d41debee8dcc23b316c9f8e98b6b5.jpg?t=1482452586",
                "403690/ss_3dc5102dd8b8f056d95bc14205608309fc9f3562.jpg?t=1482452586",
                "403690/ss_1f5e42242d3e9ae28ce9062a28eb6d6410f42a47.jpg?t=1482452586",
                "403690/ss_20ea91215f9c0d13e3c9f7ec35bb086dd4746916.jpg?t=1482452586"
            ],
            "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256677040/microtrailer.webm?t=1482452579",
            "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256677040/microtrailer.mp4?t=1482452579",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Open World",
                    "tagid": 1695
                }
            ],
            "app_to_run": 403690,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 720300,
            "type": "game",
            "title": "Toran",
            "capsule": "720300/header.jpg?t=1572862815",
            "main_capsule": "720300/capsule_616x353.jpg?t=1572862815",
            "tiny_capsule": "720300/capsule_sm_120.jpg?t=1572862815",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "720300/library_600x900.jpg?t=1572862815",
            "discount_percent": "",
            "rt_release_date": 1555605369,
            "release": "18 Apr, 2019",
            "reviews_filtered": {
                "num_reviews": 201,
                "num_positive": 189,
                "score": 8,
                "label": "Very Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 201,
                "num_positive": 189,
                "score": 8,
                "label": "Very Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "720300/ss_74b4317706969264d7841ff10018c428505d6eb6.jpg?t=1572862815",
                "720300/ss_1d9d2dc8991dbdc63c5215fa13a775b89bb8b5e2.jpg?t=1572862815",
                "720300/ss_142607394ea5f4c177093dcc66d1219d4b7f5c04.jpg?t=1572862815",
                "720300/ss_f96bf998081484a167048c90fc1c6c410dd283a4.jpg?t=1572862815"
            ],
            "microtrailer": "256696003/microtrailer.webm?t=1551867534",
            "microtrailer_mp4": "256696003/microtrailer.mp4?t=1551867534",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Adventure",
                    "tagid": 21
                },
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "VR",
                    "tagid": 21978
                },
                {
                    "name": "Short",
                    "tagid": 4234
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
                    "name": "Atmospheric",
                    "tagid": 4166
                },
                {
                    "name": "Futuristic",
                    "tagid": 4295
                },
                {
                    "name": "Puzzle",
                    "tagid": 1664
                }
            ],
            "app_to_run": 720300,
            "coming_soon": false,
            "early_access": false,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": true,
            "support_vrhmd_only": true,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 756410,
            "type": "game",
            "title": "Nova 1492",
            "capsule": "756410/header.jpg?t=1588823669",
            "main_capsule": "756410/capsule_616x353.jpg?t=1588823669",
            "tiny_capsule": "756410/capsule_sm_120.jpg?t=1588823669",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": false,
            "library_asset": "756410/library_600x900.jpg?t=1588823669",
            "discount_percent": "",
            "rt_release_date": 1578985620,
            "release": "14 Jan, 2020",
            "reviews_filtered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "reviews_unfiltered": {
                "num_reviews": 0,
                "num_positive": 0,
                "score": 0,
                "label": "No user reviews"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "756410/ss_adbcd57a1d24718349432de096445706f6fabf73.jpg?t=1588823669",
                "756410/ss_7a7bdc1c1643950fbdf863f6a7884dc685ade8cc.jpg?t=1588823669",
                "756410/ss_1397f5c81a81d511b31defa990b19e0ab5812abe.jpg?t=1588823669",
                "756410/ss_0eec6a4d589bc0ac82408049913e95c2f79823e1.jpg?t=1588823669"
            ],
            "microtrailer": "256765940/microtrailer.webm?t=1572508536",
            "microtrailer_mp4": "256765940/microtrailer.mp4?t=1572508536",
            "button_action": "",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Indie",
                    "tagid": 492
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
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
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                }
            ],
            "app_to_run": 756410,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 488430,
            "type": "game",
            "title": "Galaxy in Turmoil",
            "capsule": "488430/header.jpg?t=1590266116",
            "main_capsule": "488430/capsule_616x353.jpg?t=1590266116",
            "tiny_capsule": "488430/capsule_sm_120.jpg?t=1590266116",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "488430/library_600x900.jpg?t=1590266116",
            "discount_percent": "",
            "rt_release_date": 1590266085,
            "release": "23 May, 2020",
            "reviews_filtered": {
                "num_reviews": 282,
                "num_positive": 116,
                "score": 5,
                "label": "Mixed"
            },
            "reviews_unfiltered": {
                "num_reviews": 282,
                "num_positive": 116,
                "score": 5,
                "label": "Mixed"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "488430/ss_70f2837d6d671ec8186dfb15e61136320f81b6c7.jpg?t=1590266116",
                "488430/ss_7b8e90eec0284a055f31207c3ad7942eff370213.jpg?t=1590266116",
                "488430/ss_eba151d425414483c44a4a0faf76e3598aff8dad.jpg?t=1590266116",
                "488430/ss_91b648681d966327b36f6df6cf3c130b76c62bf5.jpg?t=1590266116"
            ],
            "microtrailer": "256769795/microtrailer.webm?t=1577549996",
            "microtrailer_mp4": "256769795/microtrailer.mp4?t=1577549996",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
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
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                },
                {
                    "name": "Shooter",
                    "tagid": 1774
                },
                {
                    "name": "Sci-fi",
                    "tagid": 3942
                },
                {
                    "name": "Third-Person Shooter",
                    "tagid": 3814
                },
                {
                    "name": "Space",
                    "tagid": 1755
                }
            ],
            "app_to_run": 488430,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        },
        {
            "appid": 423890,
            "type": "game",
            "title": "Gods and Idols",
            "capsule": "423890/header.jpg?t=1501592744",
            "main_capsule": "423890/capsule_616x353.jpg?t=1501592744",
            "tiny_capsule": "423890/capsule_sm_120.jpg?t=1501592744",
            "subid": "",
            "orig_price_in_cents": null,
            "orig_price": null,
            "price_in_cents": null,
            "price": "",
            "is_free": true,
            "library_asset": "423890/library_600x900.jpg?t=1501592744",
            "discount_percent": "",
            "rt_release_date": 1481543634,
            "release": "12 Dec, 2016",
            "reviews_filtered": {
                "num_reviews": 697,
                "num_positive": 494,
                "score": 6,
                "label": "Mostly Positive"
            },
            "reviews_unfiltered": {
                "num_reviews": 697,
                "num_positive": 494,
                "score": 6,
                "label": "Mostly Positive"
            },
            "content_descriptors": [],
            "available_windows": true,
            "available_mac": false,
            "available_linux": false,
            "screenshot_list": [
                "423890/ss_2a1d2537df2fb3d24b833f67b96cf66e95af7b20.jpg?t=1501592744",
                "423890/ss_6b67e216ef18f783e87912f13e3764b06d654562.jpg?t=1501592744",
                "423890/ss_32cc55ed7699294a6ff193cdc97d1c78634c3ec2.jpg?t=1501592744",
                "423890/ss_6466ac9b28750ad0314c20ddec249ed87c2ec220.jpg?t=1501592744"
            ],
            "microtrailer": "256674678/microtrailer.webm?t=1479263736",
            "microtrailer_mp4": "256674678/microtrailer.mp4?t=1479263736",
            "button_action": "Play for Free!",
            "tags": [
                {
                    "name": "Free to Play",
                    "tagid": 113
                },
                {
                    "name": "Strategy",
                    "tagid": 9
                },
                {
                    "name": "Space",
                    "tagid": 1755
                },
                {
                    "name": "God Game",
                    "tagid": 5300
                },
                {
                    "name": "RPG",
                    "tagid": 122
                },
                {
                    "name": "Early Access",
                    "tagid": 493
                },
                {
                    "name": "Massively Multiplayer",
                    "tagid": 128
                },
                {
                    "name": "RTS",
                    "tagid": 1676
                },
                {
                    "name": "Multiplayer",
                    "tagid": 3859
                }
            ],
            "app_to_run": 423890,
            "coming_soon": false,
            "early_access": true,
            "no_main_cap": false,
            "required_age": 0,
            "support_vrhmd": false,
            "support_vrhmd_only": false,
            "creator_clan_ids": [],
            "localized_langs": [
                0
            ]
        }
    ],
    "solr_index": 100,
    "possible_has_more": true
}
```