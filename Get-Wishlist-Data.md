# GET /wishlist/profiles/:steamid/wishlistdata

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/wishlist/profiles/:steamid/wishlistdata`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `p` | string | `TODO` | `TODO` |
> | `v` | string | `TODO` | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid` | object | `TODO` |
> | `:appid.name` | string | `TODO` |
> | `:appid.capsule` | string | `TODO` |
> | `:appid.review_score` | number | `TODO` |
> | `:appid.review_desc` | string | `TODO` |
> | `:appid.reviews_total` | string | `TODO` |
> | `:appid.reviews_percent` | number | `TODO` |
> | `:appid.release_date` | string | `TODO` |
> | `:appid.release_string` | string | `TODO` |
> | `:appid.platform_icons` | string | `TODO` |
> | `:appid.subs[]` | array | `TODO` |
> | `:appid.subs[].id` | number | `TODO` |
> | `:appid.subs[].discount_block` | string | `TODO` |
> | `:appid.subs[].discount_pct` | number | `TODO` |
> | `:appid.subs[].price` | number | `TODO` |
> | `:appid.type` | string | `TODO` |
> | `:appid.screenshots[]` | array | `TODO` |
> | `:appid.screenshots[].0` | string | `TODO` |
> | `:appid.screenshots[].1` | string | `TODO` |
> | `:appid.screenshots[].2` | string | `TODO` |
> | `:appid.screenshots[].3` | string | `TODO` |
> | `:appid.screenshots[].4` | string | `TODO` |
> | `:appid.screenshots[].5` | string | `TODO` |
> | `:appid.screenshots[].6` | string | `TODO` |
> | `:appid.screenshots[].7` | string | `TODO` |
> | `:appid.screenshots[].8` | string | `TODO` |
> | `:appid.screenshots[].9` | string | `TODO` |
> | `:appid.screenshots[].10` | string | `TODO` |
> | `:appid.screenshots[].11` | string | `TODO` |
> | `:appid.screenshots[].12` | string | `TODO` |
> | `:appid.screenshots[].13` | string | `TODO` |
> | `:appid.review_css` | string | `TODO` |
> | `:appid.priority` | number | `TODO` |
> | `:appid.added` | number | `TODO` |
> | `:appid.background` | string | `TODO` |
> | `:appid.rank` | number | `TODO` |
> | `:appid.tags[]` | array | `TODO` |
> | `:appid.tags[].0` | string | `TODO` |
> | `:appid.tags[].1` | string | `TODO` |
> | `:appid.tags[].2` | string | `TODO` |
> | `:appid.is_free_game` | boolean | `TODO` |
> | `:appid.win` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/wishlist/profiles/76561198042965266/wishlistdata/?p=0&v=202
```
```json
[
    {
        "name": "Vampire: The Masquerade - Bloodlines",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2600/header_292x136.jpg?t=1604376441",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "8,954",
        "reviews_percent": 95,
        "release_date": "1174546800",
        "release_string": "22 Mar, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 288,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000001149.jpg",
            "0000001150.jpg",
            "0000001151.jpg",
            "0000001152.jpg"
        ],
        "review_css": "positive",
        "priority": 215,
        "added": 1519671743,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2600/page_bg_generated_v6b.jpg?t=1604376441",
        "rank": 1000,
        "tags": [
            "RPG",
            "Vampire",
            "Cult Classic",
            "Singleplayer",
            "Supernatural"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "X2: The Threat",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2800/header_292x136.jpg?t=1598361540",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "292",
        "reviews_percent": 83,
        "release_date": "1153465200",
        "release_string": "21 Jul, 2006",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 100,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000000397.jpg",
            "0000000398.jpg",
            "0000000399.jpg",
            "0000000400.jpg"
        ],
        "review_css": "positive",
        "priority": 877,
        "added": 1546232382,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2600/page_bg_generated_v6b.jpg?t=1604376441",
        "rank": 1000,
        "tags": [
            "Space",
            "Strategy",
            "Simulation",
            "Sci-fi",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "X3: Reunion",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/header_292x136.jpg?t=1598361614",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "411",
        "reviews_percent": 73,
        "release_date": "1153465200",
        "release_string": "21 Jul, 2006",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>",
        "subs": [
            {
                "id": 101,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000000402.jpg",
            "0000000403.jpg",
            "0000000404.jpg",
            "0000000405.jpg"
        ],
        "review_css": "positive",
        "priority": 849,
        "added": 1515499371,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Space",
            "Simulation",
            "Strategy",
            "Space Sim",
            "Sci-fi"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1,
        "linux": 1
    },
    {
        "name": "X3: Terran Conflict",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2820/header_292x136.jpg?t=1626785899",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,732",
        "reviews_percent": 85,
        "release_date": "1224140400",
        "release_string": "16 Oct, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>",
        "subs": [
            {
                "id": 1040,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1599\"><div class=\"discount_prices\"><div class=\"discount_final_price\">15,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1599
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000005344.jpg",
            "0000005345.jpg",
            "0000005346.jpg",
            "0000005347.jpg"
        ],
        "review_css": "positive",
        "priority": 747,
        "added": 1515499379,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Space",
            "Simulation",
            "Sandbox",
            "Sci-fi",
            "Strategy"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1,
        "linux": 1
    },
    {
        "name": "X: Tension",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2850/header_292x136.jpg?t=1598361505",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "66",
        "reviews_percent": 76,
        "release_date": "1286583060",
        "release_string": "9 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6354,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"449\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,49€</div></div></div>",
                "discount_pct": 0,
                "price": 449
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_ae2d50786484082064e15dac3f3698b530a0b3b2.jpg",
            "ss_58201f6ea23148e000d9f28b29703674edab7ae4.jpg",
            "ss_0eaead218a5ce70870085e188ad55304eb7cf8b1.jpg",
            "ss_b4aa5c549f13b6178c752fd527ea475060b270ad.jpg"
        ],
        "review_css": "positive",
        "priority": 924,
        "added": 1546232388,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Strategy",
            "Space",
            "Sci-fi",
            "Space Sim"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "X Rebirth",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/2870/header_292x136.jpg?t=1611605118",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "5,029",
        "reviews_percent": 41,
        "release_date": "1384516740",
        "release_string": "15 Nov, 2013",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>",
        "subs": [
            {
                "id": 30310,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            },
            {
                "id": 93015,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"4999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">49,99€</div></div></div>",
                "discount_pct": 0,
                "price": 4999
            },
            {
                "id": 95624,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"5499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">54,99€</div></div></div>",
                "discount_pct": 0,
                "price": 5499
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_14acb03326709f51a0303a1be7ee73713e74b292.jpg",
            "ss_362d9cd877666525627d99e0141e2fdc5a40fed4.jpg",
            "ss_fcb31a49d3f80918b25ee8c587d190220b9bf0c2.jpg",
            "ss_4ad3baeb96d144ec35af90b246c5cbe410c6a77c.jpg"
        ],
        "review_css": "mixed",
        "priority": 571,
        "added": 1546232397,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Space",
            "Sci-fi",
            "Action",
            "Space Sim"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1,
        "linux": 1
    },
    {
        "name": "Xpand Rally",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/3010/header_292x136.jpg?t=1566558553",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "259",
        "reviews_percent": 78,
        "release_date": "1156402800",
        "release_string": "24 Aug, 2006",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 31907,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"99\"><div class=\"discount_pct\">-80%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">4,99€</div><div class=\"discount_final_price\">0,99€</div></div></div>",
                "discount_pct": 80,
                "price": 99
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000000484.jpg",
            "0000000483.jpg",
            "0000000485.jpg",
            "0000000481.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1629565730,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 967,
        "tags": [
            "Racing",
            "Driving",
            "Physics",
            "3D",
            "Automobile Sim"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Xpand Rally Xtreme",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/3050/header_292x136.jpg?t=1566558615",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "172",
        "reviews_percent": 75,
        "release_date": "1223503200",
        "release_string": "9 Oct, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1024,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"99\"><div class=\"discount_pct\">-80%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">4,99€</div><div class=\"discount_final_price\">0,99€</div></div></div>",
                "discount_pct": 80,
                "price": 99
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004842.jpg",
            "0000004843.jpg",
            "0000004844.jpg",
            "0000004845.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1629565728,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 971,
        "tags": [
            "Racing",
            "Automobile Sim",
            "Offroad",
            "Simulation",
            "Multiplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Judge Dredd: Dredd vs. Death",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/3710/header_292x136.jpg?t=1579791442",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "760",
        "reviews_percent": 88,
        "release_date": "1238050800",
        "release_string": "26 Mar, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1512,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"199\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">7,99€</div><div class=\"discount_final_price\">1,99€</div></div></div>",
                "discount_pct": 75,
                "price": 199
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000007628.jpg",
            "0000007629.jpg",
            "0000007630.jpg",
            "0000007631.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1629565789,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 933,
        "tags": [
            "Action",
            "FPS",
            "Cyberpunk",
            "First-Person",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Shattered Union",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/3960/header_292x136.jpg?t=1569015701",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "111",
        "reviews_percent": 50,
        "release_date": "1161759600",
        "release_string": "25 Oct, 2006",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 195,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000000707.jpg",
            "0000000708.jpg",
            "0000000709.jpg",
            "0000000710.jpg"
        ],
        "review_css": "mixed",
        "priority": 0,
        "added": 1617218642,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Turn-Based Strategy"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "CivCity: Rome",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/3980/header_292x136.jpg?t=1569015577",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "470",
        "reviews_percent": 72,
        "release_date": "1175842800",
        "release_string": "6 Apr, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 307,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000001461.jpg",
            "0000001462.jpg",
            "0000001463.jpg",
            "0000001464.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1617218641,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/2810/page_bg_generated_v6b.jpg?t=1598361614",
        "rank": 1000,
        "tags": [
            "Strategy",
            "City Builder",
            "Simulation",
            "Rome",
            "Historical"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "City Life 2008",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/header_292x136.jpg?t=1592399466",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "153",
        "reviews_percent": 73,
        "release_date": "1222718400",
        "release_string": "29 Sep, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1015,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000005501.jpg",
            "0000005502.jpg",
            "0000005503.jpg",
            "0000005504.jpg"
        ],
        "review_css": "positive",
        "priority": 892,
        "added": 1526912270,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Strategy",
            "City Builder"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Full Spectrum Warrior: Ten Hammers",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/4530/header_292x136.jpg?t=1563176977",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "145",
        "reviews_percent": 70,
        "release_date": "1184655600",
        "release_string": "17 Jul, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 398,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 399,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000002084.jpg",
            "0000002085.jpg",
            "0000002086.jpg",
            "0000002087.jpg"
        ],
        "review_css": "mixed",
        "priority": 900,
        "added": 1615846786,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Action",
            "Tactical",
            "Military"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Shank",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/6120/header_292x136.jpg?t=1602117669",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,819",
        "reviews_percent": 91,
        "release_date": "1288051200",
        "release_string": "26 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>",
        "subs": [
            {
                "id": 6321,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_849ab33a202e6e3b2a66520fbe3b7150ca5a3793.jpg",
            "ss_f65c15b54a18b9cb62b2868430d713f407b79883.jpg",
            "ss_548068b4f23306da852500d70f07525fee09a987.jpg",
            "ss_1e1d1e949593cbaf543db59906818efdee19b14b.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1629565595,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "Action",
            "Indie",
            "Beat 'em up",
            "2D",
            "Side Scroller"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1,
        "linux": 1
    },
    {
        "name": "Shank",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/6129/header_292x136.jpg?t=1447353598",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,135",
        "reviews_percent": 89,
        "release_date": "1288051200",
        "release_string": "26 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6321,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Advertising",
        "screenshots": [
            "ss_eee5372ec3631b3fece293ab02a6e61587d2d208.jpg",
            "ss_849ab33a202e6e3b2a66520fbe3b7150ca5a3793.jpg",
            "ss_1e1d1e949593cbaf543db59906818efdee19b14b.jpg",
            "ss_0ab2cb790e1756c94b766d7bca143909245a0476.jpg"
        ],
        "review_css": "positive",
        "priority": 951,
        "added": 1553199781,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Jade Empire™: Special Edition",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/7110/header_292x136.jpg?t=1615289389",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "1,360",
        "reviews_percent": 74,
        "release_date": "1172563200",
        "release_string": "27 Feb, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 259,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000001310.jpg",
            "0000001311.jpg",
            "0000001312.jpg",
            "0000001313.jpg"
        ],
        "review_css": "positive",
        "priority": 528,
        "added": 1518742655,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "RPG",
            "Fantasy",
            "Story Rich",
            "Martial Arts",
            "Third Person"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Loki",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/7260/header_292x136.jpg?t=1562029560",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "161",
        "reviews_percent": 59,
        "release_date": "1191621600",
        "release_string": "6 Oct, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 514,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000002747.jpg",
            "0000002748.jpg",
            "0000002749.jpg",
            "0000002750.jpg"
        ],
        "review_css": "mixed",
        "priority": 791,
        "added": 1554044771,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "RPG",
            "Hack and Slash",
            "Action",
            "Mythology",
            "Action RPG"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Movies",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/7900/header_292x136.jpg?t=1447351040",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,415",
        "reviews_percent": 82,
        "release_date": "1181944800",
        "release_string": "16 Jun, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000001921.jpg",
            "0000001922.jpg",
            "0000001923.jpg",
            "0000001924.jpg"
        ],
        "review_css": "positive",
        "priority": 904,
        "added": 1487123055,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Movies: Stunts and Effects ",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/7910/header_292x136.jpg?t=1447351041",
        "review_score": 0,
        "review_desc": "No user reviews",
        "reviews_total": "0",
        "reviews_percent": 0,
        "release_date": "1181944800",
        "release_string": "16 Jun, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000001945.jpg",
            "0000001946.jpg",
            "0000001947.jpg",
            "0000001948.jpg"
        ],
        "review_css": "no_reviews",
        "priority": 925,
        "added": 1487123055,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Geometry Wars: Retro Evolved",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/8400/header_292x136.jpg?t=1447351073",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "730",
        "reviews_percent": 90,
        "release_date": "1182207600",
        "release_string": "19 Jun, 2007",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 371,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"399\"><div class=\"discount_prices\"><div class=\"discount_final_price\">3,99€</div></div></div>",
                "discount_pct": 0,
                "price": 399
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000002208.jpg",
            "0000002209.jpg",
            "0000002210.jpg",
            "0000002211.jpg"
        ],
        "review_css": "positive",
        "priority": 625,
        "added": 1519671743,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/4460/page_bg_generated_v6b.jpg?t=1592399466",
        "rank": 1000,
        "tags": [
            "Arcade",
            "Twin Stick Shooter",
            "Casual",
            "Retro",
            "Bullet Hell"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Axel &amp; Pixel",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/8970/header_292x136.jpg?t=1568754217",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "60",
        "reviews_percent": 75,
        "release_date": "1286399460",
        "release_string": "6 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6329,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"449\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,49€</div></div></div>",
                "discount_pct": 0,
                "price": 449
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_2e12a7f2c2b36299a06f974371b9f17867f68f25.jpg",
            "ss_b5dfb0c37891942ce3ee4e69c5a32306db64ea0c.jpg",
            "ss_c8d51f0ff0bd653ac89bcea78790c06af2172871.jpg",
            "ss_4f29794750a8a5d6f1cdd8c31ac88791ca69782f.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1617218642,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/8970/page_bg_generated_v6b.jpg?t=1568754217",
        "rank": 1000,
        "tags": [
            "Indie",
            "Point & Click",
            "Puzzle"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Codename: Panzers - Cold War",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/9850/header_292x136.jpg?t=1563176225",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "153",
        "reviews_percent": 63,
        "release_date": "1455810300",
        "release_string": "18 Feb, 2016",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 40009,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1499
            },
            {
                "id": 92888,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000007748.jpg",
            "0000007749.jpg",
            "0000007750.jpg",
            "0000007751.jpg"
        ],
        "review_css": "mixed",
        "priority": 848,
        "added": 1615846780,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/8970/page_bg_generated_v6b.jpg?t=1568754217",
        "rank": 1000,
        "tags": [
            "Strategy",
            "RTS",
            "Simulation",
            "War",
            "Cold War"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Chronicles of Riddick&trade; Assault on Dark Athena",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/9860/header_292x136.jpg?t=1447351768",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "10",
        "reviews_percent": 70,
        "release_date": "1245178800",
        "release_string": "16 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000008137.jpg",
            "0000008138.jpg",
            "0000008139.jpg",
            "0000008140.jpg"
        ],
        "review_css": "positive",
        "priority": 761,
        "added": 1487123055,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/8970/page_bg_generated_v6b.jpg?t=1568754217",
        "rank": 1000,
        "tags": [
            "Action"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Aces of the Galaxy™",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10120/header_292x136.jpg?t=1534443559",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "33",
        "reviews_percent": 45,
        "release_date": "1248370080",
        "release_string": "23 Jul, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1877,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_64c0d3e7c527fa1ba7c04367832d5d813b5c3a24.jpg",
            "ss_0b730728fc374ffb2ccf1c6e11840a50a077a4c5.jpg",
            "ss_e5c62ec8da491bc225764ffb1c2898c4ce111f54.jpg",
            "ss_194d5566f8dc3a7fa6c9e5d1a1a8ed49921dc08c.jpg"
        ],
        "review_css": "mixed",
        "priority": 885,
        "added": 1519671744,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10120/page_bg_generated_v6b.jpg?t=1534443559",
        "rank": 1000,
        "tags": [
            "Action",
            "Casual",
            "Space",
            "On-Rails Shooter"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "3D Ultra™ Minigolf Adventures",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10140/header_292x136.jpg?t=1534443458",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "91",
        "reviews_percent": 65,
        "release_date": "1248369900",
        "release_string": "23 Jul, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1873,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008664.jpg",
            "0000008665.jpg",
            "0000008666.jpg",
            "0000008667.jpg"
        ],
        "review_css": "mixed",
        "priority": 828,
        "added": 1519671743,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10120/page_bg_generated_v6b.jpg?t=1534443559",
        "rank": 1000,
        "tags": [
            "Sports",
            "Mini Golf",
            "Golf",
            "Local Multiplayer",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Wolfenstein&trade;",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10170/header_292x136.jpg?t=1447352423",
        "review_score": 9,
        "review_desc": "Overwhelmingly Positive",
        "reviews_total": "6,172",
        "reviews_percent": 98,
        "release_date": "1250665200",
        "release_string": "19 Aug, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "ss_f1952e0457088fd1177c6fdebc080aef84c5c254.jpg",
            "ss_a71831d0d01a888d53a75f24403efe47da548755.jpg",
            "ss_aca96013253a60426e8c7dedab3655844cef28bf.jpg",
            "ss_3ba324a62ca8bee63ab4f485fba288b6e3443a24.jpg"
        ],
        "review_css": "positive",
        "priority": 721,
        "added": 1487123060,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10120/page_bg_generated_v6b.jpg?t=1534443559",
        "rank": 1000,
        "tags": [
            "Action"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Club™",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10460/header_292x136.jpg?t=1603130603",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "110",
        "reviews_percent": 55,
        "release_date": "1203548400",
        "release_string": "21 Feb, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 641,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"249\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">9,99€</div><div class=\"discount_final_price\">2,49€</div></div></div>",
                "discount_pct": 75,
                "price": 249
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000003524.jpg",
            "0000003525.jpg",
            "0000003526.jpg",
            "0000003527.jpg"
        ],
        "review_css": "mixed",
        "priority": 800,
        "added": 1570366144,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10460/page_bg_generated_v6b.jpg?t=1603130603",
        "rank": 1000,
        "tags": [
            "Action",
            "Arcade",
            "Third-Person Shooter",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Incredible Hulk&trade;: The Official Video Game",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10510/header_292x136.jpg?t=1447351376",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "94",
        "reviews_percent": 93,
        "release_date": "1218697200",
        "release_string": "14 Aug, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000004962.jpg",
            "0000004961.jpg",
            "0000004963.jpg",
            "0000004960.jpg"
        ],
        "review_css": "positive",
        "priority": 886,
        "added": 1487123055,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10460/page_bg_generated_v6b.jpg?t=1603130603",
        "rank": 1000,
        "tags": [
            "Action"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Beijing 2008&trade; - The Official Video Game of the Olympic Games",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/10520/header_292x136.jpg?t=1447351404",
        "review_score": 0,
        "review_desc": "No user reviews",
        "reviews_total": "0",
        "reviews_percent": 0,
        "release_date": "1218697200",
        "release_string": "14 Aug, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Game",
        "screenshots": [
            "0000004814.jpg",
            "0000004815.jpg",
            "0000004816.jpg",
            "0000004817.jpg"
        ],
        "review_css": "no_reviews",
        "priority": 780,
        "added": 1570366163,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/10460/page_bg_generated_v6b.jpg?t=1603130603",
        "rank": 1000,
        "tags": [
            "Sports"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Dracula: Origin",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/11050/header_292x136.jpg?t=1608659345",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "158",
        "reviews_percent": 68,
        "release_date": "1218092400",
        "release_string": "7 Aug, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 905,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"249\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">9,99€</div><div class=\"discount_final_price\">2,49€</div></div></div>",
                "discount_pct": 75,
                "price": 249
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004679.jpg",
            "0000004680.jpg",
            "0000004681.jpg",
            "0000004682.jpg"
        ],
        "review_css": "mixed",
        "priority": 0,
        "added": 1625748719,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/11050/page_bg_generated_v6b.jpg?t=1608659345",
        "rank": 1000,
        "tags": [
            "Adventure",
            "Casual",
            "Vampire",
            "Point & Click",
            "Puzzle"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Second Sight",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/11550/header_292x136.jpg?t=1617889764",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "76",
        "reviews_percent": 82,
        "release_date": "1617883200",
        "release_string": "8 Apr",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 562555,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000005782.jpg",
            "0000005783.jpg",
            "0000005784.jpg",
            "0000005785.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1620678302,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/11050/page_bg_generated_v6b.jpg?t=1608659345",
        "rank": 1000,
        "tags": [
            "Action",
            "Third-Person Shooter",
            "Classic",
            "Stealth"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Grand Theft Auto",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/header_292x136.jpg?t=1618852837",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "200",
        "reviews_percent": 81,
        "release_date": "1199468400",
        "release_string": "4 Jan, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Game",
        "screenshots": [
            "0000003369.jpg",
            "0000003370.jpg",
            "0000003371.jpg"
        ],
        "review_css": "positive",
        "priority": 588,
        "added": 1487123064,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "Classic",
            "Automobile Sim",
            "Open World",
            "2D"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Grand Theft Auto 2",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/12180/header_292x136.jpg?t=1618852840",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "153",
        "reviews_percent": 89,
        "release_date": "1199468400",
        "release_string": "4 Jan, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Game",
        "screenshots": [
            "0000003372.jpg",
            "0000003373.jpg",
            "0000003374.jpg",
            "0000003377.jpg"
        ],
        "review_css": "positive",
        "priority": 534,
        "added": 1487123064,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "Classic",
            "Automobile Sim",
            "Open World",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Grand Theft Auto: Episodes from Liberty City",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/12220/header_292x136.jpg?t=1618853641",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "7,682",
        "reviews_percent": 73,
        "release_date": "1271131260",
        "release_string": "13 Apr, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Game",
        "screenshots": [
            "ss_c773daea9ecb59a11e384acbee999e1e19cd8fd9.jpg",
            "ss_c213ba34ecd7c38742a516fb8c931c37d869ef44.jpg",
            "ss_18af911406ddb3ee80f1fd17ebf6e274bf7efcbc.jpg",
            "ss_1c64a2bceb9ffbadda97fc355a2821bc13005f54.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1629565321,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Open World",
            "Action",
            "Automobile Sim",
            "Third Person",
            "Multiplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Tom Clancy's Ghost Recon Advanced Warfighter® 2",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/13510/header_292x136.jpg?t=1447351264",
        "review_score": 0,
        "review_desc": "No user reviews",
        "reviews_total": "0",
        "reviews_percent": 0,
        "release_date": "1216105200",
        "release_string": "15 Jul, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000003740.jpg",
            "0000003741.jpg",
            "0000003742.jpg",
            "0000003743.jpg"
        ],
        "review_css": "no_reviews",
        "priority": 839,
        "added": 1487123057,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "Tactical",
            "FPS",
            "Military",
            "Shooter"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Tom Clancy's Ghost Recon Advanced Warfighter®",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/13640/header_292x136.jpg?t=1447351266",
        "review_score": 7,
        "review_desc": "Positive",
        "reviews_total": "42",
        "reviews_percent": 88,
        "release_date": "1216105200",
        "release_string": "15 Jul, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000003935.jpg",
            "0000003936.jpg",
            "0000003937.jpg",
            "0000003938.jpg"
        ],
        "review_css": "positive",
        "priority": 832,
        "added": 1487123057,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Tactical",
            "Shooter",
            "Strategy"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Beyond Good and Evil™",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15130/header_292x136.jpg?t=1620749841",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "2,474",
        "reviews_percent": 87,
        "release_date": "1210662000",
        "release_string": "13 May, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 739,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004058.jpg",
            "0000004059.jpg",
            "0000004060.jpg",
            "0000004061.jpg"
        ],
        "review_css": "positive",
        "priority": 460,
        "added": 1517165949,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Adventure",
            "Female Protagonist",
            "Action",
            "Third Person",
            "Cult Classic"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Silent Hunter®: Wolves of the Pacific",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15200/header_292x136.jpg?t=1475239720",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "672",
        "reviews_percent": 67,
        "release_date": "1251390780",
        "release_string": "27 Aug, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 810,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 13751,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004127.jpg",
            "0000004128.jpg",
            "0000004129.jpg",
            "0000004130.jpg"
        ],
        "review_css": "mixed",
        "priority": 807,
        "added": 1518805637,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Submarine",
            "World War II",
            "Naval Combat",
            "Naval"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Blazing Angels® Squadrons of WWII",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15220/header_292x136.jpg?t=1451578953",
        "review_score": 0,
        "review_desc": "2 user reviews",
        "reviews_total": "2",
        "reviews_percent": 50,
        "release_date": "1210662000",
        "release_string": "13 May, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000004193.jpg",
            "0000004194.jpg",
            "0000004195.jpg",
            "0000004196.jpg"
        ],
        "review_css": "not_enough_reviews",
        "priority": 0,
        "added": 1620648213,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Action",
            "Flight",
            "World War II",
            "Arcade"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Silent Hunter®: Wolves of the Pacific U-Boat Missions",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15240/header_292x136.jpg?t=1475239467",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "199",
        "reviews_percent": 77,
        "release_date": "1251390900",
        "release_string": "27 Aug, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 811,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            },
            {
                "id": 13751,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004643.jpg",
            "0000004641.jpg",
            "0000004642.jpg",
            "0000004644.jpg"
        ],
        "review_css": "positive",
        "priority": 837,
        "added": 1518742739,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Naval Combat",
            "Submarine",
            "World War II",
            "Naval"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Lost&trade;: Via Domus ",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15290/header_292x136.jpg?t=1447351320",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "210",
        "reviews_percent": 64,
        "release_date": "1234568460",
        "release_string": "14 Feb, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Advertising",
        "screenshots": [
            "0000004224.jpg",
            "0000004225.jpg",
            "0000004226.jpg",
            "0000004227.jpg"
        ],
        "review_css": "mixed",
        "priority": 918,
        "added": 1467593538,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Adventure"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Heroes of Might &amp; Magic V: Tribes of the East",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15370/header_292x136.jpg?t=1602603385",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,774",
        "reviews_percent": 93,
        "release_date": "1223622000",
        "release_string": "10 Oct, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1035,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004764.jpg",
            "0000004765.jpg",
            "0000004766.jpg",
            "0000004767.jpg"
        ],
        "review_css": "positive",
        "priority": 642,
        "added": 1518742739,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Turn-Based Strategy",
            "Fantasy",
            "Multiplayer",
            "Turn-Based"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Heroes of Might &amp; Magic V: Hammers of Fate",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/15380/header_292x136.jpg?t=1447351396",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "187",
        "reviews_percent": 86,
        "release_date": "1223622000",
        "release_string": "10 Oct, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1034,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000004760.jpg",
            "0000004761.jpg",
            "0000004762.jpg",
            "0000004763.jpg"
        ],
        "review_css": "positive",
        "priority": 734,
        "added": 1518742739,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 947,
        "tags": [
            "Strategy",
            "Turn-Based Strategy",
            "Turn-Based",
            "Fantasy",
            "RPG"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Warhammer® 40,000: Dawn of War® II Chaos Rising",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/20570/header_292x136.jpg?t=1603128043",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "1,350",
        "reviews_percent": 89,
        "release_date": "1268350800",
        "release_string": "12 Mar, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span><span class=\"platform_img linux\"></span>",
        "subs": [
            {
                "id": 4025,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"499\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">19,99€</div><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 75,
                "price": 499
            },
            {
                "id": 44367,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"1374\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">54,99€</div><div class=\"discount_final_price\">13,74€</div></div></div>",
                "discount_pct": 75,
                "price": 1374
            },
            {
                "id": 30561,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"1749\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">69,99€</div><div class=\"discount_final_price\">17,49€</div></div></div>",
                "discount_pct": 75,
                "price": 1749
            },
            {
                "id": 44370,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"3424\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">136,99€</div><div class=\"discount_final_price\">34,24€</div></div></div>",
                "discount_pct": 75,
                "price": 3424
            },
            {
                "id": 116764,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"16199\"><div class=\"discount_prices\"><div class=\"discount_final_price\">161,99€</div></div></div>",
                "discount_pct": 0,
                "price": 16199
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_69ba052892689f60533332f3782f5a8f062de3b4.jpg",
            "ss_f75faab5e4ec3e15503dc5f997820e694a5de34c.jpg",
            "ss_7d75c6c41b3b445d30e35c182c61d6e2f12515c5.jpg",
            "ss_4d7a3d90903178dfe5d1b8da730d60d10d893686.jpg"
        ],
        "review_css": "positive",
        "priority": 579,
        "added": 1487122249,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Warhammer 40K",
            "RTS",
            "Sci-fi",
            "Multiplayer"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1,
        "linux": 1
    },
    {
        "name": "Watchmen: The End is Nigh",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/21010/header_292x136.jpg?t=1447351702",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "372",
        "reviews_percent": 67,
        "release_date": "1236189600",
        "release_string": "4 Mar, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1422,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            },
            {
                "id": 13011,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000007544.jpg",
            "0000007545.jpg",
            "0000007546.jpg",
            "0000007547.jpg"
        ],
        "review_css": "mixed",
        "priority": 643,
        "added": 1528142081,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "Superhero",
            "Beat 'em up",
            "Local Co-Op",
            "Third Person"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Watchmen: The End is Nigh Part 2",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/21030/header_292x136.jpg?t=1583271346",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "155",
        "reviews_percent": 66,
        "release_date": "1248886800",
        "release_string": "29 Jul, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1879,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            },
            {
                "id": 13011,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_02e0307af233f6f3b8b7dce0b24059a7f4870c59.jpg",
            "ss_a341059c8e1931f5b676eb7714cbfdf8778a4459.jpg",
            "ss_90257d177071ce02599df15ada5b8042144a9660.jpg",
            "ss_31b7c4efac9de399de78d496ff0f95358e29398f.jpg"
        ],
        "review_css": "mixed",
        "priority": 725,
        "added": 1528142074,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Action",
            "Superhero",
            "Beat 'em up",
            "Third Person"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Street Fighter® IV",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/21660/header_292x136.jpg?t=1631781708",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "431",
        "reviews_percent": 69,
        "release_date": "1246978800",
        "release_string": "7 Jul, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1766,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008632.jpg",
            "0000008626.jpg",
            "0000008627.jpg",
            "0000008628.jpg"
        ],
        "review_css": "mixed",
        "priority": 659,
        "added": 1519008210,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Fighting",
            "Action",
            "Arcade",
            "Multiplayer",
            "Local Multiplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Tom Clancy's EndWar™",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/21800/header_292x136.jpg?t=1541778594",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "556",
        "reviews_percent": 78,
        "release_date": "1235606400",
        "release_string": "26 Feb, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1423,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000007185.jpg",
            "0000007186.jpg",
            "0000007187.jpg",
            "0000007188.jpg"
        ],
        "review_css": "positive",
        "priority": 726,
        "added": 1482790886,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Strategy",
            "RTS",
            "Tactical",
            "Voice Control",
            "War"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Europa Universalis: Rome - Gold Edition ",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/23420/header_292x136.jpg?t=1447351618",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "181",
        "reviews_percent": 66,
        "release_date": "1229590800",
        "release_string": "18 Dec, 2008",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1255,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000006687.jpg",
            "0000006688.jpg",
            "0000006689.jpg",
            "0000006690.jpg"
        ],
        "review_css": "mixed",
        "priority": 819,
        "added": 1615846719,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/12170/page_bg_generated_v6b.jpg?t=1618852837",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Grand Strategy",
            "Historical",
            "Rome",
            "Real-Time with Pause"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "King Arthur - The Role-playing Wargame",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/header_292x136.jpg?t=1589881021",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "359",
        "reviews_percent": 69,
        "release_date": "1259101020",
        "release_string": "24 Nov, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2538,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_44f920f0163e64e773fcf6a147691a02757359e3.jpg",
            "ss_db3e359c3dae987c542d3ff259d72fa332984fbf.jpg",
            "ss_8c64724808883b9e474d193c65e57abd0d7ef9e0.jpg",
            "ss_0d2068380d74784fc8983ffbcf5bb3c12492ed5d.jpg"
        ],
        "review_css": "mixed",
        "priority": 772,
        "added": 1515499178,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Strategy",
            "RPG",
            "Fantasy",
            "Turn-Based",
            "Real-Time with Pause"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force Xtreme 2",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32610/header_292x136.jpg?t=1563176697",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "126",
        "reviews_percent": 61,
        "release_date": "1245357600",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1704,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008830.jpg",
            "0000008831.jpg",
            "0000008832.jpg",
            "0000008833.jpg"
        ],
        "review_css": "mixed",
        "priority": 922,
        "added": 1615846783,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force Land Warrior",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32640/header_292x136.jpg?t=1563176764",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "215",
        "reviews_percent": 94,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1707,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1743,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008825.jpg",
            "0000008826.jpg",
            "0000008827.jpg",
            "0000008828.jpg"
        ],
        "review_css": "positive",
        "priority": 917,
        "added": 1615846784,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Singleplayer",
            "Military",
            "Tactical"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force: Task Force Dagger",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32650/header_292x136.jpg?t=1563177609",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "107",
        "reviews_percent": 80,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1708,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1743,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008800.jpg",
            "0000008801.jpg",
            "0000008802.jpg",
            "0000008803.jpg"
        ],
        "review_css": "positive",
        "priority": 916,
        "added": 1615846781,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Military"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force: Xtreme",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32660/header_292x136.jpg?t=1563177339",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "94",
        "reviews_percent": 81,
        "release_date": "1245357000",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1709,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46999,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"3699\"><div class=\"discount_prices\"><div class=\"discount_final_price\">36,99€</div></div></div>",
                "discount_pct": 0,
                "price": 3699
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008821.jpg",
            "0000008822.jpg",
            "0000008823.jpg",
            "0000008824.jpg"
        ],
        "review_css": "positive",
        "priority": 897,
        "added": 1615846780,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Military"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force: Black Hawk Down",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32670/header_292x136.jpg?t=1563177563",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "462",
        "reviews_percent": 92,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1718,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1499
            },
            {
                "id": 1746,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46999,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"3699\"><div class=\"discount_prices\"><div class=\"discount_final_price\">36,99€</div></div></div>",
                "discount_pct": 0,
                "price": 3699
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008968.jpg",
            "0000008969.jpg",
            "0000008970.jpg",
            "0000008971.jpg"
        ],
        "review_css": "positive",
        "priority": 827,
        "added": 1615846780,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "Military",
            "FPS",
            "Shooter",
            "Multiplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Delta Force — Black Hawk Down: Team Sabre",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32680/header_292x136.jpg?t=1563176875",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "331",
        "reviews_percent": 92,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1710,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1746,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008972.jpg",
            "0000008973.jpg",
            "0000008974.jpg",
            "0000008975.jpg"
        ],
        "review_css": "positive",
        "priority": 903,
        "added": 1615846784,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Shooter",
            "First-Person",
            "Military"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "F-16 Multirole Fighter",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32720/header_292x136.jpg?t=1563186443",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "76",
        "reviews_percent": 78,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1713,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1745,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2799\"><div class=\"discount_prices\"><div class=\"discount_final_price\">27,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2799
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008989.jpg",
            "0000008990.jpg",
            "0000008991.jpg",
            "0000008992.jpg"
        ],
        "review_css": "positive",
        "priority": 944,
        "added": 1615846783,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Flight"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "F-22 Lightning 3",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32730/header_292x136.jpg?t=1563177142",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "120",
        "reviews_percent": 60,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1714,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1745,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2799\"><div class=\"discount_prices\"><div class=\"discount_final_price\">27,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2799
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008994.jpg",
            "0000008995.jpg",
            "0000008996.jpg",
            "0000008993.jpg"
        ],
        "review_css": "mixed",
        "priority": 937,
        "added": 1615846784,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Simulation",
            "Flight"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Comanche 4",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32750/header_292x136.jpg?t=1568713840",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "186",
        "reviews_percent": 90,
        "release_date": "1245355200",
        "release_string": "18 Jun, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 1716,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 1745,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2799\"><div class=\"discount_prices\"><div class=\"discount_final_price\">27,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2799
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "0000008946.jpg",
            "0000008947.jpg",
            "0000008948.jpg",
            "0000008949.jpg"
        ],
        "review_css": "positive",
        "priority": 883,
        "added": 1615846782,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "Simulation",
            "Flight",
            "Classic"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Joint Operations: Combined Arms Gold",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/32770/header_292x136.jpg?t=1563176615",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "174",
        "reviews_percent": 88,
        "release_date": "1403870880",
        "release_string": "27 Jun, 2014",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2165,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 46999,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"3699\"><div class=\"discount_prices\"><div class=\"discount_final_price\">36,99€</div></div></div>",
                "discount_pct": 0,
                "price": 3699
            },
            {
                "id": 46995,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"6499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">64,99€</div></div></div>",
                "discount_pct": 0,
                "price": 6499
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_009c6de817553b007ede197f2657ef60141d9401.jpg",
            "ss_01589079ce0f53506349bae111d14b3b8cd15bad.jpg",
            "ss_54515d64b89723f1d2f9823fff56b16aaf8ac5ea.jpg",
            "ss_dc9d1aea041cb7685662740723913684d6a669d1.jpg"
        ],
        "review_css": "positive",
        "priority": 902,
        "added": 1615846782,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "Multiplayer",
            "Shooter",
            "FPS",
            "Co-op"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Zeit²",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/33390/header_292x136.jpg?t=1447353840",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "24",
        "reviews_percent": 79,
        "release_date": "1294855200",
        "release_string": "12 Jan, 2011",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 7057,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_f0b76c136c7428ae0baf6a407e25915259a32fee.jpg",
            "ss_dea64e998996b2413f6db942219867cd44e8dc8b.jpg",
            "ss_88c16c5cf9c06babcacdcc9150b5a65a31431aa6.jpg",
            "ss_a1ea3d71b91cd476f26fd9acb48acdc4d53f4cf3.jpg"
        ],
        "review_css": "positive",
        "priority": 813,
        "added": 1518742739,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Action",
            "Indie",
            "Shoot 'Em Up",
            "Side Scroller",
            "Time Manipulation"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Alternativa",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/33990/header_292x136.jpg?t=1582121403",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "174",
        "reviews_percent": 47,
        "release_date": "1288975020",
        "release_string": "5 Nov, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6578,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_4a017a0ec287d0c7528b1e9cad55fa17d40d85bb.jpg",
            "ss_7ea53eaee8257ff6502b8b0d226ae5a6d5076932.jpg",
            "ss_e75ade70e476d9c8f6bf18476fd9ba61fc54224d.jpg",
            "ss_8cec30a4089565a432eb2924ee38b099ff5d6f7c.jpg"
        ],
        "review_css": "mixed",
        "priority": 0,
        "added": 1629557741,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 1000,
        "tags": [
            "Adventure",
            "Point & Click",
            "Sci-fi",
            "Cyberpunk",
            "Dystopian "
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Total War: NAPOLEON – Definitive Edition",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/34030/header_292x136.jpg?t=1603132402",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "10,007",
        "reviews_percent": 91,
        "release_date": "1267138800",
        "release_string": "26 Feb, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span><span class=\"platform_img mac\"></span>",
        "subs": [
            {
                "id": 17093,
                "discount_block": "<div class=\"discount_block discount_block_large\" data-price-final=\"624\"><div class=\"discount_pct\">-75%</div><div class=\"discount_prices\"><div class=\"discount_original_price\">24,99€</div><div class=\"discount_final_price\">6,24€</div></div></div>",
                "discount_pct": 75,
                "price": 624
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_bfed43a65786e3b004a5befb7fac5390f4390be0.jpg",
            "ss_6f5066ce0eed2c904e134a93e8bb5fa3a746061e.jpg",
            "ss_583c74cea4fc5cae0571ea6e6e19351011ebd64e.jpg",
            "ss_318f0670e1979eee46313e2aa28ee6e0ea2224c7.jpg"
        ],
        "review_css": "positive",
        "priority": 539,
        "added": 1515497351,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/24400/page_bg_generated_v6b.jpg?t=1589881021",
        "rank": 855,
        "tags": [
            "Strategy",
            "Historical",
            "Grand Strategy",
            "War",
            "RTS"
        ],
        "is_free_game": false,
        "win": 1,
        "mac": 1
    },
    {
        "name": "SEASON OF MYSTERY: The Cherry Blossom Murders",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/39110/header_292x136.jpg?t=1576106010",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "214",
        "reviews_percent": 79,
        "release_date": "1265242980",
        "release_string": "4 Feb, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2887,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">4,99€</div></div></div>",
                "discount_pct": 0,
                "price": 499
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_35f1e22845bf74c2e8c1b40983c2ae76b90e9466.jpg",
            "ss_5c7efbb70ac934df85a3861f8fb5fcd1d7dbe5bb.jpg",
            "ss_619fb78cf1316f598cc67152ba9382bb2f8b9f27.jpg",
            "ss_ef153f0638756040d067553faec3bb060b725b34.jpg"
        ],
        "review_css": "positive",
        "priority": 710,
        "added": 1590614784,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/39110/page_bg_generated_v6b.jpg?t=1576106010",
        "rank": 1000,
        "tags": [
            "Casual",
            "Hidden Object",
            "Adventure",
            "Mystery",
            "Point & Click"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "FINAL FANTASY VII",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/39140/header_292x136.jpg?t=1574952550",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "17,263",
        "reviews_percent": 93,
        "release_date": "1372924800",
        "release_string": "4 Jul, 2013",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 28832,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1299\"><div class=\"discount_prices\"><div class=\"discount_final_price\">12,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1299
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_19e001c38309a504ff39ebd557eccfff5ed1c3be.jpg",
            "ss_3b111bf8ad9bdd95b55cdcda4d3ee9b70b15dca1.jpg",
            "ss_66be6e5bf8944148fe2e1fe7aa5d4c41e6e0f9e0.jpg",
            "ss_a3a9d24d81fc00db010e6f7bb9b465adaba2d639.jpg"
        ],
        "review_css": "positive",
        "priority": 254,
        "added": 1482789232,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/39110/page_bg_generated_v6b.jpg?t=1576106010",
        "rank": 943,
        "tags": [
            "JRPG",
            "RPG",
            "Classic",
            "Turn-Based",
            "Story Rich"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "FINAL FANTASY VIII",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/39150/header_292x136.jpg?t=1580830590",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "6,392",
        "reviews_percent": 88,
        "release_date": "1386264720",
        "release_string": "5 Dec, 2013",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 35094,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1299\"><div class=\"discount_prices\"><div class=\"discount_final_price\">12,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1299
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_9c4a0e800890b426007d1d11e602bfcae943421e.jpg",
            "ss_c85c33fee4eacfdce31c788c81bc9cf683b7d54c.jpg",
            "ss_8da16e79a99bd3353ed6f1586a6de933cbc7477f.jpg",
            "ss_0614754b89743c2810b1cb25e00afd7d8a1115c3.jpg"
        ],
        "review_css": "positive",
        "priority": 346,
        "added": 1482789165,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/39150/page_bg_generated_v6b.jpg?t=1580830590",
        "rank": 1000,
        "tags": [
            "JRPG",
            "RPG",
            "Classic",
            "Singleplayer",
            "Great Soundtrack"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "FINAL FANTASY XIV Online",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/39210/header_292x136.jpg?t=1621453463",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "40,571",
        "reviews_percent": 89,
        "release_date": "1392717300",
        "release_string": "18 Feb, 2014",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 33938,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_ca57d5322b116ffaab2de37958df59eba8c7807a.jpg",
            "ss_f1bc7a959795c1fad6bfc602ccbd0e311075a454.jpg",
            "ss_ddb71dc0c9a667de5c23e0b3823dad3590d5e9bb.jpg",
            "ss_912ffecab72b0ec4132e100582a6592e559ac3aa.jpg"
        ],
        "review_css": "positive",
        "priority": 466,
        "added": 1481462771,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/39150/page_bg_generated_v6b.jpg?t=1580830590",
        "rank": 75,
        "tags": [
            "MMORPG",
            "RPG",
            "Massively Multiplayer",
            "Fantasy",
            "JRPG"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "ArcaniA",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/39690/header_292x136.jpg?t=1562765910",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "1,481",
        "reviews_percent": 56,
        "release_date": "1286835540",
        "release_string": "12 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 5000,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">19,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1999
            },
            {
                "id": 12074,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_771ccdb4abe92dcadde855097aa7b1f602f0f938.jpg",
            "ss_fe11e48c51cdbf1cc92ca4c5adeb97a1b2168a33.jpg",
            "ss_d573690c5d2c68b1aa0e2904f5b8eae4075e9187.jpg",
            "ss_708802670e260e7942140c94bd9247d8dfc89a24.jpg"
        ],
        "review_css": "mixed",
        "priority": 784,
        "added": 1615846780,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/39150/page_bg_generated_v6b.jpg?t=1580830590",
        "rank": 1000,
        "tags": [
            "RPG",
            "Open World",
            "Singleplayer",
            "Fantasy",
            "Third Person"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Emergency 2012",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/40370/header_292x136.jpg?t=1572882809",
        "review_score": 0,
        "review_desc": "7 user reviews",
        "reviews_total": "7",
        "reviews_percent": 86,
        "release_date": "1290453420",
        "release_string": "22 Nov, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [],
        "type": "Game",
        "screenshots": [
            "ss_ead1e1dbd2b48fb37ebc1f2ef36015390f2110be.jpg",
            "ss_1198a0847d5a8055c9b3534884b637fda70cac37.jpg",
            "ss_b01373a40f3088f2f3a4fe7a8fd3d94ea1c04e4d.jpg",
            "ss_3fd8d5cde092beb50302eeb2fd67d6eba6d5c1c5.jpg"
        ],
        "review_css": "not_enough_reviews",
        "priority": 0,
        "added": 1617388189,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/40370/page_bg_generated_v6b.jpg?t=1572882809",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Simulation"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "The Misadventures of P.B. Winterbottom",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/40930/header_292x136.jpg?t=1568757248",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "355",
        "reviews_percent": 88,
        "release_date": "1271782200",
        "release_string": "20 Apr, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 4138,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"399\"><div class=\"discount_prices\"><div class=\"discount_final_price\">3,99€</div></div></div>",
                "discount_pct": 0,
                "price": 399
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_7ab3e8651d5bee82ad1505943e315818c1912247.jpg",
            "ss_21ccdf576ff2965c05be993b7f9acbe9fe2510ee.jpg",
            "ss_528f341aed32703c1bcbacb56f53aab3cbc7aab3.jpg",
            "ss_685886989a5b4f32cc633bf89d8d4e2783eb50ab.jpg"
        ],
        "review_css": "positive",
        "priority": 0,
        "added": 1617218642,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/40370/page_bg_generated_v6b.jpg?t=1572882809",
        "rank": 1000,
        "tags": [
            "Indie",
            "Puzzle",
            "Platformer",
            "Adventure",
            "Time Manipulation"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "For The Glory: A Europa Universalis Game",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/42810/header_292x136.jpg?t=1589877125",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "101",
        "reviews_percent": 68,
        "release_date": "1257987540",
        "release_string": "12 Nov, 2009",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2458,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_cdf595f3614c462c8d0490785f07d625ba2cfc2a.jpg",
            "ss_be1e40dfeaa1cb7e26d68a7ff7317543a50971de.jpg",
            "ss_8d23b0df9db9878b867a352ed5e24e080ef98a39.jpg",
            "ss_066073055a1eeeb4c993d1b82a27a0802837f00e.jpg"
        ],
        "review_css": "mixed",
        "priority": 835,
        "added": 1615846719,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/42810/page_bg_generated_v6b.jpg?t=1589877125",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Grand Strategy",
            "Historical"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Victoria I Complete",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/42980/header_292x136.jpg?t=1447353440",
        "review_score": 6,
        "review_desc": "Mostly Positive",
        "reviews_total": "159",
        "reviews_percent": 70,
        "release_date": "1282335540",
        "release_string": "20 Aug, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 4959,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_991c91b7d807c67792a2f1f09e5135f8c1f59369.jpg",
            "ss_a0fe1e1a6e1b649401c20ceb03f339683f02f51f.jpg",
            "ss_73db929c6b12f3291815bd2cdbfad77580fb403f.jpg",
            "ss_6986b3bfb3e15e87d48dcfd1aae97451bd2502fa.jpg"
        ],
        "review_css": "positive",
        "priority": 873,
        "added": 1615846719,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/42810/page_bg_generated_v6b.jpg?t=1589877125",
        "rank": 1000,
        "tags": [
            "Strategy",
            "Grand Strategy",
            "Real-Time with Pause",
            "Historical",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Dark Void™",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/45710/header_292x136.jpg?t=1590390493",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "437",
        "reviews_percent": 53,
        "release_date": "1264180860",
        "release_string": "22 Jan, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2795,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_ec26b3bababf1e388556edfb7f26f5cff6be2cd6.jpg",
            "ss_5498efed857723e336ddf073d6eccb853a0c34e0.jpg",
            "ss_079f7eff7fa79bc0f2cdd2e180988fe22568faec.jpg",
            "ss_42257f745354fa008e84eeeb5e67943ef8562606.jpg"
        ],
        "review_css": "mixed",
        "priority": 731,
        "added": 1519008210,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/42810/page_bg_generated_v6b.jpg?t=1589877125",
        "rank": 1000,
        "tags": [
            "Action",
            "Adventure",
            "Third-Person Shooter",
            "Third Person",
            "Sci-fi"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Dragon Age™: Origins Awakening",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/47730/header_292x136.jpg?t=1615217804",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "131",
        "reviews_percent": 93,
        "release_date": "1268866800",
        "release_string": "18 Mar, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 2824,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_fbdc41122b25f93091d282428e3c07fc4e9f8dc2.jpg",
            "ss_68d24b4ede08feb139e88c63b45f5d1a969dce3a.jpg",
            "ss_a90dbf79f505e242318a293c1e18d3fc07136b8d.jpg",
            "ss_1eb9355068b49222a80eb229104470667c792d44.jpg"
        ],
        "review_css": "positive",
        "priority": 449,
        "added": 1553199779,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/47730/page_bg_generated_v6b.jpg?t=1615217804",
        "rank": 1000,
        "tags": [
            "RPG",
            "Fantasy",
            "Party-Based RPG",
            "Choices Matter",
            "Multiple Endings"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Dragon Age: Origins - Ultimate Edition",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/47810/header_292x136.jpg?t=1615244558",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "14,121",
        "reviews_percent": 91,
        "release_date": "1288137960",
        "release_string": "27 Oct, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6517,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_7fe94447069d399c8b32c125d684ec7b255600ba.jpg",
            "ss_32fa8fda83dcb8152ba6d83bda8379eb1bf6ed2c.jpg",
            "ss_6d3f7f75d007bc2efe93b1f230b66850757001db.jpg",
            "ss_2ed7d42701bb8d97b5eaab3f26c9be5e37dc0957.jpg"
        ],
        "review_css": "positive",
        "priority": 468,
        "added": 1518742658,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/47730/page_bg_generated_v6b.jpg?t=1615217804",
        "rank": 910,
        "tags": [
            "RPG",
            "Fantasy",
            "Story Rich",
            "Singleplayer",
            "Choices Matter"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Battlefield: Bad Company 2 Vietnam",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/47880/header_292x136.jpg?t=1615216267",
        "review_score": 8,
        "review_desc": "Very Positive",
        "reviews_total": "199",
        "reviews_percent": 98,
        "release_date": "1292662620",
        "release_string": "18 Dec, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 6810,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"1499\"><div class=\"discount_prices\"><div class=\"discount_final_price\">14,99€</div></div></div>",
                "discount_pct": 0,
                "price": 1499
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_a4128a5943367b2f0e3973c673c5970d16e0aa94.jpg",
            "ss_202597d1c756f07634e61a995fe10bd2e8f3e5ba.jpg",
            "ss_f52c3f11a616c301281ca3f4f4f6b6d91797121f.jpg",
            "ss_01fc091f0e20c130524e93294def2e3ba337d2b0.jpg"
        ],
        "review_css": "positive",
        "priority": 574,
        "added": 1615846601,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/47880/page_bg_generated_v6b.jpg?t=1615216267",
        "rank": 1000,
        "tags": [
            "Action",
            "FPS",
            "Multiplayer",
            "War",
            "Singleplayer"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Silent Hunter 5®: Battle of the Atlantic",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/48110/header_292x136.jpg?t=1447352809",
        "review_score": 5,
        "review_desc": "Mixed",
        "reviews_total": "2,017",
        "reviews_percent": 43,
        "release_date": "1267736340",
        "release_string": "4 Mar, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 3079,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            },
            {
                "id": 13751,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"2999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">29,99€</div></div></div>",
                "discount_pct": 0,
                "price": 2999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_caf5ffb3f326d2c5647e2a04166b1e45851da77f.jpg",
            "ss_07bee50c4609217eebfde5c29cc686f8b37e0320.jpg",
            "ss_2932f186670aea7a28cd7c525544df7f0ff7966c.jpg",
            "ss_6c8e24cefa6ca6149ec93556069eff22579a608f.jpg"
        ],
        "review_css": "mixed",
        "priority": 829,
        "added": 1518805637,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/47880/page_bg_generated_v6b.jpg?t=1615216267",
        "rank": 930,
        "tags": [
            "Simulation",
            "Naval Combat",
            "World War II",
            "Submarine",
            "Naval"
        ],
        "is_free_game": false,
        "win": 1
    },
    {
        "name": "Voodoo Dice",
        "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/48150/header_292x136.jpg?t=1447353151",
        "review_score": 0,
        "review_desc": "9 user reviews",
        "reviews_total": "9",
        "reviews_percent": 100,
        "release_date": "1279216800",
        "release_string": "15 Jul, 2010",
        "platform_icons": "<span class=\"platform_img win\"></span>",
        "subs": [
            {
                "id": 4722,
                "discount_block": "<div class=\"discount_block discount_block_large no_discount\" data-price-final=\"999\"><div class=\"discount_prices\"><div class=\"discount_final_price\">9,99€</div></div></div>",
                "discount_pct": 0,
                "price": 999
            }
        ],
        "type": "Game",
        "screenshots": [
            "ss_60d0d4f56a1aac804f6b4101dc59eb4971947fbe.jpg",
            "ss_4bf00aba66aca81b92d8aca2dfe683a0479b70db.jpg",
            "ss_24dbe6b285da80fcb84a82505dd57654de288da2.jpg",
            "ss_cf3751e749b764d8acfcb979b919cb1439c2a7c0.jpg"
        ],
        "review_css": "not_enough_reviews",
        "priority": 905,
        "added": 1518742739,
        "background": "https://cdn.cloudflare.steamstatic.com/steam/apps/47880/page_bg_generated_v6b.jpg?t=1615216267",
        "rank": 1000,
        "tags": [
            "Casual",
            "Puzzle"
        ],
        "is_free_game": false,
        "win": 1
    }
]
```