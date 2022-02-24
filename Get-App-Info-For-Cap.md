# GET /broadcast/ajaxgetappinfoforcap

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: `TODO`
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxgetappinfoforcap`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | `TODO` | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `feature` | string | `TODO` | `TODO` |
> | `cc` | string | `TODO` | Country code |
> | `l` | string | `TODO` | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `capsule` | string | `TODO` |
> | `main_capsule` | string | `TODO` |
> | `tiny_capsule` | string | `TODO` |
> | `capsule_link` | string | `TODO` |
> | `item_id` | string | `TODO` |
> | `icon_url` | string | `TODO` |
> | `library_asset` | string | `TODO` |
> | `tags[]` | array | `TODO` |
> | `tags[].name` | string | `TODO` |
> | `tags[].tagid` | number | `TODO` |
> | `content_descriptors[]` | array | `TODO` |
> | `available_windows` | boolean | `TODO` |
> | `available_mac` | boolean | `TODO` |
> | `available_linux` | boolean | `TODO` |
> | `microtrailer` | string | `TODO` |
> | `microtrailer_mp4` | string | `TODO` |
> | `support_vrhmd` | boolean | `TODO` |
> | `support_vrhmd_only` | boolean | `TODO` |
> | `no_main_cap` | boolean | `TODO` |
> | `creator_clan_ids[]` | array | `TODO` |
> | `localized_langs[]` | array | `TODO` |
> | `screenshot` | string | `TODO` |
> | `screenshot_list[]` | array | `TODO` |
> | `screenshot_list[].0` | string | `TODO` |
> | `screenshot_list[].1` | string | `TODO` |
> | `screenshot_list[].2` | string | `TODO` |
> | `screenshot_list[].3` | string | `TODO` |
> | `screenshot_list[].4` | string | `TODO` |
> | `screenshot_list[].5` | string | `TODO` |
> | `screenshot_list[].6` | string | `TODO` |
> | `screenshot_list[].7` | string | `TODO` |
> | `screenshot_list[].8` | string | `TODO` |
> | `screenshot_list[].9` | string | `TODO` |
> | `screenshot_list[].10` | string | `TODO` |
> | `screenshot_list[].11` | string | `TODO` |
> | `screenshot_list[].12` | string | `TODO` |
> | `screenshot_list[].13` | string | `TODO` |
> | `screenshot_list[].14` | string | `TODO` |
> | `screenshot_list[].15` | string | `TODO` |
> | `screenshot_list[].16` | string | `TODO` |
> | `screenshot_list[].17` | string | `TODO` |
> | `screenshot_list[].18` | string | `TODO` |
> | `screenshot_list[].19` | string | `TODO` |
> | `screenshot_list[].20` | string | `TODO` |
> | `screenshot_list[].21` | string | `TODO` |
> | `screenshot_list[].22` | string | `TODO` |
> | `screenshot_list[].23` | string | `TODO` |
> | `screenshot_list[].24` | string | `TODO` |
> | `screenshot_list[].25` | string | `TODO` |
> | `screenshot_list[].26` | string | `TODO` |
> | `screenshot_list[].27` | string | `TODO` |
> | `screenshot_list[].28` | string | `TODO` |
> | `screenshot_list[].29` | string | `TODO` |
> | `screenshot_list[].30` | string | `TODO` |
> | `screenshot_list[].31` | string | `TODO` |
> | `screenshot_list[].32` | string | `TODO` |
> | `screenshot_list[].33` | string | `TODO` |
> | `screenshot_list[].34` | string | `TODO` |
> | `screenshot_list[].35` | string | `TODO` |
> | `screenshot_list[].36` | string | `TODO` |
> | `screenshot_list[].37` | string | `TODO` |
> | `screenshot_list[].38` | string | `TODO` |
> | `screenshot_list[].39` | string | `TODO` |
> | `screenshot_list[].40` | string | `TODO` |
> | `screenshot_list[].41` | string | `TODO` |
> | `screenshot_list[].42` | string | `TODO` |
> | `screenshot_list[].43` | string | `TODO` |
> | `screenshot_list[].44` | string | `TODO` |
> | `screenshot_list[].45` | string | `TODO` |
> | `screenshot_list[].46` | string | `TODO` |
> | `screenshot_list[].47` | string | `TODO` |
> | `screenshot_list[].48` | string | `TODO` |
> | `screenshot_list[].49` | string | `TODO` |
> | `screenshot_list[].50` | string | `TODO` |
> | `screenshot_list[].51` | string | `TODO` |
> | `screenshot_list[].52` | string | `TODO` |
> | `screenshot_list[].53` | string | `TODO` |
> | `screenshot_list[].54` | string | `TODO` |
> | `screenshot_list[].55` | string | `TODO` |
> | `screenshot_list[].56` | string | `TODO` |
> | `screenshot_list[].57` | string | `TODO` |
> | `screenshot_list[].58` | string | `TODO` |
> | `screenshot_list[].59` | string | `TODO` |
> | `screenshot_list[].60` | string | `TODO` |
> | `screenshot_list[].61` | string | `TODO` |
> | `screenshot_list[].62` | string | `TODO` |
> | `screenshot_list[].63` | string | `TODO` |
> | `screenshot_list[].64` | string | `TODO` |
> | `screenshot_list[].65` | string | `TODO` |
> | `screenshot_list[].66` | string | `TODO` |
> | `screenshot_list[].67` | string | `TODO` |
> | `screenshot_list[].68` | string | `TODO` |
> | `screenshot_list[].69` | string | `TODO` |
> | `screenshot_list[].70` | string | `TODO` |
> | `screenshot_list[].71` | string | `TODO` |
> | `screenshot_list[].72` | string | `TODO` |
> | `screenshot_list[].73` | string | `TODO` |
> | `screenshot_list[].74` | string | `TODO` |
> | `screenshot_list[].75` | string | `TODO` |
> | `screenshot_list[].76` | string | `TODO` |
> | `screenshot_list[].77` | string | `TODO` |
> | `screenshot_list[].78` | string | `TODO` |
> | `screenshot_list[].79` | string | `TODO` |
> | `screenshot_list[].80` | string | `TODO` |
> | `screenshot_list[].81` | string | `TODO` |
> | `screenshot_list[].82` | string | `TODO` |
> | `screenshot_list[].83` | string | `TODO` |
> | `screenshot_list[].84` | string | `TODO` |
> | `screenshot_list[].85` | string | `TODO` |
> | `screenshot_list[].86` | string | `TODO` |
> | `screenshot_list[].87` | string | `TODO` |
> | `screenshot_list[].88` | string | `TODO` |
> | `screenshot_list[].89` | string | `TODO` |
> | `screenshot_list[].90` | string | `TODO` |
> | `screenshot_list[].91` | string | `TODO` |
> | `screenshot_list[].92` | string | `TODO` |
> | `screenshot_list[].93` | string | `TODO` |
> | `screenshot_list[].94` | string | `TODO` |
> | `screenshot_list[].95` | string | `TODO` |
> | `screenshot_list[].96` | string | `TODO` |
> | `screenshot_list[].97` | string | `TODO` |
> | `screenshot_list[].98` | string | `TODO` |
> | `screenshot_list[].99` | string | `TODO` |
> | `screenshot_list[].100` | string | `TODO` |
> | `screenshot_list[].101` | string | `TODO` |
> | `screenshot_list[].102` | string | `TODO` |
> | `screenshot_list[].103` | string | `TODO` |
> | `screenshot_list[].104` | string | `TODO` |
> | `screenshot_list[].105` | string | `TODO` |
> | `screenshot_list[].106` | string | `TODO` |
> | `screenshot_list[].107` | string | `TODO` |
> | `screenshot_list[].108` | string | `TODO` |
> | `screenshot_list[].109` | string | `TODO` |
> | `screenshot_list[].110` | string | `TODO` |
> | `screenshot_list[].111` | string | `TODO` |
> | `screenshot_list[].112` | string | `TODO` |
> | `screenshot_list[].113` | string | `TODO` |
> | `screenshot_list[].114` | string | `TODO` |
> | `screenshot_list[].115` | string | `TODO` |
> | `screenshot_list[].116` | string | `TODO` |
> | `screenshot_list[].117` | string | `TODO` |
> | `screenshot_list[].118` | string | `TODO` |
> | `screenshot_list[].119` | string | `TODO` |
> | `screenshot_list[].120` | string | `TODO` |
> | `screenshot_list[].121` | string | `TODO` |
> | `screenshot_list[].122` | string | `TODO` |
> | `screenshot_list[].123` | string | `TODO` |
> | `screenshot_list[].124` | string | `TODO` |
> | `screenshot_list[].125` | string | `TODO` |
> | `screenshot_list[].126` | string | `TODO` |
> | `age_safe_screenshot` | boolean | `TODO` |
> | `subid` | number | `TODO` |
> | `price` | string | `TODO` |
> | `discount_percent` | number | `TODO` |
> | `app_to_run` | number | `TODO` |
> | `cart_url` | string | `TODO` |
> | `add_to_cart_url` | string | `TODO` |
> | `is_free` | boolean | `TODO` |
> | `required_age` | number | `TODO` |
> | `languages[]` | array | `TODO` |
> | `languages[].language` | string | `TODO` |
> | `languages[].interface` | boolean | `TODO` |
> | `button_action` | string | `TODO` |
> | `success` | number | `TODO` |
> | `title` | string | `TODO` |
> | `release` | string | `TODO` |
> | `rt_release_date` | number | `TODO` |
> | `coming_soon` | boolean | `TODO` |
> | `library_asset_setup_complete` | boolean | `TODO` |
> | `social[]` | array | `TODO` |
> | `creator_list[]` | array | `TODO` |
> | `creator_list[].name` | string | `TODO` |
> | `creator_list[].clan_account_id` | number | `TODO` |
> | `creator_list[].type` | string | `TODO` |
> | `creator_list[].hidden` | boolean | `TODO` |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetappinfoforcap?appid=657200&feature=library-partner-events&cc=NL&l=english&origin=https:%2F%2Fsteamloopback.host
```
```json
{
    "appid": 657200,
    "capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/header.jpg?t=1624181121",
    "main_capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/capsule_616x353.jpg?t=1624181121",
    "tiny_capsule": "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/capsule_sm_120.jpg?t=1624181121",
    "capsule_link": "https://store.steampowered.com/app/657200/Hand_Simulator/?snr=1_100400_2100__2102",
    "item_id": "107915",
    "icon_url": "https://cdn.akamai.steamstatic.com/steamcommunity/public/images/apps/657200/b2ecce2712d54f1978496919c734b6da1d1cbb5e.jpg",
    "library_asset": "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/library_600x900.jpg?t=1624181121",
    "tags": [
        {
            "name": "Simulation",
            "tagid": 599
        },
        {
            "name": "Funny",
            "tagid": 4136
        },
        {
            "name": "Multiplayer",
            "tagid": 3859
        },
        {
            "name": "Difficult",
            "tagid": 4026
        },
        {
            "name": "VR",
            "tagid": 21978
        },
        {
            "name": "Memes",
            "tagid": 10397
        },
        {
            "name": "First-Person",
            "tagid": 3839
        },
        {
            "name": "Comedy",
            "tagid": 1719
        },
        {
            "name": "Psychological Horror",
            "tagid": 1721
        },
        {
            "name": "Intentionally Awkward Controls",
            "tagid": 14906
        }
    ],
    "content_descriptors": [],
    "available_windows": true,
    "available_mac": false,
    "available_linux": false,
    "microtrailer": "https://cdn.cloudflare.steamstatic.com/steam/apps/256754147/microtrailer.webm?t=1561228293",
    "microtrailer_mp4": "https://cdn.cloudflare.steamstatic.com/steam/apps/256754147/microtrailer.mp4?t=1561228293",
    "support_vrhmd": true,
    "support_vrhmd_only": false,
    "no_main_cap": false,
    "creator_clan_ids": [
        4873819
    ],
    "localized_langs": [
        0
    ],
    "screenshot": "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/ss_cd952dfd1213e8ed6bc951bc5bdc2f892396b7cf.1920x1080.jpg?t=1624181121",
    "screenshot_list": [
        "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/ss_cd952dfd1213e8ed6bc951bc5bdc2f892396b7cf.1920x1080.jpg?t=1624181121",
        "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/ss_34d5126d2fb28a5dde454842313d30448b468301.1920x1080.jpg?t=1624181121",
        "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/ss_fd8856a1574577fb537744bdb2da03b012c0e63a.1920x1080.jpg?t=1624181121",
        "https://cdn.cloudflare.steamstatic.com/steam/apps/657200/ss_f203e01e02079f67d7d7d0eebc5a1c1cf72224be.1920x1080.jpg?t=1624181121"
    ],
    "age_safe_screenshot": true,
    "subid": 185550,
    "price": "0,99€",
    "discount_percent": 50,
    "app_to_run": 657200,
    "cart_url": "https://store.steampowered.com/cart/",
    "add_to_cart_url": "https://store.steampowered.com/cart/addtocart",
    "is_free": false,
    "required_age": 0,
    "languages": [
        {
            "language": "english",
            "interface": true
        }
    ],
    "button_action": "Add to Cart",
    "success": 1,
    "title": "Hand Simulator",
    "release": "18 Jul, 2017",
    "rt_release_date": 1500419066,
    "coming_soon": false,
    "library_asset_setup_complete": true,
    "social": [],
    "creator_list": [
        {
            "name": "HFM Games",
            "clan_account_id": 4873819,
            "type": "developer",
            "hidden": false
        }
    ]
}
```