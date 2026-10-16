# GET /default/discounts_and_events_data/

Returns the discounts and events to display on the store home page.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/default/discounts_and_events_data/`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `t` | string | No | Cache-busting token appended to the URL by the client |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `items[]` | array | The discounts and events to display |
> | `items[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `items[].style` | string | The layout style (`full` or `half`) |
> | `items[].banner` | string | The banner type (`custom`, `daily_deal`, `weekend_deal` or `none`) |
> | `items[].url` | string | The URL the item links to |
> | `items[].image` | string | URL of the capsule image |
> | `items[].alt` | string | Alt text of the image |
> | `items[].price` | object | The price information |
> | `items[].price.discount_pct` | number | Discount percentage |
> | `items[].price.formatted_final_price` | string | The formatted final price |
> | `items[].price.formatted_original_price` | string | The formatted original price |
> | `items[].price.final_price_in_cents` | string | The final price in cents |
> | `items[].price.hide_discount_pct_for_compliance` | boolean | Whether the discount percentage is hidden for compliance |
> | `items[].title` | string | The item title |
> | `items[].page` | number | The page (column) the item is assigned to |
> | `items[].sale_page` | boolean | `true` when the item links to a sale page (optional) |
> | `items[].discount_text` | string | The discount text (optional) |

## Example
```
GET https://store.steampowered.com/default/discounts_and_events_data/
```
```json
{
    "items": [
        {
            "appid": 313120,
            "style": "full",
            "banner": "custom",
            "url": "https://store.steampowered.com/app/313120",
            "image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/spotlights/8f21291d8efea5516b0ebc1d/564849422553cca07769138b75c7fa77039f094d/vertical_capsule_english.png?t=1790791318",
            "alt": "Stranded Deep",
            "price": {
                "discount_pct": 60,
                "formatted_final_price": "6,39€",
                "formatted_original_price": "15,99€",
                "final_price_in_cents": "639",
                "hide_discount_pct_for_compliance": false
            },
            "title": "Free Weekend",
            "page": 0
        },
        {
            "appid": 724040,
            "style": "full",
            "banner": "custom",
            "url": "https://store.steampowered.com/sale/wbpubsale2026",
            "image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/spotlights/7cbb11ae576becd390cb61b5/a86eb4a29fc3d816b55ee02eec44a5786307b578/vertical_capsule_english.jpg?t=1791493473",
            "alt": "Warner Bros. Games Publisher Sale",
            "sale_page": true,
            "discount_text": "Up to -95%",
            "title": "Publisher Sale",
            "page": 0
        },
        {
            "appid": 2276930,
            "style": "half",
            "banner": "daily_deal",
            "url": "https://store.steampowered.com/app/2276930/Chillquarium/",
            "image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2276930/a9beecb64992fe4cfc83c199514e0e43a187528b/header.jpg?t=1792170494",
            "alt": "Chillquarium",
            "price": {
                "discount_pct": 55,
                "formatted_final_price": "2,65€",
                "formatted_original_price": "5,89€",
                "final_price_in_cents": "265",
                "hide_discount_pct_for_compliance": false
            },
            "page": 0
        },
        {
            "appid": 2426530,
            "style": "full",
            "banner": "weekend_deal",
            "url": "https://store.steampowered.com/app/2426530",
            "image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/spotlights/1fc13b616f37714a522d77ec/c59e993af74d22066c38ecdc99d07da725a46d7b/vertical_capsule_english.png?t=1790895812",
            "alt": "Nova Roma",
            "price": {
                "discount_pct": 35,
                "formatted_final_price": "19,49€",
                "formatted_original_price": "29,99€",
                "final_price_in_cents": "1949",
                "hide_discount_pct_for_compliance": false
            },
            "page": 1
        },
        {
            "appid": 285310,
            "style": "half",
            "banner": "none",
            "url": "https://store.steampowered.com/app/285310/RollerCoaster_Tycoon_Deluxe/",
            "image": "https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/285310/header.jpg?t=1733161367",
            "alt": "RollerCoaster Tycoon®: Deluxe",
            "price": {
                "discount_pct": 75,
                "formatted_final_price": "1,49€",
                "formatted_original_price": "5,99€",
                "final_price_in_cents": "149",
                "hide_discount_pct_for_compliance": false
            },
            "page": 3
        }
    ]
}
```
