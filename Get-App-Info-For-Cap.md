# GET /broadcast/ajaxgetappinfoforcap

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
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
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `feature` | string | No | `TODO` |
> | `cc` | string | No | The country code of the region (e.g. `US`) |
> | `l` | string | No | Language |
> | `origin` | string | No | The origin URL, changes the `Access-Control-Allow-Origin` header in the response |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `capsule` | string | URL of the capsule image |
> | `main_capsule` | string | URL of the main capsule image |
> | `tiny_capsule` | string | URL of the tiny capsule image |
> | `capsule_link` | string | `TODO` |
> | `item_id` | string | The item ID |
> | `icon_url` | string | URL of the icon |
> | `library_asset` | string | URL of the library asset |
> | `tags[]` | array | The tags |
> | `tags[].name` | string | The name |
> | `tags[].tagid` | number | The tag ID |
> | `content_descriptors[]` | array | The content descriptors |
> | `available_windows` | boolean | Whether it is available on Windows |
> | `available_mac` | boolean | Whether it is available on macOS |
> | `available_linux` | boolean | Whether it is available on Linux |
> | `microtrailer` | string | URL of the micro trailer |
> | `microtrailer_mp4` | string | URL of the micro trailer (MP4) |
> | `support_vrhmd` | boolean | Whether it supports VR headsets |
> | `support_vrhmd_only` | boolean | Whether it only supports VR headsets |
> | `no_main_cap` | boolean | Whether the main capsule is missing |
> | `creator_clan_ids[]` | array | The account IDs of the creator groups |
> | `localized_langs[]` | array | The localized languages |
> | `screenshot` | string | URL of the screenshot |
> | `screenshot_list[]` | array | The list of screenshots |
> | `age_safe_screenshot` | boolean | `TODO` |
> | `subid` | number | The subscription ID |
> | `price` | string | The price |
> | `discount_percent` | number | The discount percentage |
> | `app_to_run` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) to launch |
> | `cart_url` | string | The cart URL |
> | `add_to_cart_url` | string | The add-to-cart URL |
> | `is_free` | boolean | Whether the app is free |
> | `required_age` | number | The required age |
> | `languages[]` | array | The languages |
> | `languages[].language` | string | Language |
> | `languages[].interface` | boolean | `TODO` |
> | `button_action` | string | The button action |
> | `success` | number | Whether the request was successful |
> | `title` | string | The title |
> | `release` | string | The release date (formatted) |
> | `rt_release_date` | number | Unix timestamp of the release date |
> | `coming_soon` | boolean | `true` if unreleased, `false` if released |
> | `library_asset_setup_complete` | boolean | `TODO` |
> | `social[]` | array | `TODO` |
> | `creator_list[]` | array | `TODO` |
> | `creator_list[].name` | string | The name |
> | `creator_list[].clan_account_id` | number | The 32-bit account ID of the group |
> | `creator_list[].type` | string | The type |
> | `creator_list[].hidden` | boolean | Whether it is hidden |

> ### 404 Not Found
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |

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