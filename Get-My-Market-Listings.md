# GET /market/mylistings

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/mylistings`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `norender` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of items |
> | `assets` | object | The items |
> | `assets.:appid` | object | The items |
> | `assets.:appid.:contextid` | object | The items |
> | `assets.:appid.:contextid.:assetid` | object | The items |
> | `assets.:appid.:contextid.:assetid.currency` | number | The currency code |
> | `assets.:appid.:contextid.:assetid.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `assets.:appid.:contextid.:assetid.contextid` | string | The context ID of the inventory |
> | `assets.:appid.:contextid.:assetid.id` | string | The unique identifier |
> | `assets.:appid.:contextid.:assetid.classid` | string | The class ID of the item |
> | `assets.:appid.:contextid.:assetid.instanceid` | string | The instance ID of the item |
> | `assets.:appid.:contextid.:assetid.amount` | string | The amount |
> | `assets.:appid.:contextid.:assetid.status` | number | The status code |
> | `assets.:appid.:contextid.:assetid.original_amount` | string | The original amount |
> | `assets.:appid.:contextid.:assetid.unowned_id` | string | The unowned ID |
> | `assets.:appid.:contextid.:assetid.unowned_contextid` | string | The unowned context ID |
> | `assets.:appid.:contextid.:assetid.background_color` | string | The background color (hex) |
> | `assets.:appid.:contextid.:assetid.icon_url` | string | URL of the icon |
> | `assets.:appid.:contextid.:assetid.icon_url_large` | string | URL of the large icon |
> | `assets.:appid.:contextid.:assetid.descriptions[]` | array | The item descriptions |
> | `assets.:appid.:contextid.:assetid.descriptions[].value` | string | The value |
> | `assets.:appid.:contextid.:assetid.tradable` | number | Whether the item is tradable |
> | `assets.:appid.:contextid.:assetid.owner_actions[]` | array | The owner actions |
> | `assets.:appid.:contextid.:assetid.owner_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.owner_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name` | string | The name |
> | `assets.:appid.:contextid.:assetid.type` | string | The type |
> | `assets.:appid.:contextid.:assetid.market_name` | string | The market name of the item |
> | `assets.:appid.:contextid.:assetid.market_hash_name` | string | The market hash name of the item |
> | `assets.:appid.:contextid.:assetid.market_fee_app` | number | The market fee app ID |
> | `assets.:appid.:contextid.:assetid.commodity` | number | Whether the item is a commodity |
> | `assets.:appid.:contextid.:assetid.market_tradable_restriction` | number | The market tradable restriction |
> | `assets.:appid.:contextid.:assetid.market_marketable_restriction` | number | The market marketable restriction |
> | `assets.:appid.:contextid.:assetid.marketable` | number | Whether the item is marketable |
> | `assets.:appid.:contextid.:assetid.app_icon` | string | URL of the app icon |
> | `assets.:appid.:contextid.:assetid.owner` | number | The 64-bit SteamID of the item owner |
> | `assets.:appid.:contextid.:assetid.actions[]` | array | The item actions |
> | `assets.:appid.:contextid.:assetid.actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.actions[].name` | string | The name |
> | `start` | number | The starting offset |
> | `num_active_listings` | number | `TODO` |
> | `listings[]` | array | The listings |
> | `listings[].listingid` | string | The listing ID |
> | `listings[].time_created` | number | Unix timestamp when created |
> | `listings[].asset` | object | The asset |
> | `listings[].asset.currency` | number | The currency code |
> | `listings[].asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `listings[].asset.contextid` | string | The context ID of the inventory |
> | `listings[].asset.id` | string | The unique identifier |
> | `listings[].asset.classid` | string | The class ID of the item |
> | `listings[].asset.instanceid` | string | The instance ID of the item |
> | `listings[].asset.amount` | string | The amount |
> | `listings[].asset.status` | number | The status code |
> | `listings[].asset.original_amount` | string | The original amount |
> | `listings[].asset.unowned_id` | string | The unowned ID |
> | `listings[].asset.unowned_contextid` | string | The unowned context ID |
> | `listings[].asset.background_color` | string | The background color (hex) |
> | `listings[].asset.icon_url` | string | URL of the icon |
> | `listings[].asset.icon_url_large` | string | URL of the large icon |
> | `listings[].asset.descriptions[]` | array | The item descriptions |
> | `listings[].asset.descriptions[].type` | string | The type |
> | `listings[].asset.descriptions[].value` | string | The value |
> | `listings[].asset.tradable` | number | Whether the item is tradable |
> | `listings[].asset.owner_actions[]` | array | The owner actions |
> | `listings[].asset.owner_actions[].link` | string | The URL |
> | `listings[].asset.owner_actions[].name` | string | The name |
> | `listings[].asset.name` | string | The name |
> | `listings[].asset.type` | string | The type |
> | `listings[].asset.market_name` | string | The market name of the item |
> | `listings[].asset.market_hash_name` | string | The market hash name of the item |
> | `listings[].asset.market_fee_app` | number | The market fee app ID |
> | `listings[].asset.commodity` | number | Whether the item is a commodity |
> | `listings[].asset.market_tradable_restriction` | number | The market tradable restriction |
> | `listings[].asset.market_marketable_restriction` | number | The market marketable restriction |
> | `listings[].asset.marketable` | number | Whether the item is marketable |
> | `listings[].steamid_lister` | string | `TODO` |
> | `listings[].price` | number | The price |
> | `listings[].original_price` | number | The original price |
> | `listings[].fee` | number | The fee |
> | `listings[].currencyid` | string | The currency ID |
> | `listings[].converted_price` | number | The converted price |
> | `listings[].converted_fee` | number | The converted fee |
> | `listings[].converted_currencyid` | string | The converted currency ID |
> | `listings[].status` | number | The status code |
> | `listings[].active` | number | `TODO` |
> | `listings[].steam_fee` | number | The Steam fee |
> | `listings[].converted_steam_fee` | number | The converted Steam fee |
> | `listings[].publisher_fee` | number | The publisher fee |
> | `listings[].converted_publisher_fee` | number | The converted publisher fee |
> | `listings[].publisher_fee_percent` | string | The publisher fee percentage |
> | `listings[].publisher_fee_app` | number | The publisher fee app ID |
> | `listings[].cancel_reason` | number | The cancellation reason |
> | `listings[].item_expired` | number | `TODO` |
> | `listings[].original_amount_listed` | number | `TODO` |
> | `listings[].original_price_per_unit` | number | `TODO` |
> | `listings[].fee_per_unit` | number | `TODO` |
> | `listings[].steam_fee_per_unit` | number | `TODO` |
> | `listings[].publisher_fee_per_unit` | number | `TODO` |
> | `listings[].converted_price_per_unit` | number | The converted price per unit |
> | `listings[].converted_fee_per_unit` | number | The converted fee per unit |
> | `listings[].converted_steam_fee_per_unit` | number | The converted Steam fee per unit |
> | `listings[].converted_publisher_fee_per_unit` | number | The converted publisher fee per unit |
> | `listings[].time_finish_hold` | number | `TODO` |
> | `listings[].time_created_str` | string | `TODO` |
> | `listings_on_hold[]` | array | `TODO` |
> | `listings_to_confirm[]` | array | `TODO` |
> | `buy_orders[]` | array | `TODO` |

## Example
```
GET https://steamcommunity.com/market/mylistings?norender=1
```
```json
{
    "success": true,
    "pagesize": 10,
    "total_count": 600,
    "assets": {
        "753": {
            "6": {
                "38147166557": {
                    "currency": 0,
                    "appid": 753,
                    "contextid": "6",
                    "id": "38147166557",
                    "classid": "5729645257",
                    "instanceid": "0",
                    "amount": "1",
                    "status": 2,
                    "original_amount": "1",
                    "unowned_id": "38147166580",
                    "unowned_contextid": "6",
                    "background_color": "",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgPx3QFmz4QPivs0XEwRK5fLc_CxQuwjOeICH35b3HNIiDeGQNpGeFZPTqKqDOl4riXFDCcQ7woFg5QePcE92EdNMDYPBtu0Y8PqDW62VRzGVAqfddCdR2Ew3kSNrh4zSdEJp9ani30IcWMjQ00OkM4U-q1VLzHPNKtxiwhDxw0F6hMZoPGuzuspsDnLPqEkub4BDQ",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgPx3QFmz4QPivs0XEwRK5fLc_CxQuwjOeICH35b3HNIiDeGQNpGeFZPTqKqDOl4riXFDCcQ7woFg5QePcE92EdNMDYPBtu0Y8PqDW62VRzGVAqfddCdR2Ew3kSNrh4zSdEJp9ani30IcWMjQ00OkM4U-q1VLzHPNKtxiwhDxw0F6hMZoPGuzuspsDnLPqEkub4BDQ",
                    "descriptions": [
                        {
                            "value": ""
                        }
                    ],
                    "tradable": 1,
                    "owner_actions": [
                        {
                            "link": "https://steamcommunity.com/my/gamecards/1037930/",
                            "name": "View badge progress"
                        },
                        {
                            "link": "javascript:GetGooValue( '%contextid%', '%assetid%', 1037930, 10, 0 )",
                            "name": "Turn into Gems..."
                        }
                    ],
                    "name": "A Sudden Meeting",
                    "type": "Era of Miracles Trading Card",
                    "market_name": "A Sudden Meeting",
                    "market_hash_name": "1037930-A Sudden Meeting",
                    "market_fee_app": 1037930,
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "market_bucket_id": "B1037930-10",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg",
                    "owner": 0
                },
                // ...
            }
        }
    },
    "start": 0,
    "num_active_listings": 600,
    "listings": [
        {
            "listingid": "652599675020372954",
            "time_created": 1776146206,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "38147166557",
                "classid": "5729645257",
                "instanceid": "0",
                "amount": "1",
                "status": 2,
                "original_amount": "1",
                "unowned_id": "38147166580",
                "unowned_contextid": "6",
                "background_color": "",
                "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgPx3QFmz4QPivs0XEwRK5fLc_CxQuwjOeICH35b3HNIiDeGQNpGeFZPTqKqDOl4riXFDCcQ7woFg5QePcE92EdNMDYPBtu0Y8PqDW62VRzGVAqfddCdR2Ew3kSNrh4zSdEJp9ani30IcWMjQ00OkM4U-q1VLzHPNKtxiwhDxw0F6hMZoPGuzuspsDnLPqEkub4BDQ",
                "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgPx3QFmz4QPivs0XEwRK5fLc_CxQuwjOeICH35b3HNIiDeGQNpGeFZPTqKqDOl4riXFDCcQ7woFg5QePcE92EdNMDYPBtu0Y8PqDW62VRzGVAqfddCdR2Ew3kSNrh4zSdEJp9ani30IcWMjQ00OkM4U-q1VLzHPNKtxiwhDxw0F6hMZoPGuzuspsDnLPqEkub4BDQ",
                "descriptions": [
                    {
                        "type": "text",
                        "value": ""
                    }
                ],
                "tradable": 1,
                "owner_actions": [
                    {
                        "link": "https://steamcommunity.com/my/gamecards/1037930/",
                        "name": "#Profile_ViewBadgeProgress"
                    },
                    {
                        "link": "javascript:GetGooValue( '%contextid%', '%assetid%', 1037930, 10, 0 )",
                        "name": "#TradingCards_GrindIntoGoo"
                    }
                ],
                "name": "A Sudden Meeting",
                "type": "Era of Miracles Trading Card",
                "market_name": "A Sudden Meeting",
                "market_hash_name": "1037930-A Sudden Meeting",
                "market_fee_app": 1037930,
                "commodity": 1,
                "market_tradable_restriction": 7,
                "market_marketable_restriction": 7,
                "marketable": 1,
                "sealed": 0,
                "sealed_type": 0,
                "market_bucket_id": "B1037930-10",
                "asset_properties": []
            },
            "steamid_lister": "76561198042965266",
            "price": 15,
            "original_price": 15,
            "fee": 2,
            "currencyid": "2003",
            "converted_price": 15,
            "converted_fee": 2,
            "converted_currencyid": "2003",
            "status": 1,
            "active": 1,
            "steam_fee": 1,
            "converted_steam_fee": 1,
            "publisher_fee": 1,
            "converted_publisher_fee": 1,
            "publisher_fee_percent": "0.100000001490116119",
            "publisher_fee_app": 1037930,
            "cancel_reason": 0,
            "item_expired": 0,
            "original_amount_listed": 1,
            "original_price_per_unit": 15,
            "fee_per_unit": 2,
            "steam_fee_per_unit": 1,
            "publisher_fee_per_unit": 1,
            "converted_price_per_unit": 15,
            "converted_fee_per_unit": 2,
            "converted_steam_fee_per_unit": 1,
            "converted_publisher_fee_per_unit": 1,
            "time_finish_hold": 0,
            "has_pending_price_change": 0,
            "time_can_reprice": 0,
            "time_created_str": "13 Apr"
        },
        // ...
    ],
    "listings_on_hold": [],
    "listings_to_confirm": [],
    "buy_orders": []
}
```