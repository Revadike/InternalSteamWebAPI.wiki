# GET /market/recentcompleted

Returns the most recently completed (sold) listings on the Community Market.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/market/recentcompleted`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `more` | boolean | Whether there are more listings |
> | `results_html` | string | HTML of the results |
> | `listinginfo` | object | The listing information, keyed by `:listingid` |
> | `listinginfo.:listingid.listingid` | string | The listing ID |
> | `listinginfo.:listingid.price` | number | The price |
> | `listinginfo.:listingid.fee` | number | The fee |
> | `listinginfo.:listingid.publisher_fee_app` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) that receives the publisher fee |
> | `listinginfo.:listingid.publisher_fee_percent` | string | The publisher fee percentage |
> | `listinginfo.:listingid.currencyid` | number | The currency ID |
> | `listinginfo.:listingid.asset` | object | The asset |
> | `listinginfo.:listingid.asset.currency` | number | The currency code |
> | `listinginfo.:listingid.asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `listinginfo.:listingid.asset.contextid` | string | The context ID of the inventory |
> | `listinginfo.:listingid.asset.id` | string | The unique identifier |
> | `listinginfo.:listingid.asset.amount` | string | The amount |
> | `listinginfo.:listingid.asset.market_actions[]` | array | The market actions |
> | `listinginfo.:listingid.asset.market_actions[].link` | string | The URL |
> | `listinginfo.:listingid.asset.market_actions[].name` | string | The name |
> | `purchaseinfo` | object | The purchase information, keyed by `:purchaseid` |
> | `purchaseinfo.:purchaseid.listingid` | string | The listing ID |
> | `purchaseinfo.:purchaseid.purchaseid` | string | The purchase ID |
> | `purchaseinfo.:purchaseid.paid_amount` | number | The paid amount |
> | `purchaseinfo.:purchaseid.paid_fee` | number | The paid fee |
> | `purchaseinfo.:purchaseid.currencyid` | string | The currency ID |
> | `purchaseinfo.:purchaseid.steam_fee` | number | The Steam fee |
> | `purchaseinfo.:purchaseid.publisher_fee` | number | The publisher fee |
> | `purchaseinfo.:purchaseid.publisher_fee_percent` | string | The publisher fee percentage |
> | `purchaseinfo.:purchaseid.publisher_fee_app` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) that receives the publisher fee |
> | `purchaseinfo.:purchaseid.asset` | object | The asset |
> | `assets` | object | The items, keyed by `:appid`, `:contextid` and `:assetid` |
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
> | `assets.:appid.:contextid.:assetid.descriptions[]` | array | The item descriptions |
> | `assets.:appid.:contextid.:assetid.descriptions[].value` | string | The value |
> | `assets.:appid.:contextid.:assetid.descriptions[].color` | string | The color (hex) |
> | `assets.:appid.:contextid.:assetid.descriptions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.tradable` | number | Whether the item is tradable |
> | `assets.:appid.:contextid.:assetid.actions[]` | array | The item actions |
> | `assets.:appid.:contextid.:assetid.actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name_color` | string | The color (hex) of the item name |
> | `assets.:appid.:contextid.:assetid.type` | string | The type |
> | `assets.:appid.:contextid.:assetid.market_name` | string | The market name of the item |
> | `assets.:appid.:contextid.:assetid.market_hash_name` | string | The market hash name of the item |
> | `assets.:appid.:contextid.:assetid.market_actions[]` | array | The market actions |
> | `assets.:appid.:contextid.:assetid.market_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.market_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.commodity` | number | Whether the item is a commodity |
> | `assets.:appid.:contextid.:assetid.market_tradable_restriction` | number | The market tradable restriction |
> | `assets.:appid.:contextid.:assetid.market_marketable_restriction` | number | The market marketable restriction |
> | `assets.:appid.:contextid.:assetid.marketable` | number | Whether the item is marketable |
> | `assets.:appid.:contextid.:assetid.sealed` | number | Whether the item is sealed |
> | `assets.:appid.:contextid.:assetid.market_bucket_group_name` | string | The name of the market bucket group |
> | `assets.:appid.:contextid.:assetid.market_bucket_group_id` | string | The ID of the market bucket group |
> | `assets.:appid.:contextid.:assetid.sealed_type` | number | The sealed type |
> | `assets.:appid.:contextid.:assetid.market_name_inside_group` | string | The market name inside the group |
> | `assets.:appid.:contextid.:assetid.market_bucket_id` | string | The market bucket ID |
> | `assets.:appid.:contextid.:assetid.asset_properties[]` | array | The asset properties |
> | `assets.:appid.:contextid.:assetid.app_icon` | string | URL of the app icon |
> | `assets.:appid.:contextid.:assetid.owner` | number | The 64-bit SteamID of the item owner |
> | `currency[]` | array | The currencies |
> | `hovers` | string | HTML of the item hovers |
> | `app_data` | object | The app data, keyed by `:appid` |
> | `app_data.:appid.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `app_data.:appid.name` | string | The name |
> | `app_data.:appid.icon` | string | URL of the app icon |
> | `app_data.:appid.link` | string | URL of the app page |
> | `last_time` | number | Unix timestamp when the most recent listing was completed |
> | `last_listing` | string | The listing ID of the most recent completed listing |

## Example
```
GET https://steamcommunity.com/market/recentcompleted
```
```json
{
    "success": true,
    "more": true,
    "results_html": "<div class=\"market_listing_row market_recent_listing_row listing_525384400874097407\" id=\"listing_sell_sold_525384400874097407\">...</div>",
    "listinginfo": {
        "525384400874097407": {
            "listingid": "525384400874097407",
            "price": 0,
            "fee": 0,
            "publisher_fee_app": 2157210,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2005,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "35842708480",
                "amount": "0"
            }
        }
    },
    "purchaseinfo": {
        "525384400874097407_525384400874097408": {
            "listingid": "525384400874097407",
            "purchaseid": "525384400874097408",
            "paid_amount": 17,
            "paid_fee": 2,
            "currencyid": "2001",
            "steam_fee": 1,
            "publisher_fee": 1,
            "publisher_fee_percent": "0.100000001490116119",
            "publisher_fee_app": 2157210,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "39448083947",
                "classid": "6958490729",
                "instanceid": "0",
                "amount": "1",
                "new_id": "39448083947",
                "new_contextid": "6"
            }
        }
    },
    "assets": {
        "730": {
            "2": {
                "49339844810": {
                    "currency": 0,
                    "appid": 730,
                    "contextid": "2",
                    "id": "49339844810",
                    "classid": "6360309337",
                    "instanceid": "188530139",
                    "amount": "0",
                    "status": 4,
                    "original_amount": "1",
                    "unowned_id": "49339844810",
                    "unowned_contextid": "16",
                    "background_color": "2d3042",
                    "icon_url": "i0CoZ81Ui0m-9KwlBY1L_18myuGuq1wfhWSaZgMttyVfPaERSR0Wqmu7LAocGJai0ki7VeTHjNmpNCnHtwI6547z1UnvWwS_zcWwqCAOu6D_OqI9dKjCWmHGlb0lsrQ5GXHqlkhzsDvTwoyseHKSbxhgVMXmDRE0uA",
                    "descriptions": [
                        {
                            "type": "html",
                            "value": "This item commemorates the Perfect World Shanghai 2024 CS2 Major Championship.",
                            "color": "ffd700",
                            "name": "attribute"
                        }
                    ],
                    "tradable": 1,
                    "actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20F3E3F3EB4AFAD3F3DBF0C3F791F6FBF3E356B19BF383FB31A75E25",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "name": "Sticker | phzy | Shanghai 2024",
                    "name_color": "4b69ff",
                    "type": "High Grade Sticker",
                    "market_name": "Sticker | phzy | Shanghai 2024",
                    "market_hash_name": "Sticker | phzy | Shanghai 2024",
                    "market_actions": [
                        {
                            "link": "steam://run/730//+csgo_econ_action_preview%20F3E3F3EB4AFAD3F3DBF0C3F791F6FBF3E356B19BF383FB31A75E25",
                            "name": "Inspect in Game..."
                        }
                    ],
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "market_bucket_group_name": "Sticker | phzy | Shanghai 2024",
                    "market_bucket_group_id": "G18B90930046205080010A542",
                    "sealed_type": 0,
                    "market_name_inside_group": "Sticker",
                    "market_bucket_id": "18B90930046205080010A542",
                    "asset_properties": [],
                    "app_icon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
                    "owner": 0
                }
            }
        }
    },
    "currency": [],
    "hovers": "CreateItemHoverFromContainer( g_rgAssets, 'listing_sell_sold_525384400874097407_name', 753, '6', ...",
    "app_data": {
        "730": {
            "appid": 730,
            "name": "Counter-Strike 2",
            "icon": "https://shared.akamai.steamstatic.com/community_assets/images/apps/730/8dbc71957312bbd3baea65848b545be9eae2a355.jpg",
            "link": "https://steamcommunity.com/app/730"
        }
    },
    "last_time": 1790766027,
    "last_listing": "529892439980418399"
}
```
