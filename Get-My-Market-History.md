# GET /market/myhistory

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/market/myhistory`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `norender` | string | No | `TODO` |
> | `start` | string | No | The starting offset |
> | `count` | string | Yes | The number of items |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
> | `pagesize` | number | The page size |
> | `total_count` | number | The total number of items |
> | `start` | number | The starting offset |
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
> | `assets.:appid.:contextid.:assetid.rollback_new_id` | string | `TODO` |
> | `assets.:appid.:contextid.:assetid.rollback_new_contextid` | string | `TODO` |
> | `assets.:appid.:contextid.:assetid.background_color` | string | The background color (hex) |
> | `assets.:appid.:contextid.:assetid.icon_url` | string | URL of the icon |
> | `assets.:appid.:contextid.:assetid.icon_url_large` | string | URL of the large icon |
> | `assets.:appid.:contextid.:assetid.descriptions[]` | array | The item descriptions |
> | `assets.:appid.:contextid.:assetid.descriptions[].type` | string | The type |
> | `assets.:appid.:contextid.:assetid.descriptions[].value` | string | The value |
> | `assets.:appid.:contextid.:assetid.tradable` | number | Whether the item is tradable |
> | `assets.:appid.:contextid.:assetid.actions[]` | array | The item actions |
> | `assets.:appid.:contextid.:assetid.actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name` | string | The name |
> | `assets.:appid.:contextid.:assetid.name_color` | string | The name color |
> | `assets.:appid.:contextid.:assetid.type` | string | The type |
> | `assets.:appid.:contextid.:assetid.market_name` | string | The market name of the item |
> | `assets.:appid.:contextid.:assetid.market_hash_name` | string | The market hash name of the item |
> | `assets.:appid.:contextid.:assetid.market_actions[]` | array | The market actions |
> | `assets.:appid.:contextid.:assetid.market_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.market_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.commodity` | number | Whether the item is a commodity |
> | `assets.:appid.:contextid.:assetid.market_tradable_restriction` | number | The market tradable restriction |
> | `assets.:appid.:contextid.:assetid.marketable` | number | Whether the item is marketable |
> | `assets.:appid.:contextid.:assetid.app_icon` | string | URL of the app icon |
> | `assets.:appid.:contextid.:assetid.owner` | number | The 64-bit SteamID of the item owner |
> | `assets.:appid.:contextid.:assetid.descriptions[].color` | string | The color |
> | `assets.:appid.:contextid.:assetid.market_buy_country_restriction` | string | `TODO` |
> | `assets.:appid.:contextid.:assetid.owner_actions[]` | array | The owner actions |
> | `assets.:appid.:contextid.:assetid.owner_actions[].link` | string | The URL |
> | `assets.:appid.:contextid.:assetid.owner_actions[].name` | string | The name |
> | `assets.:appid.:contextid.:assetid.market_fee_app` | number | The market fee app ID |
> | `assets.:appid.:contextid.:assetid.market_marketable_restriction` | number | The market marketable restriction |
> | `assets.:appid.:contextid.:assetid.item_expiration` | string | The item expiration date |
> | `events[]` | array | The events |
> | `events[].listingid` | string | The listing ID |
> | `events[].event_type` | number | The numeric event type |
> | `events[].time_event` | number | `TODO` |
> | `events[].time_event_fraction` | number | `TODO` |
> | `events[].steamid_actor` | string | `TODO` |
> | `events[].date_event` | string | `TODO` |
> | `purchases` | object | `TODO` |
> | `purchases.:purchaseid` | object | The purchase, keyed by purchase ID |
> | `purchases.:purchaseid.listingid` | string | The listing ID |
> | `purchases.:purchaseid.purchaseid` | string | The purchase ID |
> | `purchases.:purchaseid.time_sold` | number | Unix timestamp when sold |
> | `purchases.:purchaseid.steamid_purchaser` | string | `TODO` |
> | `purchases.:purchaseid.needs_rollback` | number | `TODO` |
> | `purchases.:purchaseid.failed` | number | `TODO` |
> | `purchases.:purchaseid.asset` | object | The asset |
> | `purchases.:purchaseid.asset.currency` | number | The currency code |
> | `purchases.:purchaseid.asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `purchases.:purchaseid.asset.contextid` | string | The context ID of the inventory |
> | `purchases.:purchaseid.asset.id` | string | The unique identifier |
> | `purchases.:purchaseid.asset.classid` | string | The class ID of the item |
> | `purchases.:purchaseid.asset.instanceid` | string | The instance ID of the item |
> | `purchases.:purchaseid.asset.amount` | string | The amount |
> | `purchases.:purchaseid.asset.status` | number | The status code |
> | `purchases.:purchaseid.asset.new_id` | string | `TODO` |
> | `purchases.:purchaseid.asset.new_contextid` | string | `TODO` |
> | `purchases.:purchaseid.paid_amount` | number | `TODO` |
> | `purchases.:purchaseid.paid_fee` | number | `TODO` |
> | `purchases.:purchaseid.currencyid` | string | The currency ID |
> | `purchases.:purchaseid.steam_fee` | number | The Steam fee |
> | `purchases.:purchaseid.publisher_fee` | number | The publisher fee |
> | `purchases.:purchaseid.publisher_fee_percent` | string | The publisher fee percentage |
> | `purchases.:purchaseid.publisher_fee_app` | number | The publisher fee app ID |
> | `purchases.:purchaseid.received_amount` | number | `TODO` |
> | `purchases.:purchaseid.received_currencyid` | string | `TODO` |
> | `purchases.:purchaseid.funds_held` | number | `TODO` |
> | `purchases.:purchaseid.time_funds_held_until` | number | `TODO` |
> | `purchases.:purchaseid.funds_revoked` | number | `TODO` |
> | `purchases.:purchaseid.funds_returned` | number | `TODO` |
> | `purchases.:purchaseid.avatar_actor` | string | `TODO` |
> | `purchases.:purchaseid.persona_actor` | string | `TODO` |
> | `listings` | object | The listings |
> | `listings.:listingid` | object | The listings |
> | `listings.:listingid.listingid` | string | The listing ID |
> | `listings.:listingid.price` | number | The price |
> | `listings.:listingid.fee` | number | The fee |
> | `listings.:listingid.publisher_fee_app` | number | The publisher fee app ID |
> | `listings.:listingid.publisher_fee_percent` | string | The publisher fee percentage |
> | `listings.:listingid.currencyid` | number | The currency ID |
> | `listings.:listingid.asset` | object | The asset |
> | `listings.:listingid.asset.currency` | number | The currency code |
> | `listings.:listingid.asset.appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `listings.:listingid.asset.contextid` | string | The context ID of the inventory |
> | `listings.:listingid.asset.id` | string | The unique identifier |
> | `listings.:listingid.asset.amount` | string | The amount |
> | `listings.:listingid.asset.market_actions[]` | array | The market actions |
> | `listings.:listingid.asset.market_actions[].link` | string | The URL |
> | `listings.:listingid.asset.market_actions[].name` | string | The name |
> | `listings.:listingid.original_price` | number | The original price |
> | `listings.:listingid.cancel_reason` | string | The cancellation reason |
> | `listings.:listingid.cancel_reason_short` | string | `TODO` |

## Example
```
GET https://steamcommunity.com/market/myhistory?norender=1&start=0&count=99
```
```json
{
    "success": true,
    "pagesize": 99,
    "total_count": 30266,
    "start": 0,
    "assets": {
        "753": {
            "6": {
                "39622914925": {
                    "currency": 0,
                    "appid": 753,
                    "contextid": "6",
                    "id": "39622914925",
                    "classid": "5958042751",
                    "instanceid": "0",
                    "amount": "0",
                    "status": 4,
                    "original_amount": "1",
                    "unowned_id": "39623577421",
                    "unowned_contextid": "6",
                    "background_color": "",
                    "icon_url": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgGwnIPkT4QPivs0XEwSOR-M87Sizbvs-2BEDL-ZTbDKnzbHgc8SbRbPWrfqDv37LuRQ2ufSe5-RlgMK_ME8mAbOcuKOhU50NEO5W-okAJ_EQQsd9d5eQK6zXFOYO8gkXFFcplTmnH4IpyK11xjOUM4WLnhArrBPdOgw30iCBhgSaBJMZXV5nL6vprzoNChqbs",
                    "icon_url_large": "IzMF03bk9WpSBq-S-ekoE33L-iLqGFHVaU25ZzQNQcXdA3g5gMEPvUZZEfSMJ6dESN8p_2SVTY7V2NgGwnIPkT4QPivs0XEwSOR-M87Sizbvs-2BEDL-ZTbDKnzbHgc8SbRbPWrfqDv37LuRQ2ufSe5-RlgMK_ME8mAbOcuKOhU50NEO5W-okAJ_EQQsd9d5eQK6zXFOYO8gkXFFcplTmnH4IpyK11xjOUM4WLnhArrBPdOgw30iCBhgSaBJMZXV5nL6vprzoNChqbs",
                    "descriptions": [
                        {
                            "value": ""
                        }
                    ],
                    "tradable": 1,
                    "owner_actions": [
                        {
                            "link": "https://steamcommunity.com/my/gamecards/1961390/",
                            "name": "View badge progress"
                        },
                        {
                            "link": "javascript:GetGooValue( '%contextid%', '%assetid%', 1961390, 4, 0 )",
                            "name": "Turn into Gems..."
                        }
                    ],
                    "name": "Market Stroll",
                    "type": "Sakura Succubus 6 Trading Card",
                    "market_name": "Market Stroll",
                    "market_hash_name": "1961390-Market Stroll",
                    "market_fee_app": 1961390,
                    "commodity": 1,
                    "market_tradable_restriction": 7,
                    "market_marketable_restriction": 7,
                    "marketable": 1,
                    "sealed": 0,
                    "sealed_type": 0,
                    "market_bucket_id": "B1961390-4",
                    "asset_properties": [],
                    "app_icon": "https://shared.fastly.steamstatic.com/community_assets/images/apps/753/1d0167575d746dadea7706685c0f3c01c8aeb6d8.jpg",
                    "owner": 0
                },
                // ...
            }
        }
    },
    "events": [
        {
            "listingid": "528764003256097562",
            "purchaseid": "528764003256097563",
            "event_type": 3,
            "time_event": 1791504838,
            "time_event_fraction": 260000000,
            "steamid_actor": "76561198089392664",
            "date_event": "8 Oct"
        },
        // ...
    ],
    "purchases": {
        "528764003256097562_528764003256097563": {
            "listingid": "528764003256097562",
            "purchaseid": "528764003256097563",
            "time_sold": 1791504838,
            "steamid_purchaser": "76561198089392664",
            "needs_rollback": 0,
            "failed": 0,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "39623577421",
                "classid": "5958042751",
                "instanceid": "0",
                "amount": "1",
                "status": 4,
                "new_id": "39623577421",
                "new_contextid": "6"
            },
            "paid_amount": 8,
            "paid_fee": 2,
            "currencyid": "2001",
            "steam_fee": 1,
            "publisher_fee": 1,
            "publisher_fee_percent": "0.100000001490116119",
            "publisher_fee_app": 1961390,
            "received_amount": 7,
            "received_currencyid": "2003",
            "funds_returned": 0,
            "added_tax": 0
        },
        // ...
    },
    "listings": {
        "528764003256097562": {
            "listingid": "528764003256097562",
            "price": 0,
            "fee": 0,
            "publisher_fee_app": 1961390,
            "publisher_fee_percent": "0.100000001490116119",
            "currencyid": 2003,
            "asset": {
                "currency": 0,
                "appid": 753,
                "contextid": "6",
                "id": "39622914925",
                "amount": "0"
            },
            "original_price": 7
        },
        // ...
    }
}
```