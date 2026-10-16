# GET /contenthub/ajaxgetcontenthubdata

Returns the data that populates a Steam Content Hub page: the hub title and subtitle, per-section visibility settings, app lists, spotlights, daily deals and live broadcasts.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxgetcontenthubdata`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `hubtype` | string | No | The content hub type (e.g. `games`) |
> | `category` | string | No | The content hub category (used when `hubtype=category`) |
> | `l` | string | No | Language |
> | `cc` | string | No | The country code of the region (e.g. `US`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `homeViewSetting` | object | The visibility settings for each section of the content hub page |
> | `homeViewSetting.:section` | object | The flags for one hub section, keyed by section name. Known sections: `main_cluster`, `new_on_steam`, `recently_updated`, `tabs`, `specials`, `more_recommendations`, `friend_recommendations`, `curators`, `home`. |
> | `homeViewSetting.:section.top_sellers` | number | `1` to show the top sellers row, `null` to hide it |
> | `homeViewSetting.:section.early_access` | number | `1` to show the early access row, `null` to hide it |
> | `homeViewSetting.:section.games_already_in_library` | number | `1` to show the games already in library row, `null` to hide it |
> | `homeViewSetting.:section.recommended_for_you` | number | `1` to show the recommended for you row, `null` to hide it |
> | `homeViewSetting.:section.prepurchase` | number | `1` to show the pre-purchase row, `null` to hide it |
> | `homeViewSetting.:section.games` | number | `1` to show the games row, `null` to hide it |
> | `homeViewSetting.:section.software` | number | `1` to show the software row, `null` to hide it |
> | `homeViewSetting.:section.dlc_for_you` | number | `1` to show the DLC for you row, `null` to hide it |
> | `homeViewSetting.:section.dlc` | number | `1` to show the DLC row, `null` to hide it |
> | `homeViewSetting.:section.recently_viewed` | number | `1` to show the recently viewed row, `null` to hide it |
> | `homeViewSetting.:section.new_on_steam` | number | `1` to show the new on Steam row, `null` to hide it |
> | `homeViewSetting.:section.popular_new_releases` | number | `1` to show the popular new releases row, `null` to hide it |
> | `homeViewSetting.:section.games_not_in_library` | number | `1` to show the games not in library row, `null` to hide it |
> | `homeViewSetting.:section.only_current_platform` | number | `1` to show the only current platform filter, `null` to hide it |
> | `homeViewSetting.:section.video` | number | `1` to show the video row, `null` to hide it |
> | `homeViewSetting.:section.localized` | number | `1` to show the localized row, `null` to hide it |
> | `homeViewSetting.:section.virtual_reality` | number | `1` to show the virtual reality row, `null` to hide it |
> | `homeViewSetting.:section.recommended_by_curators` | number | `1` to show the recommended by curators row, `null` to hide it |
> | `homeViewSetting.:section.hidden` | number | `1` to show the hidden row, `null` to hide it |
> | `homeViewSetting.success` | number | Whether the request was successful |
> | `homeViewSetting.rwgrsn` | number | `TODO` |
> | `homeViewSettingOverride` | array | The home view settings override (empty in observed responses) |
> | `searchPreferences` | object | The search preferences of the user |
> | `searchPreferences.timestamp_updated` | number | Unix timestamp when the preferences were last updated |
> | `searchPreferences.hide_owned` | number | `1` to hide owned items in search results |
> | `searchPreferences.hide_ignored` | number | `1` to hide ignored items in search results |
> | `searchPreferences.hide_wishlist` | number | `1` to hide wishlisted items in search results |
> | `searchPreferences.infiniscroll` | number | `1` if infinite scroll is enabled |
> | `title` | string | The title of the content hub |
> | `subtitle` | string | The subtitle of the content hub |
> | `partnerTakeover` | object | The partner takeover settings |
> | `partnerTakeover.rgUnusedTakeoverAppIDs[]` | array | Unused partner takeover Steam [AppIDs](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `partnerTakeover.strCSS` | string | CSS for the partner takeover (or `null`) |
> | `mainListData[]` | array | The app lists shown on the hub page |
> | `mainListData[].id` | string | The list identifier. Known values: `specials`, `featured`, `top_sellers`, `concurrent`. |
> | `mainListData[].apps[]` | array | The apps in the list |
> | `mainListData[].apps[].item_type` | string | The item type (e.g. `app`) |
> | `mainListData[].apps[].id` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `spotlights[]` | array | The spotlight items shown in the specials carousel |
> | `spotlights[].url` | string | The URL the spotlight links to |
> | `spotlights[].image_url` | string | URL of the spotlight image |
> | `spotlights[].title` | string | The spotlight title (or `null`) |
> | `spotlights[].body` | string | The spotlight body text (plain text or a localization token) |
> | `spotlights[].end_date` | number | Unix timestamp when the spotlight ends |
> | `spotlights[].open_in_new_window` | boolean | Whether the spotlight opens in a new window |
> | `spotlights[].is_weeklong_deals` | boolean | Whether the spotlight is the Weeklong Deals link |
> | `spotlights[].item_count` | number | The number of items (Weeklong Deals spotlight only) |
> | `spotlights[].item` | object | The item the spotlight points to |
> | `spotlights[].item.type` | string | The item type (e.g. `app`) |
> | `spotlights[].item.id` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `dailyDeals[]` | array | The daily deal items |
> | `dailyDeals[].item` | object | The daily deal item |
> | `dailyDeals[].item.type` | string | The item type (e.g. `app`) |
> | `dailyDeals[].item.id` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `dailyDeals[].show_price` | boolean | Whether to show the price |
> | `dailyDeals[].end_date` | number | Unix timestamp when the deal ends |
> | `dailyDeals[].desc` | string | The deal description |
> | `broadcasts` | object | The live broadcasts shown on the hub |
> | `broadcasts.success` | number | Whether the broadcasts were loaded successfully |
> | `broadcasts.filtered[]` | array | The broadcast objects |
> | `broadcasts.filtered[].accountid` | number | The 32-bit account ID of the broadcaster |
> | `broadcasts.filtered[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) being broadcast |
> | `broadcasts.filtered[].title` | string | The broadcast title |
> | `broadcasts.filtered[].duration` | number | The broadcast duration in seconds |
> | `broadcasts.filtered[].viewer_count` | number | The number of viewers |
> | `broadcasts.filtered[].viewer_count_trusted` | string | The trusted viewer count |
> | `broadcasts.filtered[].has_adult_content` | number | Whether the broadcast has adult content |
> | `broadcasts.filtered[].relay_broadcast_id` | string | The relay broadcast ID |
> | `broadcasts.filtered[].thumbnail_http_address` | string | URL of the broadcast thumbnail |
> | `broadcasts.filtered[].publisher` | string | Whether the broadcaster is the game publisher |
> | `broadcasts.filtered[].whitelist_rank` | number | The whitelist rank |
> | `broadcasts.filtered[].event_gid[]` | array | The 64-bit IDs of the associated events |
> | `broadcasts.filtered[].rowversion` | string | The row version |
> | `broadcasts.filtered[].default_selection_priority` | number | The default selection priority |
> | `broadcasts.filtered[].snr` | string | The tracking identifier |
> | `broadcasts.filtered[].app_name` | string | The app name |
> | `broadcasts.filtered[].app_link` | string | URL of the app page |
> | `broadcasts.filtered[].app_capsule_image` | string | URL of the app capsule image |
> | `broadcasts.filtered[].popular` | boolean | Whether the broadcast is popular |
> | `broadcasts.filtered[].hub_popular` | boolean | Whether the broadcast is popular in the hub |
> | `broadcasts.filtered[].broadcaststeamid` | string | The 64-bit SteamID of the broadcaster |
> | `broadcasts.filtered[].store_title` | string | The title shown on the store |
> | `broadcasts.filtered[].left_panel` | string | URL of the left panel image |
> | `broadcasts.filtered[].right_panel` | string | URL of the right panel image |
> | `broadcasts.filtered[].broadcast_chat_visibility` | string | The chat visibility (`hide`/`show`/`remove`) |
> | `broadcasts.broadcast_chat_visibility` | string | The chat visibility |
> | `broadcasts.total_count` | number | The total number of broadcasts |
> | `broadcasts.err_msg` | string | The error message (empty when successful) |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetcontenthubdata?hubtype=games&l=english&cc=US
```
```json
{
    "success": 1,
    "homeViewSetting": {
        "main_cluster": {
            "top_sellers": 1,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": 1,
            "prepurchase": 1,
            "games": null,
            "software": 1,
            "dlc_for_you": 1,
            "dlc": null,
            "recently_viewed": 1,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": 1,
            "video": 1,
            "localized": 1,
            "virtual_reality": 1,
            "recommended_by_curators": null,
            "hidden": null
        },
        "new_on_steam": {
            "top_sellers": null,
            "early_access": null,
            "games_already_in_library": null,
            "recommended_for_you": null,
            "prepurchase": null,
            "games": null,
            "software": 1,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": 1,
            "video": 1,
            "localized": 1,
            "virtual_reality": 1,
            "recommended_by_curators": null,
            "hidden": null
        },
        "recently_updated": {
            "top_sellers": null,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": null,
            "prepurchase": null,
            "games": null,
            "software": 1,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": 1,
            "only_current_platform": 1,
            "video": 1,
            "localized": 1,
            "virtual_reality": 1,
            "recommended_by_curators": null,
            "hidden": null
        },
        "tabs": {
            "top_sellers": null,
            "early_access": 1,
            "games_already_in_library": 1,
            "recommended_for_you": null,
            "prepurchase": null,
            "games": null,
            "software": null,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": null,
            "video": null,
            "localized": 1,
            "virtual_reality": null,
            "recommended_by_curators": null,
            "hidden": null
        },
        "specials": {
            "top_sellers": 1,
            "early_access": 1,
            "games_already_in_library": 1,
            "recommended_for_you": 1,
            "prepurchase": null,
            "games": null,
            "software": null,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": 1,
            "games_not_in_library": null,
            "only_current_platform": null,
            "video": null,
            "localized": 1,
            "virtual_reality": null,
            "recommended_by_curators": null,
            "hidden": null
        },
        "more_recommendations": {
            "top_sellers": 1,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": 1,
            "prepurchase": null,
            "games": null,
            "software": null,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": 1,
            "games_not_in_library": null,
            "only_current_platform": 1,
            "video": null,
            "localized": 1,
            "virtual_reality": null,
            "recommended_by_curators": null,
            "hidden": null
        },
        "friend_recommendations": {
            "top_sellers": 1,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": null,
            "prepurchase": null,
            "games": null,
            "software": null,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": null,
            "video": null,
            "localized": 1,
            "virtual_reality": null,
            "recommended_by_curators": null,
            "hidden": null
        },
        "curators": {
            "top_sellers": null,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": null,
            "prepurchase": null,
            "games": null,
            "software": 1,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": 1,
            "video": 1,
            "localized": 1,
            "virtual_reality": 1,
            "recommended_by_curators": null,
            "hidden": null
        },
        "home": {
            "top_sellers": null,
            "early_access": 1,
            "games_already_in_library": null,
            "recommended_for_you": null,
            "prepurchase": 1,
            "games": null,
            "software": 1,
            "dlc_for_you": null,
            "dlc": null,
            "recently_viewed": null,
            "new_on_steam": null,
            "popular_new_releases": null,
            "games_not_in_library": null,
            "only_current_platform": null,
            "video": 1,
            "localized": 1,
            "virtual_reality": 1,
            "recommended_by_curators": null,
            "hidden": null
        },
        "success": 1,
        "rwgrsn": -2
    },
    "homeViewSettingOverride": [],
    "searchPreferences": {
        "timestamp_updated": 0,
        "hide_owned": 0,
        "hide_ignored": 1,
        "hide_wishlist": 0,
        "infiniscroll": 1
    },
    "title": "Games",
    "subtitle": "Browse the newest, top selling and discounted PC games on Steam",
    "partnerTakeover": {
        "rgUnusedTakeoverAppIDs": [],
        "strCSS": null
    },
    "mainListData": [
        {
            "id": "specials",
            "apps": [
                {
                    "item_type": "app",
                    "id": 1203620
                },
                {
                    "item_type": "app",
                    "id": 4954910
                }
            ]
        },
        {
            "id": "featured",
            "apps": []
        },
        {
            "id": "top_sellers",
            "apps": [
                {
                    "item_type": "app",
                    "id": 3219030
                },
                {
                    "item_type": "app",
                    "id": 4954910
                }
            ]
        },
        {
            "id": "concurrent",
            "apps": [
                {
                    "item_type": "app",
                    "id": 730
                },
                {
                    "item_type": "app",
                    "id": 578080
                }
            ]
        }
    ],
    "spotlights": [
        {
            "url": "https://store.steampowered.com/app/2807960",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/e887dd3121a22ae37ab491c3/020ee755487a8112dab889d0fa97a947558c68c5/vertical_capsule_english.jpg?t=1790708742",
            "title": "Free Weekend",
            "body": "#promo_ends_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 2807960
            }
        },
        {
            "url": "https://store.steampowered.com/app/3419520",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/78c7b33972683d15b96d93ac/4e98964e30046c6e1c8dcf3c6e816e344e2bbbcb/vertical_capsule_english.png?t=1791912153",
            "title": "WEEKEND DEAL",
            "body": "#promo_ends_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 3419520
            }
        }
    ],
    "dailyDeals": [
        {
            "item": {
                "type": "app",
                "id": 529180
            },
            "show_price": true,
            "end_date": 1792688400,
            "desc": "Today's deal!"
        }
    ],
    "broadcasts": {
        "success": 1,
        "filtered": [
            {
                "accountid": 1439405158,
                "appid": 1203620,
                "title": "",
                "duration": 213939,
                "viewer_count": 48028,
                "viewer_count_trusted": "45689",
                "has_adult_content": 0,
                "relay_broadcast_id": "3868410773065971172",
                "thumbnail_http_address": "https://steambroadcast.akamaized.net/broadcast/76561199399670886/4773245263654028882/thumbnail/?broadcast_origin=ext1-fra1.steamserver.net",
                "publisher": "1",
                "whitelist_rank": 0,
                "event_gid": [
                    "685254577766793745"
                ],
                "rowversion": "210736852047",
                "default_selection_priority": 0,
                "snr": "1_5_9__broadcasterid76561199399670886",
                "app_name": "Enshrouded",
                "app_link": "https://store.steampowered.com/app/1203620/Enshrouded/",
                "app_capsule_image": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1203620/98ca939f51b39bdd41e0e9198a9ccf8421148770/header_292x136_alt_assets_2.jpg?t=1792078032",
                "popular": true,
                "hub_popular": true,
                "broadcaststeamid": "76561199399670886",
                "store_title": "Now Broadcasting: Watch the developer play",
                "left_panel": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1203620/d855fbc86dfe683dc7e613694e6c68d59a365d3a/broadcast_left_panel.jpg?t=1792078032",
                "right_panel": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1203620/a842731787f5adf0d9af8fbf3e28e8da2f8a4e7c/broadcast_right_panel.jpg?t=1792078032",
                "broadcast_chat_visibility": "hide"
            }
        ],
        "broadcast_chat_visibility": "hide",
        "total_count": 949,
        "err_msg": ""
    }
}
```
