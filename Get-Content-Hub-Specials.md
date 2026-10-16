# GET /contenthub/ajaxgetcontenthubspecials

Returns the spotlights and daily deals shown at the top of a content hub's specials section.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/contenthub/ajaxgetcontenthubspecials`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `l` | string | No | Language |
> | `hubtype` | string | No | The content hub type (e.g. `specials`) |
> | `category` | string | No | The content hub category |
> | `tagid` | number | No | The content hub tag ID |
> | `prune_list_optin_name` | string | No | The name of an opt-in list to prune from the results |
> | `optin_tagid` | number | No | The tag ID of the opt-in |
> | `optin_prune_tagid` | number | No | The tag ID of the opt-in list to prune |
> | `optin_only` | boolean | No | When `true`, only return opted-in items |
> | `tabuniqueid` | string | No | The unique ID of the tab |
> | `tabfilter` | string | No | The tab filter |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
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
> | `dailyDeals[].desc` | string | The deal description (a localization token) |

## Example
```
GET https://store.steampowered.com/contenthub/ajaxgetcontenthubspecials
```
```json
{
    "success": 1,
    "spotlights": [
        {
            "url": "https://store.steampowered.com/app/1857950",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/981f9328fcdc84e82e893cd0/bc00f5664e0325b3be16406d42ff72bd3e410de6/vertical_capsule_english.png?t=1779299772",
            "title": "WEEKEND DEAL",
            "body": "#promo_ends_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 1857950
            }
        },
        {
            "url": "https://store.steampowered.com/app/2426530",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/1fc13b616f37714a522d77ec/c59e993af74d22066c38ecdc99d07da725a46d7b/vertical_capsule_english.png?t=1790895812",
            "title": "WEEKEND DEAL",
            "body": "#promo_ends_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 2426530
            }
        },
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
            "is_weeklong_deals": true,
            "url": "https://store.steampowered.com/search/?filter=weeklongdeals",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/clusters/about_i18n_assets/about_i18n_assets_0/weeklong_spotlight_text_overlay_english.png?t=1770135282",
            "title": null,
            "body": "New deals each Monday",
            "open_in_new_window": false,
            "item_count": 9716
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
        },
        {
            "url": "https://store.steampowered.com/sale/wbpubsale2026",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/7cbb11ae576becd390cb61b5/a86eb4a29fc3d816b55ee02eec44a5786307b578/vertical_capsule_english.jpg?t=1791493473",
            "title": "Publisher Sale",
            "body": "#promo_ends_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 724040
            }
        },
        {
            "url": "https://store.steampowered.com/app/313120",
            "image_url": "https://shared.akamai.steamstatic.com/store_item_assets/steam/spotlights/8f21291d8efea5516b0ebc1d/564849422553cca07769138b75c7fa77039f094d/vertical_capsule_english.png?t=1790791318",
            "title": "Free Weekend",
            "body": "#label_play_free_until_custom",
            "end_date": 1792429200,
            "open_in_new_window": false,
            "item": {
                "type": "app",
                "id": 313120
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
        },
        {
            "item": {
                "type": "app",
                "id": 809230
            },
            "show_price": true,
            "end_date": 1792947600,
            "desc": "Today's deal!"
        },
        {
            "item": {
                "type": "app",
                "id": 859580
            },
            "show_price": true,
            "end_date": 1793293200,
            "desc": "Today's deal!"
        },
        {
            "item": {
                "type": "app",
                "id": 1296400
            },
            "show_price": true,
            "end_date": 1793293200,
            "desc": "Today's deal!"
        },
        {
            "item": {
                "type": "app",
                "id": 3385670
            },
            "show_price": true,
            "end_date": 1792688400,
            "desc": "Today's deal!"
        }
    ]
}
```
